Perfect — now that **pods are up with the corrected, schema-compliant values**, this is the **right moment** to do a **disciplined, layer-by-layer validation**.

Below is a **no-assumption, hop-by-hop runbook** that you can literally execute top-to-bottom.
If a step fails, **stop there** — that step is the root cause.

---

# 🔍 End-to-End Validation Runbook

**OpenTelemetry Demo → Splunk OTel Collector → Splunk APM**

We will validate **7 layers**, in the only order that makes sense.

---

## 0️⃣ Baseline context (confirm once)

```powershell
kubectl get ns
```

You must have:

```
otel-demo
splunk-otel
```

```powershell
kubectl get nodes -o wide
```

* 2 nodes
* STATUS = Ready
* No DiskPressure / MemoryPressure

---

# 1️⃣ Application Layer – Are services actually running and callable?

### 1.1 Pod health

```powershell
kubectl get pods -n otel-demo
```

✔️ All required pods `Running`
❌ No `Pending`, `CrashLoopBackOff`, `ImagePullBackOff`

---

### 1.2 Service endpoints

```powershell
kubectl get svc -n otel-demo
```

You must see:

```
frontend
cart
checkout
payment
shipping
recommendation
product-catalog
```

---

### 1.3 Frontend functional test (no telemetry yet)

```powershell
kubectl port-forward -n otel-demo svc/frontend 8080:8080
```

Open browser or run:

```powershell
Invoke-WebRequest http://localhost:8080
```

✔️ Page loads
✔️ Cart, checkout, recommendations visible

➡️ **If this fails: stop. This is an app problem, not telemetry.**

---

# 2️⃣ Instrumentation Layer – Are SDKs active inside the pods?

This is where HotROD failed earlier — do **not** skip.

### 2.1 Pick frontend pod

```powershell
$FPOD = kubectl get pods -n otel-demo `
  -l app.kubernetes.io/name=frontend `
  -o jsonpath="{.items[0].metadata.name}"
```

---

### 2.2 Verify OpenTelemetry environment variables

```powershell
kubectl exec -n otel-demo $FPOD -- printenv | Select-String OTEL_
```

You **must** see **at least**:

```
OTEL_EXPORTER_OTLP_ENDPOINT=splunk-otel-splunk-otel-collector-agent.splunk-otel:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_SERVICE_NAME=frontend
OTEL_SERVICE_NAMESPACE=otel-demo
```

✔️ This confirms **real SDK instrumentation**, not just env vars on empty images.

❌ If these are missing → Helm values not applied correctly.

---

# 3️⃣ DNS Layer – Can apps resolve the collector service?

From inside the frontend pod:

```powershell
kubectl exec -n otel-demo $FPOD -- nslookup splunk-otel-splunk-otel-collector-agent.splunk-otel
```

Expected:

```
Name: splunk-otel-splunk-otel-collector-agent.splunk-otel
Address: 10.x.x.x
```

❌ If DNS fails → CoreDNS / namespace issue.

---

# 4️⃣ Network Layer – Can apps reach OTLP ports?

### 4.1 OTLP gRPC (4317)

```powershell
kubectl exec -n otel-demo $FPOD -- sh -c "nc -zv splunk-otel-splunk-otel-collector-agent.splunk-otel 4317"
```

Expected:

```
succeeded
```

---

### 4.2 OTLP HTTP (optional but good sanity check)

```powershell
kubectl exec -n otel-demo $FPOD -- sh -c "nc -zv splunk-otel-splunk-otel-collector-agent.splunk-otel 4318"
```

✔️ Success confirms **ClusterIP routing + kube-proxy + NSGs** are all good.

---

# 5️⃣ Collector Layer – Is the Splunk OTel Collector receiving data?

This is the **most important checkpoint**.

### 5.1 Identify collector pod

```powershell
$CPOD = kubectl get pods -n splunk-otel `
  -l app.kubernetes.io/name=splunk-otel-collector `
  -o jsonpath="{.items[0].metadata.name}"
```

---

### 5.2 Watch logs while generating traffic

Open **two terminals**.

**Terminal A – logs**

```powershell
kubectl logs -n splunk-otel $CPOD -f
```

**Terminal B – traffic**

```powershell
1..200 | ForEach-Object {
  Invoke-WebRequest -UseBasicParsing http://localhost:8080 | Out-Null
}
```

---

### 5.3 What SUCCESS looks like in collector logs

You must see **new lines appearing** such as:

```
Received spans
Received metrics
Exporting spans
splunkapm exporter
```

✔️ This proves:

```
App → SDK → OTLP → Collector
```

❌ If you see **nothing changing**, apps are not emitting telemetry.

---

# 6️⃣ Export Layer – Is the collector exporting to Splunk?

Still watching the same logs, confirm **absence of errors**.

### 6.1 What you must NOT see

```
401 Unauthorized
Invalid token
Failed to send spans
DNS lookup failed
```

---

### 6.2 Token & realm sanity (one-time check)

```powershell
kubectl describe secret -n splunk-otel splunk-otel-collector
```

Confirm:

* `SPLUNK_ACCESS_TOKEN` exists
* `SPLUNK_REALM` is correct (e.g. `us0`, `us1`, `eu0`)

---

# 7️⃣ Splunk APM UI – Final confirmation

Now (and **only now**) go to Splunk Observability Cloud.

### 7.1 APM → Traces

Filter:

```
service.namespace = otel-demo
```

You should see traces within **30–60 seconds**.

---

### 7.2 APM → Services

Expected services:

```
frontend
cart
checkout
payment
shipping
recommendation
product-catalog
```

---

### 7.3 Service Map

You should see:

```
frontend
 ├── cart
 ├── checkout
 │    └── payment
 ├── recommendation
 └── shipping
```

---

# 🧭 Failure Isolation Matrix (use this if something breaks)

| Last passing step | Problem location           |
| ----------------- | -------------------------- |
| Step 1            | Application / Helm         |
| Step 2            | Instrumentation not active |
| Step 3            | DNS / CoreDNS              |
| Step 4            | Network / NSG / kube-proxy |
| Step 5            | Collector receivers        |
| Step 6            | Splunk token / realm       |
| Step 7            | Splunk UI filter           |

---

# ✅ Final Reality Check

At this point:

* You are **no longer guessing**
* Every hop is validated independently
* Any failure is **localized to a single layer**

This is exactly how this is done in production incident response.

---

## Next step (important)

Run **Step 5** and tell me **exactly what you see** in the collector logs while traffic is generated.
That single output will determine the final fix (if any).
