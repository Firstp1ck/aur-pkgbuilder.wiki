# Getting Started

Back: [[Home]]

## Supported environment

- **OS:** Arch Linux and Arch-based distributions (see README on the repo for a full matrix).
- **Desktop:** GNOME-style stack (GTK4 + libadwaita); Wayland or X11.

## Runtime dependencies

Install these so the app can drive a real release:

```bash
sudo pacman -S --needed \
    gtk4 libadwaita \
    base-devel git openssh pacman-contrib xdg-utils
```

Optional (Validate step; missing tools show as *skipped* with an install hint):

```bash
sudo pacman -S --needed namcap shellcheck
```

## Install options

| Method | Notes |
|--------|--------|
| **AUR helper** | `paru -S aur-pkgbuilder-bin` or `yay -S aur-pkgbuilder-bin` when the package is published — prebuilt binaries. |
| **Cargo** | `cargo install --git https://github.com/Firstp1ck/aur-pkgbuilder --locked` — binary in `~/.cargo/bin`. |
| **From source** | Clone the repo and `cargo run --release`. |

Cargo / from-source also need:

```bash
sudo pacman -S --needed rustup pkgconf
rustup default stable
```

## Next steps

- [[First Launch]] — username, import packages, SSH setup.
- [[Daily Workflow]] — after onboarding, the normal release path.
