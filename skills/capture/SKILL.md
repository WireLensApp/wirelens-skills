---
name: capture
description: >-
  Start, stop and diagnose a WireLens HTTP(S) capture on this Mac. Use when
  traffic is missing, recording should start, or capture_status is the next step.
---

# WireLens capture

The proxy listener runs inside **WireLens.app**. The MCP server cannot start a listener of its own.

## Procedure

1. Call `capture_status`. Read `appRunning`, `capturing`, `listenPort`, `decryptHosts`, `caTrusted` and `warnings`.
2. If the app is not running, `ensure_ready` launches it and can start recording.
3. `control_capture` with `start`, `stop` or `clear`. Clear deletes recorded flows: confirm with the user first.
4. The system proxy is `control_system_proxy`. Turning it on starts capture. A system proxy pointed at a stopped listener breaks the Mac's network.

## Missing traffic

- The app is not running, or capture is stopped.
- The client ignores the system proxy (Node, Python, Electron, Docker): use `proxy_env`, `run_guided_setup` or `inject_electron`.
- HTTPS shows only CONNECT rows: see the `ssl` skill.

Read captured traffic through the MCP tools or the `wirelens` CLI. Never open the app's capture database from another process.
