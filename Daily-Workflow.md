# Daily Workflow

Back: [[Home]] · Related: [[First Launch]], [[Configuration]], [[Troubleshooting]]

This page walks through the main wizard after onboarding. Step numbers match the [README — Usage](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#usage) section so you can cross-check screenshots there.

Each screen documents what external commands it runs; long output streams into a shared **log** view with toasts for one-shot outcomes.

## 0. Onboarding (first launch or **Import from AUR account…**)

Not strictly “daily,” but it is step **0** in the README narrative: username → import picks → SSH setup (**Run setup** / per-step buttons) → **Finish onboarding**. **Skip setup** is always allowed; **Publish** stays gated until SSH is verified later.

## 1. Home

**Search**, **Sort**, and **Filter** (including hiding rows that failed the last AUR-account RPC check). Package cards support **favorite**; favorites group at the top. Per-card **edit** (pencil) and **remove** (trash).

**Action row**

| Control | Purpose |
|---------|---------|
| **Add package…** | Manual registry entry: AUR pkgname, raw PKGBUILD URL, package **kind** (binary / git / other). |
| **Register new AUR package** | Wizard for a **new** pkgbase on the AUR — see [[Register New Package]]. |
| **Manage packages…** | Administration: lifecycle shortcuts (some **preview**), **Check upstream**, **AUR SSH commands**, and **interface language** (en / de). |
| **Import from AUR account…** | Re-opens onboarding to merge more packages from the RPC. |
| **Remove mismatched…** | Bulk-removes registry entries not returned as maintainer/co-maintainer for the saved AUR username on the last Connection-tab check. **Destructive** — confirms first. |

After you save your AUR username on the Connection tab, packages that fail the maintainer RPC check can appear **highlighted** in the list so you know what **Remove mismatched…** would target.

## 2. AUR connection — verify environment and SSH

- **Preflight:** probes `makepkg`, `git`, `ssh`, and `updpkgsums` on `PATH` with `pacman -S --needed …` hints when something is missing.
- **Working directory** — type a path or **Browse…**; this anchors default package trees and `<work_dir>/aur/<pkg_id>/` clone dirs.
- **SSH private key** — override path if your AUR key is not the default.
- **Test SSH connection** — non-interactive `ssh -T` style probe against `aur@aur.archlinux.org`. **Only Publish (and register push) are gated** on success in this session; you can still use Sync → Version → Validate → Build while the probe fails or is stale.
- **Set up SSH…** — sub-page with **One-click setup** (key + `~/.ssh/config` `Host aur.archlinux.org` + `known_hosts`), or individual actions: ensure key, `ssh-add`, copy public key, open AUR account page, update `known_hosts`, etc. Safe to repeat: **private keys are not overwritten.**

**Continue** through the rest of the wizard is always available regardless of probe state.

## 3. Sync PKGBUILD

Shows the configured upstream URL and the **resolved directory** (package id under the work dir, optional **relative** `sync_subdir`, or optional **absolute** `destination_dir`). **Save** registry changes, then download the upstream `PKGBUILD` into that folder. All later steps read from the same resolved path.

## 4. Version and checksums

- **Kind-specific guidance** (binary vs git vs “other”) at the top of the step.
- **Quick fields** plus full-file **PKGBUILD** editor; **Save** / **Reload** / **Apply quick fields** as appropriate.
- Optional **diff** against the last saved in-app copy.
- **Stale** hint when the tree has not been synced or reloaded from disk recently (helps catch “I edited on disk but the editor is old”).
- **Run updpkgsums** — streams `updpkgsums` output; for git packages with empty `source=` this is often a no-op but harmless.

## 5. Validate

Three tiers; shared log pane and per-row **Run** where applicable.

| Tier | Commands | Notes |
|------|-----------|--------|
| **Required** | `bash -n PKGBUILD`, `makepkg --printsrcinfo`, `makepkg --verifysource` | Failures toast; navigation is **not** hard-blocked — you can proceed, but you get a warning. |
| **Optional lints** | `shellcheck -s bash -S warning PKGBUILD`, `namcap PKGBUILD` | Missing tools → **skipped** + install hint, not a hard failure. |
| **Extended** | `makepkg -f --noconfirm` then `namcap -i` on the produced `.pkg.tar.*` | Exercises fakeroot-backed `package()`; can take minutes. Separate **Run extended checks** button. |

Use **Run all checks** for the fast stack, **Run extended checks** for fakeroot, or per-row **Run** for targeted re-runs.

## 6. Build

Runs `makepkg -f` in the package directory with optional **`--nobuild`** and **`--clean`** toggles. Streams stdout/stderr. **Refuses to run as root** (matches `makepkg` policy). If the working directory is unset, you get a clear toast pointing back to Connection.

## 7. Publish

- Clones or reuses `ssh://aur@aur.archlinux.org/<pkg_id>.git` under `<work_dir>/aur/<pkg_id>/`.
- Regenerates `.SRCINFO`, copies the working PKGBUILD into the clone, shows **`git diff`**.
- **Commit and push** with an editable message.

**Gating:** Without a successful **Test SSH connection** this session, **Prepare** and **Commit and push** stay **disabled**, but you can still edit files and regenerate `.SRCINFO` locally. The page links straight to **Set up SSH…** from the banner.

**Commit message template**

- Field is pre-filled from `default_commit_message` in `config.jsonc` (supports `{pkg}` placeholder). Built-in fallback: `{pkg}: update`.
- **Save as default** persists the current field text as the template; if you typed the current package id literally, it is de-substituted back to `{pkg}` so the template works on other packages.
- **Reset to default** re-loads the saved template and re-renders it for the current package.

## Manage packages (from Home)

**Register new AUR package** lives on **Home**, not here.

Collapsible sections typically include:

- **Lifecycle** — **Import from existing AUR repo** *(preview)*, **Check all packages for upstream updates** *(preview)* — “coming soon” toasts.
- **AUR SSH commands** — pushes the curated SSH command page (see below).
- **Per-row menu** — open full wizard for that package, **open working directory** (`xdg-open`), **Check upstream** (live fetch + diff vs disk), archive / disown *(preview)*.

## AUR SSH commands (from Manage packages)

Curated rows for commands `aur@aur.archlinux.org` accepts. One **package name** field and one **extra arguments** field are shared across groups; each row has **Run**. Output streams to the log. **Destructive** maintenance commands are visually tagged.

| Group | Commands |
|-------|-----------|
| Account | `help`, `list-repos` (read-only; package field ignored). |
| Voting & notifications | `vote`, `unvote`, `flag`, `unflag`, `notify`, `unnotify`. |
| Maintenance (destructive) | `adopt`, `disown`, `setup-repo`. |
| Package metadata | `set-comaintainers`, `set-keywords`. |

The SSH key from the Connection screen is used automatically.

For edge cases and exact button labels, keep the [README — Usage](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#usage) open beside this page.
