# Ganglion Monitor Avalonia — macOS hardened build

| Field | Value |
|---|---|
| Download | `Ganglion-Monitor-Avalonia-0.1.0-10-arm64.zip` |
| SHA-256 | `37c3ce18c4e4073d0899590308ba11101a7699c4fba428c7590f02f0ddd117a9` |
| Size | 37,270,774 bytes |
| Frozen source | `aa76d12afe0afbf01f6c96b1f89bf505ed132d3d` |
| Hardening commit | `04a00de` on local branch `release/macos-hardening-20261202` |
| App version | `0.1.0` build `10` |
| Platform | macOS 14 or later, Apple Silicon (arm64) |
| Tag | `macos-monitor-hardened-20261202` |

## Differences from the frozen build

- PDB debug symbols removed; third-party notices and ANGLE/WRCX licenses included.
- `libGanglionMacSensors.dylib` and `libAvaloniaNative.dylib` use `@rpath` install names.
- Win32/X11/FreeDesktop/DBus/DesignerSupport/debugger payloads pruned.
- Universal native libraries thinned to arm64.
- Trainer child process receives a minimal environment, not the Monitor's full
  environment. Hardcoded developer paths and the current-directory trainer
  fallback were removed. The Trainer locator requires Python 3.10 or newer.
- Bundle: 93 MB / 215 files (frozen build: 110 MB / 224 files).
- 145 Monitor checks pass; bounded launch and visual-fixture render verified.

## Extract

Use Finder's Archive Utility, or `ditto`:

```sh
ditto -x -k Ganglion-Monitor-Avalonia-0.1.0-10-arm64.zip .
open "Ganglion Monitor Avalonia.app"
```

Do **not** use plain `unzip`: it drops the extended attributes that carry the
per-file code signatures.

## Status

This is a hardened **engineering** build, not a production release:

- It is **ad-hoc signed**, not Developer ID signed, hardened, or notarized.
  Gatekeeper will block a quarantined download. For local testing only:
  `xattr -dr com.apple.quarantine "Ganglion Monitor Avalonia.app"`.
- The packager supports `SIGN_IDENTITY` and `NOTARY_PROFILE`; no signing
  credentials were used for this artifact.
- The bundle contains no model weights, Trainer Python/web assets, Go
  gateway/proxy binaries, or llama.cpp.
- Developer ID signing, notarization, Go proxy hardening, and NativeAOT remain
  open items; see the source hardening notes.
