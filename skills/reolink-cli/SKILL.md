---
name: reolink-cli
description: "Operate Reolink cameras via the installed CLI (JSON) and gateway: discovery, snapshots, preview, PTZ, lights, audio, detection, recording, storage, Hub/NVR, events and firmware. Trigger on Reolink or camera questions about a missing picture, connection failure, stutter, false alarms or firmware upgrade. Not for other brands or general networking."
metadata:
  openclaw:
    requires:
      bins: ["reolink-cli", "reolink-gateway"]
    emoji: "📷"
    always: false
---

# Reolink Camera Operator

## Overview

Primary surface: `reolink-cli` (JSON stdout by default). Claude Code also loads the local MCP server declared in its manifest; other hosts do not need MCP for these CLI workflows. Do not start a second MCP server for CLI tasks. When the user needs non-CLI access (a browser, an HTTP client, another language), point them at the gateway's `POST /api`.

**Discovery is read-only:** for “what devices are on my local network?” or “find cameras on my LAN”, run `reolink-cli discover --output json`. It needs neither a gateway nor config initialization. `device list` lists saved entries, not current discoveries; `device import` writes the registry and is only for requests to register devices. For missing commands, empty scans, or UID-only results, use [Discovery](references/setup.md#discovery).

**Slash commands (Claude Code only)** — prefer these for fixed/single-action intents; skip the intent-mapping overhead:

| Slash | Equivalent | When to use |
|---|---|---|
| `/reolink-cli:status` | `reolink-cli status` | user asks about current state / dashboard / "how are things" |
| `/reolink-cli:features` | `reolink-cli features` | user asks what the plugin can do / "what can it do" |
| `/reolink-cli:scan` | `reolink-cli discover` | scan local network / "scan". **Finds only devices that are awake and have their own LAN address** — a sleeping battery camera does not answer (the responder lives in the main application, which is powered down), and a camera paired to a hub/NVR has no address at all: use `device expand <parent>` for those. |
| `/reolink-cli:devices` | `reolink-cli device list` | list registered cameras |
| `/reolink-cli:cache-clean` | `reolink-cli cache clean` dry-run→apply | clear old snapshots / "clear cache" |
| `/reolink-cli:update` | `reolink-cli self-update` | upgrade to the latest release (checks GitHub, no-op if current) |
| `/reolink-cli:uninstall` | `reolink-cli setup --uninstall --purge --no-interactive` | complete uninstall |

**Claude Code runtime:** **Must** use the slash command when the intent matches one of these seven exactly — faster and deterministic. Other agents have no plugin slash commands: run the equivalent `reolink-cli …` directly. **All agents:** fall back to skill-driven CLI chaining for compound/fuzzy intents ("announce when a person is detected").

**The gateway is mandatory for almost every control command.** The CLI routes through `127.0.0.1:9000` by default (set in `config.toml` under the platform config dir — `~/.config/reolink-cli/config.toml` on Linux, `~/Library/Application Support/reolink-cli/config.toml` on macOS, `%APPDATA%\reolink-cli\config.toml` on Windows — as `gateway-addr`). If you see `gateway connect failed: Connection refused`, the gateway isn't running — start it once:

```bash
reolink-cli gateway start --addr 127.0.0.1:9000 &
```

Works **without** the gateway: `device add|list|update|remove|resolve|show`, `config init`, `discover`, `ping`, `features`, `doctor`, `cache status|clean` — everything that reads local config or talks to the network directly. (Verified by running each with no gateway listening.) Everything else (`login`, `info`, `config get/set`, `image`, `osd`, `ptz`, `detect`, `light`, `audio`, `preview`, `snapshot`, `vod`, `events`, `users`, `system reboot`, `system upgrade`) needs the gateway up.

**Envelopes** — parse `.ok` on CLI, `.status` on gateway:

| Surface | Success | Error |
|---|---|---|
| CLI | `{ok:true, command, protocol, data}` | `{ok:false, error:{code, message, retryable}}` (stderr) |
| CLI batch | `{command, summary, results:[{camera, host, ok, data, error}]}` | per-target `ok` |
| Gateway `/api` | `{status:"success", data}` | `{status:"error", code, message}` (HTTP status == code) |

`references/` has topic-scoped recipe files. **Must** load only the one matching your task — `references/index.md` is the router. `references/troubleshooting.md` has diagnosis decision trees for failures.

## Ground Truth (Binding)

**Forbidden** stating or implying as factual: device reachability, login state, configuration values, capabilities, detection/AI types, event counts, VOD file existence, user accounts, or any observable camera state — **except** when derived from the JSON output of an **executed** `reolink-cli` command or gateway `POST /api` response within the current task.

**Forbidden**: demo-style lists, guessed layouts, synthetic values, fake success after errors/timeouts, prose/JSON mimicking CLI output without a real response, or "the device has X" when no `get`/`info`/`inventory`/`capabilities` has run.

**Must** when data is missing: state what's missing and the cause (no camera registered, gateway down, auth failed, device offline), then take one concrete recovery step (from Error Recovery table) or ask a single clarifying question. **Forbidden** padding with plausible-sounding defaults.

## Intent Interpretation

Resolve ambiguity before picking a command. If still unclear, **ask with options**.

| User says | Command | Why / caveat |
|---|---|---|
| add a user | `users add` | Device account, NOT a CLI camera entry |
| add a camera | `device add` for a local entry; `hub add` to pair a real child to a Hub | Ask which operation if unclear; see `references/setup.md` |
| remove / unbind a Hub child | `hub remove` | Real unbinding, distinct from local `device remove`; set a new standalone password and inspect channels afterward |
| change password | `users passwd` (default) OR `device update` (CLI creds) | Ask which |
| blinking light | `light statusled` | Body LED |
| night vision | `light ir` | Invisible IR LED |
| spotlight | `light spotlight` (manual override) OR `light whiteled` (the floodlight task: mode / brightness / colour temp) | Same bulb. "Keep the light on" is a whiteled mode (2/3/7), not `spotlight --enable` — the task turns a manual on off when its alarm window ends |
| too dark | `image tune --bright` first, check `light ir get` if night | Image tuning, not spotlight |
| day/night mode / color night vision / black and white | `image night-vision set --mode auto\|color\|bw` | ISP day/night mode, not the IR lamp |
| upside down | `image flip set --flip` | Vertical |
| mirrored | `image flip set --mirror` | Horizontal |
| mask | `privacy mask` | Read current regions first |
| polygon mask | `privacy polygon` | a model without the command reports NOT_SUPPORTED |
| privacy mode / camera asleep / standby | `privacy mode` | reports NOT_SUPPORTED; `remoteAbility` is advisory |
| rename | `osd set --name` (on-screen) OR `config set device-name` (app) | Ask which |
| restart / reboot | `system reboot` | 30–60s offline |
| upgrade / flash firmware / OTA | `system upgrade <file.pak>` | ⚠️ bricking risk. Hub/NVR child: select its `--camera` alias from `device expand`, or the parent with `--channel N` (0 included). Without a flag or alias channel, upgrades the parent/device. Match model+hw_ver via `info` (`channel.device` for children); GATEWAY reads the LOCAL file. Detail in `references/admin.md` |
| factory reset | — standalone; `system upgrade --factory-reset` resets *during* a flash | Standalone reset not in CLI; ask user to use Reolink app |
| kick off | `users remove` (permanent) OR `users passwd` + `system reboot` (evict session) | Active sessions survive `users remove` until reboot |
| snapshot | `snapshot [--file PATH]` | JPEG. **Parent directories are auto-created** by the binary (since v0.5.0) — do NOT pre-`mkdir -p` the destination. Same for `vod download` and `preview capture --file`. |
| **slow / how long / time taken / performance / latency / benchmark** | **`benchmark [--iterations N] [--phases ...] [--reuse-session]`** | Per-phase p50/p95/p99: connect, login, info, snapshot. `--reuse-session` for warm-path. Detail in `references/index.md`. |
| **cpu / memory / device load / is the camera overloaded / stuttering** | **`config get performance`** | Live reading from the device: `cpuUsedPercent`, `codeRate`, `netDataRate`. Read-only and instantaneous — two calls a second apart legitimately differ. Not every model implements it; those answer a device-level rejection. Distinct from `benchmark`, which times the **client** round trip, not the camera. |
| **rtsp / rtmp / flv address / stream URL / HA / Frigate / go2rtc / VLC** | **`stream url [--kind rtsp,rtmp,flv] [--stream main,sub,ext] [--with-auth]`** | Default `--kind rtsp --stream main`. `--with-auth` is for the user to run in a local terminal, never through an AI tool call. NVR: `device expand` then `--tag <nvr>`. Detail in `references/media.md`. |
| nvr with 8 channels / RLN sub-cameras / channel N / **cameras paired to a Home Hub** | `device expand <parent-name> [--yes \| --names A,B,C]` | Any parent — RLN NVRs and a Home Hub alike. Registers one entry per populated channel, tagged with the parent name; after: `--tag <parent>` fans out. **This is the only way to reach a battery camera paired to a hub** — it has no address of its own, so `discover` cannot see it. |
| command rejected 400 / "model doesn't support it" / battery camera on a hub / first command after a pause | Nothing — the gateway already retries. `attempts` in the answer says which try got through (3 is normal after a pause, 1 during a burst) | A battery child behind a hub sleeps and then rejects commands with a bare 400, indistinguishable from unsupported. **When** it sleeps is not predictable from idle time alone (one day's readings said ~2 min; later overnight windows found it awake), so do not try to pre-empt it. What is consistent: a sleeping camera costs a flat 3 attempts (~1.6 s) to wake, and the refused request is itself the wake. If it still fails after the budget, `info` → `channel.loginState` = `standby` explains it — but **that field lags**, so it explains a failure, it cannot pre-flight one. |
| dual-lens / two lenses / bullet+PTZ in one camera / wide and telephoto / second lens | `info` first (`channel.views`, `channel.dualLens`), then `--view N` on config commands | `--view` is a **third** axis: `--channel` picks the camera, `--view` picks the lens, `--stream` picks that lens's encoding profile. Verified per-view: `encode`, `privacy mask`, `detect motion`, PTZ. **Not** per-view: `snapshot` (device answers 400 for view≥1), `preview`/`stream url` (protocol has no selector — these now **reject** `--view N` rather than silently handing back view 0), image/ISP (shared). Default 0 = the only view an ordinary camera has. |
| **preview / take a look / watch N minutes / watch live** | **`preview play`** (opens ffplay window) | **DEFAULT to `play`, not `capture`.** User wants a live window, not a file. |
| record N seconds / save a clip / save it | `preview capture --packets ≈N×fps` | Only when user explicitly says save / record / export. Packet count, not seconds: N × the stream's real fps (`encode get`); defaults ~25 main / ~10 sub |
| 60-second preview (ambiguous!) | If user says "preview for N seconds/minutes" → `preview play --packets N×fps`. If user says "record N seconds" → `preview capture`. Ask if truly unclear. | Default to `play` when the verb is "preview/watch", `capture` only when the verb is "record/save/export" |
| volume | `audio volume set` (master) | Ask if they mean mute: `audio mute` |
| mute alarm | `audio mute` | Alarm audio only, not preview |
| **siren / alarm sound / sound the alarm / scare them off / make it beep** | **`audio siren play [--duration N \| --times N] [--wait]`** | Loud and side-effectful — confirm first. A 400 from a battery camera behind a hub is not evidence the model lacks a siren; `capabilities` answers that. "Siren when motion is detected" is `audio siren task` linkage, not `play`. Full caveats, retry/standby behaviour and the `--wait` receipt: [controls.md#siren](references/controls.md#siren). |
| **arm / disarm / away / at home / i'm leaving / scene mode / stop recording while i'm in** | **`scene set <id>`** (`scene list` for the ids, `scene set --schedule` to hand back to the timetable) | Hub/NVR only. One switch re-arms every channel — it does **not** touch per-camera detection config. `scene show` first: `currentSceneId` 0 means the timetable is driving. Detail in `references/scene-mode.md`. |
| **resolution / bitrate / fps / frame rate / h265 / h264 / stream quality / make the stream smaller** | **`encode set --stream main\|sub\|third ...`** | **Run `encode capability` first** — a value the device does not advertise comes back as a bare 400. `stream url` is unrelated (that only builds a playback URL). |
| person detection | `detect ai --type person` | Check `device inventory --capabilities` first |
| vehicle | `detect ai --type vehicle` | Not all models |
| **fix false alarms / tune sensitivity / cobwebs / moving shadows / missed detections** | **Autonomous Calibration Workflow** | See `references/surveillance-tuning.md` for goal-driven loop instructions. Ask clarifying questions first. |
| turn on recording | `record schedule set --enable` | |
| battery doorbell / external wired power / adapter mode | `config get power-mode` → `config set power-mode --value '{"mode":"adapter","dryRun":1}'` to check; omit `dryRun` to switch | Requires `batteryMode` bit8. Actual switch includes supply status readback; `powerSupplyStatus=normal` confirms adapter mode. ACK or `adapterStatus` alone is insufficient. 426=insufficient power, 427=not wired, 428=empty battery. See `references/setup.md`. |
| record config / recording params / pre-record seconds / clip size | `record config get` | Read-only; cycle / pre/post record / package time |
| SD card / storage card / capacity / free space | `storage status` | Read-only; totalGB / remainGB / formatted / mounted |
| manual record / record now / start recording | — | **Not supported** on Reolink IPCs; fall back to `record schedule set --enable/--disable` |
| download yesterday / download recording | `vod search --since 24h` → `vod download NAME` | |
| download 09:45–09:55 / just that clip / a time range | `vod download --from 2026-09-02T09:45:00 --to 2026-09-02T09:55:00` | Camera-side cut — do NOT download the whole hour and trim |
| any alarms / any alarms today | `events query --since 24h` | Requires gateway |
| event history further back than the live buffer / what happened last week / hub event log | `--channel N events history --since 7d [--types people,motion]` (hub/NVR only) | Reads the device's recorded event log, not the ~500-entry live ring. Standalone cameras and some older hub/NVR builds do not serve it: the CLI reports `NOT_SUPPORTED` (exit 6) and points at `vod alarms` / `events query`. Empty list = no matching events; a hub can go briefly quiet after heavy use — wait ~30 s and retry at most once. |
| voice alert / voice announcement / announce when someone arrives / play voice when a person is detected | `audio talk` (see `references/voice-alert.md`) | PCM16 LE mono only; needs `capabilities.audioTalk=1` |
| detect X do Y / automation / event trigger / detect-then-do | **Must** `events monitor init/check/run` with TOML rule. **Forbidden** ad-hoc bash `while + events query` loops — see `references/event-monitor.md`. |
| is the monitor running / has a rule fired / monitor status / what fired recently | `events monitor status` (pid + cursor + lastFires + per-rule `expired`/`secondsRemaining`) or `events monitor history --last N [--rule NAME] [--since 30m]` | Inspect the running daemon without restarting. Filters apply **before** `--last`, so `--rule watch --last 20` is that rule's last 20 fires, not whatever survives the global tail. |
| watch this camera for the next 30 minutes / temporary rule / bounded monitoring task | add a rule with `expires_at = "<RFC 3339 or Unix second>"`, `events monitor reload`, then read back with `events monitor history --rule NAME` | Absolute time only — a relative `"30m"` would restart its countdown on every reload. Expiry stops the rule firing; it does **not** rewrite the rules file, and captured history is kept. |
| apply edited rules / reload rules | `events monitor reload` (Unix SIGHUP) | Re-reads TOML without dropping cursor. Invalid TOML keeps old rules + logs warn. On Windows, stop + run again — SIGHUP is Unix-only. |
| what can it do / what features / what's supported / `what can this CLI do` / what's new | `reolink-cli features` (add `--output text` for human view) | Lists installed commands + highlights since v0.2.8 + XDG paths. **Must** run this first to gate which subcommands exist on the user's binary |
| how much disk used / cache size / cache usage | `reolink-cli cache status` | Inspect the cache dir (`doctor` prints it) by category (snapshots/audio/captures/downloads/logs) |
| current status / how are things / system health / overview / dashboard | `reolink-cli status` | Fleet + gateway + events-monitor + cache. `--camera X` to include recent events. |
| is the gateway running / gateway status | `reolink-cli gateway status` | 500ms TCP probe; on `[DOWN]` prints exact `gateway start` to run. |
| check / diagnose / doctor / what's wrong / sanity check | `reolink-cli doctor` | 9 offline checks (binary, dirs, config, registry, perms, gateway TCP). Use FIRST when user says "broken". |
| tab completion / shell completion | `reolink-cli completions {bash\|zsh\|fish\|powershell\|elvish} > <path>` | Re-run after `self-update`. |
| **first-time setup / configure camera / set up reolink / how to use after install / how to get started** | **`reolink-cli config init`** then **`device add`** | `config init` writes default gateway addr; `device add <alias> --host <ip> --user admin` registers the first camera (password via prompt or `--password-stdin`). Then `--alias <name> login` to verify. |
| **uninstall / delete / remove reolink** | **`reolink-cli setup --uninstall --purge --no-interactive`** | **Confirm first — `--purge` irreversibly deletes the camera registry.** Drop `--purge` to keep config/cache/state. `--no-interactive` declares that deletion was intended; do not add it to make an error go away. Agent-dir, tarball and side-by-side caveats: [setup.md#uninstall](references/setup.md#uninstall). |
| skill stale / plugin cache stale / refresh skill | `reolink-cli plugin refresh` | Auto-detects agent (Claude Code / Codex / Cursor / Copilot / Gemini). Run when `features` reports `cache_state != in_sync`. |
| clean up / clear cache / delete old snapshots / clean cache | `cache clean [--older-than 7d] [--category X] [--apply]` | Dry-run by default — always preview first, run `--apply` only after the user sees the list |

## Workflow

**Container or remote gateway:** read [`references/containers.md`](references/containers.md)
first — Docker launcher / `REOLINK_CONTAINER`, MCP forwarding, media paths and the
agent-in-container notes live there. The native examples below assume a local gateway.

**Default: just run the command.** The gateway daemon caches auth across CLI invocations, so the agent doesn't pay ping+login per command. Most user intents map to **one** CLI call (`info`, `get`, `apply`, `snapshot`, `stream url`, …).

Use a documented command directly when its syntax is known. Consult the installed command's `--help` when syntax or version support is uncertain, or after a parser error. Before declaring a command unavailable, verify the executable and its complete help/error output in the same execution environment; do not infer absence from memory or truncated output. See [Discovery](references/setup.md#discovery) for the recovery steps.

**Must** batch a single user intent into one shell invocation when it needs multiple CLI commands — a PTZ sweep, snapshot before/after, "info + capabilities + storage status", or "doctor + benchmark". Chain with `&&` (or `;` to continue on error) inside one Bash call instead of N tool calls; each extra call costs a full agent turn (~2–3 s). This holds even when the commands are semantically distinct (`doctor` is local, `benchmark` hits the device): the user asked for both, so dispatch both in one line — `reolink-cli doctor && reolink-cli --camera X benchmark --iterations 3`. Prep checks for *unrelated* devices can still be parallel calls; the rule is *one intent → one invocation*.

**MCP server** (`reolink-cli mcp-server`, JSON-RPC over stdio): the fastest path
for repeated calls. Tool list and wiring: [`references/gateway-http.md#mcp-server`](references/gateway-http.md#mcp-server).

**`apply` recipes are one-shot:** `*** apply` does get → compare → (skip if idempotent) → set → verify and returns `{before, after, changed, verified}`. **Forbidden** manual `get → set → get`, or a separate `get` after `apply`. Table: [`references/controls.md#apply-recipes`](references/controls.md#apply-recipes).

**`ping` and `login` are NOT pre-steps. They are diagnostics.** The first command you actually need (`info`, `get`, `apply`, `snapshot`, …) does its own connect + auth via the gateway daemon. If that command's JSON has `error.code == "auth_required"`, re-run `login` once and retry. If it has `error.code == "connection_refused"` / `"timeout"` / `"no_route"`, that IS the same signal `ping` would give — no need to run `ping` again. **Forbidden** running `ping` followed by `login` followed by the real command on every turn; that's 3 round-trips for the work of 1. Only call `ping` standalone when the user explicitly asks "is camera X reachable?" or "why can't I connect?".

**Verify only when needed.** Re-`get` after a write **only** on capability-gated config SETs that can silently keep the old state (`light ir/whiteled/spotlight set`, `image flip/tune set`, `audio config`, `detect motion/ai set`, `osd set`, `encode set`, generic `config set`). **Forbidden** verifying after `apply` (already verified), `ptz move/stop/preset`, `system reboot`, `system upgrade` (confirm via `info` after the device reboots, not a re-`get`), `snapshot`, `preview *`, `stream url`, `audio mute/unmute/talk`, `audio siren play/stop` (a one-shot action, nothing to re-read), `vod download`, `users passwd`, `privacy mask set`. Full table in `references/troubleshooting.md#verify-rules`.

**Other safety rules** (kept verbatim — these break things if violated):

- **Target selectors are global options** (pre-subcommand). **Forbidden** positional. Priority: `--camera` > `--host` > `--uid` > env. Batch: `--tag`, `--cameras A,B`, `--all-devices`. **Must** pass `--channel N` for NVR.
- **Credential safety**: **Forbidden** `--password PLAIN` on argv. **Must** use `--camera <name>` (from `aliases.toml` 0600), `REOLINK_PASSWORD` env, or `--password-stdin`. If no camera registered and op isn't trivially read-only, ask user to run `device add` first.
- **Stored passwords are encrypted** (`RLENC1:…`, AES-256-GCM) with the key in `credentials.key` **beside the file that holds the password** (beside `aliases.toml` in every layout, including `--cameras-file`). Separate registry files have separate keys. A plaintext config converts on first use. **Forbidden** trying to read a password out of `aliases.toml` — it is ciphertext, and no command reveals it. Backing up or moving a config means copying the file **and** its `credentials.key` as a pair; with only one, passwords are unrecoverable — re-enter via `device update <camera> --password-stdin`. "Cannot be decrypted" means a missing or mismatched key, not a wrong password — do not retry with guesses. Full layout and pre-0.12.4 fallback: [setup.md#credentials-and-encryption](references/setup.md#credentials-and-encryption).
- **Pre-write read**: **Must** `get` current value before any write that's NOT covered by an `apply` recipe; confirm side effects from the table below; verify NVR channel.
- **Protocol**: leave `--protocol` unset — the default is what the whole supported fleet speaks.
- **Battery devices on LAN (transparent wake)**: when `--uid` is given without `--host`, the gateway automatically runs the BC3.0 §F.2 wake handshake on UDP 2026 before login (in LAN-only builds). **Forbidden** calling `reolink-cli wake` as a precondition — it is a hidden diagnostic command. **Must** just call `info` / `preview` / `ptz` / etc. with `--uid` and accept that the **first** call may take 2–8 s while the device boots; subsequent calls within the gateway session TTL reuse the live session and have no wake overhead.
- **Events monitor exclusivity**: when intent pairs trigger + action ("announce when a person is detected", "car detected → log"), **Must** use `events monitor init/check/run` with a TOML rule. **Forbidden** writing `while true; do events query…; done` shell loops — the rule engine already has debounce, parallel dispatch, SIGTERM draining, cursor bootstrapping, action-timeout, retry. See `references/event-monitor.md`.

## Global Options

Selectors `--host`/`--uid`/`--camera`/`--cameras`/`--tag`/`--all-devices`, `--user`/`--password`/`--channel`/`--view`, `--protocol auto`, `--output`, `--gateway-addr`, `--config-file`/`--cameras-file`; env equivalents `REOLINK_*`. `reolink-cli <subcmd> --help` is authoritative.

## Batch Operations

- **Must** keep the same selector throughout a workflow; **Forbidden** enumerating with `--tag` then switching to `--camera`.
- Batch output has per-target `ok`; a single failure doesn't fail the batch — **Must** check `summary.failed` and iterate `results[]`.

**Degenerate case:** a batch selector that resolves to exactly one device emits the **single-target envelope**; **Must** test `"summary" in response` before assuming `results[]`.

## Error Recovery

| Error | Cause | Next step |
|---|---|---|
| `reolink-cli: command not found` | Binary not installed (installing the skill does not install the binary) | Run the install snippet in `references/setup.md` → **Install the `reolink-cli` binary**, then retry |
| `gateway connect failed: Connection refused` | Gateway not running | `reolink-cli gateway start --addr 127.0.0.1:9000 &` then retry |
| `ping` returns `reachable:false` (`timeout`/`refused`/`no_route`) or `skipped` for a UID-only target | Not routable / wrong port / no route / expected for UID | Verify VPN/subnet/port; **do not** retry `login` on a timeout; proceed directly for `skipped` |
| `device unreachable` (retryable) | Net drop / device off / wrong port | Re-`ping`; check sibling |
| `auth required` / `invalid credentials` | Wrong creds | `device update`; admin-reset via Reolink app if locked out |
| `invalid params` | Caller bug | Fix request, don't retry |
| `unsupported` | Firmware lacks feature | `device inventory --capabilities` to confirm; skip |
| `Connection reset` after `system reboot` | Expected | CLI swallows this one; re-ping after 30–60s |
| Remote (UID) login timeout | First-connect warm-up | Retry with `--timeout-secs 15+` |
| `wake timed out after 3 attempts` / `acknowledged wake but did not report ready within 30s` | Battery device off-network, or MCU woke but Linux failed to boot | Verify same /24, UDP 2026, battery; **do not** retry tightly. Boot failure is physical — user must check the device |
| `no active session` (gateway) | Token expired | Re-login via `set auth.login` |
| HTTP 401/403 (gateway) | Missing/invalid/expired Bearer token | Re-login; 410 means an old v0.1.1 endpoint — use `POST /api` |
| `users remove admin` / `users passwd` permission error | Last admin, or a non-admin changing someone else | Don't; log in as admin |

## Command Reference

Full signatures and per-command caveats: [`references/commands.md`](references/commands.md); `reolink-cli <cmd> --help` is authoritative.

`discover`/`device`/`config` · `login`/`info`/`capabilities`/`system` · `preview`/`snapshot`/`benchmark`/`stream url` · `light`/`image`/`osd`/`audio`/`ptz`/`detect`/`encode`/`record`/`storage`/`vod`/`events`/`notify`/`wifi`/`users`/`hub`/`scene`/`privacy`

## Gateway HTTP API

`POST /api` + `Authorization: Bearer <token>`, body `{action, path, params}`; login is `set auth.login` → `{token, info}`. Streaming endpoints take `?token=`; **never** put `user`/`password` in a URL. HTTP recipes and MCP: [`references/gateway-http.md`](references/gateway-http.md).

## Privacy and authorization

Operate only cameras the user owns or is authorized to administer. Have users enter camera passwords in a local terminal prompt; never ask them to paste passwords, keys, or authenticated stream URLs into chat. Do not read credential files or request `--with-auth` in an agent tool call. Show only the device details the task needs. Before sharing a snapshot, recording or event history with the AI host or another destination, explain what will be shared and get authorization; inspecting one image authorizes that image only. Recipients, storage and deletion: `references/privacy.md`.

## Side-effectful commands

**Must** confirm with the user before running any of these; **Forbidden** executing them in a read-only flow.

| Command | Side effect |
|---|---|
| `ptz move|goto|patrol start|guard goto` | Physical motion |
| `light spotlight --enable`, `light whiteled --enable` | Bright visible light |
| `audio volume set` (high), `audio replies` | Loud output |
| `audio siren play` | Very loud alarm audible outside the property |
| `scene set` / `scene edit` | Re-arms every channel on the hub at once. `scene edit --tasks` **replaces** the task set, so a scene edited down to nothing records and notifies nothing (`references/scene-mode.md`) |
| `encode set` (resolution change) | Restarts the encoder — live preview / RTSP / NVR consumers drop |
| `privacy mask --disable` | Unmasks previously hidden regions |
| `hub add` / `hub remove` | Changes real Hub bindings; unbinding changes standalone credentials and can interrupt access or recording. Inspect channels and never retry blindly |
| `system upgrade` / `system reboot` | Flashes firmware (wrong model or interrupted power can brick it); reboot is 30–60s downtime and aborts in-flight work |
| `users remove|passwd` (others) | Affects login; session persists until reboot |
| `record schedule --disable`, `detect motion|ai --disable` | No new recordings / no push or LED trigger |
| `cache clean --apply` | Permanent file deletion under the cache dir — always preview with a dry-run first |

## Gotchas

- **NVR:** **Must** pass `--channel N`; wrong channel silently returns wrong config. **Must** verify via `device resolve` when uncertain.
- **Capability variance:** `detect ai --type` support differs per model. Battery cams may be `person` only. **Must** run `device inventory --capabilities` before scripting AI calls across devices.
- Empty `{}` response ≠ error on paths the device doesn't expose; argv wins over env for `--password`.
- Remote (UID) first connect is 10–15 s; **Must** bump `--timeout-secs 15+` when first-connecting a UID target.
- `preview capture` writes BC framing, not raw H.264 — ffplay needs `-f hevc|-f h264`. `preview play` already handles that.
- **Forbidden** running `events query` / `events stream` without `--gateway-addr` — it will fail fast with a clear error, but don't attempt it.
- Gateway tokens don't auto-refresh. **Must** re-login after long pauses or on HTTP 403.
- Batch cannot prompt mid-run. **Must** register cameras (with stored creds) before any batch operation.
- **Siren = `audio siren play` (cmd 263), never anything about "audio files".** The manual siren is a one-shot ring-down; a device refusal here almost always means the model genuinely lacks a siren, not a bad call. `audio siren task/enable` (the alarm-linkage config) reports **NOT_SUPPORTED on most current v3.x models** — if config-get reports not-supported, manual `play`/`stop` still works; don't conclude "no siren".
- **`encode set` is a full-stream rewrite (cmd 57).** The CLI already does GET→patch→SET so untouched streams are safe, but a value the device doesn't list is rejected with a plain device refusal — **Must** run `encode capability` first and pick a listed resolution/fps/bitrate. Changing resolution restarts the encoder, dropping any live preview/RTSP/NVR consumer.

## File locations

File locations (per OS; `doctor` prints them) and purge rules: [`references/setup.md#file-locations`](references/setup.md#file-locations). **Must** write artifacts under the CLI cache dir (Linux `~/.cache/reolink-cli/`, macOS `~/Library/Caches/reolink-cli/`, Windows `%LOCALAPPDATA%\reolink-cli\`).

## Launcher

Prefer `reolink-cli …`; in Claude Code use the plugin's bundled `scripts/run-cli.{sh,cmd}` launcher.

## References

Topic-scoped recipe files; **Must** load only the one matching your task:
`setup` · `media` · `privacy` · `controls` (light/image/OSD/audio + apply recipes) · `ptz` ·
`detection` · `recording` · `storage` · `notifications` · `events` · `event-monitor` ·
`voice-alert` · `admin` · `commands` (signatures) · `gateway-http` (+ MCP) ·
`troubleshooting` (failures, full intent map). `references/index.md` is the router.
Repo-only: `docs/cli-reference.md`.
