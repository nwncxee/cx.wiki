# Mod & Asset Manager

NWNCX:EE (CX) replaces the stock Steam Workshop loader with a multi-source **Mod & Asset Manager**. It discovers Steam Workshop subscriptions, mod folders, `.hak`/`.erf` packages, `development/` assets, and linked external folders or git repositories; lets you organize them in a visual load-order manager (`/mods`); detects overlaps and dependency issues; and hot-reloads changed assets live while testing.

> **Using shaders with Alloy?** If you only want the live hot-reload rules for shaders, see [Custom Shaders](Custom-Shaders) alongside [Developer Live Hot-Reload](#developer-live-hot-reload) below.

## Alloy vs Vanilla: What Works Where

The Mod & Asset Manager works in **both** renderers whenever **Enable CX Mod & Asset Manager** (`workshop.enabled = 1`) is on, except that live mid-module visual swapping of already-loaded 3D assets requires **Alloy**:

| Capability | With Alloy (`alloy.enabled = 1`) | With Vanilla (`alloy.enabled = 0`) |
| --- | --- | --- |
| Discovery & mounting (Workshop, `override/`, `mods/`, `development/`, linked folders, `.hak`/`.erf`) | Supported | Supported |
| Linux case-insensitive filename matching & misplaced subfolder repair | Supported | Supported |
| `/mods` manager UI, profiles (`cx-mods.cfg`), separators, `cx-mod.toml`, overlap/dep checks, toasts | Supported | Supported |
| Override & Development priority tiers (`11M`/`12M` and `70M`/`71M+`) | Supported | Supported |
| Remounting active packages at the main menu & reloading `.2da` / fonts | Supported | Supported |
| **Live in-module visual hot-reload** (textures, `.mtr`, `.mdl`/`.wok`/tilesets, grass, lightmaps, `.shd`/`.glsl`) | **Supported (live in-module)** | Applies on next area/module load or restart |
| **Shader overrides (`.shd`)** | Alloy `cx_*.shd` & `.mtr` `customShaderVS`/`FS` only; vanilla pipeline `.shd` overrides are ignored | Vanilla `.shd` overrides mount normally |

**Why Alloy ignores vanilla `.shd` mods:** Alloy runs its own Vulkan rendering pipeline instead of NWN:EE's stock OpenGL shaders, so stock-client shader overrides (for example from Workshop shader packs) cannot run against it. CX flags packages containing vanilla `.shd` files in the `/mods` inspector so you can tell immediately why one has no effect under Alloy. Custom `.mtr` material shaders (`customShaderVS` / `customShaderFS`) and Alloy stage overrides (`cx_*.shd`) are fully supported and hot-reload live — see [Custom Shaders](Custom-Shaders).

## Opening & Commands

- Click the **`❖`** icon beside the settings gear (`⚙`) at the main menu or while the in-game Options panel is open (hover badge shows when changes are queued).
- Or type `/mods` in chat. `/mods` is **exempt** from `general.commands`, so it works even on servers where normal CX chat commands are turned off.

### Chat Subcommands

| Command | What it does |
| --- | --- |
| `/mods` | Opens the Mod & Asset Manager window. |
| `/mods dev` / `/mods dev on` / `/mods dev off` | Toggles or explicitly mutes/restores all **Development** tier packages without changing their order. |
| `/mods reload` (or `/mods dev reload`) | Triggers an immediate rescan and live hot-reload of active Dev assets. |
| `/mods refresh` | Rescans all sources and queues an engine search-path refresh. |
| `/mods profile <name>` | Switches active mod profile by name. |
| `/mods status` | Prints mounted root/tier counts, overlaps, and scan timing to chat. |

### Window Tabs

1. **Mod Manager** — Active/Inactive dual lists (switchable between **Override** and **Dev** tiers), drag-and-drop reordering, source filter pills (`All`, `WS`, `OVR`, `MOD`, `DEV`, `HAK`, `LNK`), text search (name, UID, git branch, tag), collapsible colored **separators**, profile switcher + clipboard export/import (`CXMODS1;...`), **Auto-Sort**, and right-hand inspector (metadata, warnings, overlap jumper, **Create `cx-mod.toml`**).
2. **All Overlaps** — Cross-package file collision list filtered by `All`, `Override`, `Dev`, or `2DA Only`, showing which package wins and jumping straight to it on click.
3. **Dev & Hot-Reload** — Toggle **Watchdog** (`workshop.dev_watch`), mute all Dev packages (`All Dev: ON/OFF`), switch Dev priority vs `development/` root, trigger **Reload Dev Now**, link/unlink external mod or git folders, and view the live hot-reload event feed.
4. **Status & Paths** — Discovered Workshop roots, config path (`cx-mods.cfg`), priority band summary, and copyable status report.
5. **Settings** — Dedicated settings tab for all `workshop.*` knobs (plus a **Test Toast** button).

## Sources, Tiers & Priority Bands

Within each active list, **top wins** (row #1 overrides row #2, and so on):

- **Override Tier** (`Mods` / `Steam Workshop` / `override/` subfolders / `.hak` & `.erf` in `override/` or `mods/`):
  - **`workshop.priority = 0` (`Below local override`, default):** mounts in the **`11,000,000` band**. Loose files placed directly inside local `override/` win over managed packages, matching "local `override/` overrides Workshop mods".
  - **`workshop.priority = 1` (`Above local override (stock)`):** mounts in the **`12,000,000` band** alongside stock priority ordering, letting enabled Override packages beat loose files directly in `override/`.
  - On multiplayer servers using NWSync or custom server HAKs, server content continues to win over Override tier.
- **Development Tier** (`development/` subfolders, `.hak` & `.erf` in `development/`, and folders linked under **Dev**):
  - **`workshop.dev_priority = 0` (`Below development/ root`, default):** mounts in the **`70,000,000` band**, immediately below loose files directly in `development/`.
  - **`workshop.dev_priority = 1` (`Above development/ root`):** mounts in the **`71,000,001` band**, above loose files directly in `development/`.
  - Both Dev bands outrank all Override packages **and** server NWSync/HAKs so you can iterate on local visual assets in any module or server.

### Cross-Platform Discovery & Case Normalization

CX discovers sources automatically at startup and on refresh:

- **Steam Workshop (`704450`):**
  - **Linux:** native `~/.local/share/Steam` / `~/.steam`, Steam Deck paths, Flatpak (`~/.var/app/com.valvesoftware.Steam/...`), Snap (`~/snap/steam/...`), Nix/XDG variants, `libraryfolders.vdf` across extra drives, and `appworkshop_704450.acf`.
  - **Windows:** `HKCU`/`HKLM` Steam registry keys, common Steam install directories, and `libraryfolders.vdf`.
  - You can also set **Custom Steam Workshop Folder** (`workshop.path`) to a Steam root, `steamapps`, or `workshop/content/704450` folder.
- **Local & External Sources:** subfolders and `.hak`/`.erf` archives inside `<UserDir>/override/`, `<UserDir>/mods/`, and `<UserDir>/development/`, plus any linked external paths.
- **Case & Misplaced Folder Fixes:** Linux filesystems are case-sensitive while NWN expects lowercase `resref.ext` names directly in an alias root (or an `override/` subfolder). CX indexes filenames case-insensitively (`uppercase_repaired`) and normalizes nested or misplaced roots (`nested_repaired`, `misplaced_root_files`) virtually via engine hooks without modifying mod files on disk.
- **Steam Metadata (`workshop.metadata`):** fetches missing Workshop titles and descriptions in batches via the Steam Web API in the background and caches them in `cx-mods.cfg`.

## Developer Live Hot-Reload

To iterate on shaders, materials, textures, or models without closing NWN:

1. Put your work in a subfolder under `<UserDir>/development/`, or keep your git repo anywhere on disk and link it under **Dev & Hot-Reload -> Link Folder** with **Tier: Dev**.
   - Folders containing `.git` show their active branch (or short commit SHA) on a badge and in search, while `.git/` itself is never mounted or watched.
2. Either enable **Watch Dev Folders for Live Reload** (`workshop.dev_watch = 1` — **off by default** so non-developers pay zero background filesystem-watch cost) or press **Reload Dev Now** / type `/mods reload` when you save.
   - Watching uses OS-native backends (`inotify` on Linux, `ReadDirectoryChangesW` on Windows) with automatic fallback diffing.
3. Under **Alloy**, edits apply live inside a loaded module without returning to the main menu, with non-blocking bottom-right HUD toast notifications (`workshop.dev_reload_toast = 1`):

| Edited file type | Live behavior under Alloy (`alloy.enabled = 1`) | Notes |
| --- | --- | --- |
| `.dds`, `.tga`, `.plt`, `.txi`, `.bmp` | `TexRegistry` & engine texture resets flush immediately; rebuilds grass (`GrassField`) and env probes (`EnvProbe`). | Texture replaces on the next frame/upload budget. |
| `.mtr` | Invalidates cached material state, resets referenced textures, and upgrades/swaps live models whose `renderhint` (`2` or `3`) newly requires tangents. | Preserves existing runtime material parameters where applicable. |
| `.shd`, `.glsl` | Recompiles affected content shaders (`customShaderVS`/`customShaderFS`) and Alloy stage overrides (`cx_*.shd`) live. | On a compile error, Alloy keeps the last working pipeline running and raises a red error toast pointing to `cx.log`. |
| `.mdl`, `.wok`, `.pwk`, `.dwk` | Rebuilds live tiles (tileset geometry + `.wok` walkmesh), static placeables, world objects, body parts, weapons/riders, and GUI dolls; updates grass, caster shadows, env probes, and lightmap keys. | No area reload or main-menu trip needed. |
| `.ttf`, `.otf`, `.fnt` | Triggers font atlas content refresh (`TextAtlas`). | — |
| `.2da` | Reloads 2DA rules live when at the **main menu**. In-module edits show a warning toast reminding you that `.2da` changes take effect on next module load. | — |
| `.hak`, `.erf` | Remounts the archive in Rust and triggers full live visual invalidation (`2DA`/`TLK` on next module load). | — |

Toggling an Override or Dev package on/off or reordering packages also computes the exact mounted resource diff (including tileset models/textures) and applies visual updates live under Alloy on **Apply & Refresh**. Note that `ShaderResource` reads modified loose `.shd` files straight from disk so `CExoResMan` RAM caches never serve stale shader text after an edit.

## Package Manifests (`cx-mod.toml` & `manifest.json`)

Packages do not require a manifest, but dropping a `cx-mod.toml` (or clicking **Create `cx-mod.toml`** in the inspector) gives your mod a clean display title, version, dependency rules, auto-sort hints, and ignore patterns. `manifest.json` is also supported.

```toml
# CX Mod & Asset Manager manifest
# Load-order note: CX uses top-wins priority. `load_after = ["other"]` places this mod ABOVE "other".
id = "my_hd_pack"
name = "My HD Environment Pack"
version = "1.2.0"
author = "AuthorName"
description = "High-resolution textures, materials, and custom Alloy shaders."
tags = ["textures", "tilesets", "alloy"]
# priority = 0
# requires = ["base_pack"]
# load_after = ["base_pack"]
# load_before = ["patch_pack"]
# incompatible = ["conflicting_pack"]
# ignore = ["*.psd", "docs/*"]
```

- **Supported keys:** `id`, `name` / `title`, `version`, `author`, `description`, `tags` (array or comma-separated string), `priority` (integer tie-breaker used by **Auto-Sort**), `requires` / `dependencies`, `load_after` / `loadAfter`, `load_before` / `loadBefore`, `incompatible` / `conflicts`, and `ignore`.
- **Top-wins ordering note:** Because CX resolves active packages top-to-bottom (`#1` wins conflicts over `#2`), `load_after = ["base_pack"]` puts your package **above** `"base_pack"` in the active list so your files win over `"base_pack"`.
- **Always ignored automatically:** `.git`, dotfiles/dotdirs, `node_modules`, `__MACOSX`, `__pycache__`, `cx-mod.toml`, `manifest.json`, and editor backup/swap files (`*~`, `#*#`, `.swp`, `.swo`, `.tmp`, `.bak`, `.orig`, `.part`).

## Profiles & Settings

- Active packages, load order, separators (title, color, collapsed state), custom package titles, linked folders, Steam metadata cache, and named profiles persist in **`cx-mods.cfg`** next to `cx.cfg` (legacy `cx-workshop.cfg` files are migrated automatically).
- All `workshop.*` knobs are hidden from the general `/settings` panel (`OwnSurface = true`) and live in **`/mods` -> Settings** (or `cx.cfg`):

| Key | Label | Default | Effect | Description |
| --- | --- | --- | --- | --- |
| `workshop.enabled` | Enable CX Mod & Asset Manager | `1` (on) | Restart | Enables Rust multi-source mounting, `/mods`, and live hot-reload. Off, stock engine mounting runs. |
| `workshop.priority` | Override Tier Precedence | `0` (`Below local override`) | Live | `0`: local `override/` root beats Override packages (`11M` band). `1`: Override packages beat `override/` root (`12M` band). |
| `workshop.dev_priority` | Development Tier Precedence | `0` (`Below development/ root`) | Live | `0`: loose `development/` root beats Dev packages (`70M` band). `1`: Dev packages beat `development/` (`71M+` band). |
| `workshop.recursive` | Scan Nested Asset Subfolders | `1` (on) | Live | Recursively indexes nested asset subfolders while ignoring `.git`, `node_modules`, and swap files. |
| `workshop.dev_watch` | Watch Dev Folders for Live Reload | `0` (off) | Live | Watches active Dev folders and linked Dev repos for automatic live asset reloads. |
| `workshop.dev_reload_toast` | Show HUD Toasts | `1` (on) | Live | Displays bottom-right HUD toast notifications for live reloads, shader compile errors, and mod actions. |
| `workshop.metadata` | Fetch Steam Workshop Names | `1` (on) | Live | Queries Steam Workshop Web API for titles/descriptions not yet cached in `cx-mods.cfg`. |
| `workshop.path` | Custom Steam Workshop Folder | `""` | Restart | Optional path to a Steam root, `steamapps`, or `workshop/content/704450` folder. |
