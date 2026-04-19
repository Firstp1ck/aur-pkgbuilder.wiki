# First Launch

Back: [[Home]] · Related: [[Getting Started]], [[Daily Workflow]]

## Onboarding overview

On first run the app opens **Onboarding**. There are two separate concepts:

| Identity | Role | Where it is set |
|----------|------|-----------------|
| **AUR username (login)** | Identifier for the public AUR RPC; lists packages you maintain or co-maintain. No password. | Onboarding (and **Import from AUR account…** on Home). |
| **SSH verification** | Proves you can push as that user. | **AUR connection** tab + **Set up SSH…** sub-flow. |

## Typical flow

1. Enter your **aur.archlinux.org** username and press **Fetch**. The app calls the public AUR RPC and shows every package where you are **maintainer** or **co-maintainer**, with **role badges** and **out-of-date** flags when the RPC reports them.
2. Tick the packages you want in the local registry and press **Import & continue to SSH** (or **Skip setup** — see below). Imported rows get a default **PKGBUILD URL** pointing at the AUR cgit **plain** view for that package so Sync has a sensible upstream to start from.
3. On **SSH setup**, use **Run setup** for the one-click path: ensure `~/.ssh/aur` exists (ed25519 — **existing private keys are never overwritten**), append a `Host aur.archlinux.org` block to `~/.ssh/config`, and merge server host keys into `known_hosts`. When new keys are added, the app surfaces a **SHA256 fingerprint** toast so you can compare against the AUR wiki before trusting.
4. **Finish onboarding** returns to **Home**.
5. Open the **AUR connection** tab, set **working directory** and **SSH key** if needed, then run **Test SSH connection**. Until this probe **succeeds in the current session**, **Publish** (and the register wizard’s git push) stay behind an **SSH is not verified** banner — **Sync**, **Version**, **Validate**, and **Build** still work.

## Skip setup

**Skip setup** on onboarding leaves the registry empty and SSH unfinished. The app remains usable for local PKGBUILD editing and builds; **Publish** keeps its banner until you complete SSH setup and the probe succeeds.

## Returning to onboarding

Use **Import from AUR account…** on the Home screen to fetch and import **additional** packages from your account without wiping existing registry entries you already curated.

## Interface language

If the UI is not in the language you expect, see [[Configuration]] — section **Interface language (`locale`)** — for environment variables, `config.jsonc`, and the **Manage packages…** language row.

## Screenshots

See the [README — First launch (onboarding)](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#first-launch-onboarding) for labeled screenshots.
