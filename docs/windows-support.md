# Windows worker-node support (Kubernetes / AKS)

This distribution ships a Windows init-container image alongside the
Linux variants, joined into a single multi-OS manifest list at
`ghcr.io/signalfx/splunk-otel-dotnet/splunk-otel-dotnet:<version>`.
The OpenTelemetry Operator resolves the correct variant per node OS,
so consumers reference a single `image:` regardless of whether their
workloads run on Linux or Windows nodes.

## Supported platforms

- **Windows Server 2022 (`ltsc2022`)** node pools. Windows Server 2019
  (`ltsc2019`) is not supported (Microsoft has retired it on AKS as of
  2026-03-01).
- **Architecture**: `windows/amd64`. `arm64` Windows is not supported.
- **Runtime isolation**: process isolation only (AKS default). Hyper-V
  isolation is not required and not tested.

## Supported .NET runtimes

- **.NET (Core) 6, 7, 8, 9, 10** — instrumented via both the CLR
  profiler and the CLR startup hook.
- **.NET Framework 4.6.2+** — instrumented via the CLR profiler using
  the legacy `COR_*` env-var family. The operator sets both `CORECLR_*`
  and `COR_*` on injected containers, so the same injection covers
  either runtime without configuration.

## Base image

The Windows image is built on
`mcr.microsoft.com/windows/servercore:ltsc2022`. Servercore (not
Nanoserver) is required for .NET Framework 4.x support, because
Framework depends on the full Windows API surface (WMI, GAC
infrastructure, `mscoree`, IIS hosting components) that Nano Server
does not provide. The tradeoff is a larger image (~1.5–2 GB
compressed) than the Linux variants. See the "Cold start" note below.

## AKS considerations

- **Host / container OS build must match.** Because AKS uses process
  isolation, a container built on `ltsc2022` runs only on WS2022 nodes.
  Both this image and the AKS Windows node pool must be on `ltsc2022`.
- **`emptyDir` is the recommended shared volume.** The operator injects
  an `emptyDir` at `C:\otel-auto-instrumentation-dotnet` by default.
  PVCs work on Windows nodes only with a Windows-capable CSI driver
  (Azure Disk CSI and Azure Files CSI both support Windows nodes on
  AKS); they are supported but not required.
- **Windows pod `securityContext` uses `windowsOptions`.** The operator
  does not propagate the application container's Linux-style
  `securityContext` onto the injected init container when running in
  Windows mode.
- **Cold start / image pull.** The first pod on a given node will pull
  a multi-GB Windows image. For latency-sensitive rollouts, pre-pull
  the image via a DaemonSet or via AKS node-image caching. This is a
  one-time cost per node.

## Consumer configuration

For the operator's `Instrumentation` CR:

```yaml
spec:
  dotnet:
    image: ghcr.io/signalfx/splunk-otel-dotnet/splunk-otel-dotnet:v1.16.0
    env:
      - name: OTEL_DOTNET_AUTO_PLUGINS
        value: Splunk.OpenTelemetry.AutoInstrumentation.Plugin,Splunk.OpenTelemetry.AutoInstrumentation
```

For the target workload, add either:

- `instrumentation.opentelemetry.io/inject-dotnet: "true"` on a
  Deployment whose pod spec has `nodeSelector: kubernetes.io/os: windows`
  — the operator auto-detects the Windows runtime, or
- `instrumentation.opentelemetry.io/otel-dotnet-auto-runtime: "win-x64"`
  to force the Windows runtime explicitly.

## Known limitations

- IIS-hosted ASP.NET Framework applications: the profiler attaches to
  the `w3wp.exe` process; you may need to enable
  `COMPlus_EnableDiagnostics=1` (already default in most images) and
  ensure the worker process user has read access to the payload
  directory. This image marks all files as world-readable.
- Windows `arm64` is not supported by upstream OpenTelemetry .NET
  auto-instrumentation and is not shipped here.
