# VaultReborn

![build](https://github.com/xuviga/Vault-Folia/actions/workflows/build.yml/badge.svg)

[![Folia 26.3](https://img.shields.io/badge/Folia-26.3-6f42c1)](https://papermc.io/software/folia)
[![Paper 1.21+](https://img.shields.io/badge/Paper-1.21%2B-1f6feb)](https://papermc.io)
[![Java 21+](https://img.shields.io/badge/Java-21%2B-orange)](https://adoptium.net)
[![License LGPLv3](https://img.shields.io/badge/License-LGPLv3-blue)](LICENSE)
[![Hangar](https://img.shields.io/badge/Hangar-Download-6f42c1?logo=papermc)](https://hangar.papermc.io/XuViGaN/VaultReborn)

**VaultReborn is Vault 1.7.3 ported to Folia.** Vault is the economy, permissions and chat
API bridge that a lot of Minecraft plugins expect. It does not add money or
groups itself — it connects your server plugins to providers such as
EssentialsX, LuckPerms or an economy plugin.

The jar still registers as `Vault`, so plugins with `depend: [Vault]` work
unchanged. The Hangar project is named VaultReborn to avoid confusion with the
original Vault.

This is an unofficial fork and is not affiliated with the original Vault maintainers. For the original project use [MilkBowl/Vault](https://github.com/MilkBowl/Vault).

**Download:** [Hangar](https://hangar.papermc.io/XuViGaN/VaultReborn) · **Source:** [GitHub](https://github.com/xuviga/Vault-Folia)

This fork keeps the original Vault API and adds Folia-safe scheduling.

## Why this fork exists

The original Vault 1.7.3 does not load on Folia (`folia-supported` is missing)
and it uses the Bukkit scheduler in its update check. The fork:

- adds `folia-supported: true`;
- registers the update check via `AsyncScheduler`;
- cancels its tasks via `GlobalRegionScheduler` / `AsyncScheduler` on disable;
- keeps the same `net.milkbowl.vault.*` API, so existing plugins do not care.

## Install

1. Download `Vault.jar` from [Hangar](https://hangar.papermc.io/XuViGaN/VaultReborn)
   (or build it) and put it in `plugins/`.
2. Install a provider, for example [EssentialsX for Folia](https://github.com/xuviga/EssentialsX-Folia)
   for economy/permissions, or LuckPerms for permissions.
3. Restart the server.
4. Check with `/vault-info`:

```
Vault v1.7.3-folia Information
Economy: EssentialsX Economy [EssentialsX Economy, Essentials Economy]
Permission: SuperPerms [SuperPerms]
Chat: None [null]
```

`Economy: None` means no economy provider is registered yet. Vault itself is
not an economy.

## Commands

| Command | Description |
|---|---|
| `/vault-info` | Show the active economy/permission/chat providers |
| `/vault-convert <from> <to>` | Convert balances between legacy economy plugins |

Both require `vault.admin` (default: op).

## Build

```bash
mvn -B clean package
# target/Vault-1.7.3.jar
```

Requires JDK 25 and Maven 3.9+ (the jar itself targets Java 21). More details in
[docs/BUILDING.md](docs/BUILDING.md).

Releases are published to Hangar by `.github/workflows/publish.yml` — see
[docs/PUBLISHING.md](docs/PUBLISHING.md).

## Folia notes

Vault mostly delegates calls to providers. The port only changes its own
scheduling:

- update check: `AsyncScheduler`, every 6 hours;
- service registration and permission setup: `GlobalRegionScheduler`;
- disable: cancel own task and both schedulers.

Providers called through Vault still have to be Folia-safe themselves. Vault
cannot fix a provider that teleports or touches blocks from the wrong region.

## Credits

Original Vault: [MilkBowl/Vault](https://github.com/MilkBowl/Vault) by cereal,
Sleaker, mung3r and contributors. VaultAPI 1.7 is included from
[MilkBowl/VaultAPI](https://github.com/MilkBowl/VaultAPI).

Folia port and maintenance: [xuviga](https://github.com/xuviga).

Licensed under LGPLv3 — see [LICENSE](LICENSE).

---

Русская версия: [README.ru.md](README.ru.md)
