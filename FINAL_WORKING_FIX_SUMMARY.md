This comprehensive guide outlines the end-to-end implementation of the **OpenTelemetry Astronomy Shop Demo** on **Azure Kubernetes Service (AKS)** and its integration with **Splunk Observability (APM)**. It covers the corrective actions taken to resolve visibility issues and explains the configuration logic for future maintenance.

---

# 🚀 AKS to Splunk APM: End-to-End Implementation & Troubleshooting Guide

## **1. Architecture Overview**

The data flow follows a "Push-Pull-Stamp-Push" model:

1. **Apps:** Generate traces and metrics via OpenTelemetry SDKs.
2. **Collector (Intake):** Receives data from apps via OTLP (gRPC/HTTP).
3. **Collector (Processing):** Fetches Kubernetes metadata (Pod UIDs/Labels) and stamps traces with an "Identity."
4. **Collector (Export):** Pushes data to Splunk Cloud using SAPM (APM) and SignalFx (Metrics) protocols.

---

## **2. The Implementation Journey**

### **Step 1: Application Instrumentation (The "Sender")**

We deployed the OTel Demo app but disabled its built-in collector to use the centralized Splunk OTel Agent instead.

**Key Concept:** `OTEL_EXPORTER_OTLP_ENDPOINT`. This tells every microservice to send data to the Splunk Agent's internal K8s service address instead of a local sidecar.

### **Step 2: Collector Identity Mapping (The "Identity")**

Initially, traces appeared in Splunk as `unknown_service`. We corrected this by configuring the collector to look at the **Kubernetes API** and copy pod labels (like `app.kubernetes.io/component`) into the `service.name` trace attribute.

### **Step 3: Solving the "No Environments Detected" Bug**

Splunk APM hides data that lacks an environment tag. We implemented **`common_dimensions`** in the exporter. This acts as a global "Passport Stamp," ensuring every trace leaving the cluster is labeled with `otel-demo-aks`.

### **Step 4: Aligning Protocols (SAPM)**

Traces were initially missing despite successful logs. We switched from the generic `signalfx` exporter for traces to the **`sapm` (SignalFx APM)** exporter, which is the native high-performance protocol for Splunk's APM ingest.

---

## **3. Configuration File 1: `splunk-otel-values.yaml**`

This file configures the **Splunk OTel Collector** running as a DaemonSet on your AKS nodes.

```yaml
clusterName: aks-splunk-apm-otel
splunkObservability:
  realm: us1
  accessToken: "REDACTED"

agent:
  resources:
    requests: { cpu: 100m }
    limits: { cpu: 200m }

  config:
    extensions:
      headers_setter: # Injects the access token into outgoing headers
        headers:
          - action: upsert
            default_value: "yQ0rYWubgb-LK14n4wEr1g"
            from_context: X-SF-TOKEN
            key: X-SF-TOKEN

    receivers:
      otlp: # Listens for data from your microservices
        protocols:
          grpc: { endpoint: "0.0.0.0:4317" }
          http: { endpoint: "0.0.0.0:4318" }

    processors:
      # 🔑 k8sattributes: Connects to AKS API to get Pod details
      k8sattributes:
        filter: { node_from_env_var: K8S_NODE_NAME }
        extract:
          labels:
            - tag_name: app.kubernetes.io/component
              key: app.kubernetes.io/component
          metadata: [k8s.pod.uid] # Vital for unique instance identification

      # 🔑 resource: Renames K8s data into Splunk APM attributes
      resource:
        attributes:
          - action: upsert
            key: service.namespace
            value: otel-demo
          - action: upsert
            key: service.name
            from_attribute: app.kubernetes.io/component
          - action: upsert
            key: service.instance.id # Provides individual pod visibility
            from_attribute: k8s.pod.uid

      resourcedetection: # Detects that we are running on Azure
        detectors: [env, system, azure]
        override: true
      
      batch: { send_batch_size: 512, timeout: 5s }

    exporters:
      signalfx: # Used specifically for METRICS
        access_token: "yQ0rYWubgb-LK14n4wEr1g"
        api_url: "https://api.us1.signalfx.com"
        ingest_url: "https://ingest.us1.signalfx.com"
        common_dimensions:
          sf_environment: "otel-demo-aks"

      # 🔑 sapm: Native Splunk TRACE ingest protocol
      sapm:
        access_token: "yQ0rYWubgb-LK14n4wEr1g"
        endpoint: "https://ingest.us1.signalfx.com/v2/trace"

      debug: { verbosity: normal }

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [k8sattributes, resource, resourcedetection, batch]
          exporters: [sapm, debug] # Uses SAPM for APM Visibility
        metrics:
          receivers: [otlp]
          processors: [resourcedetection, batch]
          exporters: [signalfx, debug]

rbac:
  create: true # Essential for k8sattributes to read Pod metadata

```

---

## **4. Configuration File 2: `otel-demo-splunk-values.yaml**`

This file configures the **OTel Astronomy Shop Demo** to talk to the Splunk Collector.

```yaml
# 1. Disable built-in collector to save memory and avoid loops
opentelemetry-collector:
  enabled: false

# 2. Global settings for all microservices in the demo
global:
  otel:
    enabled: true
    exporter:
      otlp:
        # Routes all data to the Splunk Agent service
        endpoint: splunk-otel-splunk-otel-collector-agent.splunk-otel:4317
        protocol: grpc
        insecure: true
    service:
      namespace: otel-demo

# 3. Global environment variable overrides
default:
  envOverrides:
    - name: OTEL_COLLECTOR_NAME
      value: "splunk-otel-splunk-otel-collector-agent.splunk-otel"

# 4. Microservice specific overrides
components:
  shipping:
    envOverrides:
      - name: OTEL_EXPORTER_OTLP_ENDPOINT # Force-direct endpoint
        value: "http://splunk-otel-splunk-otel-collector-agent.splunk-otel:4317"
      - name: OTEL_RESOURCE_ATTRIBUTES # Local identity tags
        value: "deployment.environment=otel-demo-aks,service.namespace=otel-demo"
    resources:
      limits: { cpu: 200m, memory: 256Mi }

  frontend:
    envOverrides:
      - name: OTEL_EXPORTER_OTLP_ENDPOINT
        value: "http://splunk-otel-splunk-otel-collector-agent.splunk-otel:4317"
      - name: OTEL_RESOURCE_ATTRIBUTES
        value: "deployment.environment=otel-demo-aks,service.namespace=otel-demo"
    resources:
      limits: { cpu: 200m, memory: 256Mi }

# 5. Resource limits for remaining services to prevent AKS node exhaustion
  cart: { resources: { limits: { cpu: 200m, memory: 256Mi } } }
  checkout: { resources: { limits: { cpu: 200m, memory: 256Mi } } }
  payment: { resources: { limits: { cpu: 200m, memory: 256Mi } } }
  recommendation: { resources: { limits: { cpu: 200m, memory: 256Mi } } }
  product-catalog: { resources: { limits: { cpu: 200m, memory: 256Mi } } }

# 6. Disable uninstrumented infra tools to save resources
grafana: { enabled: false }
prometheus: { enabled: false }
jaeger: { enabled: false }
opensearch: { enabled: false }

```

---

## **5. End-to-End Validation Steps**

### **A. Terminal Verification**

1. **Check Pod Readiness:** `kubectl get pods -n otel-demo` (All should be Running).
2. **Verify Trace Handoff:**
```powershell
$CPOD = kubectl get pods -n splunk-otel -l component=otel-collector-agent -o jsonpath="{.items[0].metadata.name}"
kubectl logs -n splunk-otel $CPOD | Select-String "sapm.*success=true"

```


*If you see `success=true`, data is in the cloud.*

### **B. Splunk UI Verification**

1. **Metric Flow:** Go to **Dashboards** ➜ search `app.shipping.items_count`. Active graphs prove connection.
2. **Trace Discovery:** Go to **APM** ➜ **Trace Analyzer**. Select **Live Tail** and filter by `sf_environment:otel-demo-aks`.
3. **Service Map:** Go to **APM** ➜ **Explore**. Your environment will now appear in the dropdown.

---

## **6. Key Nuances & "Gotchas"**

* **RBAC:** If `k8sattributes` doesn't work, the Collector cannot see the Pod UID. Ensure the ClusterRole has `list`, `watch`, and `get` permissions for `pods`.
* **Port Forwarding:** To generate traffic from your PC, `kubectl port-forward svc/frontend -n otel-demo 8080:8080` must be active in a separate shell.
* **Aggregation Time:** Splunk APM maps are calculated over a few minutes. If the map is empty, increase the traffic frequency in your PowerShell script.

---

**Next Step:** This document is ready for your repository. Would you like me to generate a specific "Runbook" for scaling the number of AKS nodes in the future while maintaining this instrumentation?