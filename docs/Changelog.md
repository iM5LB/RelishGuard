# Changelog

## 1.0.1

Stability, performance, and alerting fixes.

### Fixes

- Fixed a shutdown crash — the violation database now closes cleanly on disable instead of scheduling a task while the plugin is shutting down
- Fixed duplicate staff message on flagged joins — players with `relishguard.inspect` no longer also receive the generic punishment broadcast; the staff alert now includes the client brand
- Guarded the resource-pack status handler against double-flagging on repeated bad statuses
- Hardened all background task scheduling against shutdown races

### Performance

- Violation storage: thread-safe database access, bounded ~30s init retry (was an infinite 1s loop), safe no-op after close
- License heartbeat no longer stacks duplicate tasks on every `/rg reload`
- License signature key parsed once instead of on every validation
- Client/channel checks: detection lists pre-normalized per check (~4k fewer allocations per client registration packet)
- Anticheat hook: collapses per-tick scheduler tasks into one queued task per player
- Container-click monitor: punishment dispatch moved outside the per-player lock

### License

- Ops now get an in-game warning once per day during the last 3 days before license expiry (console warning included)

## 1.0.0

Initial release.

### Detection

- Client brand blacklist checks on join
- Plugin-message channel inspection with namespace matching
- Stealth anvil-rename translation-key probe (MC-265322) — runs on join, on demand, and on anticheat flags
- Inventory click-burst heuristic
- Per-mod enforcement toggles; legit QoL/map/camera mods allowed by default; shared libraries ignored entirely
- `relishguard.bypass` permission — records detections, skips punishment/Discord (default: op)

### Metrics

- Optional anonymous usage statistics via bStats (`metrics.enabled`, default `true`)

### Staff dashboard

- Paper Dialog UI: Players grid, Clients, Mods (search + pagination), Settings
- Inspect view: brand, channels, detected mods, live probe, violation log, kick/ban/ban-ip actions
- Settings: debug, auto-punish (kick/ban/ban-ip), auto-probe (join + anticheat flag), Discord webhook, language picker
- All dialog text localized via `lang/*.yml`

### Storage & integrations

- `config.yml` holds the license key and all runtime settings (Settings dialog writes back to it); SQLite `data.db` stores violations and mod toggles
- Discord webhook alerts
- PacketEvents packet layer; GrimAC anticheat bridge; Folia-compatible schedulers
