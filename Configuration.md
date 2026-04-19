# Configuration

Back: [[Home]] · Related: [[Troubleshooting]], [[Contributing]]

State lives under `~/.config/aur-pkgbuilder/` as **JSONC** (JSON with comments). Every save rewrites the file body with a **fixed header** that documents the schema. Legacy **`config.json`** / **`packages.json`** are still read on first load and replaced by **`.jsonc`** on the next save.

## Files

| File | Contents |
|------|-----------|
| `config.jsonc` | Working directory, SSH key path, last-opened package, cached AUR username, default commit-message template, optional **UI `locale`**. |
| `packages.jsonc` | Package registry entries (`id`, `title`, `subtitle`, `kind`, `pkgbuild_url`, optional `icon_name`, `destination_dir`, `sync_subdir`). |

## Layout on disk

- **Package trees:** either `destination_dir` (**absolute**) or `<work_dir>/<folder>/`, where `<folder>` defaults to package `id` unless `sync_subdir` sets a safe **relative** path under the work dir.
- **AUR git clones:** `<work_dir>/aur/<pkg_id>/`.
- **Default work dir:** `$XDG_CACHE_HOME/aur-pkgbuilder/builds` (typically `~/.cache/aur-pkgbuilder/builds`).

## `config.jsonc` fields (detail)

| Field | Meaning |
|-------|---------|
| `work_dir` | Where package trees and `aur/` clones live. |
| `ssh_key` | Private key used for `aur@aur.archlinux.org` (publish, register push, AUR SSH commands). |
| `last_package` | Which package card re-opens first. |
| `aur_username` | Cached AUR login for RPC imports and mismatch checks. |
| `default_commit_message` | Publish-screen template; use `{pkg}` for the current package id. |
| `locale` | Optional UI language tag — see **Interface language** below. |

## Interface language (`locale`)

**Shipped bundles:** `en-US` (English) and `de-DE` (German).

**Resolution order**

1. If `locale` is set in `config.jsonc` to a non-empty string, that tag is used (normalized: `_` → `-`, validated for safe characters).
2. If `locale` is **missing**, empty, or whitespace-only, the app reads **`LC_MESSAGES`**, then **`LANG`**, then **`LANGUAGE`** (first usable tag).
3. If an optional **`i18n.yml`** is present next to the locale YAML (see **Locale files on disk**), its `default_locale` key supplies a fallback when the environment does not resolve to a supported bundle.
4. Anything that does not map to a shipped language falls back to **English**.

**Changing language in the GUI**

Open **Manage packages…** from Home. The **Interface language** section has **English** and **Deutsch** buttons; choosing one updates `config.locale`, saves, and refreshes tab titles and strings immediately.

**Hand-editing**

Example:

```jsonc
{
  "work_dir": "/home/you/.cache/aur-pkgbuilder/builds",
  "ssh_key": "/home/you/.ssh/aur",
  "last_package": "my-pkg",
  "aur_username": "myuser",
  "default_commit_message": "{pkg}: bump version",
  "locale": "de-DE"
}
```

Remove `"locale"` entirely (or set it to `""`) to follow the environment again.

## Locale files on disk (advanced)

For **development**, the app prefers a **`config/locales/`** directory found by walking parents of the current working directory until it finds this crate’s `Cargo.toml` — so running a binary built elsewhere still picks up YAML from the checkout you `cd` into.

For **installed** packages, YAML is loaded from **`/usr/share/aur-pkgbuilder/locales/`** (and merged over embedded defaults so partial files still work). Optional **`/usr/share/aur-pkgbuilder/config/i18n.yml`** can set `default_locale`.

Translators and packagers: see [[Contributing]] (Translations / i18n).

## `packages.jsonc`

Example registry shape (abbreviated):

```jsonc
{
  "version": 1,
  "packages": [
    {
      "id": "my-pkg-bin",
      "title": "My Package (binary)",
      "subtitle": "Short description shown on the home card.",
      "kind": "bin",
      "pkgbuild_url": "https://example.com/raw/PKGBUILD-bin",
      "icon_name": null,
      "destination_dir": null,
      "sync_subdir": null
    }
  ]
}
```

- **`kind`:** `"bin"` | `"git"` | `"other"` — drives hints on the Version step.
- **`destination_dir`:** Absolute path to that package’s tree; when `null`, the tree lives under `work_dir`.
- **`sync_subdir`:** When `destination_dir` is `null`, optional relative folder under `work_dir` (e.g. `group/pkg` for a shared tree); `null` means “use package `id`”.

## Hand-editing and comments

Safe to edit outside the GUI. Comments **outside** the main JSON object survive saves. Comments **inside** the JSON body may be stripped or overwritten when the app saves that file.

See the repo [README — Configuration](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#configuration) for the same schema block in context.
