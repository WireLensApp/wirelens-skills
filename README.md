# WireLens agent skills

Skills that teach coding agents (Claude Code, Codex, Gemini CLI, Cursor and others) to debug
HTTP(S) traffic with [WireLens](https://wirelens.app), a native debugging proxy for Mac, iPhone
and Android. They pair with the WireLens MCP server that ships inside the Mac app.

## Install

```bash
npx skills add WireLensApp/wirelens-skills
```

Then connect the MCP server once (it comes with [WireLens for Mac](https://wirelens.app/download)):

```bash
claude mcp add --scope user wirelens -- /Applications/WireLens.app/Contents/Helpers/wirelens-mcp --allow-mutations
```

Leave out `--allow-mutations` for an agent that should only read. Setup for other clients:
[wirelens.app/docs/mcp](https://wirelens.app/docs/mcp).

## The skills

| Skill | Use when |
|---|---|
| [`wirelens`](skills/wirelens/SKILL.md) | The overview: which MCP tools to use together, and what to check first |
| [`capture`](skills/capture/SKILL.md) | Starting, stopping and diagnosing a capture |
| [`ssl`](skills/ssl/SKILL.md) | HTTPS decryption, the include list and the root certificate |
| [`breakpoints`](skills/breakpoints/SKILL.md) | Pausing a request or response to edit it |
| [`map-local`](skills/map-local/SKILL.md) | Mocking an endpoint with a local response |
| [`scripting`](skills/scripting/SKILL.md) | JavaScript rules that rewrite traffic |
| [`har`](skills/har/SKILL.md) | Exporting a capture as HAR or cURL |
| [`compose`](skills/compose/SKILL.md) | Sending or replaying a request through the proxy |
| [`devices`](skills/devices/SKILL.md) | Simulators, phones and Electron apps |
| [`filters`](skills/filters/SKILL.md) | Finding flows and cutting noise |

## Links

- [WireLens](https://wirelens.app) · [Docs](https://wirelens.app/docs) · [MCP reference](https://wirelens.app/docs/mcp) · [Blog](https://wirelens.app/blog)
- Install the Mac app with Homebrew: `brew install --cask wirelensapp/tap/wirelens`

The skills are MIT licensed. WireLens itself is proprietary, free to capture and inspect.
