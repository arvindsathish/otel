# OpenTelemetry .NET Auto-Instrumentation Analysis

## Current State

**Objective:** Get telemetry data from demo applications to Splunk APM dashboard

**Root Cause Identified:** 
The OpenTelemetry demo images (`ghcr.io/open-telemetry/demo:2.1.3-*`) do NOT include the OpenTelemetry.AutoInstrumentation SDK pre-installed.

## Why Environment Variables Alone Don't Work

The following environment variables were added to all .NET services:
```yaml
- name: OTEL_DOTNET_AUTO_INSTRUMENTATION_ENABLED
  value: "true"
- name: DOTNET_STARTUP_HOOKS
  value: /otel-dotnet-auto/instrumentations/OpenTelemetry.AutoInstrumentation/net/OpenTelemetry.AutoInstrumentation.StartupHook.dll
- name: DOTNET_ADDITIONAL_DEPS
  value: /otel-dotnet-auto/Library/
```

**Problem:** These environment variables reference paths (`/otel-dotnet-auto/...`) that don't exist in the standard demo container images. The auto-instrumentation SDK must be:
1. Installed in the container image, OR
2. Mounted via a volume from a sidecar or init container, OR
3. Downloaded at runtime

## Current Deployment Status

**Services Updated with Instrumentation ENV Vars:**
- accounting (NEW)
- ad (NEW) 
- cart (NEW)
- checkout (Updated)
- currency (Updated)
- email (Updated)
- fraud-detection (Updated)
- payment (Updated)
- product-catalog (Updated)
- recommendation (Updated)
- shipping (Updated)

**Services Running:**
- accounting ✅
- ad ✅
- cart ✅
- checkout ⏳ Pending (resource constraints)
- currency ⏳ Pending (resource constraints)
- email ⏳ Pending (resource constraints)
- fraud-detection ⏳ Pending (resource constraints)
- frontend ✅
- frontend-proxy ✅
- image-provider ✅
- kafka ✅
- load-generator ✅
- payment ⏳ Pending (resource constraints)
- postgresql ✅
- product-catalog ⏳ Pending (resource constraints)
- quote ✅
- recommendation ⏳ Pending (resource constraints)
- shipping ✅
- valkey-cart ✅

## Solution Options

### Option 1: Use Custom Docker Images (Recommended)
Build new Docker images that include the OpenTelemetry.AutoInstrumentation SDK:

```dockerfile
# Example Dockerfile for checkout service
FROM mcr.microsoft.com/dotnet/runtime:8.0 as base
RUN mkdir -p /otel-dotnet-auto/Library && \
    mkdir -p /otel-dotnet-auto/instrumentations

# Install OpenTelemetry.AutoInstrumentation NuGet package files
COPY otel-dotnet-auto/ /otel-dotnet-auto/

# Copy application
COPY app/ /app/
WORKDIR /app
ENTRYPOINT ["dotnet", "checkout.dll"]
```

### Option 2: Use Init Container to Download SDK
Add an init container that downloads and extracts the SDK at pod startup:

```yaml
initContainers:
- name: otel-sdk-init
  image: curlimages/curl:latest
  command:
  - sh
  - -c
  - |
    mkdir -p /otel-dotnet-auto
    curl -L https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/releases/download/v0.x.x/otel-dotnet-auto.tar.gz | tar xz -C /otel-dotnet-auto
  volumeMounts:
  - name: otel-sdk
    mountPath: /otel-dotnet-auto
volumes:
- name: otel-sdk
  emptyDir: {}
```

### Option 3: Pre-Load SDK in DaemonSet
Use a DaemonSet to pre-cache the SDK on all nodes for quick pod startup.

### Option 4: Manual Instrumentation
Instead of auto-instrumentation, manually add OpenTelemetry SDK references to application code:
- Requires code changes to each service
- More control but more development work
- Services would need rebuilding

## Recommended Next Steps

1. **Verify collector is operational** ✅ (Already confirmed)
2. **Verify network connectivity** ✅ (Already tested)
3. **Build custom images with SDK** (NEEDED)
   - Either rebuild demo images locally with SDK included
   - Or use pre-built images from `open-telemetry/opentelemetry-demo-webstore` that have instrumentation
4. **Update deployments** to reference new images
5. **Deploy and verify telemetry flow**

## Alternative: Use Official Instrumented Demo

The OpenTelemetry community provides `opentelemetry-demo-webstore` which includes full instrumentation. Consider using that instead of the basic `opentelemetry-demo` images.

## Collector Status

✅ All collector infrastructure is operational:
- Receivers listening on 4317 (gRPC) and 4318 (HTTP)
- SignalFx exporter configured with valid token
- Connected to Splunk Cloud (no auth errors)
- Ready to receive telemetry

**Waiting for:** Application telemetry data from instrumented services
