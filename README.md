# FiestaSMP world before the 27 Nov restore

This repo preserves the damaged map captured before FiestaSMP was restored from `snapshot-2026-11-27-5`.

## What happened

FiestaSMP suffered severe griefing. The server owner reports hacked clients were used, and the server logs record destructive commands run with OP access. The logs do not establish a console breach. A CoreProtect rollback was attempted but stopped after 12 of 652 chunks; the map was still damaged.

The main server was stopped cleanly and its saved world files were copied here before rollback. This is the damaged pre-restore world, not a clean map.

## Capture

- Saved and stopped: 3 December 2026, 12:21 IST
- Archive upload completed: 2026-12-03 16:27:10 IST
- Directories: `world/`, `world_nether/`, `world_the_end/`, and `maintenance/`
- Includes 37,802 files totaling 80,529,947,457 bytes (about 80.53 GB), plus the four pre-lag-cleanup entity files under `recovery/pre-lag-cleanup/`.
- World data includes player data, statistics, advancements, region, entity, and POI files where present.
- This capture followed an emergency lag cleanup that removed an extreme cow population from three entity chunks. The original entity region and three external entity-chunk files are also preserved separately.
- The repository excludes server configuration, plugins, credentials, API keys, and tokens.

## Verification

The published Git tree was compared against `archive-manifest.tsv` on 3 December 2026. All 37,802 world and recovery paths matched their recorded byte sizes and Git blob IDs; there were no missing files, extras, or mismatches. Verified data commit: `7c92715ced07e91a3478a5f3361093b9f39e1e19`.

## Restore point

The restore used the 27 November 2026 snapshot, `snapshot-2026-11-27-5`, from the four public world repositories. The four source commits are recorded in `capture-metadata.json`.

All 37,571 restored files other than `session.lock` matched their source Git blob IDs, with zero mismatches. The four `session.lock` files were omitted intentionally so the server could create fresh locks. The main service was observed active with its Java process running and TCP 25565 listening at 2026-12-03 17:40:17 IST; the queue service was also active. A real-client login has not been verified.

**Archive status: complete.** This archive preserves the damaged pre-restore state; it is not the clean restore source.
