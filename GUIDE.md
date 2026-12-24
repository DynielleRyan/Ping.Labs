# Ping.Labs guide

Everything Ping.Labs can do. For installing it, start with the [front page](README.md).

## Light and dark

The page starts in light mode. **Settings > Dark mode** switches it, and the browser remembers your choice.

## Open it by name

Other computers on the same network can open the page as **http://simulator.local** instead of typing the IP address. On Windows, **http://simulator** works too. If port 80 is free on the computer, no port number is needed; otherwise add the port, like `http://simulator.local:8080`.

The name is shown under **Settings**. Click it to change it. If a colleague's simulator already uses the name, yours adds a number, like `simulator-2.local`. You can also set `SIM_NAME` before starting it.

Names work like a printer's name: on the same network only, not over a VPN or between offices. Use the IP address there. For PRTG itself, the IP address is the safer choice.

## Windows

1. Run `Ping.Labs.exe`.
2. If Windows warns about an unknown app, click **More info > Run anyway**.
3. Allow network access when Windows asks.

Keep the black window open. Closing it stops the simulator.

## Start it automatically

Use the **Autostart** switch under **Settings**.

- **Windows:** it starts when you sign in, in its normal window. It's also listed in Task Manager under **Startup apps**. Keep the program file where it is, or turn the switch on again after moving it.
- **Linux:** it starts with the computer, before anyone signs in.

You can also use the command `startup on`, `startup off` or `startup status`. On Linux, put `sudo device-simulator` in front.

Devices with their own IP address need **Run as administrator** on Windows, so those don't work after an automatic start.

## Update

When a new version is out, a banner appears at the top of the page. Click **Update now**, or **Later** to hide it until the next version. Your devices are kept, and the page reloads when it's done. On Windows, the tray icon also shows a notification once for each new version, so you hear about it with the page closed. Click it to open the page. On Linux you can also run `sudo device-simulator update`.

## If your antivirus complains

The Windows file isn't signed, and it opens network ports, so some antivirus programs distrust it. Don't turn the antivirus off. Build the file yourself with the steps below, or report it to the antivirus maker as a false alarm.

## Linux

**The easiest way is the `.deb` file**, on Debian, Ubuntu, Mint, Raspberry Pi OS and anything else that uses apt. Download `Ping.Labs.deb`, or `Ping.Labs-arm64.deb` on a Raspberry Pi or another ARM computer.

- On a desktop, double-click it and press Install.
- On a server or in a terminal, from the folder you downloaded it to:

      sudo apt install ./Ping.Labs.deb

It installs the simulator as a service, starts it, and makes it start with the computer. Install a newer `.deb` the same way to update, or use **Check for updates** under **Settings**. Your devices are kept.

To remove it, run `sudo apt remove ping.labs`. Your saved devices stay in `/var/lib/device-simulator`. `sudo apt purge ping.labs` deletes them too.

**On other Linux computers**, use the `.run` file. Linux doesn't let a downloaded file run until you allow it, and most file managers open a script instead of running it, so use a terminal:

    chmod +x Ping.Labs.run
    ./Ping.Labs.run

It asks for your password once, then installs and starts the simulator.

**By hand**, with the archive:

    tar xzf Ping.Labs.tar.gz
    cd ping-labs
    sudo sh install.sh

However you install it, it starts with the computer afterwards. The **Autostart** switch under **Settings** changes that. Then open `http://<address>:8080`, or `http://simulator.local` from another computer on the same network.

## SNMP

1. Click **Add device** and pick a type.
2. Click the device. Add a device in PRTG with the address shown in its panel.
3. Under **Credentials for SNMP Devices**, enter the version, community string and port shown on the page.
4. Add **SNMP System Uptime** first, then the other sensors it suggests.

Devices share one IP address and each has its own port, so check the port first if something looks wrong.

## WMI

PRTG reaches WMI through DCOM or WSMan. **WMI Protocol** in the PRTG Administration Tool decides which one a probe uses.

1. Add a **Windows server**.
2. In PRTG, enter the login from the page under **Credentials for Windows Systems**.
3. Set **Preferred Data Source** to **WMI only**.
4. **WSMan only:** on the probe's computer, run this once in PowerShell as administrator, with the simulator's address:

       Set-Item WSMan:\localhost\Client\TrustedHosts -Value 192.168.1.50 -Concatenate -Force

5. Add WMI sensors. Sensors marked v2 need WSMan.

Only one Windows machine per IP address can do WMI. A second one (another Windows server, or a SQL Server) shows **WMI needs its own IP address here**. Type a free address and press **Use it**. With WSMan and v2 sensors, you can also share the address and give each one its own port under **Setup > Network**.

**⋯ > Log** shows every query PRTG sent and what came back, newest first. If a sensor fails, look there first, or press **Only problems**. You can also save the full WMI conversation to a file there.

### A login that isn't an administrator

On a Windows server, **Setup > What the PRTG login is allowed to do** starts as **Administrator**. Switch to **Not an administrator** and take rights away to see what PRTG gets:

| Right turned off | What is refused |
| --- | --- |
| Remote Management Users | Everything over WSMan |
| WMI namespace (Root\CIMV2) | Everything |
| Performance Monitor Users | Performance counters, such as CPU load |
| Read the service list | Service sensors |
| Manage auditing and security log | Security event log |

Over DCOM, a login that isn't an administrator is refused altogether, as PRTG's own guide asks for an administrator there. **⋯ > Log** names the missing right. The rights follow Paessler's articles on [WMI sensors](https://helpdesk.paessler.com/en/support/solutions/articles/76000062954-my-wmi-sensors-don-t-work-what-can-i-do) and [non-administrator accounts](https://helpdesk.paessler.com/en/support/solutions/articles/76000088235-how-can-i-use-a-non-administrator-windows-account-for-wmi-monitoring-via-the-wsman-protocol-). Real Windows may word its errors differently.

## Mac

Needs a Mac with Apple silicon and macOS 12 or newer. This version is a beta.

1. Unzip `Ping.Labs-mac.zip` and drag **Ping.Labs** to your Applications folder.
2. Open it. macOS blocks it because it isn't notarized by Apple: open **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
3. Allow network access if asked. The page opens in your browser.

Not on a Mac yet: giving a device its own IP address. That rules out database servers and a second WMI device.

It runs in the background with no window or Dock icon. Open the app again to get the page back. **Settings** on the page has **Start at sign-in**, **Check for updates** and **Quit Ping.Labs**.

To remove it, turn off **Start at sign-in**, quit, and move the app to the Trash. Your devices are in `~/Library/Application Support/DeviceSimulator`.

## See your real PRTG sensors

Click a device, then open **Sensors in your PRTG**. Type PRTG's address and an API key (in PRTG: **Setup > Account Settings > API Keys**, read access is enough). Ping.Labs then lists the sensors PRTG has on that device, with their status, and only ever reads. It also shows under the device's name whether your local probe, a remote probe or a multi-platform probe (MPP) monitors it. The device in PRTG must use the address Ping.Labs shows for it. Devices that share this computer's address are told apart by name, so give them the same name in PRTG.

The key is kept on the computer running Ping.Labs and is never shown on the page again.

## Lab file and PRTG setup instructions

Under **Settings > Lab file**, **Save file** downloads one text file, such as `simulator-lab.txt`. It starts with what to type in PRTG for each device (address, ports, credentials and the sensors that fit, under PRTG's own headings), followed by the lab itself. **Open** that same file in Ping.Labs to get the devices. Lab files saved as `.json` by older versions still open.

The instructions are for the computer that saved the file, so after opening a lab somewhere else, save it again there. The file holds the devices' passwords and community strings.

## Browser warnings on downloads

The page is served over plain `http`, so Chrome and Edge warn about some downloads from another computer, such as the `.pcap` capture. The lab file is a text file, which they don't flag. Choose **Keep** for the capture, or open the page on the simulator's own computer at `http://localhost:8080`, where browsers don't warn.

## Which services a device can have

Each device only offers what a real one would run. A switch gets a web page, SSH, a TLS port and an open port, not a mail or FTP server. Empty and copied devices can have any of them.

## Copying and deleting a device

**Duplicate** and **Delete** sit at the top of the device panel, next to **Reboot** and **Turn off**. A copy gets the next free name and the same settings. Delete asks you to confirm.

## Database servers

Each database is its own device, the way it usually is in a real network. Click **Add device** and pick **SQL Server**, **MySQL server** or **PostgreSQL server**. You first give it its own IP address, and the dialog says whether that address is free. This needs admin rights: the Linux service has them, on Windows use **Run as administrator**. The device's panel shows the server, port, database, user and password to type into PRTG.

| Device | Runs on | Sensor in PRTG |
| --- | --- | --- |
| SQL Server | Windows | Microsoft SQL v2, ADO SQL v2, WMI Microsoft SQL Server (2005 to 2022) |
| MySQL server | Linux | MySQL v2 |
| PostgreSQL server | Linux | PostgreSQL |

- **Login:** user and password are the device's Windows login (`prtg` / `prtg` unless you changed them). `sa`, `root` and `postgres` work too, with the same password.
- **SQL Server login and encryption:** use SQL Server authentication (Windows authentication works too). The certificate is self-made, so tick "trust the server certificate" if the sensor asks for encryption.
- **What it answers:** there is no real database. Any `SELECT` returns one row with the number set under **Setup > Database**, so `SELECT COUNT(*) FROM orders` works. Questions about the server itself, such as its version and its list of databases, get proper answers.
- **Break it:** the "stopped" button under **⋯ > Break something** stops the database. "Refuse logins" gives a login failed error and "Delay in ms" makes queries slow.
- **WMI:** the SQL Server device answers the WMI sensors on its own address. Named instances aren't simulated.

Not simulated: **Oracle SQL v2**, and **Microsoft Azure SQL Database**, which needs a real Azure account.

A Windows server you added a SQL Server to in an older version keeps it.

## SSH and Remote Desktop

**Linux devices** (Linux server, MySQL, PostgreSQL) answer SSH. **Windows devices** (Windows server, SQL Server) answer Remote Desktop. Devices you already had get these when you update.

**SSH sensors in PRTG:** in the device's settings, open **Credentials for Linux/Solaris/macOS (SSH/WBEM) Systems**, turn off inheritance, and type the User Name, Password and **SSH Port** shown in the device's panel, under **SSH**. The port is 22 when the device has its own IP address, and usually 2222 when it shares this computer's.

| Sensor | What you get |
| --- | --- |
| SSH Load Average v2, SSH Meminfo v2 | Follow the CPU and memory sliders |
| SSH Disk Free v2, SSH INodes Free v2 | Two disks, `/` and `/data`, following the disk sliders |
| SSH Remote Ping v2 | Every ping succeeds; no real ping is sent |
| SSH Script | `sample.sh` returns the CPU load |
| SSH Script Advanced | `sample.xml.sh` returns the CPU load |

Nothing runs on your computer: the simulator makes up the answer to each command. If a sensor fails, open **⋯ > Log**. It lists every command PRTG sent, and marks the ones the simulator doesn't know. Copy that line and report it.

**RDP (Remote Desktop) sensor:** add it to a Windows device and set the sensor's port to the one in the device's panel, under **RDP**, (3389 with its own IP address, otherwise 33389). There is no desktop behind it, so a real Remote Desktop client connects and shows nothing.

To see the sensors go down, use **Connect > More sensors: add a service** and switch on **Refuse logins** or **Stop answering**.

## SSL/TLS sensors

Network gear and servers can get a **TLS/SSL port** under **Connect > More sensors: add a service**: add it, then use the **SSL Certificate** or **SSL Security Check** sensor against the address and port shown. The certificate is made up and self-signed, so tell the sensor to accept an unknown issuer (and, with the **SSL Certificate** sensor, to skip the revocation check, since there's no real one to look up).

Below the port, choose what the certificate should look like:

| Setting | What the SSL Certificate sensor sees |
| --- | --- |
| Good: matches the address | A normal certificate, valid for a year, naming the device's own address |
| Expired | The same certificate, but its validity ended yesterday |
| Doesn't match the address | A certificate naming something else entirely, so a hostname check fails |
| Weak key (1024-bit RSA) | A certificate that is otherwise fine, but with a key PRTG rates as too short |

**Also accept old, weak TLS (1.0 and 1.1)** controls what the **SSL Security Check** sensor finds: off (the default) refuses TLS 1.0 and 1.1, so the sensor reports them denied; on, it accepts them too. SSL 3.0 is always refused, since nothing still able to run this simulator can offer it either.

## VMware sensors

Add a **VMware ESXi host** device and it comes with everything the four VMware (SOAP) sensors need: three virtual machines, two datastores and a handful of hardware health readings, already connected up the way a real ESXi host presents them.

Add the sensor straight against the device's address, using the **VMware/XenServer** credentials shown in the device's panel (the user name and password are made up; PRTG just needs something to send). Since PRTG asks for a specific object by its Managed Object Identifier (MOID) rather than discovering it, use these fixed IDs:

| Sensor | Object | MOID |
| --- | --- | --- |
| VMware Host Hardware Status (SOAP) | the host itself | `ha-host` |
| VMware Host Performance (SOAP) | the host itself | `ha-host` |
| VMware Virtual Machine (SOAP) | web-01 / app-01 / db-01 | `vm-101` / `vm-102` / `vm-103` |
| VMware Datastore (SOAP) | datastore1 / nas01 | `datastore-201` / `datastore-202` |

The certificate on this port is self-made, so tell the sensor to accept an unknown issuer, same as for the SSL sensors above.

The device's knobs drive what the sensors see: the CPU and memory sliders move the host's and VMs' usage figures, the disk slider moves the datastores' free space, **"A hardware sensor goes into alarm"** turns the host's overall status (and a couple of its health sensors) red, and **"Power off one virtual machine"** takes web-01 down, zeroing its CPU/memory/uptime figures.

## Keeping it safe

- **Anyone on your network can open the simulator's page** and change things, unless you set a password: **Settings > Password**. Other computers then get a Ping.Labs sign-in screen. The computer the simulator runs on, opened as `localhost`, is never asked, so you can change or remove a forgotten password there. On a Linux server with no screen, reach it through SSH with `ssh -L 8080:localhost:8080 you@server`, then open `http://localhost:8080`.
- Starting the program with `SIM_PASSWORD` set still works. Everyone is then asked, this computer included.
- The page uses plain `http`, so someone watching the network could read the password. Don't reuse one that matters.
- Keep it on a lab or office network. Don't open its ports to the internet.
- The logins it shows are made up for testing. Don't reuse a real password for them.
- The page only answers to an IP address, `localhost`, a short or `.local` name, or the computer's own name. A company name for it that differs from the computer's name is refused.

## What happened

A panel at the bottom of the window stays in view however many racks there are. It counts what is broken right now and lists each problem with its device and rack, what PRTG will make of it, which sensor to check, and how long it has been broken. Fix one, or all of them, from there. The **PRTG requests** tab shows what has been asked across all devices. Drag its top edge to resize it, or hide it to a single line.

## The 3D room

The main screen is a small server room. Devices sit in racks, the way they do in a real one: a "Shop" rack might hold a switch, a Windows server and a UPS.

- **+ New rack** at the top makes an empty rack. Each rack has its own **+ Add** button, so the device goes straight into that rack. The Add device window also lets you pick the rack, or make a new one.
- **Move a device** by dragging it onto another rack in Simple view, with **Move to** in the rack's window, or with **Rack** under the device's **⋯ > Setup**.
- **Hide panel**, at the top, puts the device panel away so the racks get the whole window. Picking a device, or **Show panel**, brings it back.
- **Rename** a rack from its header. An empty rack can be deleted.
- In the 3D room, drag to turn it, scroll to zoom, and click a rack to see every device in it. The floating label shows the rack's name and how many devices it holds. A rack's light follows its worst device, so it turns red when anything inside is broken, and it flashes when PRTG asks one of them something.
- **Simple** shows the racks as plain lists side by side. Choose 1, 2 or 4 across. Each device is one line with a chip that says when it was last reached.

Press **Arrange racks** in the room to design it yourself. Drag a rack to another square, drop it on a rack to swap the two, and use **Room size** − and + to make the room smaller or bigger (up to 5 by 5 squares). Where you put things is remembered in that browser. Little admins walk the aisles, and go and stand by a rack when it breaks.

The simulator remembers which one you picked. If a computer has no graphics card and the room is slow, the simulator drops the glow first and then tells you to use Simple. The room fits 20 racks, so use Simple for more.

**The room:** drag a rack by its top or side to move it, and drag the floor to turn the room. Two dogs live downstairs: Packet, a black labrador, and Ping, a golden retriever. Cache, the cat, sleeps on a cooling unit. They have their own houses and bowls. They wander the office and ask the staff for a pat, but never go into the server room. You can click any of them to pet them too.

**Freeze** stops the animation to save your computer's resources, and is remembered in that browser. Racks and pets still respond when you click them.

**Change the order in a rack:** drag a device up or down, in the 3D room or in the Simple view (grab the dots). In Simple view you can also drag it to another rack, or select its name and press Alt+Up or Alt+Down.

## Troubleshooting a ticket

Open a device and press **⋯**. **Break something** breaks it, and **Log** shows what PRTG did.

- **Make it fail like a ticket.** Buttons under **Break something**, for problems customers report:
  - **SNMP:** time out completely, answer in 5.2 seconds (just past PRTG's 5 second timeout), ignore GETBULK like an old agent, have no 64-bit counters, let 32-bit traffic counters roll over within a minute, or renumber the ports at every reboot. You can also list OIDs that answer "No such object".
  - **WMI** (Windows devices): firewall blocks WMI (RPC server unavailable), access denied, port 135 answers but the high port is blocked, NTLM refused (Kerberos only), or WinRM off so WMI v2 sensors fail.

  **Fix everything** turns all of them off again.
- **Planned faults.** Choose **Start** and **Fix** times under the buttons to break something later and have it fix itself, to test notifications and "down for X minutes" triggers.
- **Log.** Every request with the answer it got: SNMP OIDs and walks, WMI queries and logins, database queries, and HTTP requests to the web server. **Download for Wireshark** saves the SNMP packets as a .pcap file. Wireshark reads ports 161 and 1161 as SNMP by itself. For other ports, use Decode As.
- **What PRTG should show.** The values the sensors should report right now, including traffic per port and each port's index, to compare with a customer's screenshot.

## SNMP v3

Under a device's **⋯ > Setup**, choose **v3**, set one user and press **Save**:
- **Authentication:** MD5, SHA, SHA-224, SHA-256, SHA-384 or SHA-512.
- **Encryption:** DES, AES-128, AES-192 or AES-256.
- **Refuse SNMP v1 and v2c** makes the device v3 only.

When PRTG's settings don't match, the device answers the way a real one does, with the standard SNMP v3 error reports. The device's panel and the request log say what was wrong: the user name, the authentication password or type, the encryption password or type, the security level, or the engine ID.

## Lab files and load tests

- **Lab file** under **Settings** saves everything, or one rack, as one file. Opening a lab file adds its racks and devices next to yours, with new ports.
- In **Add device**, set **How many** to add up to 200 devices at once, for testing how a probe copes.
- A rack's window has **Remove all devices** to clear it again.

## Templates

Devices sit in racks in the room, or in a rack in Simple view. Your saved templates are in a strip above them, so they are always one click away.

Set a device up the way you like it (services, readings, Windows login, interfaces, your own OIDs), open **Setup > Save as template** and save it. Your templates appear above the room as buttons. Press one to add a device like it, or press the small × next to it to delete it. Faults, unplugged cables and connection problems are not saved, so a new device from a template always starts healthy. Templates are kept in `templates.json` next to `devices.json`. Devices copied from a real one can't be saved as templates yet.

## Web server for HTTP sensors

Open **Connect > More sensors: add a service** on a device and add a **Web server**. It works with PRTG's HTTP, HTTP v2, HTTP Advanced, HTTP Content and HTTP Data Advanced sensors, over http or https on the same port. https uses a certificate the simulator made itself, so tell the sensor to accept it. Pages to try:

- `/` is a normal page that says `Status: OK`. `/health` and `/api/status` answer with JSON for text and value checks.
- `/prtg.json` is for HTTP Data Advanced, and `/values` is for HTTP Content.
- `/status/404` (or any code from 200 to 599) answers with that status code. `/redirect` sends you to `/`.
- `/slow` answers after 3 seconds, to try loading time limits.
- `/echo` answers a POST with how many bytes it got, for HTTP Advanced.
- `/secret` needs a login: user `prtg`, password `prtg`.

"Show an error page (503)" turns every page into a 503.

## Own IP address

By default, ping still works when a device is off, because the simulator's computer answers. Give the device its own IP address under **Setup > Network** and ping fails too. Pick a free address that your router doesn't hand out.

A second Windows machine needs one for WMI.

On Windows, this needs **Run as administrator**.

## Ping and Ping v2 sensors

**Ping** and **Ping v2** work against any device, no setup needed — they're plain ICMP, answered by whatever computer owns the address. Against the shared address (no own IP given to the device), that's the simulator's computer, so ping succeeds even if the device shows as off. Give the device **its own IP address** (above) and ping starts reflecting that device alone: fails when its computer is off, same as the real thing.

## Things to try

The first time you open the page, a small guide called Patch walks you through it. Click **Help** to see it again.

Under **⋯ > Break something**, select a port and press **Unplug**, or press a button under **Break something**. **Fix everything** undoes it all.

| Do this | PRTG should show |
| --- | --- |
| Turn a device off | Sensors down |
| Unplug a port | Traffic sensor down |
| Cut a UPS's mains power | Battery draining |
| Stop the Print Spooler | WMI Service sensor down |
| Firewall blocks WMI | RPC server unavailable |
| WMI login is refused | Access denied |

## NetFlow, traps and syslog

Open **Settings > PRTG address** and enter your probe's IP address. If PRTG runs in a VM on NAT, these can't reach it. Give the VM a bridged network adapter.

## Limits

- One SNMP v3 user per device. No SNMP v3 traps or informs.
- WMI covers the common classes: CPU, memory, disks, services, processes, network, uptime and event log. No event subscriptions, methods or Kerberos logins.
- WMI over DCOM works with PRTG's WMI Memory sensor and with `Get-WmiObject`. WSMan hasn't been tested with PRTG yet.
- Anyone on your network can open the web page. Set `SIM_PASSWORD` to ask for a password, and don't put it on the internet.

