# Grand Nexus · Official Releases

Independent roleplay expansions for GTA V Legacy.

This is the public home for Grand Nexus downloads, installation guides and release notes. Development sources and internal testing records are maintained separately.

## Los Santos RED expansions

| Expansion | Version | Features | Availability |
|---|---|---|---|
| **Criminal Empire** | 0.1.2 | Nine additional estate listings, rebalanced in-game contract rewards and an independent installer | [Download ZIP](https://github.com/GrandNexusStudio/grand-nexus-releases/raw/main/downloads/Grand_Nexus_Criminal_Empire_v0.1.2.zip) |
| **Living Los Santos** | 0.1.3 | 22 additional apartment units, nine optional purchasable starter homes and an Install / Repair tool | [Download ZIP](https://github.com/GrandNexusStudio/grand-nexus-releases/raw/main/downloads/Grand_Nexus_Living_Los_Santos_v0.1.3.zip) |

Both published Windows installers passed our owner's 20-check combined regression test on one GTA V Legacy / Los Santos RED installation. Compatibility with every game or LSR version has not been established.

## Download integrity (SHA-256)

- Criminal Empire v0.1.2: `c15491410ebd4a21a8f8aa17d2d3c78ce7193d97ef3bdbf9e3ac61f5cca57ac4`
- Living Los Santos v0.1.3: `0b580d0cd5d95e52a4251a234215dcf9027db0ee9a92573f4c84154fd2e5990f`

## Requirements

- GTA V Legacy on Windows, offline free roam only.
- A working, separately installed [Los Santos RED](https://github.com/thatoneguy650/Los-Santos-RED) installation with its required dependencies, including RAGE Plugin Hook.
- Windows PowerShell 5.1 and permission to write to the game's LSR configuration folder.
- Backup copies of your configuration and character saves.

## Installation

Download the intended version from this repository, extract its named folder outside GTA V, and run `INSTALL.cmd`. Select the active LSR configuration and review the installation summary. Close GTA V and RAGE Plugin Hook before making changes.

The independent installers generate additive XML locally using each player's existing LSR installation. They do not contain the LSR executable, source code, original XML records or game assets. The studio owner confirmed external distribution permission before publication.

## Support and attribution

Grand Nexus is an independent third-party project. Los Santos RED was created by Greskrendtregk and its contributors. The expansions are unofficial and are not affiliated with or endorsed by the LSR development team, Rockstar Games or Take-Two Interactive.

For the official base mod and its license, consult the [Los Santos RED project](https://github.com/thatoneguy650/Los-Santos-RED#license).

Report issues with Grand Nexus expansions through our community support channels, including the exact version, GTA V edition and relevant error details. Do not include credentials or private information.
