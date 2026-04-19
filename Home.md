# aur-pkgbuilder wiki

Welcome to the wiki for **[aur-pkgbuilder](https://github.com/Firstp1ck/aur-pkgbuilder)** — a GTK4 / libadwaita desktop app that guides AUR maintainers through syncing a PKGBUILD, running checks, building with `makepkg`, and publishing to the AUR Git remote.

The app keeps two ideas separate: your **AUR username** (read-only RPC, no password) and **SSH** (proof you can push). **Publish** and the **Register new AUR package** wizard’s remote steps require a successful **Test SSH connection** in the current session.

## What this wiki is for

- **Structured guides** — install, first launch, daily release flow, register a new pkgbase, configuration, and troubleshooting.
- **Repository** — source, issues, screenshots, and the feature table live in the [README](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md). Treat the README as the short, screenshot-heavy overview; this wiki is the long-form companion (same facts, more narrative).

## Supported environment (summary)

| Area | Notes |
|------|--------|
| **Distributions** | Arch Linux and common Arch derivatives (EndeavourOS, CachyOS, Manjaro, Artix, etc.). |
| **Desktop** | GTK4 + libadwaita; GNOME and KDE Plasma are typical; Wayland or X11. |
| **Languages** | **English** and **German** UI strings (YAML bundles). Resolution order: optional `locale` in `config.jsonc`, then `LC_MESSAGES` / `LANG`, then optional `default_locale` in shipped `i18n.yml`. Details: [[Configuration]] (Interface language). |
| **CPU** | Prebuilt binaries target **x86_64** and **aarch64** (when `aur-pkgbuilder-bin` is published). |

## Quick links

| Topic | Page |
|--------|------|
| Install and dependencies | [[Getting Started]] |
| First launch, AUR username, SSH | [[First Launch]] |
| Home → Sync → Version → Validate → Build → Publish | [[Daily Workflow]] |
| New pkgbase on the AUR | [[Register New Package]] |
| `config.jsonc`, `packages.jsonc`, locale | [[Configuration]] |
| SSH, makepkg, push, registry issues | [[Troubleshooting]] |
| Contributing, tests, translations | [[Contributing]] |

## First release (v0.1.0)

The **v0.1.0** tag is the first stable-ish release line: end-to-end wizard, JSONC config/registry, SSH setup with host-key fingerprint surfacing, optional extended fakeroot validation, **Register new AUR package** from Home, and internationalized UI. Maintainer-facing release notes: [`Release-docs/RELEASE_v0.1.0.md`](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/Release-docs/RELEASE_v0.1.0.md) in the repo.

## Two identities the app uses

1. **Login (AUR username)** — Used for the public AUR RPC to list packages you maintain or co-maintain. No password.
2. **Verification (SSH)** — Proves you can push as that user. **Publish** and the register wizard’s push steps require a successful SSH probe in the session.

## Community

- **Bugs and ideas** — [Issues](https://github.com/Firstp1ck/aur-pkgbuilder/issues)
- **Code** — [Repository](https://github.com/Firstp1ck/aur-pkgbuilder)

Use the **sidebar** (on GitHub: “Pages” box or repo **Wiki** tab) to move between wiki pages.
