# Ping.Labs

**This repository has the downloads and guide only. The source code is private.**

Simulated network devices for testing and demoing PRTG, with no hardware needed.

1. Run Ping.Labs on one computer.
2. Add switches, servers, firewalls, UPSes and more on its web page.
3. Point PRTG at them. They answer over your network like real devices.
4. Break something and watch the sensor turn red.

![The 3D server room with the device panel](screenshots/room.png)

**This repository has the downloads and guide only. The source code is private.**

## Download

| Computer | File in [downloads](downloads) | How to start it |
| --- | --- | --- |
| Windows | `Ping.Labs.exe` | Run it. If Windows warns you, click **More info > Run anyway**, then allow network access. It sits in the tray near the clock. |
| Debian, Ubuntu | `Ping.Labs.deb` | `sudo apt install ./Ping.Labs.deb` |
| Raspberry Pi, ARM | `Ping.Labs-arm64.deb` | `sudo apt install ./Ping.Labs-arm64.deb` |
| Other Linux | `Ping.Labs.run` | `chmod +x Ping.Labs.run && ./Ping.Labs.run` |

On Linux, run the command in the folder that holds the file (usually `cd ~/Downloads`). Then open **Ping.Labs** from your application menu, or `http://localhost:8080`.

WMI over DCOM needs Linux. Everything else works on both.

## New in 2.5

- Move whole racks in the simple view too. Both views keep the same order.
- Drag the side panel wider or narrower.
- One lab file: PRTG setup steps and the lab together, as a `.txt`.
- Delete and remove ask in an app window, not a browser popup.
- "Sensors that fit" and "What PRTG should show" fold away.
- Windows tray notification when a new version is out.

## What you can simulate

| | |
| --- | --- |
| **Devices** | Switch, router, firewall, Linux and Windows server, VMware ESXi, SQL Server, MySQL, PostgreSQL, NAS, UPS, printer, sensor, access point, or a blank one |
| **Protocols** | SNMP v1/v2c/v3, WMI, SSH, Remote Desktop, database logins, SSL, VMware, HTTP, NetFlow, traps, syslog |
| **Faults** | Power, fan, service, wrong password, slow or lost replies, full disk, high CPU |

## Screens

| Racks | Break something |
| --- | --- |
| ![Devices listed by rack](screenshots/simple.png) | ![A broken port listed with a Fix button](screenshots/break.png) |

| Add a device | Set it up in PRTG |
| --- | --- |
| ![The Add a device window](screenshots/add-device.png) | ![What to type into PRTG for a device](screenshots/connect.png) |

## Add it to PRTG

1. In Ping.Labs, add a device and open its **Connect** tab.
2. In PRTG, add a device with that IP address.
3. Type in the login shown, then add sensors.

**[Full guide](GUIDE.md)** · [All rights reserved](LICENSE)
