# Ganglion Monitor Avalonia — macOS frozen build

## Frozen artifact

| Field | Value |
|---|---|
| Download | `Ganglion-Monitor-Avalonia-aa76d12-arm64.zip` |
| SHA-256 | `8547c66ec74f41a3b7a1110db4178950b4d8af2f03c17adee8c2f1fecddccdcc` |
| Size | 44,246,621 bytes |
| Source commit | `aa76d12afe0afbf01f6c96b1f89bf505ed132d3d` |
| Source branch | `feat/macos-inference-settings` (untouched at the frozen commit) |
| Frozen tag | `macos-monitor-frozen-20261202` |
| App version | `0.1.0` build `9` |
| Platform | macOS 14 or later, Apple Silicon (arm64) |

## Extract

Use Finder's Archive Utility, or `ditto`:

```sh
ditto -x -k Ganglion-Monitor-Avalonia-aa76d12-arm64.zip .
open "Ganglion Monitor Avalonia.app"
```

Do **not** use plain `unzip`: it drops the extended attributes that carry the
per-file code signatures, and `codesign --verify --deep --strict` will fail on
the extracted bundle.

## Status

This is a frozen engineering build, not a production release:

- It is **ad-hoc signed**, not Developer ID signed, hardened, or notarized.
  Gatekeeper will block a quarantined download. For local testing only:
  `xattr -dr com.apple.quarantine "Ganglion Monitor Avalonia.app"`.
- Debug PDBs are included in the bundle. They embed build-machine source paths
  and local variable names.
- The bundle contains the Avalonia Monitor, `libGanglionMacSensors.dylib`, and
  the self-contained .NET 10 runtime. It contains no model weights, Trainer
  Python/web assets, Go gateway/proxy binaries, or llama.cpp.
- The Monitor is one Avalonia desktop UI. Inference, the Go hot-swap proxy,
  the Trainer, and llama.cpp run as separate optional local processes.
- SHA-256 is recorded above; verify it after download.
