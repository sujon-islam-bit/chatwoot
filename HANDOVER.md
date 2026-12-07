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
- 2026-12-07 — Two config commits made to this fork during setup (compose only, NOT app code): 4009192 removed an empty POSTGRES_PASSWORD line from the postgres service; f3d0817 added env_file: .env to the postgres service so it reads Coolify env values. — Zara- 2026-12-07 (later) — Plan B compose resource created in Coolify from this fork's docker-compose.production.yaml (prebuilt images). Containers were started MANUALLY via SSH in Coolify's saved service dir (/data/coolify/services/<id>) because the panel kept timing out on the overloaded 1 GB server. Fixes applied to the service .env on the server: added POSTGRES_HOST=postgres, POSTGRES_USERNAME=postgres, POSTGRES_DATABASE=chatwoot (the compose's postgres creates DB "chatwoot"). Rails then connected to the DB and reached `rails s` exec, but the box (1 GB RAM + 2 GB swap) is too overloaded for Rails to finish booting; a compose up command wedged and SSH began refusing connections. Next step: reboot the instance, then `docker compose up -d postgres redis rails sidekiq` (skip "base" — it restart-loops on `irb`). Chatwoot NOT live yet; chat.thealgorithmai.com still down. Root cause is server size, not config. — Zara
- 2026-12-07 (afternoon) — After a reboot + clean restart, Rails STILL never finished booting. Diagnostic (docker stats / dmesg / uptime): load average 7–9.5 on 2 vCPU; the Coolify container itself burns ~192% CPU, starving everything else; Rails sat at ~78 MB and never printed Puma/Listening output; NO OOM kills in dmesg. Verdict: CPU starvation by Coolify on the 1 GB / 2 vCPU box — config is correct, server is too small. **Sujon's decision: Chatwoot PARKED until AWS approves the bigger Lightsail plan (case 179658716900864); containers stopped, config + data stay on disk ready. FreeScout was offered as a lighter interim desk — not picked.** — Zara
