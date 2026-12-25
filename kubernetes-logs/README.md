# 为现有 Kubernetes 监控增加 Loki 日志

本目录扩展仓库已有的 Prometheus 和 Grafana Helm 部署，增加 Loki 作为日志后端，并使用 Grafana Alloy 收集 Kubernetes Pod 日志：

```text
Pod 容器日志 → Grafana Alloy (DaemonSet) → Loki → Grafana
                   └── /metrics → Prometheus
```

此示例将 Loki 与 Alloy 安装到独立的 `loki` namespace；复用 `prometheus` namespace 中已有的 Prometheus 和 Grafana，不会再安装第二套 Prometheus 或 Grafana。Loki 使用单副本和文件系统存储，适合学习和小型测试环境，不是高可用或生产存储配置。

## 这条日志链路具体做什么？

这条链路解决的是“容器打印出来的日志如何集中起来，并在 Grafana 里搜索”，不是把日志变成 Prometheus 指标：

1. **Pod 产生日志**：容器把应用输出写到标准输出和标准错误；Kubernetes 容器运行时保存这些日志，供集群读取。
2. **Alloy 收集和转发**：Grafana Alloy 是运行在每个 Kubernetes 节点上的采集代理。这里把它部署成 DaemonSet，因此每个节点有一个 Alloy Pod。每个 Alloy 只通过 Kubernetes API 读取调度到本节点的 Pod 日志，附加 namespace、Pod、container 等标签，再把日志发送到 Loki。按节点采集既能覆盖集群节点，也避免每个 Alloy 副本重复读取整个集群的日志。
3. **Loki 接收和保存**：Loki 接收 Alloy 发来的日志，保存日志内容，并利用标签缩小搜索范围。它是日志后端，不替代 Prometheus 的指标存储。
4. **Grafana 查询和查看**：Grafana 添加 Loki 数据源后，可以在 Explore 用 LogQL 按 namespace、container 等标签筛选日志，也可搜索日志正文。例如 `{namespace="default"} |= "ERROR"`。
5. **Prometheus 监控 Alloy 本身**：Prometheus 可抓取 Alloy 暴露的 `/metrics`，用于观察采集代理状态。这是对 Alloy 的指标监控，不是日志传输所必需的步骤。

因此，`Alloy (DaemonSet) → Loki` 的意思是：**每台节点上的 Alloy 负责收集该节点 Pod 的日志并推送给 Loki；Loki 集中保存日志，Grafana 再从 Loki 查询和展示。** Alloy 不是日志数据库，Loki 不负责发现或读取 Kubernetes Pod，Grafana 也不会自行采集日志。

## 准备工作

- 已有可用的 Kubernetes 集群及 `kubectl`、Helm。
- 已按[仓库部署指南](../provision/README.md)部署 Prometheus 和 Grafana。
- 集群有默认 StorageClass，或为 Loki 配置一个可用的 StorageClass。Loki PVC 默认申请 `1Gi`。
- Alloy 需要通过 Kubernetes API 读取 Pod 元数据和日志。Helm Chart 会创建对应的 ServiceAccount 和 RBAC。

## 1. 安装 Loki

在仓库根目录执行：

```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update
helm upgrade --install loki grafana-community/loki --namespace loki --create-namespace --values kubernetes-logs/loki-values.yaml
```

等待 Loki 就绪并检查 PVC：

```bash
kubectl get pods,services,pvc -n loki
kubectl rollout status statefulset/loki-single-binary -n loki
```

如果你的 Chart 版本生成的 StatefulSet 名称不同，以 `kubectl get statefulsets -n loki` 的实际名称为准。Pod 未就绪时先检查事件和日志：

```bash
kubectl describe pod -n loki <loki-pod-name>
kubectl logs -n loki <loki-pod-name>
```

如果 PVC 一直处于 `Pending`，请检查 StorageClass：

```bash
kubectl get storageclass
kubectl describe pvc -n loki
```

在 `loki-values.yaml` 的 `singleBinary.persistence.storageClass` 指定集群已有的 StorageClass。不要在未确认存储方案时关闭持久化；PVC 删除可能导致日志数据丢失。

## 2. 安装 Grafana Alloy

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm upgrade --install alloy grafana/alloy --namespace loki --values kubernetes-logs/alloy-values.yaml
```

确认每个预期节点上都有 Alloy Pod，并检查日志：

```bash
kubectl get pods -n loki -o wide
kubectl logs -n loki -l app.kubernetes.io/name=alloy
```

这个配置通过 Kubernetes API 读取本节点上的 Pod 日志，不挂载宿主机目录。若集群使用 NetworkPolicy，请允许 Alloy 到 Loki Gateway 的集群内 HTTP 流量，以及 Alloy 到 Kubernetes API 的访问。

### Prometheus 抓取 Alloy 指标

Alloy Service 带有 Prometheus 抓取注解，暴露 Alloy 自身的 `/metrics`。只有当现有 Prometheus 的抓取配置确实读取 `prometheus.io/scrape`、`prometheus.io/port` 和 `prometheus.io/path` 注解时，该目标才会自动发现。可在 Prometheus **Status > Targets** 检查 Alloy 目标；未出现时，按[自动发现指南](../architect/prometheus-service-discovery.md)检查实际的 job 和 relabel 规则。日志转发不依赖这项指标抓取。

## 3. 在 Grafana 添加 Loki 数据源

进入 Grafana **Connections > Data sources > Add data source > Loki**，填写：

| 字段 | 值 |
| --- | --- |
| Name | `Loki` |
| URL | `http://loki-gateway.loki.svc.cluster.local` |

点击 **Save & test**。Grafana 在 Kubernetes 内运行，因此应使用集群内的 Loki Gateway 地址，而不是 `localhost`。如果测试失败，先确认 `loki-gateway` Service 和 Loki Pod：

```bash
kubectl get service loki-gateway -n loki
kubectl get pods -n loki
```

## 4. 查询日志

在 Grafana **Explore** 中选择 `Loki` 数据源，切换到 Code 模式，尝试：

```logql
{cluster="learn-prometheus"}
```

按 namespace 或容器过滤：

```logql
{cluster="learn-prometheus", namespace="default"}
```

```logql
{cluster="learn-prometheus", container="spring-boot-api"} |= "ERROR"
```

实际标签值以 Explore 中查询结果为准。配置中的 `cluster` 是示例标签；可以在 `alloy-values.yaml` 中改为集群的实际名称。不要把用户 ID、请求 ID 等高基数字段设为 Loki 标签；可在日志正文中保留并按需搜索。

## 数据保留与生产环境

- Loki 配置了 7 天保留期和 PVC。根据日志量调整容量、保留期及集群 StorageClass 的回收策略。
- 文件系统存储和单副本适用于演示，不提供高可用性。生产环境应根据容量和可用性要求配置对象存储、备份、认证、网络访问控制及资源 requests/limits。
- 当前 Alloy 为集群 Pod 日志配置读取权限。评估 RBAC 范围、租户隔离及日志中的敏感信息；日志访问权限应按组织要求控制。
- 本方案没有添加分布式链路追踪后端。若需要 trace，请另行部署 Tempo 等后端并配置 OpenTelemetry。

## 卸载和彻底删除

### 仅卸载 Alloy 和 Loki，保留数据

```bash
helm uninstall alloy -n loki
helm uninstall loki -n loki
```

卸载 Helm release 不一定会删除 Loki 的 PVC；检查 PVC，确认是否要保留日志数据：

```bash
kubectl get pvc -n loki
```

### 删除整个 Loki namespace 和其中的数据

以下操作会删除 `loki` namespace 中的**所有资源**，包括 Alloy、Loki、PVC 及其他工作负载；PVC 删除可能导致日志数据不可恢复。执行前确认已备份所需数据，并确认 `loki` namespace 没有其他需要保留的资源。

先卸载 Helm release，再检查 namespace 中的资源：

```bash
helm uninstall alloy -n loki
helm uninstall loki -n loki
kubectl get all,pvc,configmap,secret,serviceaccount,role,rolebinding -n loki
```

确认可以全部删除后：

```bash
kubectl delete namespace loki
```

底层存储是否一并删除取决于 PV 的 reclaim policy；删除 namespace 后可用 `kubectl get pv` 检查是否有遗留 PV。
