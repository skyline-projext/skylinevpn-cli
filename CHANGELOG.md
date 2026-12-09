# Changelog

## v3.1.1 — 2026-12-09

| Platform | Architectures | Build |
|---|---|---|
| Linux (Ubuntu 22.04+ / Debian 12+) | amd64, arm64 | 20261209-132531 |
| macOS 12+ | Intel, Apple silicon (universal) | 20261209-131902 |
| Windows 10+ | x64 | 20261209-125536 |

- Updated connection core.
- Local logs are now in English and leave out server addresses and host names.
- Linux and macOS: the background service starts again on its own after it exits, and cleans up its socket.
- Windows: works with the network adapter of the updated core.
- The commands, the one-line installers and the uninstall steps stay the same; running the installer upgrades 3.1.0 and 3.0.x in place.
- Windows 11 on ARM64 is still not supported.

## v3.1.0 — 2026-12-07

| Platform | Architectures | Build |
|---|---|---|
| Linux (Ubuntu 22.04+ / Debian 12+) | amd64, arm64 | 20261207-024734 |
| macOS 12+ | Intel, Apple silicon (universal) | 20261207-024328 |
| Windows 10+ | x64 | 20261207-025457 |

- New version of the CLI client; the commands, the one-line installers and the uninstall steps stay the same, and running the installer upgrades 3.0.x in place.
- Linux: the background service is now its own package, `skyline-daemon`, which the installer and the offline bundle install together with `skyline-cli`.
- macOS: the release ships one universal program file instead of a `.pkg`; the installer sets it up and installs the background service.
- Windows 11 on ARM64 is not supported in this release.
- Log locations have changed; see Troubleshooting in the README.

## v3.0.1 — 2026-10-27 (rebuilt 2026-12-02)

| Platform | Architectures | Build |
|---|---|---|
| Linux (Ubuntu 22.04+ / Debian 12+) | amd64, arm64 | 20261202-125221 |
| macOS 12+ | Intel, Apple silicon (universal) | 20261202-125449 |
| Windows 10+ | x64 | 20261202-125629 |
| Windows 11 | ARM64 | 20261202-125629 |

- 2026-12-02: all platforms rebuilt with an updated connection core; the version stays 3.0.1 and the installers are unchanged apart from the new package names and checksums.
- Windows 11 on ARM64 is supported; the one-line installer picks the ARM64 package automatically.

## v3.0.0 — 2026-10-17

First public release of the SkylineVPN CLI client.

| Platform | Architectures | Build |
|---|---|---|
| Linux (Ubuntu 22.04+ / Debian 12+) | amd64, arm64 | 20261017-191924 |
| macOS 12+ | Intel, Apple silicon (universal) | 20261017-192105 |
| Windows 10+ | x64 | 20261017-205443 |

- One-line installers for Linux, macOS and Windows with automatic architecture detection and SHA-256 verification.
- Installers show a progress bar with the current step.
- English / Chinese interface (`skyline lang english` / `skyline lang chinese`).
- Smart routing and global modes (`skyline mode smart` / `skyline mode global`).
