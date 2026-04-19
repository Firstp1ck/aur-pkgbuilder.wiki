# First Launch

Back: [[Home]] · Related: [[Getting Started]], [[Daily Workflow]]

## Onboarding overview

On first run the app opens **Onboarding**. There are two separate concepts:

| Identity | Role | Where it is set |
|----------|------|-----------------|
| **AUR username (login)** | Identifier for the public AUR RPC; lists packages you maintain or co-maintain. No password. | Onboarding (and **Import from AUR account…** on Home). |
| **SSH verification** | Proves you can push as that user. | Connection screen + SSH setup sub-flow. |

## Typical flow

1. Enter your **aur.archlinux.org** username and **Fetch** the package list.
2. Tick packages to administer and **Import & continue to SSH** (or **Skip setup** — see below).
3. On **SSH setup**, use **Run setup** for the one-click path: `~/.ssh/aur` (created if missing — existing private keys are never overwritten), `Host aur.archlinux.org` in `~/.ssh/config`, and host keys in `known_hosts`.
4. **Finish onboarding** to return to Home.
5. On **AUR connection**, run **Test SSH connection** — until this succeeds in the session, **Publish** stays gated (sync, version, validate, and build still work).

## Skip setup

**Skip setup** on onboarding leaves the registry empty and SSH unfinished. The app remains usable for local PKGBUILD work; **Publish** shows an “SSH is not verified” banner until you complete SSH setup and the probe.

## Returning to onboarding

Use **Import from AUR account…** on the Home screen to fetch and import more packages from your account.

## Screenshots

See the [README — First launch (onboarding)](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#first-launch-onboarding) for labeled screenshots.
