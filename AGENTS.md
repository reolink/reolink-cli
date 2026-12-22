# Agent Setup — reolink-cli

Read this when an AI agent first encounters the plugin. Your job is to confirm the install, then operate cameras via the skill.

For container deployments, use the Docker-backed `reolink-cli` entry installed by `container/setup-container-cli.py`, or select `REOLINK_CONTAINER` and use the packaged `scripts/run-cli.sh` (`run-cli.cmd` on Windows). `REOLINK_DOCKER_CONTEXT` optionally selects a NAS context. Check the container CLI version and gateway rather than installing native binaries on the desktop. The gateway already runs under Compose: skip the native setup below. The repository distribution guide documents setup/checks, Docker contexts, and media retrieval. Read the container branches of update/uninstall commands before those actions.

For native deployments, if the binaries are not on disk yet, the one-line installer fetches them and verifies the download against the checksum committed to this repository:

```sh
curl -fsSL https://raw.githubusercontent.com/reolink/reolink-cli/main/install.sh | sh
```

**What you (the AI) should do, in order:**

1. **Part 1** — Verify the install (binaries on PATH, gateway reachable).
2. **Part 2** — Confirm the skill is loaded for your agent surface.
3. **Part 3–4** — Start the gateway and (first time only) add a camera.
4. **Part 5** — Echo installed versions back to the user.

If any step fails, do not silently continue — see **Part 6 — Troubleshooting** and surface the remedy.

---

## Part 1 — Verify CLI install

Both binaries should be at `~/.local/bin/` (or `%USERPROFILE%\.local\bin\` on Windows).

```sh
reolink-cli --version
command -v reolink-gateway
```

If `command not found`, the install prefix isn't on PATH:

```sh
# Unix
export PATH="$HOME/.local/bin:$PATH"
```

```powershell
# Windows PowerShell
$env:PATH += ";$HOME\.local\bin"
```

To **upgrade**, run `reolink-cli self-update` (macOS and Linux). It checks the
latest release, replaces both binaries in place, and is a no-op when already
current. On Windows it exits with the download link instead: the archive is a
`.zip` and a running `.exe` cannot be replaced in place, so upgrade there by
extracting the new archive and running `install.ps1`.

Re-running the one-line installer is an equivalent upgrade path on any platform,
and is idempotent — it overwrites both binaries in place.

---

## Part 2 — Confirm the skill is loaded

The plugin tree (`SKILL.md`, slash commands, skill references) is already on disk after the install. How your agent surface sees it depends on the agent:

| Agent | Skill path |
|---|---|
| **Claude Code** | `~/.claude/plugins/cache/reolink-cli/reolink-cli/<version>/` (auto-loaded by `/plugin install`) |
| **Codex / Cursor / Gemini / Copilot / other** | `~/.agents/skills/reolink-cli` — linked by `reolink-cli setup install --agents <agent>` or by `npx skills add reolink/reolink-cli` |
| **Reading the package directly** | `skills/reolink-cli/SKILL.md` next to this file |

The canonical skill reference is the local file `skills/reolink-cli/SKILL.md` inside this plugin tree. Upgrading replaces that file. There are no per-agent plugin manifests: those duplicated the same skill and made Codex list it more than once.

If the cached skill in your agent looks older than the local tarball plugin tree, ask the user to re-run their agent's plugin-refresh command (e.g. in Claude Code: `/plugin update reolink-cli`).

---

## Part 3 — Start the gateway

The gateway is mandatory for almost every control command. Start it once per session:

```sh
reolink-cli gateway start --addr 127.0.0.1:9000 &
```

Windows PowerShell:

```powershell
Start-Process -NoNewWindow reolink-cli -ArgumentList "gateway start --addr 127.0.0.1:9000"
```

If you see `gateway connect failed: Connection refused`, the gateway is not running — run the line above. The CLI's error message includes the exact start command for you, so you can paste it directly.

---

## Part 4 — First-time setup

### Initialize config

```sh
reolink-cli init
```

Creates `config.toml` and `aliases.toml` in the CLI config dir (`reolink-cli doctor` prints it) with secure permissions (0600). Skip if already done.

### Add a camera

Ask the user for the camera's IP address and admin username, then run:

```sh
reolink-cli device add front-door --host <camera-ip> --user <username>
# password is prompted interactively — never pass --password PLAIN
```

### Verify

```sh
reolink-cli --camera front-door ping
reolink-cli --camera front-door info
```

---

## Fixed-action entry points (per agent)

Each agent surface has a different way to trigger "known fixed actions" without going through AI intent mapping. The underlying shell command is always `reolink-cli ...` — the question is just how the user spells the shortcut.

| Agent | Fixed-action mechanism | Example |
|---|---|---|
| **Claude Code** | **Plugin-defined slash commands** (the seven listed below) — type `/` for autocomplete | `/reolink-cli:status` |
| **Codex** | No plugin-defined slash commands. Call the binary directly, or use natural language routed through the skill. | `!reolink-cli status` or "check current status" |
| **Cursor** | No plugin slash commands. Call the CLI or ask via the skill installed in `~/.agents/skills`. | `reolink-cli status` in terminal |
| **GitHub Copilot** | No extensible slash commands (`/explain` `/fix` `/tests` are platform built-ins, not pluggable). Call the CLI, or ask naturally via `.github/copilot-instructions.md`. | Natural language OR shell |
| **Gemini CLI** | No plugin slash commands. Skill installed in `~/.agents/skills`; speak naturally. | Natural language |
| **Any terminal** | Always the fastest (no LLM latency). | `reolink-cli status` |

### The seven slash commands (Claude Code only)

Once the plugin is installed in **Claude Code**, these seven deterministic commands are available in the chat — no natural-language phrasing needed. Type `/` to get autocomplete:

| Slash | Does |
|---|---|
| `/reolink-cli:status` | observability dashboard (fleet / gateway / monitor / cache / recent events) |
| `/reolink-cli:features` | what the CLI can do + example prompt phrasebook |
| `/reolink-cli:scan` | UDP-broadcast discover on local subnet |
| `/reolink-cli:devices` | list registered aliases |
| `/reolink-cli:cache-clean` | preview-then-delete artifacts in the CLI cache dir (`doctor` prints it; dry-run first; asks before `--apply`) |
| `/reolink-cli:update` | `reolink-cli self-update` — checks GitHub, replaces both binaries in place, no-op if current |
| `/reolink-cli:uninstall` | remove binaries (pass `purge` to also wipe user data) |

Slash commands run a single deterministic shell command — **no LLM intent mapping, no latency from AI thinking**. Use them when the intent is fixed ("show status", "scan the network"). For compound / fuzzy intents ("detect a person and play a voice alert"), keep talking to the skill in natural language — the AI maps that to the right chain of CLI commands.

**Why these seven aren't ported to Codex / Cursor / Copilot / Gemini:** those agents don't expose a plugin-defined slash command registry — only the host platform vendor can add slash commands (e.g., GitHub Copilot's `/explain`). Users on those agents have two equally-good paths: (a) type the CLI command directly (fastest, 0 AI latency), or (b) speak natural language routed through the skill. `reolink-cli features` prints a phrasebook of example prompts so non-Claude-Code users still see the exact intents the AI will understand.

## Uninstall

**Installed with the one-line installer?** There is no tarball, so use the
binary's own uninstall — this is the path most installations need:

```sh
reolink-cli setup --uninstall --no-interactive --agents none
```

It stops gateways started from this install prefix, removes both binaries, and
keeps config, aliases, cache and rules. Add `--purge` to wipe those too — that
deletes the camera registry and cannot be undone, so confirm it with the user
first.

`--no-interactive` is load-bearing, not decoration. Off a terminal — which is
every command an agent or a script launches — the uninstall refuses without it.
It is how the command tells the difference between a deletion someone meant and
one that a tool merely walked into; a documentation checker that executed the
commands it found in code blocks once wiped an installation this way.

On Windows it will report that it could not remove `reolink-cli.exe` and exit
non-zero: the OS locks a running image, so the binary running the uninstall
cannot delete itself. The message gives the one command that finishes the job.
This is expected, not a failure of the uninstall.

**Installed from the release tarball?** It ships `uninstall.sh` /
`uninstall.ps1`, thin wrappers around the same command:

```sh
# macOS / Linux — from inside the extracted tarball directory
./uninstall.sh
```

```powershell
# Windows — from inside the extracted tarball directory
.\uninstall.ps1
```

By default the scripts are non-destructive — they remove the installed binaries from `~/.local/bin/` but keep config, aliases, cache, and rules. To **fully purge** user data, pass `--purge` on both platforms — `./uninstall.sh --purge` / `.\uninstall.ps1 --purge`. (There is no `REOLINK_PURGE` environment variable; the wrappers only forward arguments.)

Both scripts stop running `reolink-gateway` / `reolink-cli` processes whose binary lives under the install prefix before removing. Foreign processes (elsewhere on disk) are listed with PID but not killed — decide case by case.

**Agent-side plugin registration is NOT removed by the scripts** — it lives in the host agent's config and must be done there:

| Agent | Command |
|---|---|
| Claude Code | `/plugin uninstall reolink-cli` then `/plugin marketplace remove reolink-cli` |
| Codex / Cursor / Gemini | Remove the skill: `npx skills remove reolink-cli`, or delete `~/.agents/skills/reolink-cli` |
| Copilot | Delete `.github/copilot-instructions.md` in each workspace that registered the skill |

## Part 5 — Report installed versions

After Parts 1–4 complete, run this block and echo the output back to the user so they can see exactly what's on their machine:

```sh
echo "--- reolink versions ---"
reolink-cli --version  || echo "reolink-cli: NOT ON PATH"
command -v reolink-gateway >/dev/null && echo "reolink-gateway: $(command -v reolink-gateway)" \
  || echo "reolink-gateway: NOT ON PATH"

echo "--- installed capabilities (machine-readable) ---"
# reolink-cli >= 0.2.8 ships a self-describing manifest. Parse this to gate
# command dispatch — don't invoke subcommands that aren't in .data.commands.
reolink-cli features --output json 2>/dev/null \
  || echo "(older binary — no 'features' command; check reolink-cli --help instead)"

echo "--- skill location (Claude Code) ---"
ls -d ~/.claude/plugins/cache/reolink-cli/reolink-cli/*/ 2>/dev/null \
  || echo "(not installed as Claude Code plugin)"

echo "--- cache usage (disposable artifacts) ---"
reolink-cli cache status --output json 2>/dev/null \
  || echo "(older binary — no 'cache' command)"
```

**Read `.data.commands`** from the `features` output before dispatching any subcommand. If a command in SKILL.md is missing from that list, the installed binary is older than the skill and the right response is to tell the user to run `reolink-cli self-update`.

The skill carries no version of its own — it is distributed with the release archive, so its version is that release. Compare `reolink-cli --version` against the latest release instead.

---

## Part 6 — Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `command not found: reolink-cli` | Install succeeded but `~/.local/bin` is not on `PATH` | `export PATH="$HOME/.local/bin:$PATH"` and add the line to `~/.zshrc` / `~/.bashrc` |
| `error: unsupported OS '<os>'` / `error: unsupported arch '<arch>'` (during install.sh) | No release archive is published for this platform — see [Platform support](README.md#platform-support) | Build from source, or open an issue asking for the target |
| `Error relocating …: __res_init: symbol not found`, or `not found` running a binary that plainly exists | A glibc archive on a musl system (Alpine, Home Assistant OS) | Re-run `install.sh`; it detects musl and fetches the `-musl` archive. Downloading an archive by hand skips that detection. `file "$(command -v reolink-cli)"` says which one you have — "statically linked" is the musl build |
| `checksum mismatch for …` during install or `self-update` | Usually a truncated or proxy-mangled download | Retry once. If it fails again, **stop** and report it at the repository's security advisories page. Do not point `REOLINK_REPO` elsewhere or fetch the archive by hand — both skip the check that just fired |
| `no committed checksum file for <tag>` | A release published before its checksums were synced | Not something the user can fix; report it. The installers fail closed by design, so there is no flag to skip verification |
| Windows: `'iwr' is not recognized as an internal or external command` | The one-liner was pasted into the Command Prompt; `iwr`/`iex` are PowerShell aliases | Use the shell-agnostic form: `powershell -NoProfile -Command "iwr https://raw.githubusercontent.com/reolink/reolink-cli/main/install.ps1 -UseBasicParsing \| iex"` |
| Windows: the install hangs, or fails with `Access is denied` (or the same message in your system language) before downloading | `Invoke-WebRequest` defaults to the Internet Explorer engine for DOM parsing on Windows PowerShell 5.1, which stalls when IE's first-launch configuration never ran | Add `-UseBasicParsing` (the documented command now has it). Harmless on PowerShell 7, where it is already the default |
| `gateway connect failed: Connection refused` | Gateway process not running | The CLI's error message prints the exact start command — paste and run it |
| Skill referenced commands that don't exist in `reolink-cli --help` | Agent loaded a stale cached skill (older than the binary) | Have the user run their agent's plugin-refresh command (Claude Code: `/plugin update reolink-cli`) |
| `reolink-cli --version` prints an older number than expected | Stale binary — no upgrade fired | `reolink-cli self-update` (macOS/Linux), or re-run the one-line installer |
| Windows: install.ps1 errors "file is in use" / `Copy-Item` locked | Running `reolink-cli.exe` / `reolink-gateway.exe` process holds the binary | install.ps1 auto-stops processes under `%USERPROFILE%\.local\bin`. Foreign processes (e.g., `C:\tools\reolink-cli.exe`) are listed with PID but not killed automatically — `Stop-Process -Id <pid> -Force` and re-run |
| `preview play` fails with `ffplay not found` | `ffmpeg` not installed | See the ffplay table below; all other commands still work |

When reporting any failure back to the user, include the exact error output — do **not** rewrite it into a vaguer summary.

---

## Optional dependency — ffplay

Only needed for `preview play` (live view). All other commands work without it.

| Platform | Install |
|----------|---------|
| macOS | `brew install ffmpeg` |
| Linux (Debian/Ubuntu) | `sudo apt-get install -y ffmpeg` |
| Linux (RHEL/Fedora) | `sudo dnf install -y ffmpeg` |
| Windows | `winget install ffmpeg` |

---

## Local file map

When the AI needs to read documentation deeper than this file, look at these local paths inside the plugin tree (no network calls required):

| Resource | Path (relative to this AGENTS.md) |
|----------|-----------------------------------|
| Canonical skill reference | `skills/reolink-cli/SKILL.md` |
| Per-topic recipe files | `skills/reolink-cli/references/` |
| Slash command definitions | `commands/` |
---

## Part 7 — Universal Agent Protocol & Goal Execution

This defines the core behavioral loop for all AI agents (Claude, Cursor, Codex, Gemini) when interacting with Reolink cameras to achieve complex goals like tuning.

### Workflow & Ground Truth
- **Default:** Just run the command. The gateway daemon caches auth across CLI invocations.
- **Diagnostics:** `ping` and `login` are diagnostics, not pre-steps. The first real command (`info`, `get`, `snapshot`) does its own connect + auth via the gateway.
- **Idempotency:** Prefer `detect motion apply`, `detect ai apply`, `image flip apply`, `osd apply`, `light ir apply` to check & apply updates in one turn without extra round trips.
- **Batching:** Batch sequenced commands in a single shell call using `&&`. (e.g., "snapshot before & after a move" should be one Bash invocation).
- **Ground Truth:** Never state device reachability or state unless derived from the JSON output of an **executed** command.

### Goal-Driven Execution (Autonomous Calibration)
When the user requests complex tuning (e.g., fixing false alarms, calibrating night vision, optimizing AI detection):
1. **Consult Reference:** Read `skills/reolink-cli/references/surveillance-tuning.md` for calibration strategies.
2. **Interactive Assessment:** Ask the user to clarify the issue (noise vs missed detection, daylight vs nighttime) before making changes. Focus on 1 camera at a time.
3. **Analyze State:** Use `info`, `detect ai get`, `detect motion get`, and `events query --since 24h` to quantify the baseline.
4. **Iterative Tuning:** If your agent surface supports goal loops (e.g., `/goal` in AGY, loops in Claude/Cursor), apply changes incrementally, then re-verify via `events query` to ensure the noise stops but true positives remain.

### Firmware Constraints (Schedules)
Some battery cameras do not support API-level recording schedule adjustments (returning `400` or `405`). Do not brute-force API calls. Provide concise steps for the user to make the change in the official Reolink App UI, wait for confirmation, and verify via `events query`.
