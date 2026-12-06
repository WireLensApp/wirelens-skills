---
name: wirelens
description: >-
  Use the WireLens MCP tools to capture, decrypt, search and mock HTTP(S) traffic
  on this Mac. Load when debugging APIs, HTTPS interception, Map Local, breakpoints,
  HAR export, or client setup (Electron, simulators, CLI runtimes).
---

# WireLens

WireLens is a native HTTP(S) debugging proxy for macOS. The proxy listener runs **inside the WireLens app**. The MCP server (`wirelens-mcp`) reads what the app captured and writes rules; it does not replace the app.

## Connect

The server ships inside the app. Add it to your agent once:

```bash
claude mcp add --scope user wirelens -- /Applications/WireLens.app/Contents/Helpers/wirelens-mcp --allow-mutations
```

Leave out `--allow-mutations` for an agent that should only read. Other clients: https://wirelens.app/docs/mcp

## First call

When expected traffic is missing, call `capture_status` before anything else. The usual causes:

1. Capture is not listening (the app is closed, or recording is stopped).
2. The SSL Proxying **include list is empty**, so every HTTPS row is an opaque CONNECT tunnel.
3. The host is not on that include list.
4. The WireLens root certificate is not trusted.

`diagnose_setup` ranks those against live state. `ensure_ready` (needs `--allow-mutations`) launches the app and can start capture. Installing the certificate is opt-in because it raises a macOS security prompt.

## Read tools

- `list_flows`: searches host, path, method and status. Never bodies.
- `get_flow` / `get_flow_body`: bodies can be large, so prefer `json_path`. Pass `reveal_secrets` only when the user asked for the raw value.
- `search_bodies`: payload search, slower than `list_flows`.
- `list_hosts`, `list_sessions`, `list_rules`, `get_rules`
- `export_har`, `export_curl`, `generate_code`, `proxy_env`
- `search_docs`, `run_guided_setup`

## Change tools (`--allow-mutations`)

- `set_ssl_include`, `toggle_ssl_host`, `set_block_list`, `set_allow_list`
- `add_map_local`, `add_map_remote`, `add_rewrite`, `add_breakpoint`, `add_script_rule`
- `add_dns_spoof`, `add_reverse_proxy`, `set_throttle`, `set_network_condition_profile`
- `toggle_rule`, `update_rule`, `remove_rule`, `move_rule`
- `send_request`, `replay_flow`: the request **goes through the proxy**. A 200 with no captured row means the listener was down.
- `control_capture`, `control_system_proxy`, `control_certificate`
- `inject_electron`: launches an Electron app with `--proxy-server` and `NODE_EXTRA_CA_CERTS`. Never set `NODE_TLS_REJECT_UNAUTHORIZED=0`.
- `setup_simulator`: installs the certificate into iOS simulators.
- `set_setting`, `quit_app`

A blank URL or host pattern is refused: it would match every request.

## Certificates

Trust the root with `control_certificate` or **Settings ▸ Certificate** in the app. Node uses `NODE_EXTRA_CA_CERTS`; Chromium renderer traffic uses the macOS keychain. Go on macOS ignores `SSL_CERT_FILE`.

## Finding a request

`list_flows` searches host, path, method and status. For a token or an error string inside a body, use `search_bodies`.
