# CYDBlocker

<p align="center">
  **Take Back Your Internet.**

  An open-source DNS ad blocker powered by ESP32.
</p>

<p align="center">
  <a href="https://x-zard-x.github.io/CYDBlocker/"><strong>🚀 Install CYDBlocker</strong></a>
  ·
  <a href="https://github.com/X-Zard-X/CYDBlocker/issues/new">Report a bug</a>
  ·
  <a href="https://github.com/X-Zard-X/CYDBlocker">⭐ Star on GitHub</a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/X-Zard-X/CYDBlocker?style=for-the-badge&label=STARS" alt="GitHub stars">
  <img src="https://img.shields.io/github/forks/X-Zard-X/CYDBlocker?style=for-the-badge&label=FORKS" alt="GitHub forks">
  <img src="https://img.shields.io/github/issues/X-Zard-X/CYDBlocker?style=for-the-badge&label=ISSUES" alt="GitHub issues">
</p>

## About

CYDBlocker is a DNS ad blocker that runs on an ESP32. Point your router or individual device at it, and it blocks domains found on its blocklist.

## Supported boards

| Board | Firmware version |
|---|---|
| ESP32-2432S028 (CYD) | 3.0.0 |
| ESP32 DevKit V1 | 1.0.0 |

## Features

- DNS filtering with a blocklist
- Web dashboard with request statistics
- Wi-Fi setup from your phone or computer
- Backup upstream DNS server
- Status screen on the CYD

## How it works

Your device sends DNS requests to CYDBlocker. The ESP32 checks each requested domain against its blocklist. Blocked domains are denied, while allowed requests are forwarded to an upstream DNS server.

```mermaid
flowchart TD
    A[Your phone, PC or other device] --> B[CYDBlocker ESP32]
    B --> C{Domain on blocklist?}
    C -->|Yes| D[Request blocked]
    C -->|No| E[Upstream DNS server]
    E --> F[DNS response returned]
    F --> A
```

## Hardware requirements

| Component | Requirement |
|---|---|
| Board | ESP32-2432S028 (CYD) or ESP32 DevKit V1 |
| USB cable | USB data cable |
| Wi-Fi | 2.4 GHz network |
| Computer | Chrome or Edge for browser-based installation |

## Setup

1. Connect the board with a USB data cable and flash it from the [browser installer](https://x-zard-x.github.io/CYDBlocker/) using Chrome or Edge on a computer.
2. Join the **CYDBlocker Setup** Wi-Fi network.
3. Open `192.168.4.1` (DevKit V1: `192.168.4.1/setup`) and enter your 2.4 GHz Wi-Fi details.
4. Find the board’s IP address on the CYD screen, your router’s device list or the serial logs.
5. Set that IP as the DNS server on your router or individual device.

## Limitations

DNS blocking can’t remove ads served from the same domain as the content, such as most YouTube ads. Devices using their own encrypted DNS can bypass it.

## Author

Made by **Zard**.
