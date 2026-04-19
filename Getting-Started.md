# Getting Started

Back: [[Home]]

## Supported environment

- **OS:** Arch Linux and Arch-based distributions. The [README — Supported Platforms](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#supported-platforms) table lists badges for common derivatives.
- **Desktop:** GTK **4** and libadwaita **1.6+** (match your distro’s `gtk4` / `libadwaita` packages).
- **Session:** Wayland or X11.
- **UI language:** English (`en-US`) and German (`de-DE`). If you do not set `locale` in `config.jsonc`, the app follows `LC_MESSAGES` / `LANG` like other GTK apps. You can also switch language from **Manage packages…** (see [[Configuration]], Interface language).

## Runtime dependencies

Install these so the app can drive a real release:

```bash
sudo pacman -S --needed \
    gtk4 libadwaita \
    base-devel git openssh pacman-contrib xdg-utils
```

**Why these matter**

| Tool / library | Role in the app |
|----------------|-----------------|
| `gtk4`, `libadwaita` | UI toolkit. |
| `base-devel` | Meta-group for `makepkg`, compilers, and packaging helpers. |
| `git` | AUR publish flow clones/commits/pushes. |
| `openssh` | `ssh`, `ssh-keygen`, `ssh-keyscan` for AUR Git and probes. |
| `pacman-contrib` | Provides `updpkgsums` on the Version step. |
| `xdg-utils` | `xdg-open` for “open folder” / browser shortcuts. |

Optional (Validate step; missing tools show as *skipped* with an install hint):

```bash
sudo pacman -S --needed namcap shellcheck
```

The **Connection** screen also surfaces a **Recommended environment** hint (for example `base-devel` and optional `devtools`) and shortcuts to common packaging config paths — useful when something is missing but not strictly required for the wizard.

## Install options

| Method | Notes |
|--------|--------|
| **AUR helper** | `paru -S aur-pkgbuilder-bin` or `yay -S aur-pkgbuilder-bin` — **prebuilt** x86_64 / aarch64 from GitHub release assets once the AUR package exists. No local Rust toolchain. Until the package is published on the AUR, use Cargo or from-source below. |
| **Cargo** | `cargo install --git https://github.com/Firstp1ck/aur-pkgbuilder --locked` — binary in `~/.cargo/bin`. Tracks the default branch; pin a tag in your workflow if you need a fixed revision. |
| **From source** | Clone the repo and `cargo run --release` (see README). Best for contributors. |

Cargo / from-source also need:

```bash
sudo pacman -S --needed rustup pkgconf
rustup default stable
```

`gtk4` and `libadwaita` from the runtime list double as build-time headers via `pkg-config`; you do not need a separate `-devel` split on Arch.

## After install

1. [[First Launch]] — username, import packages, SSH setup, **Test SSH connection**.
2. [[Daily Workflow]] — normal release path for existing AUR packages.
3. [[Register New Package]] — only when the AUR Git repo for the pkgbase does **not** exist yet.
