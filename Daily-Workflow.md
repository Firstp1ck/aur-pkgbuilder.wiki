# Daily Workflow

Back: [[Home]] · Related: [[First Launch]], [[Configuration]], [[Troubleshooting]]

This page summarizes the main wizard screens after onboarding. Each screen documents what it will run.

## 0. Connection (verify environment and SSH)

- Preflight: `makepkg`, `git`, `ssh`, `updpkgsums` with install hints if missing.
- Working directory and SSH key selection.
- **Test SSH connection** — required for **Publish** in this session; other steps are not blocked by a failed probe.
- **Set up SSH…** — one-click or per-step key, config, `known_hosts`, copy public key, open AUR account page.

## 1. Home

Search, sort, filter; favorites first. Actions include **Add package…**, **Register new AUR package** (see [[Register New Package]]), **Manage packages…**, **Import from AUR account…**, and **Remove mismatched…** (drops packages failing the last RPC maintainer check — destructive, confirms first).

## 2. Sync PKGBUILD

Downloads the upstream `PKGBUILD` into the resolved tree: default under the work dir, optional relative `sync_subdir`, or absolute `destination_dir`.

## 3. Version and checksums

Editor, quick fields, optional diff against last saved copy, **Run updpkgsums** with streamed log.

## 4. Validate

- **Required:** `bash -n`, `makepkg --printsrcinfo`, `makepkg --verifysource`.
- **Optional:** `shellcheck`, `namcap` (skipped with hint if missing).
- **Extended:** `makepkg -f --noconfirm` then `namcap -i` on the package artefact — separate button; can be slow.

## 5. Build

`makepkg -f` with optional `--nobuild` / `--clean`; streamed log. Refuses to run as root.

## 6. Publish

Clones or reuses `ssh://aur@aur.archlinux.org/<pkg_id>.git` under the work dir, regenerates `.SRCINFO`, shows `git diff`, then **Commit and push** with an editable message (default template supports `{pkg}`).

Needs verified SSH. Commit message defaults and **Save as default** / **Reset to default** are documented in the repo README **Publish** section.

## Manage packages and AUR SSH commands

**Manage packages** groups administration; **AUR SSH commands** exposes curated `aur@aur.archlinux.org` commands (`help`, `vote`, `flag`, `adopt`, etc.) with streamed output. Some rows are still **preview** stubs (“coming soon”).

For full narrative and edge cases, see the [README — Usage](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#usage).
