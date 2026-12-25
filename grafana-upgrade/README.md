# Grafana Helm 升级指南

本指南介绍如何升级本仓库通过 Helm 安装在 `prometheus` namespace 中的 Grafana Release。升级前请先确认目标 Chart 和 Grafana 版本、备份配置及持久化数据；不要直接假设最新版与当前 Kubernetes、插件或配置兼容。

## 适用范围

本仓库的 Grafana Release 名为 `grafana`，Chart 为 `grafana/grafana`。Helm Chart 版本和其中 Grafana 应用版本是两个不同的版本号。升级时应显式选择经过确认的 Chart 版本，并查看该 Chart 对应的 Grafana 应用版本。

以下命令使用 Bash。请在能访问目标 Kubernetes 集群的终端执行，并确认 `kubectl` 当前 context 正确。

## 1. 检查当前版本和状态

```bash
kubectl config current-context
helm list -n prometheus
helm status grafana -n prometheus
helm history grafana -n prometheus
kubectl get pods,pvc,service -n prometheus
```

记录 `helm list` 中 Grafana 的 `CHART` 和 `APP VERSION`，并确认 Grafana Pod、PVC 和 Service 状态正常。升级失败时，这些信息可用于排查和回滚。

## 2. 备份配置和数据

先将当前 Release 的用户配置保存到安全位置：

```bash
helm get values grafana -n prometheus -o yaml > grafana-values-backup.yaml
```

备份文件可能包含敏感配置，不要提交到 Git 或分享给未经授权的人。还应根据环境备份 Grafana 的持久化卷数据；PVC 本身不是备份。确认备份可用后再继续。

本仓库的安装命令启用了持久化。不要在升级时关闭持久化或删除 Grafana PVC，否则可能丢失 Grafana 数据库中的 Dashboard、用户和其他状态。

## 3. 选择并检查目标 Chart 版本

更新本机 Chart 仓库索引并查看可用版本：

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm search repo grafana/grafana --versions
```

从输出中选择目标 Chart 版本，将下面的 `<目标-chart版本>` 替换为明确的版本号。检查 Chart 元数据和默认配置，确认 Chart 支持的 Grafana 应用版本以及配置变更：

```bash
helm show chart grafana/grafana --version <目标-chart版本>
helm show values grafana/grafana --version <目标-chart版本>
```

升级大版本前，阅读 Grafana 和 Helm Chart 对应版本的升级说明，特别检查弃用配置、插件兼容性及数据库迁移要求。不要仅因某版本号较新就直接升级。

## 4. 执行 Helm 升级

确认目标版本及备份无误后，使用原 Release 名称、namespace 和现有用户配置升级：

```bash
helm upgrade grafana grafana/grafana \
  --namespace prometheus \
  --version <目标-chart版本> \
  --reuse-values
```

`--reuse-values` 会沿用 Release 现有的用户配置。若目标 Chart 有配置键变更，应按该版本的 Chart 文档更新配置，而不是盲目复用旧配置。升级期间 Grafana Pod 可能重启并短暂不可用。

## 5. 验证升级结果

```bash
helm status grafana -n prometheus
helm list -n prometheus
kubectl rollout status deployment/grafana -n prometheus
kubectl get pods,pvc,service -n prometheus
```

部署资源名称若与默认值不同，请先用 `kubectl get deployments -n prometheus` 找到实际 Deployment 名称。确认 Pod 已就绪、PVC 仍为 `Bound`、Grafana Service 仍存在，然后登录 Grafana 检查 Dashboard、数据源、插件和告警页面，并实际运行一次查询。

## 6. 升级异常时回滚

查看升级历史并选择升级前的 revision：

```bash
helm history grafana -n prometheus
helm rollback grafana <升级前的revision> -n prometheus
kubectl rollout status deployment/grafana -n prometheus
```

回滚只恢复 Helm 管理的 Kubernetes 资源和 Chart 配置，不会自动撤销 Grafana 对持久化数据库执行的数据迁移。若新版本已迁移数据库，回滚前应参考相应版本的 Grafana 升级说明，并在必要时从升级前的数据备份恢复。
