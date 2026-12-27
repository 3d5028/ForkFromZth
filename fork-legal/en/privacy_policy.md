# Privacy Policy

This document explains how ForkFromZth Launcher (this fork build) handles data.

## 1. What we do not collect

- This build bundles **no advertising, analytics, or crash telemetry SDK** and does not upload usage data or crash reports automatically in the background.

## 2. Data kept on your device

- Account tokens, launcher settings and layouts, downloaded game and mod files, screenshots, logs and crash logs remain in local storage and app data.
- Uninstalling the app or clearing app data removes them (unless you back them up).

## 3. When the app goes online

- **Login**: requests to Microsoft / Xbox authentication services.
- **Game resources**: requests to Mojang metadata and resource hosts (piston-meta, launchermeta, resources.download, etc.).
- **Mods and versions**: requests to CurseForge, Modrinth, Fabric / Forge / NeoForge / Quilt / LegacyFabric metadata and Maven repositories, and mirrors such as BMCLAPI, Tencent Cloud, and mcimirror.
- **Launcher info and update check**: requests to the Zalith-Info repository (GitHub API, Gitee, miawa mirror) for public text such as version notes and sponsor lists.
- **Log upload** (only when you trigger it): the log content is uploaded to mclo.gs or logshare.cn and a public link is generated.

## 4. Permissions

| Permission | Purpose |
|---|---|
| Storage / manage external storage | read and write game files, mods, screenshots, import/export |
| Microphone (RECORD_AUDIO) | used only for the in-app microphone input test |
| Notifications / foreground service | background notices while downloading or playing |
| Wake lock, vibration, sensors (gyroscope, etc.) | keep running and motion controls while playing |
| Network and network state | login, downloads, update check |

## 5. Third parties

Those third-party services process requests under their own privacy policies; this fork does not control them.

## 6. Feedback

https://github.com/3d5028/ForkFromZth/issues
