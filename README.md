<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Claw / cl5w" width="100%">
</picture>

<p align="center">
  <a href="https://clw.bio/">clw.bio</a> · <a href="https://dynastyplugins.com">dynastyplugins.com</a> · <a href="https://discord.gg/wNCAaDpzve">Discord</a> · <a href="https://modrinth.com/organization/dyplugin">Modrinth</a> · <a href="README.tr.md">Türkçe</a>
</p>

I'm Claw, a developer from Türkiye. I run [Dynasty Plugins](https://github.com/DyPlugin), where I build Minecraft server plugins, and I write the odd networking or Discord tool when I need one myself. You may also see me as **Claww** on plugin releases.

Most of my work is in Java. Torvi is written in C# and Go, and the Discord bits are JavaScript and TypeScript.

## Torvi

<img src="assets/torvi.png" width="250" align="right" alt="Torvi on Windows">

**[Torvi](https://github.com/cl5w/Torvi)** is a small local proxy that gets around SNI-based DPI blocking, the kind used in Türkiye to block Discord. It splits the TLS ClientHello so the filter can't read the hostname, resolves names over DNS-over-HTTPS and tries a different split if a site still refuses to connect.

- Windows: a single exe under 200 KB, no installer, no driver, updates itself from GitHub releases
- Linux: a static binary for amd64 and arm64
- Android: a local VPN, with per-app selection
- MIT licensed, builds on GitHub Actions

[Download](https://github.com/cl5w/Torvi/releases/latest) · [Source](https://github.com/cl5w/Torvi)

<br clear="right">

## Minecraft plugins

All of these are under [DyPlugin](https://github.com/DyPlugin) and published on [Modrinth](https://modrinth.com/organization/dyplugin).

| Plugin | |
| --- | --- |
| [DyClaim](https://github.com/DyPlugin/DyClaim) | Chunk claiming and land protection, with trust levels and optional economy. The base the other plugins hook into. |
| [DyMarket](https://github.com/DyPlugin/DyMarket) | Multi-currency economy with a Vault provider, an auction house, a web-store credits bridge and land sale and rent on top of DyClaim. One SQLite file, no database server. |
| [DyHomes](https://github.com/DyPlugin/DyHomes) | Homes, warps and spawn with rank limits, safe teleports, DyClaim trust and Folia support. |
| [DyRTP](https://github.com/DyPlugin/DyRTP) | Random teleport with destination safety checks, world profiles, biome selection and claim awareness. |
| [DyDiscord](https://github.com/DyPlugin/DyDiscord) | Links a Minecraft server with Discord through your own bot: account linking, chat bridge, role sync and server updates. |

Each repository has its own docs for supported server versions, configuration and license.

## Other

- [Role Copy Bot](https://github.com/cl5w/discordRoleCopyBot): copies a chosen range of roles from one Discord server to another.

## Contact

Plugin support and questions go to [DyHub on Discord](https://discord.gg/wNCAaDpzve). Bugs and feature requests are best as an issue in the project's repository.