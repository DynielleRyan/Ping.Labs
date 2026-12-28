# Ping.Labs

**This repository has the downloads and guide only. The source code is private.**

Simulated network devices for testing and demoing PRTG, with no hardware needed.

1. Run Ping.Labs on one computer.
2. Add switches, servers, firewalls, UPSes and more on its web page.
3. Point PRTG at them. They answer over your network like real devices.
4. Break something and watch the sensor turn red.

![Rack view: each rack wired to the PRTG probe that watches it](screenshots/room.png)

**Rack view** shows your lab in 3D, with each rack wired to the probe that monitors it. The probe has to be able to reach the computer Ping.Labs runs on, over the same network, routing or a VPN.

![Every device, service, protocol and fault Ping.Labs can simulate](screenshots/simulates.png)

## Download

| Computer | File in [downloads](downloads) | How to start it |
| --- | --- | --- |
| Windows | `Ping.Labs.exe` | Run it. If Windows warns you, click **More info > Run anyway**, then allow network access. It sits in the tray near the clock. |
| Debian, Ubuntu | `Ping.Labs.deb` | `sudo apt install ./Ping.Labs.deb` |
| Raspberry Pi, ARM | `Ping.Labs-arm64.deb` | `sudo apt install ./Ping.Labs-arm64.deb` |
| Other Linux | `Ping.Labs.run` | `chmod +x Ping.Labs.run && ./Ping.Labs.run` |
| Mac with Apple silicon (beta) | `Ping.Labs-mac.zip` | Unzip, drag **Ping.Labs** to Applications, open it. |

**Mac:** macOS blocks it the first time. Open **System Settings > Privacy & Security** and click **Open Anyway**. Quit from **Settings** on the web page. The Mac version is new and hasn't been tested on a real Mac yet.

On Linux, run the command in the folder that holds the file (usually `cd ~/Downloads`). Then open **Ping.Labs** from your application menu, or `http://localhost:8080`.

WMI over DCOM needs Linux or a Mac. On a Mac, database servers and a second WMI device don't work yet, because they need their own IP address.

## New in 3.0

- 3.0.1: each device says why it isn't working, and how to fix it.
- 3.0.2: the Linux downloads install again.
- A new layout: a sidebar, one search for devices, views and settings, and tooltips on the fields.
- **Rack view** replaces the 3D room: turn it, zoom it, drag racks, devices and probes, and see which probe watches what.
- Each device has its own tabs: **Setup**, **Add to PRTG**, **Break it**, **Services**, **Sensors** and **Logs**.
- Change a login or port right where you copy it.
- Each device shows how often it is asked, worked out from what arrives.
- Enter your PRTG address and API key once, under **Settings**.
- Racks fold away, and a new install offers a ready-made starter lab.
- Fixed: large volumes showing 0 % free, the firewall's CPU and memory sensors, the Windows tray menu, and repeated clicks adding several devices.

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

1. In Ping.Labs, add a device and click it to see its values.
2. In PRTG, add a device with that IP address.
3. Type in the login shown, then add sensors.

**[Full guide](GUIDE.md)** · [All rights reserved](LICENSE)
