# 使用 Grafana 监控 Kubernetes 集群负载

本指南使用已有的 Prometheus、node-exporter 和 Grafana，按节点查看负载及其变化趋势。尚未部署时，请先参阅[部署指南](../provision/README.md)。

## 1. 登录 Grafana

在能访问 `master` 主机的网络中打开：

```text
http://master:30759/login
```

此地址假设 `master` 可解析到集群节点，且 Grafana NodePort 为 `30759`；实际端口可用 `kubectl get service grafana-ext -n prometheus` 确认。

- **用户名**：默认是 `admin`。
- **密码**：Grafana Helm Chart 可能生成初始密码，具体值因安装而异。不要猜测密码或将其提交到仓库；在有集群访问权限的 Bash 终端运行：

  ```bash
  kubectl get secret grafana -n prometheus -o jsonpath='{.data.admin-password}' | base64 --decode; echo
  ```

如果安装时自定义了用户名，也可以从同一个 Secret 获取初始用户名：

```bash
kubectl get secret grafana -n prometheus -o jsonpath='{.data.admin-user}' | base64 --decode; echo
```

以上 Secret 名称和 namespace 对应[部署指南](../provision/README.md)中的安装方式。如果安装配置使用其他 Secret，请按实际配置调整；登录密码后来被修改时，应使用修改后的密码。请勿分享命令输出。

## 2. 确认指标可用

登录后，在 Grafana 的 **Connections > Data sources** 确认 Prometheus 数据源可用；部署指南中的集群内地址是：

```text
http://prometheus-server.prometheus.svc.cluster.local:80
```

点击 **Save & test**，再进入 **Explore**，选择该数据源。查询区域默认可能显示 **Builder** 模式和 `Select metric`，不是直接输入 PromQL 的文本框。点击查询区域右上角的 **Code**，输入：

```promql
node_load1
```

点击页面右上角的蓝色刷新按钮运行查询。

正常情况下，每个 Linux 节点的 node-exporter 抓取实例会返回一条时间序列。`instance` 通常是抓取地址，不一定是 Kubernetes 节点名称。

如果没有结果，检查 node-exporter 和 Prometheus Targets：

```bash
kubectl get pods,services -n prometheus
```

在 Prometheus **Status > Targets** 中确认 node-exporter 的目标为 **UP**；若为 **DOWN**，查看目标的错误信息。没有目标时检查 Prometheus 的发现和抓取配置。刚启动时也可能需要等待一次抓取。

## 3. 查询节点负载

在 Grafana **Explore** 中依次运行：

```promql
node_load1
```

```promql
node_load5
```

```promql
node_load15
```

它们分别是 Linux 过去 1、5、15 分钟的 load average，反映可运行或处于不可中断等待状态的任务数量的平均值；它们不是 CPU 使用率百分比。短期负载高于长期负载可能表示负载正在上升，也需要结合趋势判断。

不同节点的 CPU 逻辑核心数可能不同。下面的查询将 5 分钟负载除以每个节点的逻辑 CPU 数，方便比较：

```promql
node_load5 / on (instance) count by (instance) (node_cpu_seconds_total{mode="idle"})
```

结果为 `1` 表示 load average 数值等于逻辑 CPU 数，不代表 CPU 一定用满。持续高于 `1` 值得关注，但负载也可能来自不可中断的 I/O 等待，应结合 CPU、磁盘和应用表现排查。这个查询假设每个节点只有一个 node-exporter 抓取实例；如果同一实例被重复抓取，请先按实际 `job` 等标签筛选，避免重复计数。

结合节点 CPU 使用率一起看：

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

结果单位为百分比。该查询需要至少两次抓取；高 load 但 CPU 使用率不高时，可进一步检查磁盘或其他 I/O 等待。节点内存、Pod 重启和 Deployment 状态查询见 [Kubernetes 可观测性指南](../kubernetes-observability/README.md)。

## 4. 创建 Dashboard

1. 在 Grafana 选择 **Dashboards > New > New dashboard > Add visualization**，选择 Prometheus 数据源。
2. 将查询编辑器切换到 **Code**，粘贴 `node_load1`、`node_load5` 或上面的归一化查询，点击 **Run queries**。
3. 选择 **Time series**，图例设置为 `{{instance}}`。load average 和归一化负载可使用 **Short** 单位；CPU 使用率面板使用 **Percent (0-100)**。
4. 点击 **Apply**，按需添加其他面板，然后保存 Dashboard，例如命名为 `Kubernetes - Cluster load`。

建议同时观察 1、5、15 分钟负载、归一化负载和 CPU 使用率，识别持续高负载的节点。集群总体情况需要结合所有节点查看，单个节点正常并不代表整个集群正常。告警示例及进一步排查方法见 [Kubernetes 可观测性指南](../kubernetes-observability/README.md)。
