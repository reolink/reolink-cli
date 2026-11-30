# Events (Gateway)

Events are served from the gateway's in-memory ring buffer. **Must** have the gateway running and pass `--gateway-addr HOST:PORT` to every `events` subcommand.

## Rules

- **Must** start the gateway once before any `events` call: `reolink-cli gateway start --addr 127.0.0.1:9000 &`
- **Must** `login` once per gateway lifetime — gateway maintains the device session + cmd 192 alarm subscription in the background.
- **Forbidden** reporting "no events" to the user immediately after gateway startup; ring buffer takes seconds to populate and event flow depends on device activity.
- **Forbidden** mixing VOD `--type` vocabulary with event `--types`. They're different:
  - **Events**: `motion | people | vehicle | face | dog_cat | visitor | package | cry`
  - **VOD** (see [`media.md`](media.md)): `manual | sched | io | md | people | vehicle | face | dog_cat | visitor | other | package`
- Ring buffer capacity: 500 entries (FIFO). Old events get evicted.

## Query buffered events (snapshot)

```bash
# Last N
reolink-cli --camera front-door --gateway-addr 127.0.0.1:9000 events query --last 20
# Time window
reolink-cli --camera front-door --gateway-addr 127.0.0.1:9000 events query --since 1h
# Filter by type
reolink-cli --camera front-door --gateway-addr 127.0.0.1:9000 events query --since 1h --types motion,people
```

## Fleet-wide query

```bash
reolink-cli --tag outdoor --gateway-addr 127.0.0.1:9000 events query --since 1h --types motion
```

## Live stream (NDJSON)

```bash
reolink-cli --camera front-door --gateway-addr 127.0.0.1:9000 events stream --types people,vehicle
reolink-cli --camera front-door --gateway-addr 127.0.0.1:9000 events stream --timeout 60
```

## Stored history (device event log)

`events history` asks the device for its own recorded event log — a different store from the live ring buffer above.

```bash
reolink-cli --camera nvr --gateway-addr 127.0.0.1:9000 --channel 3 events history --since 7d
```

- Hub/NVR firmware that implements this query answers it; a standalone camera usually rejects the call. **RLN8-410 firmware v3.3.0.282_23103128 cannot serve this history on that build.**
- When the device does not implement the command the CLI reports **`NOT_SUPPORTED`** (exit code 6), not a generic device/protocol error, and names the alternatives.
- Fallbacks that work when the device does not serve this log: `vod alarms` (classified alarm-video index) for recording intervals, and `events query` for the live buffer.

## Event shape

Each item:
```json
{
  "timestamp": 1776765505,
  "channel": 0,
  "device": "192.168.1.58:9000",
  "eventType": "motion",
  "data": { "status": "MD", "aiType": "people", "aiTypes": ["people"] }
}
```

- `eventType`: normalized label — `motion | people | vehicle | face | dog_cat | visitor | package | cry | none | siren.on | siren.off | raw.cmd<N>`
- `status`: raw `<status>` from device (`MD` = motion detected; `none` = ended).
- `aiType` / `aiTypes`: AI classification (e.g. `people`).
- `siren.on` / `siren.off` come from the device's cmd 547 push — the only way to observe siren state (there is no siren GET).
- `raw.cmd<N>` items are other ambient state reports (PTZ param change, floodlight, sleep) — safe to filter out.

## Related

- [`detection.md`](detection.md) — detection rules must be enabled for event types to be emitted.
- [`notifications.md`](notifications.md) — separate mechanism (mobile push).
- [`gateway-http.md`](gateway-http.md) — consuming events via curl / browser (`GET /api/events`).
