---
name: scripting
description: >-
  WireLens JavaScript rules that rewrite requests or responses in flight. Use
  when Map Local or Rewrite is not enough and a script should run per match.
---

# WireLens scripting

`add_script_rule` attaches `on_request` and/or `on_response` JavaScript to a host pattern. Scripts run inside the WireLens app.

## Write, test, then add

1. `script_reference`: the API (`req`, `res`, `mock()`, `abort()`, `$state`, `$env`, `$utils`).
2. `generate_script`: builds a hook from named operations. Pass `flow_id` to target a captured request or to replay its response as a mock.
3. `test_script`: runs it in the real engine against a captured flow or a request you describe. Read `error`: a script that throws leaves traffic unchanged, so "nothing changed" does not prove it ran.
4. `add_script_rule`.

## Fields

- A non-blank `host` pattern. `path` matches the whole path and defaults to `*`.
- At least one of `on_request` (`function onRequest(req) { … }`) or `on_response` (`function onResponse(req, res) { … }`). Bare statements are wrapped for you.
- Optional `name`, `scope`, `timeout_seconds`, `on_timeout`, `note`, `enabled`.

Only the first enabled script rule that matches an exchange runs. Reorder with `move_rule`.

Master switch: `set_setting` with `scriptingEnabled`. `toggle_rule` turns off one rule.

Prefer Map Local or Rewrite when a fixed stub or a header patch is enough: a script is harder to review.
