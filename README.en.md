# Tether

[简体中文](README.md) · **English**

**Tether — a minimal cross-platform terminal, SSH, SFTP and database workspace.** Type what you want to connect to, press Enter, and you're in.

- Website: https://slove.github.io/tether/
- Repository: https://github.com/slove/tether
- Buy Tether Pro (Annual): https://www.creem.io/product/prod_52tU9B1RcSe3A9kn06W0ms
- Buy Tether Pro (Lifetime): https://www.creem.io/product/prod_6RtnNZGFulv5ljunpa8bYT

## Preview

| Light | Dark |
|---|---|
| ![Linux light](docs/screenshots/linux-light-en.png) | ![Linux dark](docs/screenshots/linux-dark-en.png) |

## Features

- Direct-input connections: `ssh user@host`, SFTP, database URLs, SQLite paths and local paths — no need to create a connection first
- Local terminal, SSH (host-key TOFU verification, terminal/files/probe multiplexed over one connection, keepalive), Mosh (UDP state sync with roaming/reconnect; remote needs `mosh-server` + UDP 60000-61000 reachable), SFTP browsing and transfers
- Local port forwarding (`ssh -L`): enter rules when creating/editing an SSH connection (`[bind:]local_port:remote_host:remote_port`, `;`-separated for multiple); forwards really start on connect, share the terminal's SSH connection, stop when the tab/pane closes, and report success/failure in the terminal
- Four auth methods: private key / password / ssh-agent / keyboard-interactive 2FA (key or agent falls back to 2FA for public-key + OTP, prompted in both SSH terminal and SFTP); jump hosts in the new-connection form (ProxyJump syntax, comma-separated hops); direct input accepts `~/.ssh/config` aliases (HostName/User/Port/IdentityFile/ProxyJump resolved)
- Windows: SFTP upload/download and in-place remote file editing, tabular database results, passwords in Credential Manager, terminal selection/copy, edit-with-prefill from the context menu, any connection in a split pane
- Database workspace: PostgreSQL / MySQL / SQLite, no silent TLS downgrade, streamed results with row limits
- Split panes and broadcast input, tabs, connection picker, context menus (pin / rename / edit / delete)
- Light/dark themes with cool and warm palettes, English/Chinese UI, 4K / HiDPI anti-aliased rendering, programmer monospace fonts (Cascadia Mono, JetBrains Mono, Fira Code, Ubuntu Mono) with aligned CJK text
- Status bar: session state, latency, CPU / memory / disk
- One interface and interaction model across macOS, Windows and Linux, sharing a Rust core

## Free vs Tether Pro

The free version saves up to 3 sessions with local terminal, SSH and basic SFTP. Tether Pro unlocks unlimited sessions and tab cloning, split panes with broadcast, the database workspace, in-place remote file editing over SFTP, Mosh mode and port forwarding.

After purchase, Creem emails your license key; enter it under "Compare / Upgrade" in the app to activate. Annual and lifetime plans are available — see the Creem product pages for pricing. License validation uses Creem's official API; no extra server required.

## Download

Latest version **v0.2.0** — get the installer for your platform from [GitHub Releases](https://github.com/slove/tether/releases/tag/v0.2.0):

- macOS: [Tether-macOS.dmg](https://github.com/slove/tether/releases/download/v0.2.0/Tether-macOS.dmg) (not notarized; right-click and choose "Open" the first time)
- Windows: [Tether-Windows.zip](https://github.com/slove/tether/releases/download/v0.2.0/Tether-Windows.zip) (unsigned; on the SmartScreen prompt choose "More info → Run anyway")
- Linux: [Tether-Linux.tar.gz](https://github.com/slove/tether/releases/download/v0.2.0/Tether-Linux.tar.gz) (requires GTK ≥ 4.14)

## Licensing

Tether is closed-source commercial software; the source code is not public. This repository only hosts installers and the website. The free version saves up to 3 sessions; Tether Pro (annual or lifetime) is sold via Creem, and the license key is emailed by Creem for in-app activation.
