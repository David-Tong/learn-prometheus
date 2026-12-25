# Prometheus 和 Kubernetes 可观测性

本仓库使用 Prometheus、Grafana、Loki 和 Alloy 学习 Kubernetes 可观测性。

## 目录

- [provision：部署 Prometheus 和 Grafana](provision/README.md)
- [grafana-upgrade：升级 Grafana](grafana-upgrade/README.md)
- [Spring Boot 应用指标与 SLO](spring-observability/README.md)
- [Kubernetes 集群可观测性](kubernetes-observability/README.md)
- [Kubernetes 集群负载](kubernetes-cluster-load/README.md)
- [Kubernetes 日志采集](kubernetes-logs/README.md)
- architect：原理与架构
  - [应用埋点与 Exporter](architect/metrics-vs-exporter.md)
  - [Prometheus 自动发现和查询指标](architect/prometheus-service-discovery.md)
- [clean：清理教程部署的 Kubernetes 资源](clean/README.md)

建议先完成部署，再按需选择案例；不再需要环境时参考清理指南。案例中的文件路径和命令以仓库根目录为工作目录。
