The `--log-ndjson` option of `rx-repack` configures `rx-repack` to do structured logging, which can be treated as metrics.

## Background

When programs run, they produce **logs**, **metrics**, and (optionally) **traces.** These data need to be:

1. collected from the program runtime (e.g. Docker, containerd, CRI-O)
2. sent to a service for aggregation and storage
3. optionally parsed and/or indexed

Read more: https://opentelemetry.io/docs/concepts/observability-primer/

## Using OpenObserve

> Rewritten in Rust!

[OpenObserve](https://openobserve.ai/) is an MIT-licensed observability solution which boasts 140x lower storage costs and to be easier to deploy than the alternatives. OpenObserve is one thing which does the equivalent of whatever combination of Grafana, Loki, ElasticSearch, Kibana, Logstash, ...

For this reason, we recommend OpenObserve. However, the Grafana LGTM stack is preferable if you already have it working, and/or need features such as LDAP/OAuth login.

## Using Vector and Grafana

... And Prometheus and Loki (optional)

For our internal deployment of _ChRIS_ and [pfdcm](https://github.com/FNNDSC/pfdcm) we have everything deployed on Kubernetes powered by [CRI-O](https://cri-o.io/). [Vector](https://vector.dev), [Loki](https://grafana.com/oss/loki/), and [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack#readme) (which includes [Prometheus](https://prometheus.io) and [Grafana](https://grafana.com/oss/grafana/)) are deployed using [Helm](https://helm.sh/).

1. `rx-repack` writes [NDJson](http://ndjson.org/)-formatted logs to `stdout`
2. `vector` tails, filters, parses, and enriches the logs, then it sends them to Prometheus and Loki.
3. Grafana visualizes data out of Prometheus and Loki

### Vector Helm `values.yaml`

```yaml
# See default values for Vector by running
#
#     helm show values vector/vector

# role -- [Role](https://vector.dev/docs/setup/deployment/roles/) for this Vector instance, valid options are:
# "Agent", "Aggregator", and "Stateless-Aggregator".

# Each role is created with the following workloads:
# Agent = DaemonSet
# Aggregator = StatefulSet
# Stateless-Aggregator = Deployment
role: "Agent"

# customConfig -- Override Vector's default configs, if used **all** options need to be specified. This section supports
# using helm templates to populate dynamic values. See Vector's [configuration documentation](https://vector.dev/docs/reference/configuration/)
# for all options.
customConfig:
  data_dir: /vector-data-dir
  api:
    enabled: true
    address: 127.0.0.1:8686
    playground: false
  sources:
    # https://vector.dev/docs/reference/configuration/sources/kubernetes_logs/
    kubernetes_logs:
      type: kubernetes_logs
  # https://vector.dev/docs/reference/configuration/transforms/log_to_metric/#examples-sum
  transforms:
    # Logging done by the pypx-listener service's handler, rx-repack
    rx_repack_logs:
      type: filter
      inputs:
        - kubernetes_logs
      condition:
        type: vrl
        source: .kubernetes.pod_labels."chrisproject.org/logging" == "rx-repack-ndjson" && .stream == "stdout"
    rx_repack_json:
      type: remap
      inputs:
        - rx_repack_logs
      source: . = parse_json!(.message)
    rx_repack_metrics:
      type: log_to_metric
      inputs:
        - rx_repack_json
      metrics:
        # count of packed files
        - namespace: rx_repack
          name: packed_count_total
          type: counter
          field: dst
        # sum of packed files size
        - namespace: rx_repack
          name: packed_bytes_total
          type: counter
          field: size
          increment_by_value: true
  sinks:
    # https://vector.dev/docs/reference/configuration/sinks/loki/
    loki:
      type: loki
      inputs:
        - kubernetes_logs
      endpoint: http://loki:3100
      compression: snappy
      encoding:
        codec: text
      # https://github.com/vectordotdev/vector/issues/2710
      labels:
        # Go template mustache bracket escape
        # https://github.com/helm/helm/issues/2798#issuecomment-518207645
        file: '{{ "{{" }} file {{ "}}" }}'
        stream: '{{ "{{" }} stream {{ "}}" }}'
        source_type: '{{ "{{" }} file {{ "}}" }}'
        # https://vector.dev/docs/reference/configuration/sources/kubernetes_logs/#pod_annotation_fields
        k8s_pod_namespace: '{{ "{{" }} kubernetes.pod_namespace {{ "}}" }}'
        k8s_pod_name: '{{ "{{" }} kubernetes.pod_name {{ "}}" }}'
        k8s_container_name: '{{ "{{" }} kubernetes.container_name {{ "}}" }}'
        k8s_container_image: '{{ "{{" }} kubernetes.container_image {{ "}}" }}'
        k8s_pod_label_app_kubernetes_io_name: '{{ "{{" }} kubernetes.pod_labels."app.kubernetes.io/name" {{ "}}" }}'
    prometheus:
      type: prometheus_remote_write
      endpoint: http://prom-stack-kube-prometheus-prometheus:9090/api/v1/write
      inputs:
        - rx_repack_metrics

# Configuration for Vector's data persistence.
persistence:
  # persistence.enabled -- If true, create and use PersistentVolumeClaims.
  enabled: true
  hostPath:
    # persistence.hostPath.enabled -- If true, use hostPath persistence. Valid for the "Agent" role, if it's disabled
    # the "Agent" role will use emptyDir.
    enabled: true
    # persistence.hostPath.path -- Override path used for hostPath persistence. Valid for the "Agent" role, persistence
    # is always used for the "Agent" role.
    path: "/var/lib/vector"

# Log level for Vector.
logLevel: "warn"
```