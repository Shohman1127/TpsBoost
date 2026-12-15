# TpsBoost

A performance optimizer for **Paper 1.21.11 through 26.3**. It trims the work that causes lag, tunes your server settings, and keeps its required plugins installed and up to date.

**Author:** Shohman

## Install
1. Put `TpsBoost-1.0.0.jar` in your server's `plugins/` folder.
2. Start the server.

On startup, TpsBoost downloads any required plugins that are missing and loads them without a restart. Then it checks for updates about once an hour.

## Required plugins
TpsBoost installs and keeps these up to date:

| Plugin | Downloaded from |
|---|---|
| PacketEvents | Modrinth |
| ProtocolLib | GitHub releases |
| WorldEdit | Modrinth |
| WorldGuard | Modrinth |
| LibsDisguises | Official build server |
| PvP Clumps | Modrinth |
| OptiCore | GitHub |

It only downloads a plugin that's missing, or whose file on its source has changed.

## Live optimizations
These run while the server is online:

- **Far-mob AI pause:** mobs more than 48 blocks from every player stop pathfinding and targeting. They resume when a player gets close. Named mobs, tamed pets, bosses and villagers are never paused.
- **Entity caps per chunk:** limits TNT, falling blocks, minecarts, armor stands, item frames, arrows, XP orbs and similar entities in each chunk.
- **Mob farm limit:** stops natural and farm spawns once a chunk holds 25 mobs of one type. Tamed pets are not counted.
- **Ground item clear:** removes dropped items and XP orbs on a timer, with chat warnings beforehand. Renamed items are kept.
- **Dynamic view distance:** lowers view and simulation distance when TPS drops, and raises them again once TPS recovers. It also lowers them early when many players are online.
- **Emergency mode:** when TPS falls very low, it clears ground items, halves the entity caps, shortens the AI range, and warns staff. It turns off once TPS recovers.

## Server settings
On first start, TpsBoost tunes these files for performance. It backs up each file before changing it:

- `server.properties`: view and simulation distance, network compression, chunk writes, entity broadcast range
- `bukkit.yml`: spawn limits and spawn timing
- `spigot.yml`: item and XP merge radius, entity activation and tracking ranges, despawn rates
- Paper world defaults and global settings: chunk saving, entity limits, redstone implementation, tick rates

Backups are saved in `plugins/TpsBoost/backups/`.

## Configuration
Every feature can be turned on or off and tuned in `plugins/TpsBoost/config.yml`. This includes the auto-update interval, the AI range, the entity caps and the emergency thresholds.

## Requirements
- Paper (or a fork) 1.21.11 through 26.3
- Java 21
