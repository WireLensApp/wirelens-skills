---
name: har
description: >-
  Export a WireLens capture as HAR (or cURL). Use when the user wants a file
  for browser DevTools, a bug report, or another debugger.
---

# WireLens HAR export

`export_har` writes matching flows to a `.har` file at the absolute `path` you give and returns the path and a count. It reads the capture, so it works with the app closed.

## Rules

- Credentials are redacted by default. Pass `reveal_secrets` only when the user asked for an archive that replays with real tokens.
- Bound large exports with `limit`, `host`, `session`, `since` or `errors_only`.
- `export_curl` is the one-request version; `generate_code` writes client code for a flow.

Use a timestamped file name so a second export does not overwrite the first.
