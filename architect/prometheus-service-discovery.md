# Prometheus 如何自动发现和查询指标

Prometheus 的自动发现主要解决的是**找到要抓取的目标地址**，不是自动生成业务指标。应用或 Exporter 先暴露 Prometheus 格式的 HTTP 指标端点；Prometheus 根据发现规则找到端点，定期抓取并保存其中的时间序列，之后才能用 PromQL 查询。

```text
应用埋点 / Exporter → HTTP 指标端点
                          ↑ 定期抓取
Kubernetes API → 服务发现 → relabel 筛选和改写 → Target → Prometheus 存储 → PromQL / Grafana
```

Prometheus 也可以使用静态地址、DNS、云平台等其他方式发现目标。本文重点介绍 Kubernetes 中已有 `kubernetes-service-endpoints` job 时如何确认发现规则、找到目标和查询指标。指标由应用产生还是由 Exporter 提供，可参考[应用埋点与 Exporter](metrics-vs-exporter.md)。

## 1. 先看实际配置，不要只看 job 名称

`kubernetes-service-endpoints` 是一个抓取配置的常见名称，不是 Prometheus 内置的固定功能。不同 Chart、版本和自定义配置中的规则可能不同；已有这个名称也不保证所有 Service 或注解都会被采集。

打开 Prometheus 的 **Status > Configuration**，搜索 `job_name: kubernetes-service-endpoints`。页面名称或布局因版本可能略有不同。重点检查：

| 配置 | 要确认什么 |
| --- | --- |
| `kubernetes_sd_configs` | 是否使用 Kubernetes 服务发现；`role` 是 `endpoints` 还是 `endpointslice`；是否限制 namespace。 |
| `relabel_configs` | 如何根据发现到的元数据保留或丢弃目标，是否读取 Service 注解、改写地址、路径和协议，以及是否保留 `namespace`、`service` 等标签。 |
| `metrics_path`、`scheme`、`scrape_interval` | 未被规则覆盖时使用什么路径、协议和抓取间隔。 |
| `metric_relabel_configs` | 抓取后是否进一步过滤或改写指标；即使目标为 `UP`，部分指标也可能被丢弃。 |

在 **Status > Service Discovery** 找到该 job，可以查看发现到的元数据和 relabel 后的结果，包括被丢弃的目标；保留的 dropped target 数量可能受配置限制。再到 **Status > Targets** 查看实际抓取 URL、最终标签、状态和错误。

发现阶段的 `__meta_kubernetes_*` 是临时元数据，只有被 relabel 规则映射或保留的标签才会出现在最终时间序列中。例如 `namespace` 和 `service` 是常见标签，但不是所有安装都一定有。查询前以 **Targets** 页面实际显示的标签为准。

Prometheus Operator 是另一种常见安装方式：它可以根据 `ServiceMonitor`、`PodMonitor` 等资源生成抓取配置。创建这些资源也不保证一定生效，还要检查 Prometheus 对 monitor 的选择器及其 namespace 范围；它们与注解抓取并不是同一机制。如果两个 job 同时抓取同一端点，可能产生重复采集，应检查 Targets。

## 2. Kubernetes 中的发现流程

以本仓库 Spring Boot 示例使用的 Service 注解模式为例，前提是实际 job 的 relabel 规则支持这些注解：

1. 应用暴露指标，例如 `/actuator/prometheus`。Service 的 selector 选择对应 Pod；Kubernetes 为 Service 维护 Endpoints 或 EndpointSlice，其中包含后端地址和端口。
2. Prometheus 用自身 Kubernetes 身份访问 API，按配置的发现角色和 namespace 范围获取对象变化。它需要相应的 API 权限。
3. 抓取 job 的 relabel 规则根据发现元数据筛选目标。例如，保留 Service 上 `prometheus.io/scrape: "true"` 的目标，并按配置读取路径、端口和协议注解。
4. Prometheus 对保留下来的每个 Target 定期发起 HTTP 请求。对于此类 endpoint 发现，实际抓取地址通常是后端 IP 和端口，而不是 Service 的 ClusterIP；具体 URL 以 Targets 页面为准。
5. 抓取成功后，指标经可能存在的指标 relabel 等处理再写入 Prometheus。查询按指标名和标签选择已保存的时间序列。

例如，下面的注解位于 **Service 的 `metadata.annotations`**，不是应用代码，也不是 Prometheus 的通用内置指令：

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/path: /actuator/prometheus
    prometheus.io/port: "8080"
```

只有对应 job 明确读取这些注解时它们才有作用。端口要与实际后端指标监听端口及 relabel 规则匹配；不要假定 Service 的 `port`、`targetPort` 和容器监听端口始终相同。完整示例见 [Spring Boot Service 配置](../spring-observability/spring-boot-observability.yaml)和[部署指南](../spring-observability/README.md)。

## 3. 已有 job，怎么查看发现了什么？

先到 **Status > Targets** 展开 `kubernetes-service-endpoints`：

- **Endpoint / URL**：Prometheus 实际抓取的地址、端口和路径。
- **Labels**：最终用于区分来源的标签，例如 `job`、`instance`，以及规则可能添加的 `namespace`、`service`。
- **UP / DOWN**：最近一次抓取成功或失败；`DOWN` 时查看页面中的错误。

在 Prometheus 查询页运行：

```promql
up{job="kubernetes-service-endpoints"}
```

每条结果对应一个匹配的抓取目标，`1` 表示最近一次抓取成功，`0` 表示失败。结果中的标签可用于进一步筛选；例如，**仅当实际存在这些标签且值与示例一致时**：

```promql
up{job="kubernetes-service-endpoints", namespace="observability-demo", service="spring-boot-api"}
```

`up` 是 Prometheus 针对抓取生成的指标，不是应用的业务健康状态。查询为空也不等于 `up=0`：目标可能没有被发现、已被丢弃或移除，标签值可能不匹配，或查询的时间点没有该序列。先去 Targets 和 Service Discovery 核对。

也可以从 Kubernetes 侧查看 Service 与后端。以下以仓库示例为例，请替换 namespace 和名称：

```bash
kubectl get service spring-boot-api -n observability-demo -o yaml
kubectl get pods -n observability-demo -l app.kubernetes.io/name=spring-boot-api -o wide
kubectl get endpoints spring-boot-api -n observability-demo -o yaml
kubectl get endpointslices -n observability-demo -l kubernetes.io/service-name=spring-boot-api -o yaml
```

检查 Service 注解、selector、端口及后端地址；还要结合 endpoint 的就绪状态和 job 的实际 relabel 规则判断是否会被抓取。使用哪类资源取决于 job 的发现角色，不要假设它一定使用 EndpointSlice。某些环境可能限制访问或不提供其中一种资源。

## 4. 已发现目标，怎么查看它提供了哪些指标？

先确认目标为 `UP`，在 Targets 页面找到它的 URL 和标签。然后在查询页执行以下查询，列出**当前能查询到**的指标名及每个指标匹配的时间序列数量：

```promql
count by (__name__) ({__name__=~".+", job="kubernetes-service-endpoints"})
```

如果这个 job 下目标很多，结果可能很大。可以先按 Targets 中确认存在的标签缩小范围：

```promql
count by (__name__) ({__name__=~".+", job="kubernetes-service-endpoints", namespace="observability-demo", service="spring-boot-api"})
```

这些查询也可能包含 Prometheus 自身生成的抓取指标，如 `up`；数量是时间序列数，不是指标值或请求次数。查询的是当前已存储且匹配的序列，并非目标端点暴露内容的完整清单：未产生、被过滤或当前无样本的指标可能不出现。也可以在查询页输入已知指标名，利用界面的指标名补全查找。

例如仓库已有的 kube-state-metrics 例子：

```promql
up{job="kubernetes-service-endpoints", namespace="prometheus", service="prometheus-kube-state-metrics"}
```

```promql
kube_pod_container_status_restarts_total
```

第一个查询检查指定目标的抓取状态；第二个查询容器累计重启次数。实际 Service 名和标签以你的集群为准；第二个查询不依赖该特定 job，但必须有某个目标成功采集到这个指标。更多查询见 [Kubernetes 可观测性指南](../kubernetes-observability/README.md)。

想直接检查某个应用当前暴露的原始指标，可在本机临时转发 Service 端口（另开终端运行 `curl`）：

```bash
kubectl port-forward -n observability-demo service/spring-boot-api 18080:8080
```

```bash
curl http://localhost:18080/actuator/prometheus
```

这会通过 Service 选择一个后端，实际端口和路径请按应用修改。它能帮助确认应用是否暴露指标，但**不能证明 Prometheus Pod 到目标的网络可达**，也不保证看到每个副本的内容；完成后按 `Ctrl+C` 停止转发。原始端点中有指标而 PromQL 查不到时，检查抓取 URL、标签、时间范围及指标过滤规则。

## 5. 常见排查顺序

| 现象 | 优先检查 |
| --- | --- |
| 找不到 job | **Status > Configuration** 中是否有该 job；安装方式是否改用其他 job 或 Operator 管理的配置。 |
| 有 job，但没有目标 | Service 和后端是否存在；发现角色及 namespace 范围；Prometheus 的 Kubernetes API 权限；**Service Discovery** 中是否被 relabel 丢弃；注解是否放在规则读取的对象上。 |
| 有目标但 `DOWN` | Targets 的错误、实际 URL、端口、路径、协议、认证、网络策略和应用监听地址；从 Prometheus 所在网络验证连通性。 |
| 目标 `UP`，指标不存在 | 端点是否真正暴露该指标、是否需要流量或业务事件才产生、指标名和标签是否正确、`metric_relabel_configs` 是否过滤、查询时间是否合适。 |
| 指标出现多份 | 检查是否由多个 job、多个 Prometheus 或多个副本采集；核对 `job`、`instance` 等标签，避免重复计数。 |

对于本仓库的 Spring Boot 示例，完整验证顺序是：检查 Service 注解和后端 → 检查 Service Discovery 和 Targets → 查询 `up` → 查询应用实际暴露的指标 → 在 Grafana 选择对应 Prometheus 数据源查询。

## 参考

- [Prometheus 配置：服务发现和 relabel](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Prometheus：Jobs 和 Instances](https://prometheus.io/docs/concepts/jobs_instances/)
- [Prometheus Operator：使用 ServiceMonitor 和 PodMonitor](https://prometheus-operator.dev/docs/developer/getting-started/)
