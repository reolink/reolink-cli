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

`audio volume` is the master; `audio config.volume` is per-profile. When the user says "volume N" they usually mean master.

```bash
reolink-cli --camera front-door audio config get
reolink-cli --camera front-door audio config set --volume 80
reolink-cli --camera front-door audio volume get
reolink-cli --camera front-door audio volume set 70        # master, 0-100
reolink-cli --camera front-door audio mute                 # alarm-audio only
reolink-cli --camera front-door audio unmute
reolink-cli --camera front-door audio replies              # list quick-reply clips
```

## Privacy Masks

Region JSON: array of `{x, y, width, height}` as `0.0`–`1.0` fractions of the frame (same convention as the PTZ guard rectangle). Always `get` first to see current layout before editing.

```bash
reolink-cli --camera front-door privacy mask get
reolink-cli --camera front-door privacy mask set --enable
reolink-cli --camera front-door privacy mask set --enable --json '[{"x":0,"y":0,"width":0.5,"height":0.5}]'
reolink-cli --camera front-door privacy mask set --disable
```

Disabling removes masking — previously hidden regions go into recordings. Warn user.
