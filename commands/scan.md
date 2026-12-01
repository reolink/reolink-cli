---
description: Discover Reolink devices on the local network (UDP broadcast, 2s)
---

Container mode: use the installed Docker-backed CLI entry on PATH. Otherwise, when `REOLINK_CONTAINER` is set, run the CLI commands below through the packaged `scripts/run-cli.sh` (`run-cli.cmd` on Windows), preserving their arguments. This operates on the selected container, not a native installation.

Run `reolink-cli discover --output json` and parse the `data.devices[]` array. Report each device as one line:

```
<host>  uid=<uid>  "<name-from-scopes>"
```

For `remoteUid` records without a host, say “UID scan result; IP unknown”. This
does not establish remote connectivity or an off-LAN location. Do not invent
missing names or addresses, or treat saved registry entries as scan results.

For an unavailable command or an empty scan, follow
`skills/reolink-cli/references/setup.md#discovery`. Do not initialize config or
run `device import` for a scan-only request. A scan is a snapshot, not a complete
inventory: sleeping devices, packet loss, and broadcast boundaries can hide devices.
