# VaultReborn

![build](https://github.com/xuviga/Vault-Folia/actions/workflows/build.yml/badge.svg)

[![Folia 26.3](https://img.shields.io/badge/Folia-26.3-6f42c1)](https://papermc.io/software/folia)
[![Paper 1.21+](https://img.shields.io/badge/Paper-1.21%2B-1f6feb)](https://papermc.io)
[![Java 21+](https://img.shields.io/badge/Java-21%2B-orange)](https://adoptium.net)
[![License LGPLv3](https://img.shields.io/badge/License-LGPLv3-blue)](LICENSE)
[![Hangar](https://img.shields.io/badge/Hangar-Download-6f42c1?logo=papermc)](https://hangar.papermc.io/XuViGaN/VaultReborn)

**VaultReborn — Vault 1.7.3, портированный на Folia.** Vault — это мост API для экономики,
прав и чата, который ожидают многие плагины. Сам он не добавляет деньги или
группы, а связывает плагины с провайдерами: EssentialsX, LuckPerms, экономикой
и т.п.

Jar по-прежнему регистрируется как `Vault`, поэтому плагины с `depend: [Vault]`
работают без изменений. Проект на Hangar называется VaultReborn, чтобы не
путать его с оригинальным Vault.

Это неофициальный форк, не связанный с авторами Vault. Оригинал — [MilkBowl/Vault](https://github.com/MilkBowl/Vault).

**Скачать:** [Hangar](https://hangar.papermc.io/XuViGaN/VaultReborn) · **Исходники:** [GitHub](https://github.com/xuviga/Vault-Folia)

Этот форк сохраняет оригинальный API Vault и добавляет безопасный для Folia
планировщик.

## Зачем форк

Оригинальный Vault 1.7.3 не грузится на Folia (нет `folia-supported`) и
использует Bukkit-планировщик в проверке обновлений. В форке:

- добавлен `folia-supported: true`;
- проверка обновлений идёт через `AsyncScheduler`;
- задачи отменяются через `GlobalRegionScheduler`/`AsyncScheduler` при disable;
- API `net.milkbowl.vault.*` не менялся — плагинам всё равно.

## Установка

1. Скачай `Vault.jar` с [Hangar](https://hangar.papermc.io/XuViGaN/VaultReborn)
   (или собери сам) и положи в `plugins/`.
2. Поставь провайдера: например,
   [EssentialsX для Folia](https://github.com/xuviga/EssentialsX-Folia)
   (экономика/права) или LuckPerms (права).
3. Перезапусти сервер.
4. Проверь `/vault-info`:

```
Vault v1.7.3-folia Information
Economy: EssentialsX Economy [EssentialsX Economy, Essentials Economy]
Permission: SuperPerms [SuperPerms]
Chat: None [null]
```

`Economy: None` означает, что провайдер экономики ещё не зарегистрирован.
Сам Vault экономикой не является.

## Команды

| Команда | Описание |
|---|---|
| `/vault-info` | Показать активных провайдеров экономики/прав/чата |
| `/vault-convert <откуда> <куда>` | Конвертировать балансы старых экономик |

Обе требуют `vault.admin` (по умолчанию — op).

## Сборка

```bash
mvn -B clean package
# target/Vault-1.7.3.jar
```

Нужны JDK 25 и Maven 3.9+ (сам jar собирается под Java 21). Подробнее —
[docs/BUILDING.md](docs/BUILDING.md).

Релизы публикуются на Hangar через `.github/workflows/publish.yml` — см.
[docs/PUBLISHING.md](docs/PUBLISHING.md).

## Особенности Folia

Vault в основном делегирует вызовы провайдерам. В порте изменено только
собственное планирование:

- проверка обновлений — `AsyncScheduler`, раз в 6 часов;
- регистрация сервисов и настройка прав — `GlobalRegionScheduler`;
- disable — отмена своей задачи и задач планировщиков.

Провайдеры, вызванные через Vault, сами должны быть Folia-safe. Vault не
исправит провайдера, который телепортирует или трогает блоки не из своего
региона.

## Благодарности

Оригинал: [MilkBowl/Vault](https://github.com/MilkBowl/Vault) — cereal, Sleaker,
mung3r и участники. VaultAPI 1.7 включён из
[MilkBowl/VaultAPI](https://github.com/MilkBowl/VaultAPI).

Порт на Folia и поддержка: [xuviga](https://github.com/xuviga).

Лицензия LGPLv3 — см. [LICENSE](LICENSE).

---

English: [README.md](README.md)
