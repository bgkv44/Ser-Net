<p align="right">
  <a href="README.md">Русский</a> | <strong>English</strong>
</p>

<div align="center">

<h1>Ser-Net</h1>

<p><b>A Windows x64 VPN client built on Xray-core: subscriptions, smart routing and <code>sernet://</code> links.</b></p>

<p>
  <a href="https://github.com/bgkv44/Ser-Net/releases"><img alt="Release" src="https://img.shields.io/github/v/release/bgkv44/Ser-Net?include_prereleases&amp;label=release&amp;color=7ee0ad"></a>
  <a href="https://github.com/bgkv44/Ser-Net/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/bgkv44/Ser-Net/total?label=downloads&amp;color=82b8ff"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6?logo=windows&amp;logoColor=white">
  <img alt="Core" src="https://img.shields.io/badge/core-Xray--core-6f42c1">
  <img alt="Status" src="https://img.shields.io/badge/status-beta-ffd27d">
</p>

<p>
  <a href="https://github.com/bgkv44/Ser-Net/releases">Download</a> ·
  <a href="https://github.com/bgkv44/Ser-Net-android">Android</a> ·
  <a href="https://bgkv44.github.io/Ser-Net/">User guide</a> ·
  <a href="https://t.me/secureNet_Support_new">Support</a> ·
  <a href="README.md">Русский</a>
</p>

</div>

**Contents:** [About](#about) · [Android](#android-version) · [Screenshots](#screenshots) · [Features](#features) · [Protocols](#supported-protocols) · [Modes](#connection-modes) · [Routing](#routing) · [Install](#installation) · [First connection](#first-connection) · [Commands](#sernet-commands) · [Settings](#settings) · [Troubleshooting](#troubleshooting) · [Support](#support)

## About

Ser-Net is a Windows desktop VPN client built on [Xray-core](https://github.com/XTLS/Xray-core). It reads servers from a standard provider subscription link or a single server link and lets you choose one of three modes: keep Russian sites direct, route all traffic through the VPN, or tunnel only the sites and applications you pick.

> [!NOTE]
> Ser-Net does not provide VPN servers, subscriptions or infrastructure access. You need your own compatible link or subscription from a provider.

## Android version

Ser-Net is also available for Android: a tunnel through the system `VpnService`, per-app selection, a quick settings tile and the same subscriptions as on the desktop. It supports the same protocols, including Hysteria2 (enabled in `1.0.0-beta.1.6.1`; older APKs, including `1.0.0-beta.1.6`, do not have it).

- Repository and description: [bgkv44/Ser-Net-android](https://github.com/bgkv44/Ser-Net-android)
- Download APK: [releases page](https://github.com/bgkv44/Ser-Net-android/releases) — builds for `arm64-v8a`, `armeabi-v7a`, `x86` and `x86_64`.

The Android version is built separately from Windows and follows its own version line: it has its own app and its own versionCode.

## Screenshots

<p align="center">
  <img src="docs/screenshots/connection.png" alt="Connection screen: status, timer, speed and server list" width="880">
</p>

<p align="center"><em>Connection screen</em> — status, speed, IP and servers with latency. The public IP is hidden in the screenshot.</p>

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Settings: connection mode, themes, logs and routing" width="880">
</p>

<p align="center"><em>Settings</em> — Smart mode is selected and pending changes are visible. Apply was not pressed. HWID and device name are hidden.</p>

## Features

| Feature | Details |
|---|---|
| **Subscriptions** | Several links at once, single server links (`vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://`, `hysteria2://`), the active subscription's servers on the main screen, and per-card refresh without switching the others. |
| **Subscription data** | Traffic used, expiry date, HWID status and a provider dashboard button when the subscription exposes them. |
| **Server selection** | Search by name or country, latency checks (Ser-Net by default — a real HTTP request through the server; also GET/HEAD, TCP, ICMP), an available-only filter, and fastest-server picking with confirmation. |
| **Routing** | Three modes, ready-made service presets, custom domains and IPs, list import and export. |
| **Tunnel modes** | System proxy without administrator rights, or TUN through the Ser-Net service for system-wide traffic. |
| **DPI evasion** | TLS fragmentation for TLS/REALITY profiles over TCP when connections are blocked by SNI; not applied to Hysteria2 (QUIC/UDP). |
| **Automation** | Launch at Windows sign-in, auto-connect to the fastest server at startup, and `sernet://` links for shortcuts. |
| **Diagnostics** | Core and service logs, core version, service state and update checks inside the app. |

## Supported protocols

| Protocol | Support |
|---|---|
| VLESS | ✅ |
| VMess | ✅ |
| Trojan | ✅ |
| Shadowsocks | ✅ |
| Hysteria2 | ✅ Windows and Android |

Hysteria2 (`hy2://`, `hysteria2://`, JSON subscriptions) runs through the built-in Xray-core outbound (`protocol: "hysteria"`, version 2) on Windows and in the Android version (in APKs from `1.0.0-beta.1.6.1`; older APKs do not have it): TLS, `salamander`/`gecko` obfs, port hopping (`mport`/multi-port, `hop-interval`), `pinSHA256` and `ech`. UDP must reach the server. `insecure=1` without `pinSHA256` is not supported (Xray cannot turn TLS verification off), and the ping tooltip shows this reason. Hysteria2 latency checks always use an HTTP request through the server (`Ser-Net`/`GET`/`HEAD`); TCP and ICMP are not used for it.

A connection is reported as ready only after Xray starts, the TUN adapter (or the local proxy in system proxy mode) comes up, and an end-to-end check through the selected server passes: HTTPS GET `https://www.gstatic.com/generate_204` with certificate verification, expecting HTTP 204. In TUN mode the check goes directly through the adapter; in system proxy mode it goes through the local HTTP proxy `127.0.0.1:10809`. Errors are classified as «Локация недоступна», «Не удалось запустить туннель», «Нет доступа к интернету через выбранную локацию», «Не удалось проверить соединение», or «Соединение потеряно». The external IP is requested separately in the background for display only.

## Supported transports

TCP (raw) · WebSocket (WS) · gRPC · XHTTP (including splithttp) · HTTPUpgrade · mKCP

Security: TLS, REALITY or none (Hysteria2 uses TLS 1.3/QUIC). The legacy `http` transport is migrated to XHTTP; `allowInsecure` was removed in Xray 26.11.9 and is not generated. Availability of a specific combination depends on the server configuration.

## Connection modes

| Mode | Behaviour |
|---|---|
| **System proxy** | Sets a local proxy in Windows settings. Works without administrator rights; apps that honour system proxy settings use it. Local ports: SOCKS5 `127.0.0.1:10808`, HTTP `127.0.0.1:10809`. |
| **TUN** | Brings up a virtual network interface and routes traffic for the whole system. Requires the installed Ser-Net service and a UAC confirmation during installation. |

## Routing

| Mode | Behaviour |
|---|---|
| **Smart** | Russian sites and the local network stay direct; everything else goes through the VPN. |
| **All traffic through VPN** | Everything is tunnelled except local networks and your exceptions. In system proxy mode it is labelled “Traffic through proxy”. |
| **Selected only** | Only rules in the “Through VPN” list are tunnelled; everything else stays direct. Ad-domain blocking works in this mode. |

On an active connection, changes are marked as pending and applied with the **Apply** button. A JSON array of configs is split into servers, and Ser-Net routing settings control them. If a subscription ships a single ready-made JSON config without a server list, it is used as-is with the provider's routing.

## Requirements

- Windows 10 or 11, 64-bit.
- A compatible Xray-core configuration.
- Your own connection link or subscription.
- For TUN: the Ser-Net service (installed from the app, requires a UAC confirmation).

## Installation

1. Open the [releases page](https://github.com/bgkv44/Ser-Net/releases).
2. Pick a file:
   - **Installer** `Ser-Net_..._x64-setup.exe` — regular system installation;
   - **Portable** `SerNet-...-windows-x64-portable.zip` — unpack anywhere and run without installing.
3. Launch Ser-Net.

Current builds are marked **beta**: test versions that may change between releases.

## First connection

1. Open **Subscriptions** in the bottom navigation.
2. Click **Add subscription**, paste the link and press **Load**. Pasting straight from the clipboard works too. The same field accepts a single server link (`hy2://`, `hysteria2://`, `vless://`, `vmess://`, `trojan://`, `ss://`): the server is added to the list at once, without a subscription. Loading and refreshing a subscription also works while the VPN is connected; a new subscription does not switch the active one.
3. With several subscriptions, press **Select** on the one you need; its servers appear on the main screen. While the VPN is connected, the app asks you to confirm disconnecting and switching with the “Disable protection” button.
4. On the **Connection** screen pick a server and press the round power button. Or press **Connect to fastest server**: the app checks the nodes, picks the one with the lowest latency and asks you to confirm.
5. Adjust the connection mode (“Connection”) and routing mode (“Route”) in settings if needed.

## `sernet://` commands

Commands control the app from a shortcut, script or another application. Replace placeholders in braces with your own values.

| Command | Action |
|---|---|
| `sernet://connect` | Connect to the selected server, or start fastest-server picking when none is selected. If the VPN is already connected, the command does not switch it. |
| `sernet://open` | Show the window and connect if the VPN is not running and no other operation is in progress. |
| `sernet://disconnect` | Disconnect the VPN (including a connection attempt in progress). |
| `sernet://toggle` | Turn the VPN on if it is off, and vice versa. |
| `sernet://best` | Check servers and pick the fastest one; a new connection or a notably faster server needs confirmation. |
| `sernet://refresh` | Refresh the active subscription (also works while the VPN is connected). |
| `sernet://add/{url}` | Add an http/https subscription from a URL-encoded link; while connected, the new subscription does not switch the active one. |
| `sernet://server/{name-or-country-code}` | Select a supported server by exact country code or part of its name. |
| `sernet://routing/off` | Return to Smart mode; manual rules are kept. |
| `sernet://routing/mode/smart` | Enable Smart mode. |
| `sernet://routing/mode/global` | Enable All traffic through VPN. |
| `sernet://routing/mode/selective` | Enable Selected only. |
| `sernet://routing/add/{base64}` | Import rules from base64url: JSON arrays `proxy`/`direct`/`block`, or a plain list. |

While the VPN is connected, routing changes made by commands take effect after pressing **Apply** in the routing settings. The in-app reference with copy buttons lives under **Settings → “URL schemes”**.

## Settings

- **Tunnel** — TLS fragmentation, multiplexing (mux), sniffing, routing profiles, preferred IP (AUTO/IPv4/IPv6), VPN DNS (Internal / Cloudflare `1.1.1.1` / Google `8.8.8.8`), MTU (auto, 1280, 1400, 1500). Most of them apply on the next connection; fragmentation reconnects immediately if the server supports TLS/REALITY.
- **Connection** — connection mode (system proxy or TUN), Ser-Net service (install, update, reinstall), auto-connect (check servers and connect to the fastest one at startup), local proxy (SOCKS5 `127.0.0.1:10808` and HTTP `127.0.0.1:10809`, SOCKS5 auth), network (capture system DNS, block UDP), the “Ads and trackers” switch.
- **Route** — routing mode and rules (“How the internet works”).
- **Latency test** — check method (Ser-Net, GET, HEAD, TCP, ICMP), test URL for HTTP modes and timeout (1–15 s; default 3 s).
- **Theme** — light, dark or system.
- **Launch with Windows** — start at sign-in without a UAC prompt.
- **URL schemes** — `sernet://` command reference with copy buttons.
- **Logs** — core and service journals for the last minute, with copy.
- **About** — app version, Xray-core version, service version, HWID, device, update checks and the “Beta updates” switch.

> [!WARNING]
> A subscription URL is access to your account. Do not post it in chats or attach it to issues. Logs without the link are enough for diagnostics.

## Troubleshooting

- **No servers appeared** — check the subscription link and press “Refresh”. A failed download keeps the previous list.
- **“Device limit exceeded”** — the panel limits devices by HWID. Remove an old device in the provider dashboard and refresh the subscription.
- **Cannot connect** — try another server and check the connection mode. For TUN, make sure the Ser-Net service is installed.
- **Hysteria2 does not work** — make sure the network allows UDP/QUIC to the server on its port. The connection is confirmed by an end-to-end check through the tunnel (HTTPS GET `https://www.gstatic.com/generate_204`, expecting HTTP 204; in system proxy mode through the local HTTP proxy). An `insecure=1` profile without `pinSHA256` is rejected by Xray; the ping tooltip shows that reason.
- **A site takes the wrong route** — check the mode, the relevant rule list, and apply pending changes.
- **Need details** — open “Settings” → “Logs”, copy the journal and attach it to your report.

## Support

- User guide: [bgkv44.github.io/Ser-Net](https://bgkv44.github.io/Ser-Net/)
- Telegram: [@secureNet_Support_new](https://t.me/secureNet_Support_new)
- Bugs and ideas: [GitHub Issues](https://github.com/bgkv44/Ser-Net/issues)

Include the version from About and attach logs. Never send your subscription link or passwords.

## Source code

This repository publishes ready-to-use builds, documentation and the user guide. Application source code is not hosted here, so the program cannot be built from this repository — use the files on the [releases page](https://github.com/bgkv44/Ser-Net/releases).

## Important

Check the legal requirements in your jurisdiction before using or distributing the program. Do not use or distribute it where it is prohibited or restricted by applicable law.

---

<div align="center">
  <sub>Ser-Net · <a href="#">Back to top</a> · <a href="README.md">Русская версия</a> · <a href="https://github.com/bgkv44/Ser-Net/releases">Releases</a></sub>
</div>
