# FiestaSMP world before the 27 Nov restore

This repo is being made to keep a copy of the damaged world before it is replaced with the latest available restore point, `snapshot-2026-11-27-5`.

## What happened

FiestaSMP suffered severe griefing. The server owner reports hacked clients were used, and the server logs record destructive commands run with OP access. The logs do not establish a console breach. A CoreProtect rollback was attempted but stopped after 12 of 652 chunks; the map was still damaged.

Before the restore, we stopped the main server cleanly and saved the world files. This archive is the damaged pre-restore state, not a clean map.

## Capture

- Saved and stopped: 3 December 2026, 12:21 IST
- Source: the four world directories on the Oracle main server
- Directories: `world/`, `world_nether/`, `world_the_end/`, and `maintenance/`
- The world saves include player data, statistics, advancements, region, entity, and POI data where present.
- This capture was made after an emergency lag cleanup removed the extreme cow population from three entity chunks. The original entity-region file and three original external entity-chunk files are also kept under `recovery/pre-lag-cleanup/` so that pre-cleanup data is preserved separately.

## Restore point

The planned restore is the 27 November 2026 snapshot, `snapshot-2026-11-27-5`, from the four public world repositories. Restoring it will roll world data back to that date. Changes saved after the snapshot may be lost. The server must stay offline until the transfer and checks are complete.

## Scope and status

This repository contains world saves and the listed pre-cleanup entity files. It does not contain the server's plugin directory, server configuration, credentials, API keys, or tokens.

**Upload status: in progress. Do not use this archive as a restore source until `archive-manifest.tsv` is present and the final status says complete.**
