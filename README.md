# CYDBlocker

A DNS ad blocker that runs on an ESP32. Point your router or device at it, and it blocks domains on its blocklist.

**[Install from your browser](https://x-zard-x.github.io/CYDBlocker/)** (Chrome or Edge on a computer)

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

## Setup

1. Connect the board with a USB data cable and flash it from the installer page.
2. Join the **CYDBlocker Setup** Wi-Fi network.
3. Open `192.168.4.1` (DevKit V1: `192.168.4.1/setup`) and enter your 2.4 GHz Wi-Fi details.
4. Find the board’s IP address on the CYD screen, your router’s device list or the serial logs.
5. Set that IP as the DNS server on your router or device.

## Limitations

DNS blocking can’t remove ads served from the same domain as the content, such as most YouTube ads. Devices using their own encrypted DNS can bypass it.

## Author

Made by Zard.
