# Building

## Requirements

- JDK 25
- Maven 3.9+

## Build

```bash
mvn -B clean package
```

The shaded jar is `target/Vault-1.7.3.jar`.

## Dependencies

- `io.papermc.paper:paper-api:26.3.build.262-stable` (provided)
- `com.googlecode.json-simple:json-simple:1.1.1` (shaded)
- third-party plugin APIs from `lib/` (system scope, compile only)

`lib/craftconomy3-stub.jar` is a compile-only stub for the abandoned
Craftconomy3 API. It is not included in the output jar.

## Run locally

```bash
mvn -B clean package
cp target/Vault-1.7.3.jar /path/to/server/plugins/
```

Then install a provider (EssentialsX, LuckPerms, an economy plugin) and restart.
