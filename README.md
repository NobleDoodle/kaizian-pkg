# Kaizian packages

The signed `apt` repository of [Kaizian](https://github.com/NobleDoodle/kaizian), for Debian 13
(amd64), served at `https://nobledoodle.github.io/kaizian-pkg/apt`.

| Suite | What it holds |
|---|---|
| `trixie-kaizian-dev` | Development builds |
| `trixie-kaizian-test` | Release candidates, promoted from dev |
| `trixie-kaizian-stable` | Releases, promoted from test |
| `trixie-kaizian-security` | Fixes for the stable release |

Packages move between suites as the same files; they are never rebuilt on the way.

## Use it

Kaizian is in development, and so far packages are only in `trixie-kaizian-dev`.
`kaizian-hyprbars` also needs Hyprland from `trixie-backports`.

```sh
sudo curl -fsSLo /usr/share/keyrings/kaizian-archive-keyring.gpg https://nobledoodle.github.io/kaizian-pkg/kaizian-archive-keyring.gpg
gpg --show-keys /usr/share/keyrings/kaizian-archive-keyring.gpg
```

The fingerprint must be `7B1BDB53D28E43948F46F9231937E44CE882582F`. Then:

```sh
printf '%s\n' 'Types: deb' 'URIs: https://nobledoodle.github.io/kaizian-pkg/apt' 'Suites: trixie-kaizian-dev trixie-kaizian-security' 'Components: main' 'Architectures: amd64' 'Signed-By: /usr/share/keyrings/kaizian-archive-keyring.gpg' | sudo tee /etc/apt/sources.list.d/kaizian.sources
sudo apt update
sudo apt install kaizian-archive-keyring
```

## Sources and changes

`apt/` is written by `debs/publish.sh` in the Kaizian repository, where the build recipes and pinned
sources are too; do not edit it by hand. Each package names the commit it was built from
(`apt show`, `Kaizian-Git-Commit`) and installs its license in `/usr/share/doc`.
