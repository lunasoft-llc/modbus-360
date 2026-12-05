<div align="center">

<img src="modbus360-banner.svg" alt="MODBUS 360: Modbus TCP/RTU master, slave simulator and diagnostics" width="100%" />

**A cross-platform Modbus TCP/RTU master, slave simulator and diagnostics workbench for industrial engineers.**

[![Latest release](https://img.shields.io/github/v/release/lunasoft-llc/modbus-360?style=for-the-badge&label=release&color=2563eb)](https://github.com/lunasoft-llc/modbus-360/releases/latest)
[![Platforms](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-555?style=for-the-badge)](https://github.com/lunasoft-llc/modbus-360/releases/latest)
[![.NET 9](https://img.shields.io/badge/.NET%209-Avalonia-7c3aed?style=for-the-badge)](https://dotnet.microsoft.com/)

[**Download**](https://github.com/lunasoft-llc/modbus-360/releases/latest) · [Website](https://lunasoft.az/en/products/modbus-360) · [Features](#features) · [Install](#install) · [Modbus testing guide](https://lunasoft.az/en/blog/how-to-test-a-modbus-device-tcp-rtu)

</div>

---

## Why MODBUS 360

Commissioning PLCs, energy meters, drives and RTUs usually means juggling a polling tool, a simulator, a serial sniffer and a spreadsheet of register addresses. MODBUS 360 puts all of that into one desktop app:

- **Master**: poll, decode, scale, chart and write registers on live devices.
- **Slave / server**: simulate a device with realistic, changing values before the hardware arrives.
- **Diagnostics**: raw frames, traffic sniffer, address scanner and Unit ID finder.
- **Operator dashboard**: gauges, trends, status lamps and command buttons with alarm limits.
- **AI register-map import**: turn a device's PDF manual into a ready-to-use register profile with OpenAI, DeepSeek or a local model.
- **MCP server**: let AI agents such as Claude, Cursor or VS Code read your devices, with every write approved by you.

<img src="modbus360-architecture.svg" alt="MODBUS 360 polls field devices as a Master, serves a simulated device to a SCADA or HMI under test, and turns PDF manuals into register profiles" width="100%" />

## Features

### Connectivity

| | |
|---|---|
| Transports | Modbus TCP/IP, Modbus RTU (serial), Modbus RTU over TCP |
| Connections | Saved device profiles, transport settings and live link telemetry on one page |
| Sessions | Multiple parallel, isolated device sessions |
| Serial | Auto COM-port discovery, baud rate, data bits, parity, stop bits, flow control |
| Recall | Last working connection and per-IP register layouts are restored automatically |

### Polling and data decoding

- Smart block polling: adjacent registers are read in a single request.
- Coils, Discrete Inputs, Holding Registers and Input Registers.
- `Int16`, `UInt16`, `Int32`, `UInt32`, `Float`, `Double`, `Boolean`, `Hex`.
- Word/byte order `ABCD`, `CDAB`, `BADC`, `DCBA`; raw hex shown next to the decoded value.
- Scaling: `value = raw × multiplier + offset`, with engineering units.
- Writes with FC05, FC06, FC15, FC16; FC23 read/write multiple registers.

### Slave simulator

- Modbus TCP and RTU server with all four register tables.
- Per-register simulation: manual, count up, alternate, random.
- Float32 random signals and a **three-phase power meter simulation** (voltage, current, power factor, frequency, active power and an accumulating energy counter).
- Paste address/value columns straight from Excel.
- Live client count, master-write synchronisation and request log.
- Save the whole device as a reusable `.m360slave` profile.

### Diagnostics

- **Test Center** for raw Modbus TCP frames (MBAP + PDU) with validation and TX/RX view.
- Traffic sniffer with CSV export.
- Address scanner and Unit ID device finder.
- Real-time charts and connection performance metrics.

### Operator dashboard

- Value, gauge, trend, status lamp and command tiles.
- Low/high alarm limits per tile, normal or wide tiles, named layouts.
- Edit tiles in a side inspector; add any polled register from the Live Grid.

### MCP server for AI agents

- Turn it on in **Settings → MCP server**: a local endpoint (`http://localhost:3360/mcp`) protected by an access token.
- Agents can read status, profiles and registers, add registers to the Live Grid and read the traffic log.
- Writes are off by default; when enabled, each write waits for your approval in the app.
- Ready-made setup for Claude Code and a JSON config for other MCP clients are on the same page.

### AI register-map import from PDF

Point MODBUS 360 at a device manual and it extracts the register table (address, name, data type, scale, unit and word order) into an editable JSON preview. Every row keeps its source page so you can check it against the manual before saving it as a **Master profile** or opening it directly in the **Slave simulator**.

<details>
<summary>How it works and example map</summary>

1. Pick the AI provider in **Settings → AI provider** and save its key: **OpenAI** reads the PDF itself (scanned pages work), **DeepSeek** and **Custom (OpenAI-compatible)** such as Ollama receive text extracted on your computer.
2. Open **Connections → Import register map** and choose the PDF (up to 20 MB).
3. Review the JSON and resolve warnings. Large manuals can be split to the register pages.
4. **Save Master** to add it to the Connections profile list, or **Save and open Slave** to simulate it.

You can also paste an existing JSON map without any API call:

```json
{
  "name": "Example meter",
  "unitId": 1,
  "registers": [
    {
      "name": "Voltage",
      "address": 0,
      "type": "HoldingRegister",
      "dataType": "Uint16",
      "multiplier": 0.1,
      "offset": 0,
      "unit": "V",
      "source": "Page 12, 40001",
      "initialWords": [2300]
    }
  ]
}
```

Addresses are zero-based. Two-word values use wire byte order `ABCD`, `BADC`, `CDAB` or `DCBA`.

</details>

> Modbus ASCII and Modbus UDP are not currently supported.

New to Modbus troubleshooting? Read [How to Test a Modbus Device: A Practical Guide to Modbus TCP and RTU](https://lunasoft.az/en/blog/how-to-test-a-modbus-device-tcp-rtu): register addressing, float byte order, exception codes and RS-485 wiring.

## Install

Download from the [latest release](https://github.com/lunasoft-llc/modbus-360/releases/latest). Each release ships a `checksums.txt` for SHA-256 verification.

| Platform | Package | Notes |
|---|---|---|
| **Windows** | `Modbus360_Setup_v*.exe` or `Modbus360-Windows-v*.zip` | Installer adds *Modbus360 Master* and *Modbus360 Slave* shortcuts. Portable: run `Modbus360.exe`, or `Modbus360.exe --slave` for the simulator. |
| **Linux** | `Modbus360-Linux-v*.zip` | Self-contained. Keep executable permissions when extracting. |
| **macOS** (Apple Silicon) | `Modbus360-macOS-Apple-Silicon-v*.dmg` / `.zip` | Self-contained `.app`. Intel Macs are not supported. |

<details>
<summary>macOS: app blocked by Gatekeeper</summary>

Packages are ad-hoc signed but not notarized. After dragging the app to Applications:

```bash
xattr -cr /Applications/Modbus360.app
```

Then Control-click the app and choose **Open**.

</details>

## Built with

.NET 9 · Avalonia UI 11 · CommunityToolkit.Mvvm · FluentModbus · LiveChartsCore

This repository is the public distribution channel for MODBUS 360. Source code is maintained privately.

## Support

Developed by [LUNASOFT INDUSTRIAL SYSTEMS](https://lunasoft.az), Baku, Azerbaijan.
Questions, bug reports and feature requests: [support@lunasoft.az](mailto:support@lunasoft.az).

© 2024–2026 LUNASOFT INDUSTRIAL SYSTEMS. All rights reserved.
