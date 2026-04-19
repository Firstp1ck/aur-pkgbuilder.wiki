# Troubleshooting

Back: [[Home]] · Related: [[First Launch]], [[Configuration]]

| Symptom | What to try |
|---------|-------------|
| SSH probe: **key rejected** | Register the tested public key on [aur.archlinux.org](https://aur.archlinux.org/) or set the SSH key path on the connection screen to the correct key, then re-probe. |
| SSH probe: **host key** / connection failed | First connection must trust `aur.archlinux.org`. Stale `known_hosts` entries block updates — run `ssh-keygen -R aur.archlinux.org` and re-probe. |
| **Refusing to build as root** | `makepkg` cannot run as root. Run the GUI as a normal user. |
| **`updpkgsums: command not found`** | Install `pacman-contrib` (`sudo pacman -S --needed pacman-contrib`). |
| **Commit and push** seems to do nothing | Read the publish log; common causes are non-fast-forward remote, wrong key, or unregistered package. |
| Registry looks corrupt | Remove `~/.config/aur-pkgbuilder/packages.jsonc` (and legacy `packages.json` if present); restart with an empty registry and re-add entries from the UI. |

If something looks like a bug, open an [issue](https://github.com/Firstp1ck/aur-pkgbuilder/issues) with steps and logs (redact keys and private data).
