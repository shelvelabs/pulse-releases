# Unispond Rebrand & Domain Migration Plan (`pulse-releases` → `unispond-releases`)

Target repository: **`shelvelabs/unispond-releases`** (remains **Public** for direct unauthenticated installer downloads)  
Connected sites: **`https://unispond.com`** (`unispond-web`) · Source repos: `unispond-windows`, `unispond-mac`, `unispond-linux`

---

## Release Cutover Order

```mermaid
flowchart LR
    R1["1. Rename repo to shelvelabs/unispond-releases"]
    R2["2. Verify RELEASES_TOKEN across desktop repos"]
    R3["3. Build & upload Unispond-* installers on new release tag"]
    R4["4. Switch unispond-web download URLs to unispond-releases"]

    R1 --> R2 --> R3 --> R4
```

> **Important:** Keep existing `Pulse-*` assets on `v0.2.0` intact until `unispond-web` and all 3 desktop `release.yml` workflows are updated and new `Unispond-*` assets are published on the latest tag, so download links on the live website never 404 mid-migration.

---

## 1. Repository Rename

### GitHub Rename (No Local Clone Needed Unless Mirrored)
```powershell
gh repo rename unispond-releases -R shelvelabs/pulse-releases --yes
```

If you keep a local clone:
```powershell
Move-Item "D:\Work\pulse\pulse-releases" "D:\Work\unispond\unispond-releases"
git -C "D:\Work\unispond\unispond-releases" remote set-url origin https://github.com/shelvelabs/unispond-releases.git
```

---

## 2. Exact Asset & Documentation Changes

### `README.md` Updates
| Current (`pulse-releases`) | Target (`unispond-releases`) |
| :--- | :--- |
| `# Pulse Official Desktop Releases` | `# Unispond Official Desktop Releases` |
| `Pulse by ShelveLabs` | `Unispond by ShelveLabs` |
| `pulse-windows`, `pulse-mac`, `pulse-linux`, `pulse-web` | `unispond-windows`, `unispond-mac`, `unispond-linux`, `unispond-web` |
| `shelvelabs/pulse-releases` | `shelvelabs/unispond-releases` |
| `Pulse-Windows-x64-setup.exe` | `Unispond-Windows-x64-setup.exe` |
| `Pulse-macOS-aarch64.dmg` | `Unispond-macOS-aarch64.dmg` |
| `Pulse-Linux-x64.AppImage` | `Unispond-Linux-x64.AppImage` |
| `Pulse-Linux-x64.deb` | `Unispond-Linux-x64.deb` |

### Target `releases/latest/download/` Asset URLs
| Platform | Filename | Direct Download URL |
| :--- | :--- | :--- |
| **Windows (x64)** | `Unispond-Windows-x64-setup.exe` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-Windows-x64-setup.exe` |
| **macOS (Apple Silicon)** | `Unispond-macOS-aarch64.dmg` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-macOS-aarch64.dmg` |
| **Linux (x64 AppImage)** | `Unispond-Linux-x64.AppImage` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-Linux-x64.AppImage` |
| **Linux (x64 Debian/Ubuntu)** | `Unispond-Linux-x64.deb` | `https://github.com/shelvelabs/unispond-releases/releases/latest/download/Unispond-Linux-x64.deb` |

---

## 3. Cross-Repo Dependencies & Secrets Check

1. **Desktop `release.yml` workflows** (`unispond-windows`, `unispond-mac`, `unispond-linux`):
   - Update `gh release view ... -R shelvelabs/pulse-releases` and `gh release upload ... -R shelvelabs/pulse-releases` → **`-R shelvelabs/unispond-releases`**.
   - Update release titles/notes (`"Pulse $tag"` → `"Unispond $tag"`).
   - Update staged asset filenames (`Pulse-*` → `Unispond-*`).
2. **`RELEASES_TOKEN` GitHub Secret:**
   - If using a fine-grained PAT scoped by repository selection, verify it still grants **Contents: Read and write** on `shelvelabs/unispond-releases` after the rename (classic repo-scoped PATs continue working automatically).
3. **`unispond-web` (`src/data/siteContent.ts`):**
   - Update `RELEASE_DOWNLOAD_BASE` to `https://github.com/shelvelabs/unispond-releases/releases/latest/download` and update each platform's `href` / `fileName` / `altHref` / `altFileName` to `Unispond-*`.
4. **Release Cutover Tag (e.g., `v0.3.0`):**
   - Trigger `Release` on `unispond-windows`, `unispond-mac`, and `unispond-linux` (or build & upload via `gh release create v0.3.0 ... -R shelvelabs/unispond-releases`) **before** deploying `unispond-web` pointing to `Unispond-*`.
   - *(Future Option B)*: When migrating downloads to Cloudflare R2 later, host under **`downloads.unispond.com`**.

---

## 4. Verification

```powershell
# Verify public release assets after publishing the Unispond tag
gh release view --repo shelvelabs/unispond-releases --json tagName,assets --jq '{tag: .tagName, assets: [.assets[].name]}'
```
Confirm all four `Unispond-*` installer URLs return HTTP `200`/`302` without authentication.
