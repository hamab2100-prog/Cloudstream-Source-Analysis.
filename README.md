# Cloudstream Source Analysis

This repository is prepared for inspecting a decompiled Cloudstream source archive and comparing its plugin-loading flow with 64 TV.

## How to use

1. Upload the Cloudstream source ZIP archive to the repository root (top level).
2. Open the **Actions** tab.
3. Select **Extract Cloudstream source archive**.
4. A push of a ZIP file starts the workflow automatically. If needed, use **Run workflow** manually.
5. After a successful run, open the `extracted/` directory.

The workflow copies source and configuration files such as Kotlin, Java, Smali, JSON, XML, Gradle, and manifest files into `extracted/<archive-name>/`, preserving their folder structure.

## Important

- The workflow does not execute the extracted source code.
- It skips local secrets and signing files such as `.env`, `local.properties`, `.jks`, and `.keystore`.
- It does not copy large binary assets or compiled DEX files.
- Keep the original ZIP in the repository so the extraction can be repeated.
- **Repository visibility:** this repository is currently public. Change it to private before uploading any source archive you do not intend to publish.

## Files needed for the plugin investigation

Prioritize these files if present:

- `PluginManager.kt`
- `Plugin.kt`
- `BasePlugin.kt`
- `MainAPI.kt`
- `APIHolder.kt`
- `ExtractorApi.kt`
- `manifest.json`

The extracted files will be reviewed as source only. No player-engine changes are part of this investigation.
