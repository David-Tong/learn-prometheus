# 清理 Kubernetes 资源

本指南清理本仓库教程部署的 Spring Boot 示例、Alloy、Loki、Grafana 和 Prometheus。它不会清空整个 Kubernetes 集群，也不会删除其他 namespace 或集群基础组件。以下命令使用 Bash 和仓库中的默认名称；如果安装时使用了其他名称，请先按实际情况调整。

**删除 namespace 会删除其中所有资源，包括其他应用和 PVC；删除 PVC 可能导致指标、日志和 Grafana 配置不可恢复。** 仅在确认目标集群和资源归属、备份需要保留的数据后执行。不要在共享集群中直接照搬删除命令。

## 1. 确认集群和资源

```bash
kubectl config current-context
kubectl cluster-info
kubectl get namespaces
helm version
kubectl get all,pvc,configmap,serviceaccount,role,rolebinding -n observability-demo
kubectl get all,pvc,configmap,serviceaccount,role,rolebinding -n loki
kubectl get all,pvc,configmap,serviceaccount,role,rolebinding -n prometheus
kubectl get pvc -n loki -o wide
kubectl get pvc -n prometheus -o wide
kubectl get pv
```

查看 Helm Release 时，按 `helm version` 选择命令。Helm 4 默认列出所有状态，不支持 `--all`：

```bash
helm list -n loki
helm list -n prometheus
```

Helm 3 默认只列出已部署和失败的 Release，需要加 `--all` 查看其他状态：

```bash
helm list --all -n loki
helm list --all -n prometheus
```

未创建的 namespace 或 Release 可以跳过；其他错误（如权限不足或无法连接集群）应先解决。`kubectl get all` 和上面的列表不包含所有资源类型，也不证明 namespace 没有其他资源。检查 Secret 时不要公开其内容；还应根据集群实际安装的资源类型检查 Ingress、Job、自定义资源等。可用 `kubectl api-resources --namespaced=true --verbs=list` 查看可列出的类型，再逐类检查。

记录属于本教程的 PVC 对应的 PV 名称和回收策略，以及需要保留的数据。PV 的 `Delete` 策略可能同时删除底层存储；`Retain` 策略可能保留 PV 和数据，具体取决于存储实现。

Helm Chart 还可能创建 ClusterRole、ClusterRoleBinding 等集群级资源。卸载前，对实际存在的每个 Release 分别检查其清单和 hooks，例如：

```bash
helm get manifest prometheus -n prometheus
helm get hooks prometheus -n prometheus
```

对 `grafana`、`loki`、`alloy` 使用各自的 Release 名和 namespace 重复检查，记录属于它们的集群级资源。Chart 版本和配置不同，生成的资源也可能不同。

## 2. 卸载 Helm Release

先停止日志采集，再卸载日志后端和监控组件。**只运行对应已安装 Release 的命令**：

```bash
helm uninstall alloy -n loki
helm uninstall loki -n loki
helm uninstall grafana -n prometheus
helm uninstall prometheus -n prometheus
```

如果卸载失败，先查看错误并处理，不要把失败当作清理成功。Helm 卸载会移除其管理的大部分资源，但 PVC、hooks、带保留策略的资源或 CRD 等可能仍然存在。卸载 Prometheus 也会移除通过该 Release 配置的示例 SLO 告警规则。

## 3. 删除教程 namespace

下面的命令会删除三个 namespace 中的**全部资源和 PVC**，不只是本教程创建的资源。Spring Boot 清单本身也包含 `observability-demo` namespace，因此不要在尚未确认其他资源时对该清单执行 `kubectl delete -f`。

重新检查每个存在的 namespace，确认其中没有要保留的工作负载、Secret、数据或其他资源；只有确认可全部删除后，才执行对应命令：

```bash
kubectl delete namespace observability-demo
kubectl delete namespace loki
kubectl delete namespace prometheus
```

删除 `prometheus` namespace 也会删除教程手动创建的 `prometheus-server-ext` 和 `grafana-ext` NodePort Service。删除 namespace 可能需要等待；如卡在 `Terminating`，检查事件、finalizer 和相关控制器，不要直接强制移除 finalizer。

## 4. 检查遗留资源

```bash
kubectl get namespaces
kubectl get pv
kubectl get clusterrole,clusterrolebinding
kubectl get crd
```

确认三个目标 namespace 不再存在，并对照第 1 步记录检查 PV 和集群级资源。对于仍存在的 PV、ClusterRole、ClusterRoleBinding、CRD、hook 或其他资源，先确认所有权及是否被其他应用使用，再按实际资源名称单独处理。**删除 CRD 会删除该类型的所有自定义资源，可能影响整个集群**；不要因为名称相似或仍然存在就删除。保留的 PV 或外部存储可能需要按存储供应商的流程单独清理；本指南不会自动删除它们。

### PV 仍为 Bound

`kubectl get pv` 中的 `CLAIM` 显示绑定的 `namespace/PVC`。例如，`prometheus/storage-prometheus-alertmanager-0` 表示该 PV 仍绑定 Alertmanager 的 PVC。`RECLAIM POLICY` 为 `Delete` 并不会立即删除仍被绑定的 PV；通常需要先删除 PVC，才能触发回收。卸载 Helm Release 后，PVC 也可能保留。

例如，如果 `prometheus` namespace 仍存在，先检查 PVC、使用它的工作负载及 PV：

```bash
kubectl get pvc storage-prometheus-alertmanager-0 -n prometheus -o wide
kubectl describe pvc storage-prometheus-alertmanager-0 -n prometheus
kubectl get pods,statefulsets -n prometheus
kubectl describe pv <pv-name>
```

将 `<pv-name>` 替换为 `kubectl get pv` 中对应的名称。如果 namespace 正在删除，先等待并检查其状态和事件，不要强制移除 finalizer。

**只有确认该 PVC 属于本教程、Alertmanager 等使用它的工作负载已停止，且数据已备份或不再需要时**，才单独删除它：

```bash
kubectl delete pvc storage-prometheus-alertmanager-0 -n prometheus
kubectl get pv
```

回收可能需要一些时间。如果 PVC 或 PV 一直未删除，使用 `kubectl describe` 检查事件、finalizer 和存储 provisioner；不要直接移除保护性 finalizer。`Delete` 策略的底层数据处理也取决于存储实现，NFS 等存储可能需要检查 provisioner 的配置和实际存储目录。

Helm 仓库配置属于本机，不是 Kubernetes 资源；如不再需要，可自行用 `helm repo list` 检查并删除相应仓库配置。
