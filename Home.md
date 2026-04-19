# aur-pkgbuilder wiki

Welcome to the wiki for **[aur-pkgbuilder](https://github.com/Firstp1ck/aur-pkgbuilder)** — a GTK4 / libadwaita desktop app that guides AUR maintainers through syncing a PKGBUILD, running checks, building with `makepkg`, and publishing to the AUR Git remote.

## What this wiki is for

- **Structured guides** — onboarding, daily release flow, configuration, and fixes for common problems.
- **Repository** — source code, issue tracker, and full feature list live on [GitHub](https://github.com/Firstp1ck/aur-pkgbuilder). The [README](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md) includes screenshots and a detailed table of contents.

## Quick links

| Topic | Page |
|--------|------|
| Install and dependencies | [[Getting Started]] |
| First launch, AUR username, SSH | [[First Launch]] |
| Home → Sync → Version → Validate → Build → Publish | [[Daily Workflow]] |
| New pkgbase on the AUR | [[Register New Package]] |
| `config.jsonc` and `packages.jsonc` | [[Configuration]] |
| SSH, makepkg, push issues | [[Troubleshooting]] |
| Contributing and development | [[Contributing]] |

## Two identities the app uses

1. **Login (AUR username)** — Used for the read-only AUR RPC to list packages you maintain or co-maintain. No password.
2. **Verification (SSH)** — Proves you can push as that user. **Publish** and the register wizard’s push steps require a successful SSH probe in the session.

## Community

- **Bugs and ideas** — [Issues](https://github.com/Firstp1ck/aur-pkgbuilder/issues)
- **Code** — [Repository](https://github.com/Firstp1ck/aur-pkgbuilder)

Use the **sidebar** (on GitHub: “Pages” box or repo **Wiki** tab) to move between wiki pages.
