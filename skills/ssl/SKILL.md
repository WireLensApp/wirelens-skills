---
name: ssl
description: >-
  WireLens HTTPS decryption: the SSL Proxying include list, root certificate trust,
  and CONNECT-only rows. Use when headers or bodies are missing on HTTPS.
---

# WireLens SSL Proxying

Nothing is decrypted while the include list is empty. Those connections are still captured, as opaque CONNECT tunnels.

## Checks

1. `capture_status`: `decryptHosts` (the include list), `opaqueConnectHosts` (hosts seen only as CONNECT) and `caTrusted`.
2. `set_ssl_include`: add the host (for example `api.example.com` or `*.example.com`). Prefer specific hosts; `*` decrypts everything and breaks apps that pin certificates.
3. `toggle_ssl_host` turns one host on or off without rewriting the list.
4. `control_certificate` installs or exports the WireLens root. The trust prompt belongs to the app.

## Client trust

| Runtime | Trust |
|---|---|
| Chromium / Electron renderer | macOS keychain |
| Node main process | `NODE_EXTRA_CA_CERTS` |
| Python | `REQUESTS_CA_BUNDLE` / `SSL_CERT_FILE` |
| Go on macOS | keychain; `SSL_CERT_FILE` is ignored |
| cURL | `--cacert` |

Never recommend `NODE_TLS_REJECT_UNAUTHORIZED=0` or `verify=False` as the setup.

Hosts that pin their certificate can be passed through untouched: `set_setting` with `autoPassthroughPinnedHosts`.
