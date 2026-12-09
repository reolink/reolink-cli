# Gateway HTTP API (non-CLI clients)

Single entry `POST /api` with Bearer token and `{action, path, params}` body. Only exception: `set auth.login` is pre-auth (it issues the token).

## Start the Gateway

```bash
reolink-cli gateway start --addr 127.0.0.1:9000 &
```

## Login → Token

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:9000/api \
  -H 'Content-Type: application/json' \
  -d '{
        "action": "set",
        "path":   "auth.login",
        "params": {
          "username": "admin",
          "password": "<CAMERA_PASSWORD>",
          "host":     "192.0.2.43:9000",
          "protocol": "auto"
        }
      }' | jq -r .data.token)
export AUTH="Authorization: Bearer $TOKEN"
```

Substitute `<CAMERA_PASSWORD>` from your secret store at call time; never commit it or leave it in shell history.

Response shape: `{"status":"success","data":{"token":"…","info":{…}}}`

### Change a camera password from PowerShell

Use the camera's current password to obtain a token. Then send `set users.password`
with that Bearer token. The login request uses `username`. The change request
uses `userName` and the new `password`. An ordinary request without a Bearer
token returns 401, and an invalid or expired token returns 403.

The example assumes the application has supplied `$currentPassword` and
`$newPassword` in memory. Use an empty current password only if the camera
accepts one. Keep both passwords and the token out of command arguments and logs.

```powershell
$uri = 'http://127.0.0.1:9000/api'
$camera = '192.0.2.43:9000' # Replace with the camera's LAN address.

function Get-CameraSession([string]$password) {
    $body = @{
        action = 'set'
        path = 'auth.login'
        params = @{ username = 'admin'; password = $password; host = $camera; protocol = 'v20' }
    } | ConvertTo-Json -Depth 4 -Compress
    Invoke-RestMethod -Method Post -Uri $uri -ContentType 'application/json; charset=utf-8' `
        -Body $body -ErrorAction Stop
}

$session = Get-CameraSession $currentPassword
if (-not $session.data.token) { throw 'Camera login did not return a token.' }

$body = @{
    action = 'set'
    path = 'users.password'
    params = @{ userName = 'admin'; password = $newPassword }
} | ConvertTo-Json -Depth 4 -Compress
$updated = Invoke-RestMethod -Method Post -Uri $uri -ContentType 'application/json; charset=utf-8' `
    -Headers @{ Authorization = "Bearer $($session.data.token)" } -Body $body -ErrorAction Stop
if (-not $updated.data.ok) { throw 'The gateway did not confirm the password change.' }

$verified = Get-CameraSession $newPassword
if (-not $verified.data.token) { throw 'Login with the new password could not be verified.' }
```

## Authenticated Calls

```bash
# Read
curl -s -X POST http://127.0.0.1:9000/api -H "$AUTH" \
  -d '{"action":"get","path":"system.info"}'
curl -s -X POST http://127.0.0.1:9000/api -H "$AUTH" \
  -d '{"action":"get","path":"image.tune"}'
curl -s -X POST http://127.0.0.1:9000/api -H "$AUTH" \
  -d '{"action":"get","path":"osd"}'

# Write
curl -s -X POST http://127.0.0.1:9000/api -H "$AUTH" \
  -d '{"action":"set","path":"image.tune","params":{"bright":140,"contrast":150}}'

# Reboot (no params)
curl -s -X POST http://127.0.0.1:9000/api -H "$AUTH" \
  -d '{"action":"set","path":"system.reboot"}'
```

## Real Hub child binding

Use a token issued by logging in to the **parent Hub on channel 0**, with a
reachable Hub LAN address and compatible firmware. POST either body below to
`/api` with that Bearer token. Read `system.info` before and after the change
to inspect channels. This changes actual bindings, not the local alias registry.

```jsonc
// Add by child IPv4 address; password is the child's current password.
{"action":"set","path":"hub.add","params":{
  "channel":0,"ip":"192.0.2.30","port":9000,
  "userName":"admin","password":"<CHILD_PASSWORD>"
}}
// Unbind; password is the new standalone password to set on the child.
{"action":"set","path":"hub.remove","params":{
  "channel":0,"port":0,"userName":"admin","password":"<STANDALONE_PASSWORD>"
}}
```

`channel` (0–63), `port`, `userName`, and `password` are required. For addition,
provide exactly one of `ip` or `uid`; a UID is sent to the Hub for pairing.
Removal requires empty/omitted `ip` and `uid` and a nonempty password. User names
and passwords must fit 31 bytes. Construct request bodies in memory; keep
passwords out of URLs, command arguments, logs, and response dumps.

The HTTP API has no interactive confirmation: obtain the user's intended Hub,
channel, and permission before submitting. Allow at least 120s on the HTTP
client; the device operation can wait 64s. Disable automatic retries for these
mutations. A timeout means unknown outcome; inspect channels before another
attempt. Responses expose `data.channel`, `data.operation`, and numeric channel
fields under `data.result.channels`. They do not return child credentials.
Local aliases are unchanged; use `device expand` after a confirmed addition.
Wi-Fi reassignment is not exposed. See [setup.md](setup.md#real-hub-child-binding-and-unbinding)
for device error meanings and the CLI workflow.

## Streaming Endpoints (token via query)

Browser-native elements (`<video src>`, `<img src>`) use the query-string token.
The token supplies the device credentials server-side — **never put `user` /
`password` in a URL**; the gateway rejects requests without a valid token.

```bash
# Live video for a browser <video src> element
curl -Ns "http://127.0.0.1:9000/api/preview/video?token=$TOKEN&host=192.0.2.43:9000&stream=sub"

# Stop that stream
curl -s -X POST "http://127.0.0.1:9000/api/preview/stop?token=$TOKEN"

# Events NDJSON
curl -Ns "http://127.0.0.1:9000/api/events?token=$TOKEN&types=motion,people"

# Snapshot JPEG
curl -s -o /tmp/snap.jpg "http://127.0.0.1:9000/api/snapshot?token=$TOKEN&host=192.0.2.43:9000&stream=sub"

# Recording download
curl -s -o /tmp/clip.h264 "http://127.0.0.1:9000/api/vod/download?token=$TOKEN&host=192.0.2.43:9000&fileName=$NAME"
```

## HTTP API endpoints

The embedded web dashboard has been removed from this build (it is being split
into a separate project); `GET /` returns 404. These endpoints remain for the
CLI, MCP and server-side integrations. The CLI is the supported
surface — reach for these only when you are building a UI.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/health` | GET | liveness; no token required |
| `/api/features` | GET | what this build supports (same data as `features`) |
| `/api/cameras` | GET / POST | list the registry / add an entry |
| `/api/discover` | GET | LAN discovery, same probes as `discover` |
| `/api/doctor` | GET | health checks; `/api/doctor/fix` (POST) applies them |
| `/api/recent-ops` | GET | recent operations (kept for API consumers) |

This table and the streaming list above are the complete set the gateway
serves. If you find one that is not here, the docs are stale — please say so.

## Response Shapes

```jsonc
// Success
{"status":"success","data":{...}}

// Error — HTTP status equals .code
{"status":"error","code":403,"message":"invalid or expired token"}
```

## Removed in v0.1.2

`POST /api/login` and `POST /api/request` now return HTTP 410. Use `POST /api` + Bearer instead.

## MCP server

**MCP server is the fastest path for repeated calls.** `reolink-cli mcp-server` speaks JSON-RPC 2.0 over stdio (MCP protocol 2025-11-25; call `tools/list` for the current set): identity (`camera_{ping,login,info,capabilities,discover}`), PTZ (`camera_ptz_{move,stop,presets,preset_goto,preset_set,preset_delete}`), light (`camera_light_{ir,statusled}_{get,set}`, `camera_light_spotlight_set`), audio (`camera_audio_{volume_get,volume_set,mute}`), detection (`camera_detect_{motion,ai}_{get,set}`), recording/storage (`camera_record_config_get`, `camera_storage_status`, `camera_vod_search`), events (`camera_events_query`), image/OSD (`camera_image_{flip,tune}_get`, `camera_image_flip_set`, `camera_osd_{get,set}`), users (`camera_users_list`), system (`camera_system_reboot`), plus `camera_config_{get,set}`, `camera_preview_capture`, `camera_snapshot` (JPEG to a file). Benchmarked locally: 5 sequential `camera_info` calls take 52 ms via MCP vs 108 ms via 5 Bash spawns — ~52% faster, saving ~11 ms per call by avoiding process startup. **When to suggest MCP wire-up**: the user is going to do >3 ops in one conversation, or runs the agent in a tight loop. **How to wire it in Claude Code** (claude.json or settings):
```json
"mcpServers": {
  "reolink-cli": {
    "command": "reolink-cli",
    "args": ["mcp-server"],
    "env": { "REOLINK_GATEWAY_ADDR": "127.0.0.1:9000" }
  }
}
```
Pass `alias`, `host`, or `uid` per tool call to target a specific camera; the server validates input schemas and returns `{structuredContent, isError}` payloads. Add `cloud: true` (with `uid`, optional `cloudProfile`) to reach a device through the saved cloud account — no credential goes into the call. **Caveat**: the gateway must be running separately (MCP routes through it the same way the CLI does).
