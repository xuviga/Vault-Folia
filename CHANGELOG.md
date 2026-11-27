# Changelog

## 1.7.3-folia.1 — 2026-11-27

Fork of Vault 1.7.3 with Folia 26.3 support.

### Added

- `folia-supported: true`.
- Folia-safe scheduling for the update check and shutdown.

### Changed

- Build target is `paper-api 26.3`, Java 21 release.
- VaultAPI 1.7 sources are part of the project.
- `json-simple` is shaded (Paper 26.x does not provide it).

### Removed

- bStats 1.5 (it calls the Bukkit scheduler from a timer thread).
- `Bukkit.getScheduler()` usage.
