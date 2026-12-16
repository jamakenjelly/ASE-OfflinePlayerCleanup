# ASE-OfflinePlayerCleanup

Automatically removes a sleeping player body after too many offline days, or immediately if the player transferred to another map. Tracks online/offline status, current map, and last-online time in a shared MySQL table across the cluster. Requires libmysql.dll, libssl-1_1-x64.dll and libcrypto-1_1-x64.dll next to the DLL.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Enables the plugin. Fully standalone - does not need PVPVE. Requires MySQL (below) to be configured; the plugin won't load without it, since tracking a player across every server in the cluster (online status,...
- `DebugMode`: Logs every online player and offline body found on every check (every CheckIntervalSeconds) - useful to confirm this is working, but noisy on a busy server since it repeats for every online player every check. Off by...
- `RemoveOfflineBodyAfterDays`: Removes a sleeping body after its owner has been offline this many consecutive days.
- `CheckIntervalSeconds`: How often (in seconds) to check online players and offline bodies.
- `MySQL`: Same MySQL server every other server in the cluster uses (can be the same database PVPVE uses, or its own - this plugin creates and owns its own table, offline_player_cleanup_players, either way). Requires...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/OfflinePlayerCleanup/` and run `plugins.load OfflinePlayerCleanup` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
