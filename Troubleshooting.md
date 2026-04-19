# Troubleshooting

Back: [[Home]] · Related: [[First Launch]], [[Configuration]]

## SSH and Git

| Symptom | What to try |
|---------|-------------|
| SSH probe: **key rejected** | Register the tested **public** key on [aur.archlinux.org](https://aur.archlinux.org/) account settings, or set **SSH key** on the Connection screen to the correct private key path, then re-run **Test SSH connection**. |
| SSH probe: **host key** / TLS-style “unknown host” behaviour | First connection must trust `aur.archlinux.org`. The app uses `StrictHostKeyChecking=accept-new` where applicable, but a **stale** `known_hosts` line will still block updates. Run `ssh-keygen -R aur.archlinux.org`, then use the app’s **Update known hosts** / setup flow again and compare the toast **fingerprint** to the AUR wiki. |
| **Commit and push** seems to do nothing | Read the **Publish** log pane. Common causes: non-fast-forward remote (someone else pushed), wrong SSH key registered on AUR, or trying to publish a package name that does not match the repo. |
| Permission denied on `git push` | Confirm the pkgbase name matches the AUR repo, and that the key in use is the one registered for your AUR account. |

## Build and tooling

| Symptom | What to try |
|---------|-------------|
| **Refusing to build as root** | `makepkg` cannot run as root. Launch the GUI as your normal user. |
| **`updpkgsums: command not found`** | Install `pacman-contrib`: `sudo pacman -S --needed pacman-contrib`. |
| Validate rows stuck on **skipped** | Install the optional tool (`shellcheck`, `namcap`) or ignore skipped lints if you accept the risk — skipped is **not** a failure. |
| **No working directory** toasts on Build / Version | Set **working directory** on the **AUR connection** tab (or `work_dir` in `config.jsonc`). |

## Registry and config

| Symptom | What to try |
|---------|-------------|
| Registry looks **corrupt** or the app errors parsing JSON | Back up, then remove `~/.config/aur-pkgbuilder/packages.jsonc` (and legacy `packages.json` if present). Relaunch with an empty registry and re-add entries from the UI. |
| **Remove mismatched…** removed something I still maintain | Re-save your **AUR username** on the Connection tab and run the maintainer RPC check again; re-import missing packages from **Import from AUR account…**. |
| Hand-edited **`config.jsonc`** reverted a field | The GUI re-saves the whole object; some comments inside the JSON body are expected to disappear — keep long-lived notes **above** the `{` block. |

## Interface language

| Symptom | What to try |
|---------|-------------|
| Wrong UI language after install | Check `locale` in `config.jsonc`. Remove it or set `""` to follow `LC_MESSAGES` / `LANG`. Or open **Manage packages…** and pick **English** / **Deutsch** explicitly. |
| Mixed language / stale tab titles | Pick the language again in **Manage packages…** (forces save + shell refresh). |

## Still stuck?

Open an [issue](https://github.com/Firstp1ck/aur-pkgbuilder/issues) with steps to reproduce, app version or `git describe`, and **redacted** logs (no private keys, no passphrases, no full `.SRCINFO` secrets if you consider them sensitive).
