<div align="center">

<img src="docs/banner.svg" alt="Reolink CLI" width="320">

# Reolink CLI

**Local command-line control for Reolink cameras. JSON by default, with an MCP
server and an agent skill.**

![release](https://img.shields.io/github/v/release/reolink/reolink-cli)
![platform](https://img.shields.io/badge/platform-macOS%20·%20Linux%20·%20Windows-lightgrey)
![build](https://img.shields.io/badge/build-external%20·%20LAN--only-green)

</div>

`reolink-cli` operates Reolink cameras on the local network. It needs no cloud
account and no mobile app.

## Highlights

- 🔍 **Discovery.** LAN broadcast, plus bulk `device import`.
- 🎥 **Live media.** `preview play`, file or stdout capture, batch capture, JPEG
  snapshot.
- 🕹️ **PTZ.** Pan, tilt, zoom, presets, patrol, guard, autotrack, timed jog.
- 💡 **Lights.** IR, spotlight with native blink, white LED, status LED.
- 🎚️ **Video encoder.** Resolution, frame rate, bit rate, H.264/H.265, GOP.
- 📢 **Siren.** Play or silence the camera siren.
- 🧠 **Detection.** Motion and AI classes for person, vehicle, dog or cat, and
  package.
- 📼 **Recording and storage.** Schedule, SD or HDD status, VOD search and
  download.
- 🔔 **Events.** Query, stream, and a declarative rule engine (`events monitor`).
- 🗣️ **Two-way audio.** Talkback and TTS to the camera speaker.
- 🌐 **Stream URLs.** RTSP, RTMP, and FLV for Frigate, Home Assistant, go2rtc,
  and VLC.
- 🤖 **Agents.** Built-in MCP stdio server and a cross-agent operator skill.
- 🧩 **Fleet use.** Camera and tag selectors, with a local session daemon.
- ⬆️ **Firmware.** Apply a firmware file with `system upgrade`.

The binary is the command authority: `reolink-cli --help`,
`reolink-cli <command> --help`, or `reolink-cli features`.

## Demo

### Terminal

Discover cameras, read device information, then take a snapshot.

![Terminal demo: discover, info, and snapshot](docs/demo-terminal.gif)

### Agent

Ask in plain language. The agent loads the skill, runs the same commands, and
reports the model and scene.

![Agent demo: ask in plain language, then inspect the camera](docs/demo-agent.gif)

Addresses, UIDs, and on-screen names in these recordings are placeholders. The
snapshot clock and device name are redacted.

## Contents

- [Highlights](#highlights)
- [Demo](#demo)
- [Supported devices](#supported-devices)
- [Install](#install)
- [Quick start](#quick-start)
- [Multi-device workflow](#multi-device-workflow)
- [Stream URLs](#stream-urls)
- [AI agents & MCP](#ai-agents--mcp)
- [Platform support](#platform-support)
- [Security and privacy](#security-and-privacy)
- [License](#license)

Guides: [Operator Guide](docs/operator-guide.md),
[CLI Reference](docs/cli-reference.md), [MCP Guide](docs/mcp-guide.md).

## Supported devices

- IP cameras and video doorbells with a LAN address, wired or Wi-Fi.
- NVRs and the Home Hub. `device expand <nvr>` registers one entry per channel,
  and that is the only way to reach a battery camera paired to a hub.
- Battery cameras on Wi-Fi or through a Home Hub. A sleeping camera can take
  several seconds to answer the first command.

Feature support differs by model. Check with
`reolink-cli --camera porch capabilities`. An unsupported operation fails with a
device error.

## Install

Install the CLI and gateway first. The plugin and skill register agent
integration. They do not install the binaries or start the gateway.

### Command line

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/reolink/reolink-cli/main/install.sh | sh
```

```powershell
# Windows
powershell -NoProfile -Command "iwr https://raw.githubusercontent.com/reolink/reolink-cli/main/install.ps1 -UseBasicParsing | iex"
```

The installers write `reolink-cli` and `reolink-gateway` to `~/.local/bin`
(`%USERPROFILE%\.local\bin` on Windows). They download the latest release from
`github.com` and verify it against `checksums/<tag>.sha256` on this
repository's default branch before writing any files.

Windows x64 requires the
[Microsoft Visual C++ runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

Upgrade with `reolink-cli self-update --yes` on macOS or Linux. On Windows, run
the installer again.

<details>
<summary>Install from a release archive</summary>

Download the archive for your platform from the
[latest Release](https://github.com/reolink/reolink-cli/releases/latest),
verify it, extract it, and run the bundled installer:

```bash
tar -xzf reolink-cli-*.tar.gz && cd reolink-cli-*/ && ./install.sh
# Windows: extract the .zip and run .\install.ps1
```

</details>

<details>
<summary>Uninstall</summary>

```bash
reolink-cli setup --uninstall
# add --purge to also delete config and the camera registry
npx skills remove reolink-cli
# if you installed the skill with npx
```

In Claude Code, also run `/plugin uninstall reolink-cli`.

</details>

<details>
<summary>Verify a download</summary>

<a id="verifying-a-download"></a>
<a id="install-and-verify"></a>

### Manual download verification

```bash
tag=vX.Y.Z
curl -fsSL -o CHECKSUMS \
  "https://raw.githubusercontent.com/reolink/reolink-cli/main/checksums/$tag.sha256"
shasum -a 256 -c CHECKSUMS --ignore-missing    # sha256sum -c on Linux
```

Use this committed file, not the `SHA256SUMS` attached to the release. The
check proves integrity, not who built the archive. See
[SECURITY.md](.github/SECURITY.md#download-verification-what-it-proves-and-what-it-does-not).

</details>

### Claude Code

```text
/plugin marketplace add reolink/reolink-cli
/plugin install reolink-cli@reolink-cli
```

### Other agents

Codex, Cursor, Gemini, Copilot, OpenCode, and other clients supported by the
skills installer need [Node.js](https://nodejs.org):

```bash
npx skills@latest add reolink/reolink-cli
```

## Quick start

Start the gateway and leave it running:

```bash
reolink-cli gateway start --addr 127.0.0.1:9000
```

Point this shell at it, or set `gateway-addr = "127.0.0.1:9000"` in
`config.toml`. `reolink-cli doctor` prints the config path.

```bash
export REOLINK_GATEWAY_ADDR=127.0.0.1:9000
```

If port 9000 is taken, use another free port in both places.

Then discover, register, and use a camera:

```bash
reolink-cli discover
reolink-cli device add porch --host 192.0.2.41 --user admin
reolink-cli --camera porch info
reolink-cli --camera porch snapshot --file ./porch.jpg
```

`device add` prompts for the password. For scripts:

```bash
printf '%s\n' "$DEVICE_PASSWORD" |
  reolink-cli device add porch --host 192.0.2.41 --user admin --password-stdin
unset DEVICE_PASSWORD
```

To import many cameras:

```bash
export REOLINK_PASSWORD='<device-password>'
reolink-cli --user admin device import
unset REOLINK_PASSWORD
```

`preview play` needs `ffplay` on `PATH`, or `--player` / `REOLINK_PLAYER`.

## Multi-device workflow

There is no hidden current device. Pass a selector on each command.

| Selector | Meaning |
|---|---|
| `--camera <name>` | One registered device |
| `--cameras <a,b,c>` | Several registered devices |
| `--tag <tag>` | Every device carrying a tag |
| `--all-devices` | The whole registry |
| `--host <ip[:port]>` | An ad-hoc device by address |

```bash
reolink-cli device list
reolink-cli --tag outdoor device inventory --capabilities
reolink-cli --tag outdoor snapshot
```

## Stream URLs

```bash
reolink-cli --camera porch stream url --kind rtsp,rtmp,flv --stream main,sub
```

URLs omit credentials by default. `--with-auth` embeds `user:password@` for
players that need it. Treat that output as a password.

## AI agents & MCP

The skill and the MCP server use the same runtime as the CLI. Setup details are
in the [MCP Guide](docs/mcp-guide.md).

The Claude Code plugin registers the MCP server. For any other MCP client:

```json
{
  "mcpServers": {
    "reolink-cli": {
      "command": "reolink-cli",
      "args": ["mcp-server"],
      "env": {
        "REOLINK_GATEWAY_ADDR": "127.0.0.1:9000"
      }
    }
  }
}
```

The server speaks JSON-RPC 2.0 over stdio. The gateway must be running.

## Platform support

| OS | Architectures |
|---|---|
| macOS | arm64 (Apple Silicon) |
| Linux (glibc) | x86_64, arm64 |
| Linux (musl, static) | x86_64, arm64 |
| Linux 32-bit ARM | armv7, armv6, glibc 2.28+ |
| Windows | x86_64 |

Installers select the matching archive. Manual downloads are on the
[Releases](https://github.com/reolink/reolink-cli/releases) page. Host notes are
in the [Operator Guide](docs/operator-guide.md). Container builds are in the
[container deployment guide](docs/distribution-guide.md).

## Security and privacy

Use this tool only on cameras you own or are authorised to administer.
`discover` and `ping` are for locating your own devices, not for sweeping
networks you were not asked to work on. Snapshots, recordings, and event
history written to disk are personal data.

- The gateway binds `127.0.0.1` by default and refuses browser cross-origin
  requests. `--addr 0.0.0.0:9000` exposes camera control to the LAN.
- The public build is LAN-only. `reolink-cli --version` shows
  `(external · LAN-only)`.
- Report vulnerabilities privately. See [SECURITY.md](.github/SECURITY.md).

### Safe credential handling

- Do not pass `--password` on the command line. Use the prompt,
  `--password-stdin`, `REOLINK_PASSWORD`, or `device add`.
- Stored passwords are encrypted at rest with AES-256-GCM. Config files are
  owner-only (`0600`). Back up the registry and `credentials.key` together. See
  [SECURITY.md](.github/SECURITY.md#stored-credentials).
- Do not put credentials in a URL, except `stream url --with-auth`.
- Redact UIDs, serial numbers, LAN addresses, and stream URLs before sharing
  output.

## License

- The skill, plugin manifests, installers, and docs in this repository are
  [Apache License 2.0](LICENSE). See also [NOTICE](NOTICE).
- The prebuilt `reolink-cli` binaries are proprietary and governed by the
  royalty-free EULA in each release archive. The CLI source is not published
  here.
- Third-party components bundled in the binaries are listed in
  `THIRD-PARTY-LICENSES.txt` inside each release archive.
- "Reolink" and the Reolink logo are trademarks of Reolink Innovation Limited.
  Forks must rename the project and remove the marks. See
  [TRADEMARKS.md](TRADEMARKS.md).
