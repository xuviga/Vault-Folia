# Publishing to Hangar

VaultReborn is published on Hangar as
[`XuViGaN/VaultReborn`](https://hangar.papermc.io/XuViGaN/VaultReborn) under the `PAPER`
platform with the `SUPPORTS_FOLIA` tag. Folia is not a separate Hangar
platform. The jar still registers as `Vault`.

## One-time setup

1. Create a Hangar API key scoped to the `VaultReborn` project with the
   `create_version` and `edit_page` permissions.
2. In GitHub: **Settings → Secrets and variables → Actions → New repository
   secret**.
3. Name it `HANGAR_API_TOKEN` and paste the key. Never commit the key.

The current local key lives at
`C:\Users\XuViGaN\.hangar\vaultreborn-publisher.key` (outside the repository) and
expires on 2027-11-27. Rotate it before then and update the GitHub secret.

## Release

A plain version tag publishes to the `Release` channel:

```bash
git tag v1.7.4
git push origin v1.7.4
```

A tag with a suffix publishes to the hidden `Snapshot` channel:

```bash
git tag v1.7.4-folia
git push origin v1.7.4-folia
```

Before tagging, bump the version in `pom.xml` and `plugin.yml` — Hangar reads
the jar metadata, and the uploaded version must match the intended release.

You can also run the `publish` workflow manually (**Actions → publish → Run
workflow**) and pass the version and channel.

## Local publish

```bash
mvn -B clean package
HANGAR_API_TOKEN=... ./scripts/publish-hangar.sh 1.7.4 Release
```

Dry run without uploading:

```bash
HANGAR_API_TOKEN=... DRY_RUN=1 ./scripts/publish-hangar.sh 1.7.4 Release
```

The script picks `target/Vault-*.jar`, builds the `versionUpload` JSON, logs in
with the API key, and calls `POST /api/v1/projects/XuViGaN/VaultReborn/upload`.
