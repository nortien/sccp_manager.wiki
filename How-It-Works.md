# How it works

Five minutes on the moving parts, so the rest of the wiki makes sense: what runs where, which ports and files are involved, and what happens when you press Submit or plug in a phone.

## The parts

```
                DHCP option 150            TFTP (UDP 69)  /tftpboot
  Cisco phone ────────────────▶ address ────────────────▶ firmware, locales,
      │                                                   SEP<MAC>.cnf.xml
      │ SCCP, TCP 2000                                          ▲ written by
      ▼                                                         │
  Asterisk ── chan_sccp.so ◀── /etc/asterisk/sccp.conf ◀── SCCP Manager (FreePBX GUI)
                  ▲                                             │
                  └──────────── AMI (reload, status, reset) ────┘
```

- **The phone** gets an address from DHCP and, in option 150, the address of the TFTP server. It fetches its firmware and its own configuration file from there, then opens a TCP connection to port 2000 and registers with the SCCP server named in that file.
- **chan_sccp.so** is that server. It lives inside Asterisk, reads `sccp.conf`, answers the phones, and turns their key presses into Asterisk calls, exactly as `chan_pjsip` does for SIP phones. The dialplan sees channels named `SCCP/<line>-<id>`.
- **SCCP Manager** is the FreePBX module. It keeps phones, lines and settings in the FreePBX database, writes `sccp.conf` and the phone files from them, and talks to the driver over the Asterisk Manager Interface to reload it and to show status.
- **TFTP** is a plain file server. FreePBX ships one, rooted at `/tftpboot`. Nothing here is Cisco-specific except the file names the phone asks for.

There is no CallManager, no licensing server and no Cisco software on the PBX. The firmware on the phones is Cisco's, and it must be the SCCP variant.

## What happens when you save a device

1. You press Submit on a phone in Phones Manager. The module stores the device, its lines and its buttons in the database.
2. It regenerates `/etc/asterisk/sccp.conf` (every device and line, from the database) and `/tftpboot/SEP<MAC>.cnf.xml` for that phone (from the model's template in `/tftpboot/templates/`).
3. You press Apply Config. FreePBX reloads; the module asks the driver over AMI to reload its configuration.
4. The driver compares old and new settings per device. Changes it can apply live (a label, a speed dial number) take effect at once; changes the phone must reboot for (buttons, softkey set, language) make the driver reset that phone, which fetches its file again and re-registers.

So: the database is the source of truth, `sccp.conf` and the phone files are generated from it, and the driver decides whether a phone needs a reset. Editing the generated files by hand works until the next save.

## What happens when a phone boots

1. DHCP: address, gateway, option 150.
2. TFTP: `CTLSEP<MAC>.tlv` (ignored), `SEP<MAC>.cnf.xml`, or `XMLDefault.cnf.xml` if the phone has no file of its own.
3. Firmware check: the file names a load; if it differs from what is installed, the phone downloads it, upgrades, reboots and starts over.
4. Registration on TCP 2000 with the server address from the file. The driver checks the allow and deny lists and whether it knows the device (or Hotline is on), then sends the buttons, softkeys and line states. The phone shows its lines and the date.
5. Keepalives every 30 seconds keep the session alive; if they stop being answered the phone falls back to the next server in its list or reboots.

Every step shows on the phone under Settings → Status → Status Messages, which is why [Troubleshooting](Troubleshooting) keeps pointing there.

## Where everything lives

| Thing | Place |
|---|---|
| Driver | `/usr/lib/asterisk/modules/chan_sccp.so` (`/usr/lib64/...` on sng7) |
| Driver configuration | `/etc/asterisk/sccp.conf`, generated |
| Module | `/var/www/html/admin/modules/sccp_manager/` |
| Module data | tables `sccpdevice`, `sccpline`, `sccpbuttonconfig`, `sccpsettings`, `sccpdevmodel` in the FreePBX database |
| Phone files, firmware, locales | `/tftpboot/` |
| Templates the phone files are made from | `/tftpboot/templates/` |
| Logs | `/var/log/asterisk/full` (driver), FreePBX's own log for the module |
| Ports | TCP 2000 SCCP, UDP 69 TFTP, UDP 10000 to 20000 RTP |

## Where to look when something is wrong

- The phone's Status Messages screen tells you whether it got an address, found TFTP, fetched its file and reached the server.
- `asterisk -rx "sccp show devices"` tells you whether the driver sees the phone and what it thinks its state is.
- `/var/log/asterisk/full` tells you why a registration was refused or a file failed to parse.
- Server Config → *SCCP info* in the GUI tells you whether the module can reach the driver at all.

Next: [Installation](Installation).
