# Phone provisioning

A Cisco phone does not register until it has fetched its firmware and its configuration file over TFTP. This page covers what the phone expects, what the module writes for you, and the parts you still have to arrange yourself: the DHCP option and the firmware.

## How a phone boots

1. DHCP gives the phone an address and, through **option 150** (or 66), the TFTP server address. Without it the phone tries the DNS name `CiscoCM1`, then whatever was set by hand under Settings → Network.
2. The phone asks TFTP for `CTLSEP<MAC>.tlv` (a Cisco certificate list; there is none here and the phone carries on without it), then `SEP<MAC>.cnf.xml`, and if that is missing `XMLDefault.cnf.xml`.
3. The file names the server to register with and the firmware load the phone must run. If the load differs from what is installed, the phone downloads the new firmware from the same TFTP root, installs it, reboots, and starts again.
4. The phone connects to the server on TCP 2000 and registers. From then on DHCP and TFTP are not used until the phone resets.

Every step shows up on the phone under Settings → Status → Status Messages, which is the first place to look when a phone does not come up.

## The TFTP server

Both Sangoma distributions serve `/tftpboot`. FreePBX 17 runs `tftpd-hpa` out of the box; on FreePBX 16 enable the socket once:

```bash
systemctl enable --now tftp.socket
```

Test from another machine on the phone network:

```bash
tftp <pbx-address> -c get XMLDefault.cnf.xml
```

The module writes into the root you set under Site Default Settings → *SCCP Server Path config*. Leave it at `/tftpboot` unless you serve the phones from another host, in which case the PBX must be able to write there.

## DHCP option 150

FreePBX does not run a DHCP server. Add the option to whatever serves the phone VLAN:

- **ISC dhcpd**: `option cisco-tftp code 150 = array of ip-address;` at the top, then `option cisco-tftp <pbx-address>;` in the subnet.
- **dnsmasq**: `dhcp-option=150,<pbx-address>` (and `dhcp-option=66,<pbx-address>` for older loads).
- **Windows DHCP**: define option 150 as an IP address array under *Set Predefined Options*, then set it in the scope.
- **Cisco IOS**: `option 150 ip <pbx-address>` in the pool.

Without DHCP control, set the TFTP server on each phone by hand: Settings → Network Configuration → unlock with `**#` → Alternate TFTP = Yes, TFTP Server 1 = PBX address.

## Firmware

Phones need **SCCP** loads, not SIP ones. Load names tell them apart: `P003...` and `SCCP...` are SCCP for the 7940/7960, `P0S3...` is SIP; for the 7900 Java phones the name starts with `SCCP` followed by the model number (`SCCP75.9-4-2SR3-1S` for a 7975), `SIP75...` being SIP.

Two sources:

- **Cisco**, with a service contract. Download the SCCP firmware archive for the model, unpack every file into `/tftpboot`.
- **The provisioning repository**, through the module: Site Default Settings → *Get data files from Provision* = Yes, then System Parameters → SCCP Model information → *Update Files from Provisioner*. This fetches firmware, locales and ringtones for the enabled models from [nortien/provision_sccp](https://github.com/nortien/provision_sccp) into the TFTP root. The PBX needs internet access for this step only.

The model table carries a known-good load per model; it is what the module writes into `SEP<MAC>.cnf.xml`. If you install a different firmware by hand, change the load name on the model's row, or the phone will keep asking TFTP for a file that is not there and refuse to register.

Very old firmware cannot jump straight to the current load. If a phone shows the new load name, downloads and then reboots to the old version, install an intermediate release first; Cisco's release notes for the model list the required path. A phone converted from SIP follows the same rule, see [Change firmware from SIP to SCCP](Change-firmware-from-SIP-to-SCCP).

## What the module writes

| File | Purpose |
|---|---|
| `SEP<MAC>.cnf.xml` | The phone's own file: server address and port, load, lines and buttons, locale, time zone, NTP, vendor settings, service URLs. Regenerated on every save of the device. |
| `XMLDefault.cnf.xml` | Fallback for a phone without its own file, pointing at the PBX; used with Hotline to bring up unconfigured phones. |
| `dial<template>.xml` | The dial plan templates from System Parameters, so the phone knows when a dialed number is complete. |
| `templates/` | The per-model templates the files above are generated from (`SEP0000000000.cnf.xml_79xx_template` and friends), seeded by the installer. |

The file format is documented element by element in [Cisco phone configuration files](Cisco-phone-configuration-files-SEPXXXXXXXXX.cnf.xml). Edit the generated files only for experiments; the next save overwrites them. To change something for every phone of a model, edit the template instead. Ringtone lists, background images and locale files are not generated: the provisioner download puts them in place, or you copy them by hand as described on [Adding custom ringtones](Adding-custom-ringtones) and [Adding custom background images](Adding-custom-background-images).

### Directory layout

Firmware and locale files can sit flat in `/tftpboot` or in subfolders per firmware and locale. The module detects whether your TFTP server supports path remapping (*TFTP SERVER remapping support* on Site Default Settings) and chooses the layout accordingly; the provisioner download follows the same choice. Mixing both layouts is the usual cause of "file not found" that never clears after a download.

Locales, the files that translate the phone's menus and softkey labels, live in `/tftpboot/<locale>/` (for example `Russian_Russian_Federation/`); country tones, the ring and dial tone patterns of a country, live in `/tftpboot/<country>/`. *Create tftp empty language dir* makes the folders when you want to fill them by hand.

## Converting a SIP phone

Point the phone at a TFTP root that holds the SCCP load and an `XMLDefault.cnf.xml` naming it, then factory-reset the phone (hold `#` while powering on, then `123456789*0#` on the 7900 series). The phone fetches the SCCP firmware and comes up unregistered until you add it in Phones Manager. Details and model-specific keys: [Change firmware from SIP to SCCP](Change-firmware-from-SIP-to-SCCP), [Basic reset](Basic-Reset), [Factory reset](Factory-Reset).

## Checking a phone

- `asterisk -rx "sccp show devices"` lists registered phones with their address and status.
- `asterisk -rx "sccp show device SEP<MAC>"` shows what the driver thinks the phone has: buttons, lines, load, capabilities.
- On the phone: Settings → Status → Status Messages for TFTP and registration errors, Settings → Status → Network for the addresses it got.
- `tcpdump -ni <iface> port 69 or port 2000` on the PBX shows whether the phone even reaches it.

---
**See also:** [Troubleshooting](Troubleshooting) for the symptoms, [Supported phones](Supported-Phones) for the models, and the element-by-element [phone configuration file reference](Cisco-phone-configuration-files-SEPXXXXXXXXX.cnf.xml).
