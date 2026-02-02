# OpenTelemetry to Splunk APM Integration - Troubleshooting & Corrective Actions

## Overview
This document provides a comprehensive guide to resolving common issues when integrating OpenTelemetry demo applications with Splunk Observability Cloud using the Splunk OpenTelemetry Collector on Kubernetes.

---

## Issue #1: Missing Service Namespace in Demo Applications

### Problem Description
Traces and metrics from demo microservices weren't properly attributed to their namespace in Splunk APM, making it difficult to filter and organize services by environment.

### Root Cause
The OpenTelemetry demo services in `otel-demo.yaml` were not sending the `OTEL_SERVICE_NAMESPACE` environment variable. Without this, Splunk couldn't determine which namespace/environment each service belonged to, resulting in incomplete service identity in APM.

### Impact
- Services appeared in Splunk without proper namespace attribution
- Filtering by namespace was impossible
- Service identities were incomplete

### Solution
Added `OTEL_SERVICE_NAMESPACE` environment variable to all 11 microservices in `otel-demo.yaml`:

```yaml
env:
  - name: OTEL_SERVICE_NAMESPACE
    value: otel-demo
  - name: OTEL_SERVICE_NAME
    valueFrom:
      fieldRef:
        apiVersion: v1
        fieldPath: metadata.labels['app.kubernetes.io/component']
```

**Services Updated:**
- accounting
- ad
- cart
- checkout
- currency
- email
- fraud-detection
- frontend
- frontend-proxy
- payment
- all others sending telemetry

### Why This Works
- The `OTEL_SERVICE_NAMESPACE` is a standard OpenTelemetry resource attribute
- Splunk APM uses this attribute for organizing services by namespace
- It allows filtering and grouping of services in dashboards

**Verification Command:**
```bash
grep -n "OTEL_SERVICE_NAMESPACE: otel-demo" otel-demo.yaml
```

---

## Issue #2: Collector Configuration Using Unsubstituted Shell Variables

### Problem Description
The Splunk OTEL collector was failing with repeated `401 Unauthorized` errors when trying to export data, preventing any telemetry from reaching Splunk Cloud.

### Root Cause
The `splunk-otel-values.yaml` Helm values file contained shell-style variable references (`${VARIABLE_NAME}`) that were **never substituted** before Helm deployment:

```yaml
# INCORRECT (Original)
endpoint: "https://ingest.${SPLUNK_REALM}.signalfx.com:443"
X-SF-Token: "${SPLUNK_ACCESS_TOKEN}"
```

These variables created:
1. **Malformed DNS names**: `ingest..signalfx.com` (double dots) - invalid hostname
2. **Missing authentication**: Token header contained the literal string `"${SPLUNK_ACCESS_TOKEN}"` instead of the actual token
3. **HTTP 401 errors**: Splunk rejected requests with invalid/missing token

### Impact
- Complete telemetry export failure
- All data was dropped by the collector
- 401 Unauthorized errors every 10 seconds in collector logs
- No data reaching Splunk APM

### Solution
Replaced unsubstituted variables with hardcoded actual values:

```yaml
# CORRECT (Fixed)
exporters:
  otlp:
    endpoint: "https://ingest.us1.signalfx.com:443"
    headers:
      X-SF-Token: "xxxxxxxxxx"
  
  signalfx:
    access_token: "xxxxxxxxxx"
    api_url: "https://api.us1.signalfx.com"
    ingest_url: "https://ingest.us1.signalfx.com"
```

**Helm Deployment:**
```bash
helm upgrade splunk-otel splunk-otel-collector-chart/splunk-otel-collector \
  -n splunk-otel \
  -f splunk-otel-values.yaml \
  --wait
```

### Why This Works
- **Helm does NOT automatically substitute shell variables** - it passes values as-is to the chart
- The OpenTelemetry collector reads configuration from ConfigMaps and doesn't perform variable substitution
- Hardcoding values (or using Kubernetes Secrets) ensures the collector gets actual, valid values
- Variables must be substituted BEFORE Helm deployment or come from actual environment variables in the pod

### Why NOT to Use Shell Variables in Helm
```
Shell Variable Substitution Flow:
Your Shell → substitute variables → Helm → kubectl → ConfigMap
PROBLEM: Variables are substituted in your shell, but values might be empty!

Correct Flow:
Values File (with hardcoded/secret values) → Helm → kubectl → ConfigMap
```

### Security Considerations
For production, never hardcode tokens in version control:
1. Use Kubernetes Secrets with external references
2. Use CI/CD pipeline to inject tokens
3. Use Helm Secrets plugin
4. Use ArgoCD/Flux with sealed secrets

Example with Kubernetes Secret reference:
```yaml
splunkObservability:
  realm: us1
  accessToken:
    secretRef:
      name: splunk-credentials
      key: access-token
```

---

## Issue #3: OTLP Receiver Listening Only on Localhost

### Problem Description
Although the collector was receiving data, demo applications sending telemetry via OTLP (OpenTelemetry Protocol) were failing to connect to the collector. The connection succeeded only from the collector pod itself.

### Root Cause
The OTLP receiver was configured to listen only on `127.0.0.1` (localhost):

```yaml
# INCORRECT (Default)
receivers:
  otlp:
    protocols:
      grpc: # listening on 127.0.0.1:4317
      http:  # listening on 127.0.0.1:4318
```

**Network Topology Problem:**
```
Demo Pod (10.x.x.x)
    ↓ (tries to connect to 127.0.0.1:4318)
    ✗ FAILS (127.0.0.1 doesn't exist in a different pod)

Collector Pod (10.y.y.y)
    ↓ 127.0.0.1 = local loopback only
    No external connectivity
```

### Impact
- Demo applications couldn't send telemetry to the collector
- OTLP receiver was operational but unreachable from remote pods
- Traces and metrics from applications were not collected
- Splunk APM remained empty of application data

### Solution
Configure OTLP receiver to listen on all network interfaces (`0.0.0.0`):

```yaml
# CORRECT (Fixed)
receivers:
  otlp:
    protocols:
      http:
        endpoint: "0.0.0.0:4318"
      grpc:
        endpoint: "0.0.0.0:4317"
```

**Result in Logs:**
```
Starting GRPC server  {"endpoint": "[::]:4317"}
Starting HTTP server  {"endpoint": "[::]:4318"}
```

The `[::]` notation means "all IPv6 addresses" which also accepts IPv4 on dual-stack networks.

**Helm Deployment:**
```bash
helm upgrade splunk-otel splunk-otel-collector-chart/splunk-otel-collector \
  -n splunk-otel \
  -f splunk-otel-values.yaml \
  --wait
```

### Why This Works
- **0.0.0.0** = Listen on all available network interfaces
- Demo pods (in different containers/nodes) can now reach the collector via Kubernetes DNS
- Service name: `splunk-otel-splunk-otel-collector-agent.splunk-otel:4318`
- Network traffic flows: Demo Pod → Service DNS → Collector Pod

### Network Architecture After Fix
```
Demo Pod (10.1.1.5)
    ↓
kubernetes.default.svc DNS
    ↓ resolves to
splunk-otel-splunk-otel-collector-agent.splunk-otel (Service IP)
    ↓ routes to
Collector Pod (10.2.2.3) listening on 0.0.0.0:4318
    ✓ SUCCESS
```

### Port Configuration
- **4317**: gRPC protocol (protobuf binary format, lower overhead)
- **4318**: HTTP protocol (JSON, more compatible but higher overhead)

Most SDKs default to gRPC (4317) for better performance.

---

## Issue #4: OTLP Exporter Incompatible with Splunk Cloud

### Problem Description
After fixing the receiver networking, data started flowing into the collector, but when the collector tried to export traces and metrics to Splunk Cloud using the `otlp` exporter, it failed with authentication and "Unimplemented" errors.

### Root Cause
The configuration used OTLP protocol to send data to Splunk:

```yaml
# INCORRECT
exporters:
  otlp:
    endpoint: "https://ingest.us1.signalfx.com:443"
    headers:
      X-SF-Token: "xxxxxxxxxx"

service:
  pipelines:
    traces:
      exporters: [otlp]  # ← Problem: wrong exporter type
    metrics:
      exporters: [otlp]  # ← Problem: wrong exporter type
```

**Errors in Logs:**
```
otlp exporter - traces: "invalid token" - rpc error: code = Unauthenticated
otlp exporter - metrics: "Unimplemented" - rpc error
```

**Root Cause Explanation:**
- Splunk Cloud's ingest endpoint (`ingest.us1.signalfx.com`) expects **SignalFx native format** on `/v2/datapoint` and `/v2/trace` endpoints
- The OTLP exporter sends **OpenTelemetry protobuf format** on different endpoints (`/v1/traces`, `/v1/metrics`)
- The endpoints are incompatible → Splunk returns "Unimplemented" (HTTP 501)
- The token validation also fails because OTLP uses different authentication mechanism

### Impact
- Traces were being received but couldn't be exported (dropped)
- Metrics were being received but couldn't be exported (dropped)
- Data loss: dropped_items: 3-76 per batch
- Splunk APM remained empty despite collector receiving data
- Logs showed export failures every ~10 seconds

### Solution
Switch from OTLP exporter to SignalFx exporter, which Splunk understands natively:

```yaml
# CORRECT (Fixed)
exporters:
  signalfx:
    access_token: "xxxxxxxxxx"
    api_url: "https://api.us1.signalfx.com"
    ingest_url: "https://ingest.us1.signalfx.com"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [signalfx]  # ← Use signalfx exporter

    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [signalfx]  # ← Use signalfx exporter
```

### Why SignalFx Exporter Works
1. **Native Protocol**: SignalFx exporter uses Splunk's native data format
2. **Correct Endpoints**: 
   - Metrics: `https://ingest.us1.signalfx.com/v2/datapoint`
   - Traces: `https://ingest.us1.signalfx.com/v2/trace`
3. **Proper Authentication**: Uses `access_token` in Authorization header (not custom headers)
4. **Format Conversion**: Automatically converts OpenTelemetry data to SignalFx format

### Protocol Comparison

| Aspect | OTLP | SignalFx |
|--------|------|----------|
| **Format** | Protocol Buffer (protobuf) | JSON or custom binary |
| **Endpoints** | `/v1/traces`, `/v1/metrics`, `/v1/logs` | `/v2/trace`, `/v2/datapoint`, `/v3/event` |
| **Authentication** | Custom headers | Authorization: Bearer token |
| **Splunk Support** | ✗ Not native to Splunk Cloud | ✓ Native, optimized |
| **Use Case** | Vendor-neutral, interoperability | Splunk-first deployments |

### Data Flow After Fix
```
Demo Apps (OTLP Protocol)
    ↓ sends to
Collector OTLP Receiver (receives OpenTelemetry format)
    ↓ batches and processes
Collector SignalFx Exporter (converts to SignalFx format)
    ↓ sends to
Splunk Cloud (ingest.us1.signalfx.com/v2/datapoint)
    ✓ SUCCESS (native format understood)
```

---

## Issue #5: signalfx Exporter Using Unsubstituted Token Variable

### Problem Description
The `signalfx` exporter (used by collector's own metrics, e.g., agent health) was still failing with 401 Unauthorized errors because it was using an unsubstituted environment variable.

### Root Cause
The Helm chart's default configuration for `signalfx` exporter contained:

```yaml
# INCORRECT (in ConfigMap)
signalfx:
  access_token: ${SPLUNK_OBSERVABILITY_ACCESS_TOKEN}
```

This is the same issue as Issue #2 - shell variables aren't substituted by Helm or the collector.

### Impact
- Collector's own metrics (agent health, pipeline metrics) weren't exported
- 401 errors for agent telemetry every ~10 seconds
- Log pollution with error messages
- Although not critical (application data takes priority), prevents monitoring collector health

### Solution
Added hardcoded `signalfx` exporter configuration to `splunk-otel-values.yaml`:

```yaml
exporters:
  signalfx:
    access_token: "xxxxxxxxxx"
    api_url: "https://api.us1.signalfx.com"
    ingest_url: "https://ingest.us1.signalfx.com"
  
  signalfx/histograms:
    access_token: "xxxxxxxxxx"
    api_url: "https://api.us1.signalfx.com"
    ingest_url: "https://ingest.us1.signalfx.com"
    send_otlp_histograms: true
```

### Why This Works
- Hardcoded token is explicit and available
- Helm merges this configuration with chart defaults
- ConfigMap receives the correct token value
- SignalFx exporter can authenticate successfully

### Priority Note
- Application traces/metrics (OTLP pipeline): HIGH priority
- Collector agent metrics (signalfx pipeline): MEDIUM priority
- If agent metrics fail but app metrics work, APM still functions

---

## Issue #6: OTEL_EXPORTER_OTLP_ENDPOINT Still Pointing to Local Collector

### Problem Description (Preventive)
Demo applications have `OTEL_EXPORTER_OTLP_ENDPOINT` environment variable that points to the collector. If not set correctly, applications send to wrong location.

### Current Configuration
```yaml
# In otel-demo.yaml, all services have:
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: http://splunk-otel-splunk-otel-collector-agent.splunk-otel:4318
```

### Why This Works
- **DNS Resolution**: Kubernetes automatically resolves service names
- **HTTP (not HTTPS)**: Internal cluster communication, TLS overhead unnecessary
- **Port 4318**: HTTP OTLP receiver port (not gRPC 4317)
- **Service Name**: Points to Kubernetes Service which load-balances to collector pods
- **Namespace**: `splunk-otel` is where collector is deployed

### Verification
```bash
# From demo pod, test connectivity:
kubectl exec -it deployment/cart -n otel-demo -- sh -c \
  'wget -O /dev/null http://splunk-otel-splunk-otel-collector-agent.splunk-otel:4318/v1/metrics'
```

---

## Complete Fix Summary

### Changes Made to splunk-otel-values.yaml

1. **Added explicit OTLP receiver endpoints** (Issue #3)
2. **Added hardcoded signalfx exporter config** (Issues #2 & #5)
3. **Changed pipeline exporters from otlp to signalfx** (Issue #4)

### Final Configuration

```yaml
clusterName: aks-splunk-apm-otel

splunkObservability:
  realm: us1
  accessToken: xxxxxxxxxx

agent:
  config:
    receivers:
      otlp:
        protocols:
          http:
            endpoint: "0.0.0.0:4318"
          grpc:
            endpoint: "0.0.0.0:4317"

    processors:
      batch:

    exporters:
      signalfx:
        access_token: "xxxxxxxxxx"
        api_url: "https://api.us1.signalfx.com"
        ingest_url: "https://ingest.us1.signalfx.com"
      
      signalfx/histograms:
        access_token: "xxxxxxxxxx"
        api_url: "https://api.us1.signalfx.com"
        ingest_url: "https://ingest.us1.signalfx.com"
        send_otlp_histograms: true

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [batch]
          exporters: [signalfx]

        metrics:
          receivers: [otlp]
          processors: [batch]
          exporters: [signalfx]
```

### Helm Deployment Command
```bash
helm upgrade splunk-otel splunk-otel-collector-chart/splunk-otel-collector \
  -n splunk-otel \
  -f splunk-otel-values.yaml \
  --wait
```

---

## Verification Steps

### 1. Verify Collector is Receiving Data
```bash
kubectl logs -n splunk-otel splunk-otel-splunk-otel-collector-agent-<POD_ID> \
  --tail=50 | grep -i "dropped_items"
```

Expected: You should see entries like `"dropped_items": 42` which means data is flowing through the collector.

### 2. Verify Collector Receivers are Accessible
```bash
kubectl logs -n splunk-otel splunk-otel-splunk-otel-collector-agent-<POD_ID> \
  --tail=50 | grep -E "0\.0\.0\.0|Starting.*server"
```

Expected: Receivers listening on `[::]:4317` and `[::]:4318` (IPv6 all interfaces).

### 3. Check Export Errors
```bash
kubectl logs -n splunk-otel splunk-otel-splunk-otel-collector-agent-<POD_ID> \
  --tail=100 | grep -i "exporting"
```

Expected: Should show successful exports or minimal errors (not 401 or Unauthenticated).

### 4. Verify Demo Apps Are Generating Telemetry
```bash
kubectl logs -n otel-demo deployment/cart --tail=50 | head -20
```

Expected: Application logs showing active requests (AddItemAsync, GetCartAsync, etc.).

### 5. Check Splunk APM Dashboard
- URL: `https://app.us1.signalfx.com/`
- Navigate: APM → Service Map
- Expected: Services from `otel-demo` namespace should appear with active metrics

---

## Troubleshooting Decision Tree

```
Is data in Splunk APM?
├─ NO
│  ├─ Are collector logs showing "dropped_items"?
│  │  ├─ NO  → Collector not receiving data (Issue #3)
│  │  │       Check: OTLP receiver endpoints (0.0.0.0)
│  │  │       Check: Demo apps → Services connectivity
│  │  │
│  │  └─ YES → Data received but export failing
│  │           Check: Exporter type (should be signalfx, not otlp)
│  │           Check: Token validity and format
│  │           Check: Splunk realm (us1, us0, eu0, etc.)
│  │
│  └─ Are there 401 Unauthorized errors?
│     └─ YES → Issue #2 or #5 (Unsubstituted variables)
│              Check: Hardcoded tokens in ConfigMap
│              Check: Headers are not using ${VARIABLES}
│
└─ YES
   └─ Integration successful! 
      Monitor: Agent health metrics
      Monitor: Service health in APM
      Monitor: Trace sampling rates
```

---

## Common Mistakes to Avoid

### ❌ Mistake #1: Using OTLP Exporter with Splunk Cloud
```yaml
# DON'T DO THIS
exporters:
  otlp:
    endpoint: "https://ingest.us1.signalfx.com:443"
```
**Why**: Splunk Cloud expects SignalFx protocol, not OTLP. Will get 501 Unimplemented.

### ❌ Mistake #2: Leaving Shell Variables in Helm Values
```yaml
# DON'T DO THIS
endpoint: "https://ingest.${SPLUNK_REALM}.signalfx.com:443"
access_token: "${SPLUNK_OBSERVABILITY_ACCESS_TOKEN}"
```
**Why**: Helm and collectors don't substitute shell variables. Results in malformed endpoints and authentication failures.

### ❌ Mistake #3: OTLP Receiver on Localhost Only
```yaml
# DON'T DO THIS
receivers:
  otlp:
    protocols:
      http: {} # defaults to 127.0.0.1
```
**Why**: Remote pods can't connect. Data won't flow.

### ❌ Mistake #4: Hardcoding Tokens in Git
```bash
# DON'T DO THIS
git add splunk-otel-values.yaml  # contains real access token
```
**Why**: Security risk. Use Secrets, CI/CD injection, or Sealed Secrets instead.

### ❌ Mistake #5: Omitting OTEL_SERVICE_NAMESPACE
```yaml
# DON'T DO THIS
# Missing OTEL_SERVICE_NAMESPACE in environment
```
**Why**: Services won't be organized by namespace in APM. Filtering becomes impossible.

---

## Best Practices

### 1. Token Management
```yaml
# GOOD: Use Kubernetes Secret
splunkObservability:
  realm: us1
  accessToken:
    secretRef:
      name: splunk-credentials
      key: token
```

### 2. Receiver Configuration
```yaml
# GOOD: Explicit endpoint configuration
receivers:
  otlp:
    protocols:
      http:
        endpoint: "0.0.0.0:4318"  # All interfaces
      grpc:
        endpoint: "0.0.0.0:4317"  # All interfaces
```

### 3. Environment Variables in Demo Apps
```yaml
# GOOD: Explicit, no variables
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: "http://splunk-otel-splunk-otel-collector-agent.splunk-otel:4318"

- name: OTEL_SERVICE_NAMESPACE
  value: "otel-demo"

- name: OTEL_SERVICE_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.labels['app.kubernetes.io/component']
```

### 4. Error Monitoring
```bash
# Monitor for export errors regularly
kubectl logs -n splunk-otel -f <collector-pod> \
  | grep -i "exporting failed\|401\|unauthorized"
```

### 5. Testing Connectivity
```bash
# Test collector accessibility from demo pod
kubectl run test-pod --image=curlimages/curl -it --rm -- \
  curl -v http://splunk-otel-splunk-otel-collector-agent.splunk-otel:4318/v1/metrics
```

---

## Summary Table

| Issue | Symptom | Root Cause | Fix |
|-------|---------|-----------|-----|
| #1 | Missing namespace in APM | No OTEL_SERVICE_NAMESPACE env var | Add env var to all services |
| #2 | 401 Unauthorized to Splunk | Unsubstituted ${VARIABLE} in endpoint | Hardcode actual values |
| #3 | Collector can't receive OTLP | Receiver on 127.0.0.1 only | Change to 0.0.0.0 |
| #4 | Data received but not exported | Wrong exporter type (otlp instead of signalfx) | Switch to signalfx exporter |
| #5 | Agent metrics 401 error | signalfx exporter using ${TOKEN} | Hardcode token value |

---

---

## Issue #7: SignalFx Exporter 401 Authentication Error (Ongoing)

### Problem Description
After fixing all previous issues and switching to the signalfx exporter, the exporter still fails with 401 Unauthorized errors when trying to send data to Splunk Cloud.

**Error Log:**
```
signalfx exporter - metrics: "not retryable error: Permanent error: HTTP 
"/v2/datapoint" 401 \"Unauthorized\""
```

### Root Cause Analysis (In Progress)

Possible causes:
1. **Invalid/Expired Token**: The access token `xxxxxxxxxx` may be:
   - Expired (common in trial accounts)
   - Lacking necessary permissions (not scoped for metrics/traces ingest)
   - Revoked or disabled

2. **Helm Chart Default Overrides**: The Helm chart may be using `splunkObservability.accessToken` parameter which doesn't apply to agent exporters
   - Chart defaults may still be using `${SPLUNK_OBSERVABILITY_ACCESS_TOKEN}` environment variable
   - Manual exporter config in `agent.config.exporters` may not override chart defaults

3. **Token Scope Limitations**: The token may be limited to specific scopes that don't include:
   - Metrics ingestion (`/v2/datapoint`)
   - Trace ingestion (`/v2/trace`)

### Recommended Actions

1. **Verify Token Validity**
   ```bash
   # Check token format and structure
   # Should be 21+ characters, alphanumeric with hyphens
   echo "xxxxxxxxxx" | wc -c  # Should show ~21
   ```

2. **Generate New Token**
   - Login to Splunk Observability Cloud: `https://app.us1.signalfx.com/`
   - Navigate: Settings → Access Tokens → Create Token
   - Ensure token has scopes:
     - Ingest data (metrics, traces, logs)
     - Export to third-party endpoints

3. **Check Token Permissions**
   - Verify the token isn't restricted to specific hosts or metrics

4. **Enable Debug Logging** (Optional)
   ```yaml
   service:
     telemetry:
       logs:
         level: debug
   ```

5. **Alternative: Use Kubernetes Secret Reference**
   Instead of hardcoding, use secrets for better security:
   ```bash
   kubectl create secret generic splunk-credentials \
     -n splunk-otel \
     --from-literal=access-token=<NEW_VALID_TOKEN>
   ```

### Expected Behavior Once Fixed
Logs should show:
```
Successfully exported {N} spans to Splunk
Successfully exported {N} metrics to Splunk
```

Instead of:
```
Exporting failed. Dropping data. [...] "dropped_items": 81
```

### Note
- **Application data flow**: Verified working (receiver receiving 81-150 items per batch)
- **Data export**: Currently failing due to authentication
- **Service namespace attribution**: Correctly configured (Issue #1)
- **Collector receiver accessibility**: Fixed and working (Issue #3)

This is the final step to complete the end-to-end integration.

---

## Additional Resources

- [OpenTelemetry Protocol (OTLP) Specification](https://opentelemetry.io/docs/reference/specification/protocol/)
- [Splunk SignalFx Exporter Documentation](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/exporter/signalfxexporter)
- [Splunk Observability Documentation](https://docs.splunk.com/Observability/en/gdi/opentelemetry/opentelemetry.html)
- [Kubernetes Service DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

