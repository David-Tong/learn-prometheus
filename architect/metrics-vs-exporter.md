# Prometheus 指标采集：应用埋点与 Exporter

在 Prometheus 监控中，常见两种指标来源：

1. **应用自身生成并暴露指标**：在应用中加入指标库，记录 HTTP 请求、业务事件等，再通过指标端点提供给 Prometheus。
2. **Exporter 采集并暴露指标**：由独立进程读取操作系统、Kubernetes API 或其他系统的数据，将其转换为 Prometheus 指标格式，再提供给 Prometheus。

两者不是 Prometheus 的两种采集协议，也不是互斥方案。它们都是指标的生产方式；Prometheus 通常以相同的 pull 模式定期抓取其 HTTP 指标端点。

## 工作方式

### 应用直接暴露指标

```text
应用代码 / 框架埋点
        ↓
应用内指标库（例如 Micrometer）
        ↓
应用的指标端点（例如 /actuator/prometheus）
        ↓ Prometheus 定期抓取
Prometheus 时序数据
```

应用在处理请求或业务操作时更新计数器、直方图等指标。Prometheus 抓取端点时，指标库将当前指标序列化为 Prometheus 可读取的格式。

例如，Spring Boot 可使用 Actuator 和 Micrometer Prometheus registry 暴露 `/actuator/prometheus`。Micrometer 可记录 HTTP 请求数和耗时；订单完成数等业务指标则需要应用在适当的业务位置主动记录。仓库中的配置示例见 [Spring Boot 可观测性指南](../spring-observability/README.md)。

### Exporter 暴露指标

```text
操作系统 / Kubernetes API / 外部系统
        ↓ Exporter 读取或探测
Exporter 转换并暴露指标端点（通常为 /metrics）
        ↓ Prometheus 定期抓取
Prometheus 时序数据
```

Exporter 通常是独立进程或服务，负责从 Prometheus 原生指标格式以外的数据源读取数据，并将其转换、整理成指标。Prometheus 抓取的是 Exporter 的端点，而不是 Exporter 所读取的原始系统端点。

常见例子：

- **node-exporter** 读取主机操作系统信息，暴露 CPU、内存、磁盘和网络指标。
- **kube-state-metrics** 读取 Kubernetes API 中的对象状态，暴露 Pod、Deployment、Node 等资源的状态指标。
- **Blackbox Exporter** 按配置探测 HTTP、DNS、TCP 等目标，暴露探测结果和耗时。
- 数据库或其他外部系统的 Exporter 可读取其状态或内部统计信息，再暴露给 Prometheus。

## 对比

| 维度 | 应用内埋点并暴露指标 | Exporter 采集并暴露指标 |
| --- | --- | --- |
| 指标由谁产生 | 应用代码、运行时或框架 | 独立 Exporter 从目标系统读取或探测 |
| 适合观测什么 | HTTP 流量、业务操作、应用内部状态 | 主机、集群对象、数据库或第三方系统状态 |
| Prometheus 抓取对象 | 应用自己的指标端点 | Exporter 的指标端点 |
| 是否需要改应用 | 通常需要添加依赖、配置或埋点 | 通常不改目标应用，但需要部署和配置 Exporter |
| 业务语义 | 最容易在正确的业务事件处记录，例如“订单事务提交成功” | 通常只能表达 Exporter 能读取到的状态；不了解应用内部业务结果 |
| 部署与维护 | 指标库随应用发布；应用副本通常各自是一个抓取目标 | 多一个组件需要部署、升级、监控和配置；部署形态取决于 Exporter |
| 典型故障点 | 指标未埋点、端点未启用或不可达、标签设计不当 | Exporter 未运行、无法访问目标系统、抓取配置错误或数据转换不完整 |

## 如何选择

### 优先在应用中埋点的场景

- 需要衡量成功率、业务操作次数、业务处理延迟等**应用内部才能准确判断**的数据。
- 需要按受控的业务维度分析应用请求，例如 HTTP 方法、路由模板或状态码。
- 应用框架已经提供成熟的指标集成，例如 Spring Boot 与 Micrometer。

业务指标应在业务结果确定的位置记录。例如，若要统计成功提交的订单，应在事务成功提交后计数，而不是在请求刚进入时就计为成功。标签应使用数量有限、稳定的取值；不要把用户 ID、订单 ID 或请求 ID 等高基数值作为标签。

### 优先使用 Exporter 的场景

- 监控主机、Kubernetes 资源或无法修改的第三方系统。
- 目标系统没有 Prometheus 格式的指标端点，但 Exporter 能读取它的数据。
- 需要用现成、维护良好的 Exporter 复用标准指标，而不是自行编写采集程序。

部署 Exporter 时，还要确认它能访问所需数据源、Prometheus 能访问 Exporter 端点，并为 Exporter 端点配置合适的网络访问控制。Exporter 的 `up` 只说明 Prometheus 是否成功抓取 Exporter；若要确认 Exporter 能否访问其目标系统，还应查看对应的采集结果或 Exporter 提供的探测指标。

### 实际环境通常两者并用

例如，一个 Kubernetes 服务可以同时使用：

- 应用内的 Micrometer 指标，观察 API 请求量、延迟和业务结果；
- node-exporter，观察节点资源；
- kube-state-metrics，观察 Kubernetes 对象状态。

这些组件各自提供不同指标，最终由同一个 Prometheus 抓取和查询。仓库中的集群监控示例使用 node-exporter 和 kube-state-metrics；Spring Boot 示例则展示应用指标的配置。

## 常见误区

1. **“Exporter 方式不需要 Prometheus 抓取。”**  
   通常仍由 Prometheus 定期抓取 Exporter 暴露的端点。Exporter 负责采集或转换数据，不会自动把数据存入 Prometheus。

2. **“Exporter 指标和应用指标是两套不同的 Prometheus 数据。”**  
   只要被 Prometheus 成功抓取，它们都存为 Prometheus 时序数据，可以用 PromQL 查询。不同点在于指标来源、语义和采集链路。

3. **“应用提供了 `/metrics`，就自动有了所有业务指标。”**  
   端点只会暴露应用或指标库实际记录的内容。未埋点的业务事件不会因为启用端点而自动出现。

4. **“`up = 1` 就代表服务健康。”**  
   `up = 1` 表示 Prometheus 最近一次成功抓取该目标，并不代表业务请求成功，也不代表 Exporter 所观察的所有对象都健康。应结合目标指标、业务 SLI 和告警条件判断。

5. **“所有系统都应该各自部署一个 Exporter。”**  
   是否需要 Exporter 取决于数据来源和部署模型。有的应用直接暴露原生 Prometheus 指标，有的集成由集中式 Exporter 完成；应按具体 Exporter 的设计和目标数量选择，避免重复采集或不必要的组件。

## 简单决策流程

```text
要监控的数据是否来自应用内部业务行为？
  是 → 在应用中埋点，并通过指标端点暴露
  否 ↓
数据源是否已经原生暴露 Prometheus 指标？
  是 → 直接配置 Prometheus 抓取该端点
  否 → 查找适用的 Exporter；没有合适方案时再评估自行实现
```
