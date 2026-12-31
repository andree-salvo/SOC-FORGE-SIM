# Save format and migration plan

SQLite state(id INTEGER PRIMARY KEY, data TEXT) has one active row with id 1. JSON p holds profile, goal, rank, XP, history, seen keys, skills, promotions and rules. JSON w holds the active shift UUID, elapsed seconds, wall checkpoint, sequence, logs, cases, audit, pause and impact. Cases include private scenario state, evidence, notes, actions and chat. Reports include scored rows and handover. The original schema has no version column.

Use additive optional JSON fields with legacy defaults. Do not reset history, rescore old cases or regenerate existing shifts. No SQL migration is needed for timing. Preserve the existing Operations to Independent compatibility mapping. A pre-expansion backup belongs with the matching source revision.

Before normalization, version the schema and build a separate database from a verified snapshot. Key cases by shift UUID and local case number, events by shift UUID and sequence, rewards by unique grant ID. Index event time and asset. Compare counts, evidence, chat, XP and open investigations before cutover. Roll back using the untouched original. Do not run older code on a live extended shift.

## Additive fields in the expansion build

New worlds store duration and interval in seconds, schedule, maintenance boundaries, integer speed, offline policy and private cursor and recent action IDs. Missing timing fields preserve the original 1800-second lab at 1x with 60-second queue checks and elapsed catch-up. A missing cursor initializes on the next draw. World IDs remain random and independent of event generation.

Optional p.searches holds eight applied filters. Cases add archived, reported, room and escalation fields. New evidence includes custody metadata. A digest is SHA-256 over UTF-8 JSON.stringify of the unmodified event. New sealed rows retain chats and room transcripts. Legacy records with no custody or transcript remain readable. All additions use the existing SQLite row. No tables were dropped or rewritten for the upgrade.

## Dashboard history

Newly sealed report rows retain host, severity, start and closed when available. These are copies of existing case values used to reconstruct the dashboard history. Old rows are not backfilled. There is no SQL migration or XP recalculation. Browser preferences socCompact and socGroups store sidebar choices.
