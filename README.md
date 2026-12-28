<img src="./logo.png" height="130" align="right" alt="Prometheus logo depicting a fire next to the text 'Prometheus'">

# Steadybit extension-prometheus

A [Steadybit](https://www.steadybit.com/) check implementation to gather Prometheus metrics within chaos engineering experiment executions. These can be used as checks within experiments, e.g., to implement pre- and post-conditions.

Learn about the capabilities of this extension in our [Reliability Hub](https://hub.steadybit.com/extension/com.steadybit.extension_prometheus).

## Configuration

| Environment Variable                                         | Helm value                               | Meaning                                                                                                                                                                                                                              | Required |
|--------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| `STEADYBIT_EXTENSION_PROMETHEUS_INSTANCE_<n>_NAME`           | `prometheus.name`                        | Name of the Prometheus instance                                                                                                                                                                                                      | yes      |
| `STEADYBIT_EXTENSION_PROMETHEUS_INSTANCE_<n>_ORIGIN`         | `prometheus.origin`                      | Url of the Prometheus                                                                                                                                                                                                                | yes      |
| `STEADYBIT_EXTENSION_PROMETHEUS_INSTANCE_<n>_HEADER_KEY`     | `prometheus.headerKey`                   | Optional header key to send to the Prometheus API. Typically used for authentication purposes.                                                                                                                                       | no       |
| `STEADYBIT_EXTENSION_PROMETHEUS_INSTANCE_<n>_HEADER_VALUE`   | `prometheus.headerValue`                 | Optional header value to send to the Prometheus API. Typically used for authentication purposes.                                                                                                                                     | no       |
| `STEADYBIT_EXTENSION_DISCOVERY_ATTRIBUTES_EXCLUDES_INSTANCE` | `discovery.attributes.excludes.instance` | List of Target Attributes which will be excluded during discovery. Checked by key equality and supporting trailing "*"                                                                                                               | no       |
| `STEADYBIT_EXTENSION_ENABLE_REQUEST_LOGGING`                 | via extraEnv variables                   | Set to `true`to enable detailed Request logging                                                                                                                                                                                      | no       |
| `STEADYBIT_EXTENSION_ADDITIONAL_REQUEST_PARAMS`              | via extraEnv variables                   | Additional Request Parameters that will be added when metrics are fetched, key value pairs for example `latency_offset,1` when using [Victoria Metics](https://docs.victoriametrics.com/victoriametrics/keyconcepts/#query-latency). | no       |
| `STEADYBIT_EXTENSION_QUERY_RETRIES`                          | via extraEnv variables                   | Retry Prometheus queries this many times.                                                                                                                                                                                            | no       |
| `STEADYBIT_EXTENSION_REQUEST_TIMEOUT`                        | via extraEnv variables                   | Timeout for Prometheus query responses (e.g., `10s`, `30s`). Increase for slow or heavily loaded Prometheus instances. Defaults to `10s`.                                                                                            | no       |

Beyond the settings above, this extension supports the configuration common to all Steadybit
extensions:

- [extension-kit](https://github.com/steadybit/extension-kit#environment-variables) — HTTP and
  health ports, TLS and mutual TLS, unix domain socket, logging, and pprof.
- [Target Filtering](https://github.com/steadybit/discovery-kit/blob/main/docs/target-filtering.md) —
  stop the extension reporting targets you do not want.
- [Group Matching](https://github.com/steadybit/discovery-kit/blob/main/docs/target-enrichment.md#group-matching) —
  tag discovered targets with a group, so enrichment rules only match within it.

## Installation

### Kubernetes

Detailed information about agent and extension installation in kubernetes can also be found in
our [documentation](https://docs.steadybit.com/install-and-configure/install-agent/install-on-kubernetes).

#### Recommended (via agent helm chart)

All extensions provide a helm chart that is also integrated in the
[helm-chart](https://github.com/steadybit/helm-charts/tree/main/charts/steadybit-agent) of the agent.

You must provide additional values to activate this extension.

```
--set extension-prometheus.enabled=true \
--set extension-prometheus.prometheus.name="dev" \
--set extension-prometheus.prometheus.origin="http://prometheus-server.default.svc.cluster.local" \
```

Additional configuration options can be found in
the [helm-chart](https://github.com/steadybit/extension-prometheus/blob/main/charts/steadybit-extension-prometheus/values.yaml) of the
extension.

#### Alternative (via own helm chart)

If you need more control, you can install the extension via its
dedicated [helm-chart](https://github.com/steadybit/extension-prometheus/blob/main/charts/steadybit-extension-prometheus).

```bash
helm repo add steadybit-extension-prometheus https://steadybit.github.io/extension-prometheus
helm repo update
helm upgrade steadybit-extension-prometheus \
  --install \
  --wait \
  --timeout 5m0s \
  --create-namespace \
  --namespace steadybit-agent \
  --set prometheus.name="dev" \
  --set prometheus.origin="http://prometheus-server.default.svc.cluster.local" \
  steadybit-extension-prometheus/steadybit-extension-prometheus
```

#### Restricting access to the extension

The extension executes every request it receives on its port. To only admit the Steadybit agent, enable the
NetworkPolicy of the Helm chart with `--set networkPolicy.create=true` (requires a network plugin that enforces
network policies), or configure mutual TLS. See
[Extension Network Policy](https://github.com/steadybit/helm-charts/blob/main/docs/extension/network-policy.md).

### OpenShift Prometheus behind Thanos

To reach Prometheus through the Thanos querier, allow the service account from the extension to fetch metrics:
```bash
oc adm policy add-cluster-role-to-user cluster-monitoring-view -z steadybit-extension-prometheus -n steadybit-agent
```

Then you need to get a dedicate token for the extension, the rotation of the token is your responsability:
```bash
oc create token steadybit-extension-prometheus --namespace steadybit-agent
```

You can now pass the authorization token via helm values:
```yaml
prometheus:
  headerKey: Authorization
  headerValue: Bearer ${YOUR_GENERATED_TOKEN}
```

This will create a kubernetes secret with header key and value, then use it for environment variable of the extension deployment.

### Linux package

Use
our [agent-linux.sh script](https://docs.steadybit.com/install-and-configure/install-agent/install-on-linux-hosts)
to install the extension on your Linux machine. The script will download the latest version of the extension and install
it using the package manager.

After installing, configure the extension by editing `/etc/steadybit/extension-prometheus` and then restart the service.

## Extension registration

Make sure that the extension is registered with the agent. In most cases this is done automatically. See
the [documentation](https://docs.steadybit.com/install-and-configure/install-agent/extension-registration) for more
information about extension registration and how to verify.

## Version and revision

The version and revision of the extension:
- are printed during the startup of the extension
- are added as a Docker label to the image
- are available via the `version.txt`/`revision.txt` files in the root of the image

### Importing your own certificates

You may want to import your own certificates. Mount a volume with the certificates and reference it in `extraVolumeMounts` and `extraVolumes` in the helm chart.

This example uses a config map to store the `*.crt`-files in a configmap:

```shell
kubectl create configmap -n steadybit-agent prometheus-self-signed-ca --from-file=./self-signed-ca.crt
```


```yaml
extraVolumeMounts:
	- name: extra-certs
		mountPath: /etc/ssl/extra-certs
		readOnly: true
extraVolumes:
	- name: extra-certs
		configMap:
			name: prometheus-self-signed-ca
extraEnv:
	- name: SSL_CERT_DIR
		value: /etc/ssl/extra-certs:/etc/ssl/certs
```

## FAQ

#### I don't see metrics from my VictoriaMetrics instance

By [default](https://docs.victoriametrics.com/victoriametrics/keyconcepts/#query-latency), Victoria Metrics does not immediately return the recently written samples. You can set the `latency_offset` parameter to `1` to disable this behavior. This can be done by setting the environment variable `STEADYBIT_EXTENSION_ADDITIONAL_REQUEST_PARAMS` to `latency_offset,1`.
