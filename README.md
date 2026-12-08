# Pulse Official Desktop Releases

Public binary distribution repository for **Pulse by ShelveLabs**.

Compiled desktop installers are uploaded to GitHub Releases here so **`pulse-web`** and users can download binaries directly without exposing private source repositories (`pulse-windows`, `pulse-mac`, `pulse-linux`).

---

## Release Distribution Architecture (HLD)

```mermaid
flowchart LR
    WinRepo["pulse-windows (Private)"]
    MacRepo["pulse-mac (Private)"]
    LinuxRepo["pulse-linux (Private)"]
    RelRepo["shelvelabs/pulse-releases (Public Releases)"]
    Web["pulse-web (Download Buttons)"]
    Users["End Users"]

    WinRepo -->|"release.yml / Local NSIS Build"| RelRepo
    MacRepo -->|"release.yml (DMG)"| RelRepo
    LinuxRepo -->|"release.yml (AppImage + DEB)"| RelRepo
    Web -->|"releases/latest/download/..."| RelRepo
    Users -->|"Direct Installer Download"| RelRepo
```

---

## Direct Download Assets (`releases/latest/download/`)

| Platform | Asset Filename | Direct Latest URL |
| :--- | :--- | :--- |
| **Windows (x64)** | `Pulse-Windows-x64-setup.exe` | `https://github.com/shelvelabs/pulse-releases/releases/latest/download/Pulse-Windows-x64-setup.exe` |
| **macOS (Apple Silicon)** | `Pulse-macOS-aarch64.dmg` | `https://github.com/shelvelabs/pulse-releases/releases/latest/download/Pulse-macOS-aarch64.dmg` |
| **Linux (x64 AppImage)** | `Pulse-Linux-x64.AppImage` | `https://github.com/shelvelabs/pulse-releases/releases/latest/download/Pulse-Linux-x64.AppImage` |
| **Linux (x64 Debian/Ubuntu)** | `Pulse-Linux-x64.deb` | `https://github.com/shelvelabs/pulse-releases/releases/latest/download/Pulse-Linux-x64.deb` |

---

## Release Workflow

1. Merge feature/fix PRs into `main` on `pulse-windows`, `pulse-mac`, or `pulse-linux`.
2. Run **Actions → Release → Run workflow** (or push a `v*` tag) on the target desktop repo (requiring `RELEASES_TOKEN` repo secret with write access to `shelvelabs/pulse-releases`).
3. Each workflow compiles the release bundle and runs `gh release upload <tag> ... -R shelvelabs/pulse-releases --clobber`.

> **TODO (Option B later):** Migrate release binary hosting to Cloudflare R2 (10 GB/mo free, $0 egress) once a payment method is linked.