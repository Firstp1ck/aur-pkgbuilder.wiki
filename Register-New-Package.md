# Register New Package

Back: [[Home]] · Related: [[First Launch]], [[Daily Workflow]]

**Register new AUR package** on **Home** is the path when the **AUR Git repository for the pkgbase does not exist yet**. It walks you through naming, folder choice, optional remote **`PKGBUILD` probe**, starter or custom **`PKGBUILD`**, validation, **Prepare** (clone / tree layout), then the initial **`git push`** that creates the repo on the AUR.

For packages that **already** have an AUR repo, use the normal **Publish** flow from Sync → … → Publish instead.

## Requirements

- **Verified SSH** in the current session — same **Test SSH connection** gate as **Publish**.
- Your account must be allowed to create a new pkgbase (AUR policy still applies; the app does not bypass AUR rules).

## What the wizard checks (bootstrap)

Before you invest effort in a broken name, the flow validates:

- **Pkgbase naming** — legal AUR pkgbase rules and clear errors when the name is invalid.
- **Pkgbase vs split `pkgname`** — short explanation when a split package might confuse first-time authors.
- **Collision probing** — checks the AUR and official repos so you do not pick a name that already exists or conflicts in a way the AUR will reject.

A **remote `PKGBUILD` probe** can fetch what would be at the AUR side so the wizard does not blindly overwrite an existing tree if something already appeared upstream.

## Typical stages (conceptual)

1. **Define** pkgbase and where files live (new folder vs existing tree on disk).
2. **PKGBUILD** — start from a minimal template or edit an existing file; iterate in the in-app editor as needed.
3. **Validate** — same tiers as the main wizard (required checks, optional lints, optional extended fakeroot) so the first push is not obviously broken.
4. **Prepare** — sets up the local git layout expected for the first push (details depend on whether the remote is empty or already has history — the wizard handles the common cases with confirmation when something risky is detected).
5. **Push** — initial upload to `ssh://aur@aur.archlinux.org/<pkgbase>.git` once SSH is verified.

If any step fails, read the **log** pane and the **toast** — they quote command output where safe (never private keys).

## Screenshots

[README — Register new AUR package](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#register-new-aur-package).

## After the repo exists

Switch to the standard **Daily Workflow** for future releases: Sync → Version → Validate → Build → **Publish**.
