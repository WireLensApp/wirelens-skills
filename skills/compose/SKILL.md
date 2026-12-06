---
name: compose
description: >-
  Send or replay an HTTP request through the WireLens proxy. Use when composing
  a new call, changing a captured one, or confirming a Map Local rule.
---

# WireLens compose

`send_request` and `replay_flow` both go through the **live proxy**. A success without a `capturedFlowID` usually means capture was not listening and the request went straight to the origin.

## send_request

Requires `url`. Optional method, headers, body and timeout.

## replay_flow

Start from a captured flow id, then override headers or body. Header names match case-insensitively.

## Afterwards

`list_flows` / `get_flow` for the new row. For HTTPS, the host must be on the SSL Proxying include list or you will only see CONNECT.

Do not print secrets into the chat unless the user asked (`reveal_secrets` on reads).
