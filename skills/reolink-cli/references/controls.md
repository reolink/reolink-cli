# Display & Peripherals: Light / Image / OSD / Audio / Privacy

## Light

Status-LED = small body LED. IR = invisible night-vision. Spotlight = the device's manual white-light override. Whiteled = the floodlight task that owns the same bulb (mode, brightness, colour temperature).

`light spotlight set --enable` is a manual override, **not** a lasting "on":
on a floodlight camera the light task keeps running and turns the lamp off
again when its alarm window ends. For light that stays on, set a steady mode
(`--alarm-mode 2` always on at night, `3` schedule, `7` lighting).

```bash
# IR LED (night vision)
reolink-cli --camera front-door light ir get
reolink-cli --camera front-door light ir set --state auto    # or on / off

# Status indicator LED
reolink-cli --camera front-door light statusled get
reolink-cli --camera front-door light statusled set --state off

# Spotlight (manual on/off; `--duration` is deprecated — see
# `light spotlight set --help`. For repeated flashes: `light spotlight blink`)
reolink-cli --camera front-door light spotlight set --enable
reolink-cli --camera front-door light spotlight set --disable

# Floodlight task: mode, brightness, colour temperature
reolink-cli --camera front-door light whiteled get
reolink-cli --camera front-door light whiteled set --alarm-mode 2            # always on at night
reolink-cli --camera front-door light whiteled set --enable --brightness 80 --detect-type people,vehicle
reolink-cli --camera front-door light whiteled set --color-temp 30           # 0..100 extremes; tunable-white models only (confirm which end is warm)
reolink-cli --camera front-door light whiteled set --duration 180            # seconds the lamp stays on after a trigger

# Anything else the task reports is writable through one JSON patch
reolink-cli --camera front-door light whiteled set --alarm-mode 3 \
  --json '{"schedule":{"startHour":19,"startMin":30,"endHour":5,"endMin":45}}'
reolink-cli --camera front-door light whiteled set --json '{"scheduleList":{"items":[{"enable":1,"daymap":97,"action":1,"timeStamp":1,"time":{"year":2026,"month":11,"day":24,"hour":20,"minute":30,"second":0}}]}}'
```

`light whiteled get` returns the whole task; `null` means the model does not
report that field, and a read-only key in a patch is rejected by name.

## Image

`image tune` uses 0–255 (128 = neutral). If the user says "60%" → `~160`. Call it out so they can correct.

```bash
# Flip / mirror
reolink-cli --camera front-door image flip get
reolink-cli --camera front-door image flip set --flip
reolink-cli --camera front-door image flip set --no-flip --mirror
reolink-cli --camera front-door image flip set --no-flip --no-mirror

# Tune
reolink-cli --camera front-door image tune get
reolink-cli --camera front-door image tune set --bright 140 --contrast 150
reolink-cli --camera front-door image tune set --bright 128 --contrast 128 --saturation 128 --hue 128 --sharpen 128
```

## OSD (On-Screen Display)

```bash
reolink-cli --camera front-door osd get
reolink-cli --camera front-door osd set --name "Front Door"
reolink-cli --camera front-door osd set --datetime --name-overlay
reolink-cli --camera front-door osd set --no-datetime
```

"Rename" is ambiguous — `osd set --name` changes the ON-SCREEN label. To rename the device as shown in the Reolink app, use `config set device-name` (see `setup.md`).

## Audio

`audio volume` is the master; `audio config.volume` is per-profile. A bare "volume N" means the master; use `audio config set --volume` only when the user names a profile.

```bash
reolink-cli --camera front-door audio config get
reolink-cli --camera front-door audio config set --volume 80
reolink-cli --camera front-door audio volume get
reolink-cli --camera front-door audio volume set 70        # master, 0-100
reolink-cli --camera front-door audio mute                 # alarm-audio only
reolink-cli --camera front-door audio unmute
reolink-cli --camera front-door audio replies              # list quick-reply clips
```

## Siren

`audio siren play` (cmd 263) is the manual ring-down — the app's siren button. It is loud and audible outside the property; confirm before running. The device self-stops after `--duration` seconds, or use `audio siren stop`.

```bash
reolink-cli --camera front-door audio siren play --duration 10
reolink-cli --camera front-door audio siren play --times 3 --wait   # stops explicitly, reports a receipt
reolink-cli --camera front-door audio siren stop
```

- `--wait` holds for the duration, then stops explicitly and reports `stoppedAt` + `stopAcknowledged`. Use it when you must be able to say the siren stopped, not just that it started.
- **A 400 from a battery camera behind a hub is not evidence about the hardware** — a sleeping child answers 400 exactly like an unimplemented command. The gateway retries (a camera idle >2 min needs ~3 attempts, ~1.6 s); `attempts` in the answer says which try got through. `info` → `channel.loginState` = `standby` explains a failure afterwards, but that field lags — it cannot pre-flight.
- Never tell a user their camera lacks a feature on the strength of a 400. `capabilities` answers that. Same rule for `light spotlight`.
- On one Home Hub 2 the siren was measured not to sound even when the command succeeds (`verified: false`). Never claim it sounded.
- "Siren when motion is detected" is a different feature: `audio siren task` linkage. It is often 405 on newer models; a config-get refusal there does not disable manual `play`/`stop`.

## Privacy Masks

Region JSON: array of `{x, y, width, height}` as `0.0`–`1.0` fractions of the frame (same convention as the PTZ guard rectangle). Always `get` first to see current layout before editing.

```bash
reolink-cli --camera front-door privacy mask get
reolink-cli --camera front-door privacy mask set --enable
reolink-cli --camera front-door privacy mask set --enable --json '[{"x":0,"y":0,"width":0.5,"height":0.5}]'
reolink-cli --camera front-door privacy mask set --disable
```

Disabling removes masking — previously hidden regions go into recordings. Warn user.

## Apply recipes

**`apply` recipes are one-shot.** For "set X to Y" intents, the `*** apply` subcommand does get → compare → (skip if idempotent) → set → verify internally and returns `{before, after, changed, verified}`. **Forbidden** running `get → set → get` manually, and **forbidden** running a separate `get` after an `apply` — the verify is already inside.

| Recipe | Replaces |
|---|---|
| `light ir apply --state auto\|on\|off` | manual ir get/set/get |
| `image flip apply [--flip\|--no-flip] [--mirror\|--no-mirror]` | manual flip get/set/get |
| `osd apply [--name] [--datetime] [--name-overlay]` | manual osd get/set/get |
| `detect motion apply [--enable] [--sensitivity N]` | manual motion get/set/get |
| `detect ai apply --type T [--sensitivity N]` | manual ai get/set/get |
