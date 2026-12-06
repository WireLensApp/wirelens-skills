---
name: filters
description: >-
  Find WireLens flows and limit what is captured: search, hosts, allow list,
  block list. Use when locating a request or cutting noise.
---

# WireLens filters

## Finding rows

`list_flows` searches host, path, method and status. `search_bodies` reads payloads (slower). `list_hosts` groups by host.

Do not pull the whole capture into context. Page with `limit` and a query.

## Allow and block

- `set_allow_list`: only matching traffic is recorded (when configured).
- `set_block_list`: matching hosts never reach the origin.
- A blank pattern is refused.

`set_throttle` and `set_network_condition_profile` delay or shape matching traffic.

When reporting counts, filter `list_flows` the same way the user is filtering the app, not against the whole capture.
