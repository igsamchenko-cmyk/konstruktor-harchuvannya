# Portable data format

JSON exports use schema version `2`. Shared URL payloads use compact schema version `5`. Version 4 links still open when their menu is compatible with the current catalog. Version 4 client menus have substitutions disabled because those links did not carry reliable exclusion data.

## JSON backup

Top-level fields:

- `v`: schema version;
- `profile`: bounded profile and medical-screening values;
- `settings`: generation settings, exclusions, and sanitized meal times;
- `days`: seven days of meal components;
- `weights` and `checkins`: normalized progress records;
- `note`, `done`, and `activeDay`: specialist note, completion checklist, and current day;
- `ui`: display mode and whether a legacy client program has substitutions disabled;
- `customProducts`: sanitized custom food records;
- `exportedAt`: ISO timestamp.

Imports are allowlisted. Unknown object properties are ignored; strings and collections are size-limited; numeric settings are clamped to UI-supported ranges; product IDs and checklist keys must match their expected shapes. Unsupported versions and invalid meal structures are rejected before replacing the open program. Version 1 and unversioned backups that contain an identifiable profile and settings remain supported. Older flat exclusions are migrated.

## Compact shared payload

Compact keys are `p` (profile), `s` (settings), `d` (days), `n` (note), `m` (mode), and `c` (custom foods). The outer URL marker identifies raw or deflate-raw encoding. Encoding is compression, not encryption.

The simplified-view variant deliberately omits identifying, medical, and progress-history fields. It carries the effective exclusions in `s.excluded` without preset names or reasons. See [PRIVACY.md](PRIVACY.md).
