# HANDOVER — Chatwoot fork

**RULE (Sujon, 2026-12-07):** Work done on THIS repo gets written in THIS file, the same day —
what was done and the current state. No passwords or keys in this file, ever.

## Role of this repo
Sujon's frozen fork of Chatwoot (from chatwoot/chatwoot). Upstream updates are NEVER pulled (his order).

## State
- Not deployed yet. Planned: deploy on the agency server (Lightsail ringreply-main, Sydney) through Coolify FROM THIS FORK.
- Planned domain: chat.thealgorithmai.com (client inbox)

## Log
- 2026-12-07 — Fork created (code untouched) — Zara
- 2026-12-07 — First deploy attempt (source build via Application resource) got stuck pulling/building on the 1 GB server; cancelled. Server rebooted to clear the load. Old Application resource deleted (project RingReply kept, now empty). Deploy PAUSED by Sujon pending a possible move to the $24 / 4 GB plan; will resume as a Docker Compose resource from this fork (docker-compose.production.yaml, prebuilt image chatwoot/chatwoot:latest). — Zara
- 2026-12-07 — Two config commits made to this fork during setup (compose only, NOT app code): 4009192 removed an empty POSTGRES_PASSWORD line from the postgres service; f3d0817 added env_file: .env to the postgres service so it reads Coolify env values. — Zara