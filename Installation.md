# Installation

Each [release](https://github.com/alpham8/notepadqq/releases) of this fork has packages for:

| System | File |
|---|---|
| Debian 13 | `notepadqq-<version>-debian-13-amd64.deb` |
| Ubuntu 26.04 | `notepadqq-<version>-ubuntu-26.04-amd64.deb` |
| Fedora 45 | `notepadqq-<version>-fedora-45-x86_64.rpm` |
| openSUSE Leap 16.1 | `notepadqq-<version>-opensuse-leap-16.1-x86_64.rpm` |
| openSUSE Tumbleweed | `notepadqq-<version>-opensuse-tumbleweed-x86_64.rpm` |
| Any Linux (x86_64, arm64) | `notepadqq-v<version>-linux-<arch>.AppImage` |
| macOS (Apple silicon) | `notepadqq-v<version>-macos-arm64.dmg` |

Each `.deb` and `.rpm` is built on its distribution and installed on a clean system of it before the release is
published.

## Debian and Ubuntu

    sudo apt install ./notepadqq-<version>-debian-13-amd64.deb

Install the file with `apt`, not `dpkg -i`: apt also installs the Qt libraries it needs.

## Fedora

    sudo dnf install ./notepadqq-<version>-fedora-45-x86_64.rpm

## openSUSE

    sudo zypper install ./notepadqq-<version>-opensuse-tumbleweed-x86_64.rpm

The packages are not signed, so zypper asks whether to install it anyway.

## AppImage

    chmod +x notepadqq-v<version>-linux-x86_64.AppImage
    ./notepadqq-v<version>-linux-x86_64.AppImage

## macOS

Open the `.dmg` and drag Notepadqq into Applications.

## Spell checking

Spell checking uses the Hunspell dictionaries of the system. Install the ones for your languages, for example
`hunspell-de-de` and `hunspell-en-us` on Debian and Ubuntu, or `hunspell-de` and `hunspell-en` on Fedora.

## Other sources

The `notepadqq` packages in the distributions' own repositories, in the AUR and in the Snap Store are built from the
original project, not from this fork. To build Notepadqq yourself, see the
[README](https://github.com/alpham8/notepadqq#build-it-yourself).
