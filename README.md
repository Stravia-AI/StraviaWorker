# StraviaWorker

Official **release-only distribution repository** for **StraviaWorker** — the standalone compute and execution node for [Stravia](https://github.com/Stravia-AI/StraviaPlatform).

> **Note:** StraviaWorker is closed-source commercial software. This repository contains only documentation, the official verification public key, and pre-built multi-platform release artifacts published via [GitHub Releases](https://github.com/Stravia-AI/StraviaWorker/releases) and [GitHub Container Registry](https://ghcr.io/stravia-ai/stravia-worker).

## Supported Platforms

Every release publishes minimal, single-binary Rust archives (no pre-bundled C++ engines, CUDA toolkits, or browser binaries — engines and models are downloaded on demand at runtime):

| Platform | Target Triple | Archive Format | Binary Path |
| --- | --- | --- | --- |
| Linux x86_64 | `x86_64-unknown-linux-gnu` | `.tar.gz` | `stravia-worker` |
| Linux ARM64 | `aarch64-unknown-linux-gnu` | `.tar.gz` | `stravia-worker` |
| macOS Apple Silicon | `aarch64-apple-darwin` | `.tar.gz` | `stravia-worker` |
| macOS Intel | `x86_64-apple-darwin` | `.tar.gz` | `stravia-worker` |
| Windows x86_64 | `x86_64-pc-windows-msvc` | `.zip` | `stravia-worker.exe` |
| Windows ARM64 | `aarch64-pc-windows-msvc` | `.zip` | `stravia-worker.exe` |

### Container Images

Official minimal multi-arch image (`linux/amd64`, `linux/arm64`), running as non-root UID/GID `65532`:

```bash
docker pull ghcr.io/stravia-ai/stravia-worker:latest
```

## Release Verification (Minisign)

All official `stravia-worker` archives and release manifests (`manifest.json`) are signed with the dedicated **Worker Runtime Minisign** trust root (isolated from Desktop updater and plugin catalog keys):

- **Key ID:** `7B8E9E0099B68017`
- **Public Key:** `RWR7jp4AmbaAFwWp2lgZ0L9yQK2l26ffRmY2gDJv7i2SaSN26ql0CZWt`
- **Public Key File:** [`stravia-worker-runtime.pub`](./stravia-worker-runtime.pub)

Verify a downloaded release archive or `manifest.json` using [`minisign`](https://jedisct1.github.io/minisign/):

```bash
minisign -Vm stravia-worker-v<VERSION>-linux-x86_64.tar.gz \
  -P RWR7jp4AmbaAFwWp2lgZ0L9yQK2l26ffRmY2gDJv7i2SaSN26ql0CZWt

sha256sum -c SHA256SUMS --ignore-missing
```

## Quick Start

### 1. Check Host Readiness

```bash
stravia-worker doctor --json
```

### 2. Enroll & Run as a Standalone Remote Node

Generate an enrollment token in the Stravia Admin Console, then enroll without passing the token on the command line:

```bash
printf '%s\n' "$STRAVIA_ENROLLMENT_TOKEN" | stravia-worker enroll \
  --platform-url https://your-stravia.example.com \
  --token-stdin \
  --write-config /etc/stravia-worker/worker.toml

stravia-worker run --config /etc/stravia-worker/worker.toml
```

### 3. Single-Host External Sidecar (Docker)

Run `stravia-worker` alongside Stravia Server under shared UID/GID `65532:65532`, sharing only the read-only sidecar bootstrap directory (never mount the server's `/data` directory into the worker):

```bash
docker run -d \
  --name stravia-worker \
  --user 65532:65532 \
  -e STRAVIA_PLATFORM_URL=http://stravia-server:23471 \
  -v stravia-sidecar-bootstrap:/run/stravia-sidecar:ro \
  -v stravia-worker-runtime:/var/lib/stravia-worker/runtime \
  -v stravia-worker-state:/var/lib/stravia-worker/state \
  ghcr.io/stravia-ai/stravia-worker:latest \
  run --sidecar-bootstrap-file /run/stravia-sidecar/sidecar-bootstrap.json
```

## License

See [`LICENSE`](./LICENSE).
