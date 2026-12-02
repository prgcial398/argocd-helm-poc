# PHP Helm proof of concept

A minimal Helm chart that deploys PHP with Apache on Kubernetes. The application
returns `Welcome to <pod-hostname>` from `/index.php`, making it easy to identify
which replica handled a request.

This is a deployment proof of concept, not a production-ready application.

## Repository layout

```text
.
├── php-helm-poc/
│   ├── Chart.yaml          # Chart metadata
│   ├── .helmignore         # Files excluded from Helm packages
│   ├── templates/          # Kubernetes resources and Helm helpers
│   └── values.yaml         # Shared defaults
└── values-dev.yaml         # Development overrides
```

The chart creates a Deployment, Service, ConfigMap, and, by default, a
ServiceAccount. The ConfigMap supplies `index.php` and is mounted read-only at
`/var/www/html`. No custom image build, database, or persistent storage is required.

## Prerequisites

- Helm 3 or a compatible later version.
- `kubectl` configured for a Kubernetes cluster, with permission to manage the
  resources above and create the example namespace.
- Cluster access to pull `php:8.2.36-apache`.
- A load balancer implementation if using the default `LoadBalancer` Service.
  Otherwise, use the `ClusterIP` alternative below.

Run all commands from the repository root. Check the target cluster before
installing:

```sh
kubectl config current-context
kubectl cluster-info
```

## Deploy

Install or update the development release:

```sh
helm upgrade --install php-helm-poc ./php-helm-poc \
  --namespace php-helm-poc-dev \
  --create-namespace \
  --values ./values-dev.yaml \
  --wait --timeout 5m
```

The development values set one replica; the chart defaults to two. Helm merges
the override file with the chart defaults.

For clusters without a load balancer implementation, use this command instead:

```sh
helm upgrade --install php-helm-poc ./php-helm-poc \
  --namespace php-helm-poc-dev \
  --create-namespace \
  --values ./values-dev.yaml \
  --set service.type=ClusterIP \
  --wait --timeout 5m
```

## Verify and access

```sh
kubectl --namespace php-helm-poc-dev rollout status deployment/php-helm-poc
kubectl --namespace php-helm-poc-dev get pods,services
```

Port-forwarding works with either Service type and does not require an external
load balancer. Keep this command running:

```sh
kubectl --namespace php-helm-poc-dev port-forward service/php-helm-poc 8080:8080
```

In another terminal:

```sh
curl --fail http://127.0.0.1:8080/index.php
```

Expect `Welcome to ` followed by a pod hostname. A port-forward session does not
demonstrate load balancing across replicas.

With the default Service type, inspect its external IP or hostname using
`kubectl --namespace php-helm-poc-dev get service php-helm-poc`, then visit
`http://<external-ip-or-hostname>:8080/index.php`. External provisioning can take
several minutes. Docker Desktop may expose the Service at `http://localhost:8080`;
do not use that port for port-forwarding at the same time if it is already bound.

## Configuration

Shared defaults are in [values.yaml](./php-helm-poc/values.yaml); development
overrides are in [values-dev.yaml](./values-dev.yaml).

| Value | Default | Purpose |
| --- | --- | --- |
| `replicaCount` | `2` | Deployment replicas; development uses `1`. |
| `image.repository` | `php` | Container image repository. |
| `image.tag` | `8.2.36-apache` | Explicit image tag; the template does not fall back to `appVersion`. |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy. |
| `service.type` | `LoadBalancer` | Service exposure type. |
| `service.port` | `8080` | Service listener port. |
| `service.targetPort` | `80` | Container port; must match the Apache listener. |
| `resources.requests` | CPU `100m`, memory `128Mi` | Per-container resource requests. |
| `resources.limits` | CPU `100m`, memory `128Mi` | Per-container resource limits. |
| `serviceAccount.create` | `true` | Create a dedicated ServiceAccount. |
| `serviceAccount.automount` | `true` | Token automount setting on the created ServiceAccount. |
| `serviceAccount.name` | `""` | Override the account name; when creation is disabled, use an existing account or `default`. |
| `livenessProbe`, `readinessProbe` | HTTP GET `/index.php` on `http` | Container health checks. |

The chart also supports name overrides, pod labels and annotations, ServiceAccount
annotations, and pod/container security contexts. See the shared values file for
the complete configuration.

Keep shared environment values in version control. Use an ignored
`values-dev.local.yaml` for machine-specific overrides, passing it after
`values-dev.yaml` with another `--values` flag. Later files take precedence.
Ignoring a file does not make it secure: do not put credentials in this chart or
its ConfigMap, and review rendered manifests before sharing them.

## Validate and package

These checks do not require a cluster:

```sh
helm lint ./php-helm-poc
helm lint ./php-helm-poc --values ./values-dev.yaml
helm template php-helm-poc ./php-helm-poc \
  --namespace php-helm-poc-dev \
  --values ./values-dev.yaml
```

Linting and rendering do not verify image availability, cluster admission rules,
or runtime health. Use the deployment and HTTP checks above for those.

To build a local chart archive:

```sh
mkdir -p dist
helm package ./php-helm-poc --destination ./dist
```

Generated archives and `dist/` are ignored by Git. Helm package exclusions are
controlled separately by [.helmignore](./php-helm-poc/.helmignore).

## Troubleshooting

- **External address stays pending:** verify load balancer support, or redeploy
  using `service.type=ClusterIP` and port-forward.
- **Pod is not ready:** inspect
  `kubectl --namespace php-helm-poc-dev describe deployment php-helm-poc` and
  `kubectl --namespace php-helm-poc-dev logs deployment/php-helm-poc`.
  The probes require `/index.php` to respond on the container's HTTP port.
- **Page does not change immediately after an upgrade:** ConfigMap volume updates
  propagate asynchronously. The chart does not trigger a rollout solely for
  ConfigMap content changes. To force a refresh, run
  `kubectl --namespace php-helm-poc-dev rollout restart deployment/php-helm-poc`.

The chart does not configure TLS, authentication, Ingress, autoscaling, or
NetworkPolicies. Review image support, resource sizing, token mounting, and
security contexts before adapting it for production.

## Remove the release

```sh
helm uninstall php-helm-poc --namespace php-helm-poc-dev
```

The namespace remains; uninstalling the release does not delete it.
