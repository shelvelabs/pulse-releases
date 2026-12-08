# Unispond Official Desktop Releases

Public binary distribution repository for **Unispond by ShelveLabs** (`https://unispond.com`).

Compiled desktop installers are uploaded to GitHub Releases here so **`unispond-web`** and users can download binaries directly without exposing private source repositories (`unispond-windows`, `unispond-mac`, `unispond-linux`).

---

## Release Distribution Architecture (HLD)

```mermaid
flowchart LR
    WinRepo["unispond-windows (Private)"]
    MacRepo["unispond-mac (Private)"]
    LinuxRepo["unispond-linux (Private)"]
    RelRepo["shelvelabs/unispond-releases (Public Releases)"]
    Web["unispond.com (Download Buttons)"]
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
| **Windows (x64)** | `Unispond-Windows-x64-setup.exe` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-Windows-x64-setup.exe` |
| **macOS (Apple Silicon)** | `Unispond-macOS-aarch64.dmg` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-macOS-aarch64.dmg` |
| **Linux (x64 AppImage)** | `Unispond-Linux-x64.AppImage` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-Linux-x64.AppImage` |
| **Linux (x64 Debian/Ubuntu)** | `Unispond-Linux-x64.deb` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-Linux-x64.deb` |

---

## Release Workflow

1. Merge feature/fix PRs into `main` on `unispond-windows`, `unispond-mac`, or `unispond-linux`.
2. Run **Actions → Release → Run workflow** (or push a `v*` tag) on the target desktop repo (requiring `RELEASES_TOKEN` repo secret with write access to `shelvelabs/unispond-releases`).
3. Each workflow compiles the release bundle and runs `gh release upload <tag> ... -R shelvelabs/unispond-releases --clobber`.

> **TODO (Option B later):** Migrate release binary hosting to Cloudflare R2 (`downloads.unispond.com`, 10 GB/mo free, $0 egress) once a payment method is linked.
