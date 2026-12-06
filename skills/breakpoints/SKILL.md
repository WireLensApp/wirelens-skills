---
name: breakpoints
description: >-
  Pause matching WireLens exchanges so they can be edited. Use when the user
  wants to intercept a request or response before it completes.
---

# WireLens breakpoints

A breakpoint **holds the real client** until the exchange is released. Use sparingly.

## Create

`add_breakpoint` with a `host` pattern and optional `path`. Narrow it with `scope` (for example `{"methods": ["POST"]}`), choose the phase with `on_request` / `on_response`, and set `timeout_seconds` and `on_timeout` (`execute` or `abort`).

Master switch: `set_setting` with `breakpointsEnabled`. Rules do nothing while it is off.

## While paused

`list_paused_flows` shows what is waiting and how long it has left; with an `id` it returns the parked headers and body. `resume_paused_flow` continues it (optionally with edited headers, body, method, URL or status), aborts it, or extends its wait.

The same exchanges appear in the app under **Tools ▸ Waiting Traffic** (⇧⌘B). Whichever side answers first wins. Do not poll in a tight loop waiting for something to pause.

`toggle_rule`, `update_rule` and `remove_rule` take the rule id from `list_rules`.
