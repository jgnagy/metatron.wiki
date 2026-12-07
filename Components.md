## Provided In the Gem

The following components are provided in the gem:
* Controllers
  * [`Metatron::Controllers::Ping`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/controllers/ping.rb) - A pre-built, ready-to-use Rack application that responds to `GET` requests with a `200 OK` and a `{ "status": "up" }` message, useful for monitoring. This is totally optional, but it's included in the gem for convenience if you're using Metatron in a standalone Ruby project.
  * [`Metatron::Controller`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/controller.rb) - The base class for Metacontroller API hooks. You'll likely never need to subclass this directly, as you'll probably inherit from the `Metatron::CompositeController` (or future `Metatron::DecoratorController`) instead.
  * [`Metatron::CompositeController`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/composite_controller.rb) - The base class for Metacontroller [`CompositeController`](https://metacontroller.github.io/metacontroller/api/compositecontroller.html) controllers. This is the class you'll want to subclass if you're creating a typical Kubernetes controller that follows the [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) to manage [custom resources](https://kubernetes.io/docs/concepts/api-extension/custom-resources/).
* Kubernetes Resource Templates
  * [`Metatron::Templates::ClusterRole`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/cluster_role.rb) - A template for creating a [`ClusterRole`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#clusterrole-v1-rbac-authorization-k8s-io) resource.
  * [`Metatron::Templates::ClusterRoleBinding`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/cluster_role_binding.rb) - A template for creating a [`ClusterRoleBinding`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#clusterrolebinding-v1-rbac-authorization-k8s-io) resource.
  * [`Metatron::Templates::ConfigMap`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/config_map.rb) - A template for creating a [`ConfigMap`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#configmap-v1-core) resource.
  * [`Metatron::Templates::Container`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/container.rb) - A template for creating a [`Container`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#container-v1-core) meta-resource. **Note:** this is only useful when passed to a `Pod` template (or other templates that use containers).
  * [`Metatron::Templates::CronJob`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/cron_job.rb) - A template for creating a [`CronJob`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#cronjob-v1-batch) resource.
  * [`Metatron::Templates::DaemonSet`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/daemon_set.rb) - A template for creating a [`DaemonSet`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#daemonset-v1-apps) resource.
  * [`Metatron::Templates::Deployment`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/deployment.rb) - A template for creating a [`Deployment`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#deployment-v1-apps) resource.
  * [`Metatron::Templates::Gateway`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/gateway.rb) - A template for creating a [`Gateway`](https://gateway-api.sigs.k8s.io/reference/spec/) resource.
  * [`Metatron::Templates::GRPCRoute`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/grpc_route.rb) - A template for creating a [`GRPCRoute`](https://gateway-api.sigs.k8s.io/reference/spec/) resource.
  * [`Metatron::Templates::HorizontalPodAutoscaler`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/horizontal_pod_autoscaler.rb) - A template for creating an [`HorizontalPodAutoscaler`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#horizontalpodautoscaler-v2-autoscaling) resource.
  * [`Metatron::Templates::HTTPRoute`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/http_route.rb) - A template for creating an [`HTTPRoute`](https://gateway-api.sigs.k8s.io/reference/spec/) resource.
  * [`Metatron::Templates::Ingress`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/ingress.rb) - A template for creating an [`Ingress`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#ingress-v1-networking-k8s-io) resource.
  * [`Metatron::Templates::Job`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/job.rb) - A template for creating a [`Job`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#job-v1-batch) resource.
  * [`Metatron::Templates::LimitRange`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/limit_range.rb) - A template for creating a [`LimitRange`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#limitrange-v1-core) resource.
  * [`Metatron::Templates::Namespace`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/namespace.rb) - A template for creating a [`Namespace`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#namespace-v1-core) resource.
  * [`Metatron::Templates::NetworkPolicy`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/network_policy.rb) - A template for creating a [`NetworkPolicy`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#networkpolicy-v1-networking-k8s-io) resource.
  * [`Metatron::Templates::PersistentVolumeClaim`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/persistent_volume_claim.rb) - A template for creating a [`PersistentVolumeClaim`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#persistentvolumeclaim-v1-core) resource.
  * [`Metatron::Templates::Pod`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/pod.rb) - A template for creating a [`Pod`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#pod-v1-core) resource.
  * [`Metatron::Templates::PriorityClass`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/priority_class.rb) - A template for creating a [`PriorityClass`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#priorityclass-v1-scheduling-k8s-io) resource.
  * [`Metatron::Templates::ReplicaSet`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/replica_set.rb) - A template for creating a [`ReplicaSet`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#replicaset-v1-apps) resource.
  * [`Metatron::Templates::ResourceQuota`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/resource_quota.rb) - A template for creating a [`ResourceQuota`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#resourcequota-v1-core) resource.
  * [`Metatron::Templates::Role`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/role.rb) - A template for creating a [`Role`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#role-v1-rbac-authorization-k8s-io) resource.
  * [`Metatron::Templates::RoleBinding`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/role_binding.rb) - A template for creating a [`RoleBinding`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#rolebinding-v1-rbac-authorization-k8s-io) resource.
  * [`Metatron::Templates::Secret`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/secret.rb) - A template for creating a [`Secret`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#secret-v1-core) resource.
  * [`Metatron::Templates::Service`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/service.rb) - A template for creating a [`Service`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#service-v1-core) resource.
  * [`Metatron::Templates::ServiceAccount`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/service_account.rb) - A template for creating a [`ServiceAccount`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#serviceaccount-v1-core) resource.
  * [`Metatron::Templates::StatefulSet`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/stateful_set.rb) - A template for creating a [`StatefulSet`](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.36/#statefulset-v1-apps) resource.
  * [`Metatron::Templates::TCPRoute`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/tcp_route.rb) - A template for creating a [`TCPRoute`](https://gateway-api.sigs.k8s.io/reference/spec/) resource.
  * [`Metatron::Templates::TLSRoute`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/tls_route.rb) - A template for creating a [`TLSRoute`](https://gateway-api.sigs.k8s.io/reference/spec/) resource.
  * [`Metatron::Templates::UDPRoute`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/udp_route.rb) - A template for creating a [`UDPRoute`](https://gateway-api.sigs.k8s.io/reference/spec/) resource.
  * [`Metatron::Templates::VolumeSnapshot`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/volume_snapshot.rb) - A template for creating a [`VolumeSnapshot`](https://kubernetes.io/docs/concepts/storage/volume-snapshots/) resource.
  * [`Metatron::Templates::VolumeSnapshotContent`](https://github.com/jgnagy/metatron/blob/main/lib/metatron/templates/volume_snapshot_content.rb) - A template for creating a [`VolumeSnapshotContent`](https://kubernetes.io/docs/concepts/storage/volume-snapshots/) resource.

## Supported Resources and API Versions

Each template renders one Kubernetes kind. `Deployment` is the first template migrated to the version registry and render-time validation; the rest still render their built-in version. See [Validation](User-Guide#validation) for how validation works.

| Template | Kind | apiVersion |
| --- | --- | --- |
| `ClusterRole` | `ClusterRole` | `rbac.authorization.k8s.io/v1` |
| `ClusterRoleBinding` | `ClusterRoleBinding` | `rbac.authorization.k8s.io/v1` |
| `ConfigMap` | `ConfigMap` | `v1` |
| `Container` | `Container` | n/a (meta-resource) |
| `CronJob` | `CronJob` | `batch/v1` |
| `DaemonSet` | `DaemonSet` | `apps/v1` |
| `Deployment` | `Deployment` | `apps/v1` |
| `Gateway` | `Gateway` | `gateway.networking.k8s.io/v1` |
| `GRPCRoute` | `GRPCRoute` | `gateway.networking.k8s.io/v1` |
| `HorizontalPodAutoscaler` | `HorizontalPodAutoscaler` | `autoscaling/v2` |
| `HTTPRoute` | `HTTPRoute` | `gateway.networking.k8s.io/v1` |
| `Ingress` | `Ingress` | `networking.k8s.io/v1` |
| `Job` | `Job` | `batch/v1` |
| `LimitRange` | `LimitRange` | `v1` |
| `Namespace` | `Namespace` | `v1` |
| `NetworkPolicy` | `NetworkPolicy` | `networking.k8s.io/v1` |
| `PersistentVolumeClaim` | `PersistentVolumeClaim` | `v1` |
| `Pod` | `Pod` | `v1` |
| `PriorityClass` | `PriorityClass` | `scheduling.k8s.io/v1` |
| `ReplicaSet` | `ReplicaSet` | `apps/v1` |
| `ResourceQuota` | `ResourceQuota` | `v1` |
| `Role` | `Role` | `rbac.authorization.k8s.io/v1` |
| `RoleBinding` | `RoleBinding` | `rbac.authorization.k8s.io/v1` |
| `Secret` | `Secret` | `v1` |
| `Service` | `Service` | `v1` |
| `ServiceAccount` | `ServiceAccount` | `v1` |
| `StatefulSet` | `StatefulSet` | `apps/v1` |
| `TCPRoute` | `TCPRoute` | `gateway.networking.k8s.io/v1alpha2` |
| `TLSRoute` | `TLSRoute` | `gateway.networking.k8s.io/v1` |
| `UDPRoute` | `UDPRoute` | `gateway.networking.k8s.io/v1alpha2` |
| `VolumeSnapshot` | `VolumeSnapshot` | `snapshot.storage.k8s.io/v1` |
| `VolumeSnapshotContent` | `VolumeSnapshotContent` | `snapshot.storage.k8s.io/v1` |
