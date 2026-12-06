---
name: devices
description: >-
  Capture from iOS simulators, physical devices and injected desktop clients
  (Electron). Use when traffic is not coming from this Mac's system proxy.
---

# WireLens devices and injected clients

## This Mac

System proxy: `control_system_proxy`. Clients that ignore it need `proxy_env` or `run_guided_setup` (node, python, ruby, go, docker and more).

## Electron

`inject_electron` launches the app with `--proxy-server=host:port` and `NODE_EXTRA_CA_CERTS`. Renderer traffic still needs the WireLens root **in the keychain**. Pass `dry_run` to see the arguments first. Never turn off TLS verification.

## iOS Simulator

A simulator uses this Mac's network, so capture already covers it, but it has its own trusted certificates. `list_simulators`, then `setup_simulator` (all booted simulators, or one by name or UDID; `boot: true` starts one). In the app: **Tools ▸ iOS Simulators**. An Apple Watch simulator sends much of its traffic through its paired iPhone, so set up both.

## Physical devices

Set the device's Wi-Fi HTTP proxy to this Mac's LAN address and the `listenPort` from `capture_status`. With capture on, open `http://wire.lens/` on the device to install the certificate.

The Android emulator reaches the Mac at `10.0.2.2`, never `localhost`.
