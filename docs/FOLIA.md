# Folia port notes

Vault 1.7.3 is a small plugin, so the port is small too.

## Build target

- `pom.xml` now builds against `paper-api 26.3.build.262-stable`.
- `maven.compiler.release` is 21 (the server runs on Java 25).
- VaultAPI 1.7 sources are compiled inside the project, so the old
  `net.milkbowl.vault:VaultAPI` dependency is not needed.
- `json-simple 1.1.1` is shaded because Paper 26.x no longer ships it.

## Scheduling

`Vault.java` used `Bukkit.getScheduler()` in three places. They are now:

- permission setup and service registration: `GlobalRegionScheduler.run`;
- update check: `AsyncScheduler.runAtFixedRate`, every 6 hours (same cadence as
  the original `432000` ticks);
- disable: cancel the tracked `ScheduledTask` and call
  `GlobalRegionScheduler.cancelTasks` / `AsyncScheduler.cancelTasks`.

`newVersion` / `newVersionTitle` are `volatile` because the update check writes
them from an async thread while the join listener reads them on a region
thread.

## bStats

bStats 1.5 is removed. Its `java.util.Timer` calls `Bukkit.getScheduler()` from
a background thread, which throws on Folia. Metrics were optional telemetry and
had no gameplay effect.

## plugin.yml

```yaml
version: 1.7.3-folia
api-version: '1.21'
folia-supported: true
```

## Craftconomy3

Craftconomy3 API is no longer published. `Economy_Craftconomy3` compiles
against `lib/craftconomy3-stub.jar`, which is a compile-only stub and is not
shaded into the output. Without the real Craftconomy3 plugin that integration
does nothing, exactly as before.

## Compatibility

The public API (`net.milkbowl.vault.economy.*`, `chat.*`, `permission.*`) is
unchanged. Plugins compiled against Vault 1.7.x work as usual.
