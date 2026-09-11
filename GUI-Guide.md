# GUI guide

After the module is installed, FreePBX shows an **SCCP Connectivity** menu with three pages. Words like softkey set, hint, BLF or feature button are explained in the [Glossary](Glossary). Every change is written to `sccp.conf` and to the phone configuration files when you press Submit; a red *Apply Config* then reloads the driver. Phones pick up most changes on the next reload; a few (buttons, softkey set, language) reset the phone, and the driver does that by itself when needed.

## Server Config

Global settings, in tabs. In *simple* view (the default) the NTP, Codec and Advanced tabs are hidden; switch *SCCP Config Mode* on the first tab to see them.

| Tab | What lives there |
|---|---|
| **Site Default Settings** | Server name shown on the phones, bind address and port (2000), keepalive, NAT, debug level. *SCCP Networks*: deny and allow lists and the local networks, plus the address phones connect to. Language and country. Digit timeouts, ring times, tones, call answer order, message lamp. Global softkey switches. Hotline. Line defaults: contexts, pickup group, directed pickup, transfer on hangup, dial plan, music on hold. Paths: the TFTP root and, if you keep them elsewhere, the provisioning files; *Get data files from Provision* enables downloads from GitHub. |
| **SCCP Device** | Defaults every phone inherits: direct RTP (audio phone to phone, not through Asterisk), early RTP (ringing and progress tones sent as audio), simulated enbloc dialing (for phones that send digit by digit), the phone's own vendor settings (settings menu access, web access, the PC port on the back of the phone, mirroring calls to that port, CDP and LLDP network discovery, display and backlight timers), and SRST (a backup server list the phone falls back to). A device can override each of these on its own page. |
| **SCCP Device URL** | The web addresses the phone opens from its buttons: Services, Directories, Messages, Information, and the page shown when idle. Plain and secure (https) variants. Leave empty unless you run a phone-services web application. |
| **SCCP Time** | NTP server for the phones, day and date format, time zone. |
| **SCCP Codec** | Allowed and preferred codecs. Keep G.711 first unless every phone in the fleet supports the same wideband codec. |
| **Advanced SCCP Settings** | QoS: the ToS and CoS priority marks the phones put on signalling, audio and video packets so switches can prioritise voice; and rarely used driver options. |
| **SCCP info** | What the driver reports over AMI: version, build options, registered devices. If this tab shows nothing, the module cannot reach the driver; see [Troubleshooting](Troubleshooting). |

## System Parameters

| Tab | What it does |
|---|---|
| **SCCP Dial Plan information** | Dial plan templates the phones use to decide when a dialed number is complete. The default template suits most installs; add one when your numbering plan has fixed lengths. |
| **SCCP Model information** | The phone models the module knows, with their firmware load names and button layouts. Only *enabled* models are offered when you add a phone; switch the filter to *Show All* to enable more. *Update Files from Provisioner* downloads firmware, locales and ringtones for the enabled models from the provisioning repository; it needs *Get data files from Provision* set to Yes and internet access from the PBX. |
| **SCCP Device Keyset** | Softkey sets: which softkeys the phone shows in each call state (on hook, off hook, ringing, connected, on hold, and so on). The default set is fine to start with; copy it to create a variant and assign it per device. |
| **SIP Dial Plan information** | Dial plan templates for Cisco phones running SIP firmware, if you manage those here too. |

## Phones Manager

| Tab | What it does |
|---|---|
| **SCCP Extension** | Lines. An SCCP extension is a FreePBX extension of the custom type with SCCP line settings: mailbox, incoming call limit, contexts, named call and pickup groups, secondary dial tone, directed pickup, transfer, echo cancel, DND mode, silence suppression, music on hold. Create the line first, then attach it to a phone. |
| **SCCP Phone** | The phones. Add one by its MAC address (12 hex digits, from the label on the back) and model, then *Save + Continue* to reach the device tabs. |
| **SIP CISCO Phone** | Cisco phones running SIP firmware, provisioned by the same TFTP mechanism but registered through PJSIP. |

### Device tabs

- **Device configuration**: label, default line, softkey set, time zone offset, phone and network language, background image, ringtone.
- **Device Buttons**: the button layout. Each line button takes an SCCP extension; the rest can be speed dials (with an optional BLF hint), feature buttons (DND, call forward, privacy, park) or service URLs. Expansion modules (7914, 7915, 7916, SPA500DS) add their buttons here.
- **Device SCCP Advanced**: per-device softkey switches (transfer, park, forward, DND, conference), *Redial using Phonebook* (on by default: the Redial key opens the phone's placed-calls list), DTMF mode, message lamp behaviour, conference options, network overrides (deny and allow lists, NAT, direct and early RTP, keepalive).

Save, then Apply Config. The module writes `SEP<MAC>.cnf.xml` into the TFTP root and the driver reloads the device; a phone that needs a full reset shows it in the *SCCP info* tab and in the Asterisk log.

## Actions on the phone list

Each row offers *Reset* (the phone reboots and fetches its files again), *Restart* (re-registers without a reboot), *Token reset* (clears a stuck registration token) and *Delete*. *Reset all* and *Restart all* act on every registered phone.

## Where the files go

| What | Where |
|---|---|
| Driver configuration | `/etc/asterisk/sccp.conf` (generated, do not edit by hand) |
| Dial plan glue | `/etc/asterisk/extensions_additional.conf` through FreePBX |
| Phone configuration | `<TFTP root>/SEP<MAC>.cnf.xml` |
| Firmware, locales, ringtones | `<TFTP root>` and the subfolders the provisioner creates |
| Module database | tables `sccpdevice`, `sccpline`, `sccpbuttonconfig`, `sccpsettings`, `sccpdevmodel` in the FreePBX database |

---
**See also:** what the generated options mean, in the [Configuration reference](Configuration-Reference); how to get a first phone up, in [Getting started](Getting-Started).
