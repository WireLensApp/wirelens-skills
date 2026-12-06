---
name: map-local
description: >-
  Serve a local HTTP response from WireLens instead of the origin (Map Local).
  Use when mocking an endpoint, forcing a status, or stubbing a JSON body.
---

# WireLens Map Local

Matching requests never reach the origin. WireLens answers with the mapped status and body.

## Create

`add_map_local` with:

- `pattern`: the URL to match, for example `https://api.example.com/v1/me` (required, never blank)
- `body`: the response body (required)
- `status`: HTTP status, default 200
- optional `content_type`, `headers`, `delay_ms`, `scope`

`add_map_remote` sends the request to a different origin instead. `add_rewrite` patches headers or body on the way through.

## Rules

- `update_rule` changes only the fields you pass.
- `toggle_rule` / `remove_rule` take the id from `list_rules`.
- Master switch: `set_setting` with `mapLocalEnabled`.

Check it with `send_request` or `replay_flow`, which go through the proxy, then find the new row with `list_flows`.
