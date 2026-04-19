# Configuration

Back: [[Home]] · Related: [[Troubleshooting]]

State lives under `~/.config/aur-pkgbuilder/` as **JSONC** (JSON with comments). Saves include a fixed header describing the schema. Legacy `.json` files are still read once and rewritten as `.jsonc` on next save.

## Files

| File | Contents |
|------|-----------|
| `config.jsonc` | Working directory, SSH key path, last-opened package, cached AUR username, default commit-message template. |
| `packages.jsonc` | Package registry entries (`id`, `title`, `subtitle`, `kind`, `pkgbuild_url`, optional `icon_name`, `destination_dir`, `sync_subdir`). |

## Layout on disk

- Package trees: either `destination_dir` (absolute) or `<work_dir>/<folder>/` where `<folder>` defaults to package `id` unless `sync_subdir` is set.
- AUR git clones: `<work_dir>/aur/<pkg_id>/`.
- Default work dir: `$XDG_CACHE_HOME/aur-pkgbuilder/builds`.

## Hand-editing

Safe to edit outside the GUI. Comments **outside** the main JSON object survive saves; comments **inside** the JSON body may be overwritten when the app saves that file.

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

See the repo [README — Configuration](https://github.com/Firstp1ck/aur-pkgbuilder/blob/main/README.md#configuration) for the authoritative commentary.
