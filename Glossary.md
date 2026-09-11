# Glossary

The words this wiki uses without stopping to explain them. Each entry says what the thing is, why you meet it here, and where to read more.

## The phones and their protocol

**SCCP, Skinny** — Skinny Client Control Protocol, the protocol Cisco desk phones speak to a Cisco CallManager. The phone sends key presses and the server tells the phone what to display and which sounds to make; the phone itself has almost no logic. The driver in this project plays the server side. Runs over TCP port 2000.

**CallManager, CUCM** — Cisco Unified Communications Manager, Cisco's own PBX and the thing SCCP phones normally register to. There is none here; Asterisk with chan-sccp stands in for it.

**Firmware, load** — the software running on the phone. Cisco ships two families for most models: SCCP and SIP. A *load* is one firmware version, named like `SCCP75.9-4-2SR3-1S`; the phone's configuration file names the load it must run and the phone fetches it over TFTP if it differs. See [Phone provisioning](Phone-Provisioning).

**SIP, PJSIP** — the standard VoIP protocol and Asterisk's SIP driver. Cisco phones running SIP firmware register through PJSIP like any other SIP phone; this project is for the SCCP firmware. Newer Cisco models (7800, 8800, 9800) are SIP only.

**MAC address, SEP** — the phone's hardware address, twelve hex digits printed on the label on its back. Cisco names a phone `SEP` followed by the MAC (`SEP001122AABBCC`), and the phone asks the TFTP server for a file with that name.

**SEP\<MAC\>.cnf.xml** — the phone's own configuration file: which server to register to, which firmware to run, lines, buttons, locale, time zone. The module writes it; the phone fetches it at boot. Reference: [Cisco phone configuration files](Cisco-phone-configuration-files-SEPXXXXXXXXX.cnf.xml).

**XMLDefault.cnf.xml** — the fallback file a phone fetches when it has no file of its own. Points at the PBX; used together with Hotline to bring up unconfigured phones.

**Provisioning** — everything that happens before a phone registers: DHCP, TFTP, firmware, configuration files. [Phone provisioning](Phone-Provisioning) is the page.

**TFTP** — Trivial File Transfer Protocol, a bare-bones file server on UDP port 69 with no authentication. Cisco phones fetch firmware and configuration from it. FreePBX ships one with `/tftpboot` as its root.

**DHCP option 150** — the extra field in a DHCP answer that tells a Cisco phone the address of its TFTP server. Without it the phone does not know where to fetch its files. Option 66 is the older, generic equivalent.

**Registration** — the phone's session with the server: it connects to TCP port 2000, identifies itself by its SEP name, and the server sends it its lines and buttons. `asterisk -rx "sccp show devices"` lists registered phones.

**Keepalive** — the small message a phone sends every 30 seconds to prove the connection is alive. When answers stop, the phone falls back to another server or reboots. [Keepalive and failover architecture](Keepalive-and-Failover-Architecture) explains Cisco's side.

## Lines, buttons, keys

**Line, extension** — a phone number the phone can use. In FreePBX terms an *SCCP extension*; in the driver's terms a *line* that one or more phones carry on a *line button*.

**Shared line** — the same line on several phones. Each phone sees whether the line is busy or held and can pick the call up. [Shared lines](Shared-Lines).

**Button** — the physical keys next to the display. Each is a line, a speed dial, a feature button (DND, forward, park, privacy) or a service URL. Set on the phone's *Device Buttons* tab. [Button configuration](Button-Configuration).

**Speed dial** — a button that dials a number. With a *hint* it also shows whether that number is busy.

**Hint, BLF** — a *hint* is Asterisk's way of exposing the state of an extension (idle, ringing, busy). *Busy Lamp Field* is the button lamp that shows it. Speed dials with a hint give BLF. [Busy lamp field](Busy-Lamp-Field), [Device state](DeviceState).

**Softkeys, softkey set** — the row of keys under the display whose labels change with the call state (NewCall, Redial, Hold, Transfer, EndCall...). A *softkey set* defines which labels appear in each state; assigned per phone. [Softkeys](Softkeys).

**Feature button** — a button that switches something on the phone: do not disturb, call forward, privacy, park. Has a lamp for its state.

**Expansion module, sidecar, add-on** — the extra button panel bolted to the side of a phone (7914, 7915, 7916, SPA500DS). Adds line and speed-dial buttons.

**Hotline** — a driver mode in which an unknown phone is allowed to register and gets a single line that dials a fixed number when picked up. Handy to bring up phones before they are configured; unsafe to leave on. [Hotline](Hotline), [Security notes](Security-Notes).

**DND** — Do Not Disturb. As a *feature* it is the softkey or button; as the line option `dnd` it is what happens to callers: reject (busy) or silent.

**Directed pickup, group pickup** — answering a call that rings on another phone, by dialing its number (directed) or by being in the same pickup group (group). [Pickup and group pickup](Pickup-and-Gpickup).

**Park** — put a call on a numbered slot so another phone can retrieve it. [Visual parking lot](Visual-Parking-Lot).

**Enbloc dialing, dial plan template** — the phone collects the whole number before sending it, deciding when it is complete from a *dial plan template* (a set of patterns). Without one the phone waits for a timeout after the last digit. [Digit timeout and enbloc dialing](Digit-timeout---Enbloc-Dialing).

**Auto-answer, aa1w/aa2w** — options in the dial string (`SCCP/7001/aa2w`) that make the phone answer by itself after one or two beeps. Used for intercom and for testing.

## The server side

**Asterisk** — the open-source PBX under FreePBX. Everything that is a call happens here.

**FreePBX** — the web interface on top of Asterisk. It generates Asterisk's configuration from its database; *Apply Config* is the button that writes the files and reloads.

**Module (FreePBX)** — a plug-in for FreePBX. SCCP Manager is one. Installed from Admin → Module Admin.

**Module (Asterisk), chan_sccp.so** — a shared library Asterisk loads. Channel drivers are modules named `chan_*`; `chan_sccp.so` is this project's driver, `chan_pjsip.so` is SIP, `chan_skinny.so` is Asterisk's own old Skinny driver which must not be loaded at the same time.

**Channel, channel driver** — in Asterisk, a *channel* is one leg of a call and a *channel driver* is the module that speaks one protocol. Channels of this driver are named `SCCP/<line>-<id>`.

**Dialplan** — Asterisk's call-routing rules, generated by FreePBX. The driver adds functions you can use in it. [Dialplan](Dialplan), [Dialplan functions](Dialplan-Functions).

**Context** — a named section of the dialplan. Each line has a *context* that decides what it can dial; `regcontext` is a special one the driver fills with registered lines.

**sccp.conf** — the driver's configuration file, `/etc/asterisk/sccp.conf`. The module generates it; without the module you write it by hand. [sccp.conf options](sccp.conf-options).

**AMI, manager interface** — Asterisk Manager Interface, a TCP control port (5038) on which programs can ask Asterisk questions and give orders. The module uses it to talk to the driver. FreePBX has its own account for it.

**CLI, Asterisk console** — the command line inside Asterisk. Enter it with `asterisk -r` on the PBX, or run one command with `asterisk -rx "sccp show devices"`. Commands starting with `sccp` come from the driver. [CLI functions](CLI-Functions).

**fwconsole** — FreePBX's command-line tool: `fwconsole restart` restarts Asterisk, `fwconsole reload` applies configuration, `fwconsole ma install` installs a module, `fwconsole chown` fixes file ownership. Lives in `/usr/sbin`, so use `sudo`.

**RTP** — the protocol that carries the audio, on UDP ports 10000 to 20000 by default. *Direct RTP* means the two phones send audio to each other without passing through Asterisk. [DirectRTP](DirectRTP).

**Codec** — the audio format: G.711 (alaw, ulaw), G.722 (wideband), G.729. Both sides must agree on one.

**NAT** — a router rewriting addresses between the phone's network and the PBX's. Needs the NAT switches in the driver so audio finds its way back. [NAT](NAT).

**Allow and deny lists, ACL** — which network addresses may register. *Deny* everything, then *allow* your phone networks. The driver's `permit`/`deny` options; in the GUI *SCCP Networks*.

**Realtime** — Asterisk's way of reading configuration from a database instead of files. The module uses it for some tables; you normally do not touch it.

## The distributions

**Sangoma distribution, sng7, sng12** — the ready-made FreePBX operating system images from Sangoma. *sng7* is FreePBX 16 on a CentOS 7 base (package manager `yum`); *sng12* is FreePBX 17 on Debian 12 (package manager `apt`). The precompiled driver binaries are named after them.

**`asteriskNN-devel`** — the package with Asterisk's header files for a given major version (`asterisk22-devel`). Needed only to compile the driver yourself.

**Headers, ABI** — the C declarations a module is compiled against. A driver compiled for Asterisk 22 does not load into Asterisk 20; that is why there is one binary per major version.

## The project

**Upstream** — the original projects this fork comes from: chan-sccp/chan-sccp and chan-sccp/sccp_manager. [Changes vs upstream](Changes-vs-Upstream).

**Fork** — a copy of a project developed separately. This one is nortien's.

**Release, tag, asset** — a *tag* marks a version in git; a GitHub *release* is the page for that tag, and its *assets* are the files attached to it (driver binaries, the module tarball).

**CI** — continuous integration: GitHub Actions building the release binaries automatically when a release is published.

**Review (2026)** — two passes in which every line of both projects was read for security and correctness defects, and the fixes applied. Explained in [Changes vs upstream](Changes-vs-Upstream).

---
**See also:** [How it works](How-It-Works) for how these parts talk to each other, and the [FAQ](FAQ).
