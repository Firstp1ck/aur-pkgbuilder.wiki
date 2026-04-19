# Contributing

Back: [[Home]]

Development happens on [GitHub](https://github.com/Firstp1ck/aur-pkgbuilder).

## Pull requests

Fork, branch, and open a PR. Keep changes focused; match existing patterns for GTK / libadwaita workflow code, **typed errors** at workflow boundaries, and **no shell interpolation** of user paths or package names (use `Command::new().arg()`).

## Local checks

From the repo root, `make help` lists `fmt`, `clippy`, `test`, and related targets. Typical full loop:

1. `cargo fmt --all`
2. `cargo clippy --all-targets --all-features -- -D warnings`
3. `cargo check`
4. `cargo test --bin aur-pkgbuilder` (the crate has no `lib` target — plain `cargo test` is not enough)

Optional: `cargo deny check` if you use `make pre-commit`.

Full policy: **`CONTRIBUTING.md`** and **`AGENTS.md`** in the repository (security rules for SSH, JSONC, HTTP, etc.).

## Scope

Remaining **preview** administration features should land one at a time with matching UX and wiki/README updates when user-facing behaviour changes.

## Translations (i18n)

User-visible strings are loaded from **YAML** bundles, not hardcoded English in most screens.

| Path | Role |
|------|------|
| `config/locales/en-US.yml` | Canonical English keys (dotted keys like `app.window_title`). |
| `config/locales/de-DE.yml` | German bundle — **must expose the same key set** as `en-US.yml`. |

The crate includes **tests** that enforce identical key sets between locale files; CI will fail if you add a key to one language and forget the other.

**Runtime loading:** embedded defaults are merged with on-disk YAML from the resolved locales directory (development checkout, install prefix under `/usr/share/aur-pkgbuilder/locales/`, etc.). See `src/i18n.rs` rustdoc for the full search order.

**Do not** embed secrets or maintainer-specific paths in locale files — they ship to all users.

Detailed security and shell rules remain in the repo docs; this wiki page stays contributor-oriented only.
