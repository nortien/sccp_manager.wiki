# Getting started

From an installed module to the first call between two phones. Do the steps in order; each one builds on the previous.

## 1. Server settings

**SCCP Connectivity → Server Config → Site Default Settings.**

- *SCCP Server Name*: what the phones show on their display.
- *Bind Address : [ Port ]*: `0.0.0.0` and `2000` unless the PBX has several interfaces.
- *SCCP Networks*: these are the driver's allow and deny lists, checked when a phone tries to register. Put `0.0.0.0/0.0.0.0` under *Deny* (meaning: refuse everyone) and your phone subnets under *Allow* (meaning: except these). List the same subnets under *Local Networks*, which tells the driver which addresses are on your side of any NAT so audio is sent directly. *Device Connect Address* is the PBX address the phones will connect to; it goes into every phone's configuration file.
- *SCCP Language*: system and default device language, network country (tones and rings).
- *SCCP TFTP SERVER Path*: `/tftpboot`.
- Leave *Hotline* off.

Submit, then Apply Config. `sccp show version` in the Asterisk console should still answer; `sccp show globals` reflects the settings.

## 2. Phone models and firmware

**System Parameters → SCCP Model information.** Switch the filter to *Show All*, enable your models. If you want the module to fetch firmware, locales and ringtones: set *Get data files from Provision* to Yes on the Site Default Settings tab first, then press *Update Files from Provisioner* here. Otherwise copy the SCCP firmware files into `/tftpboot` yourself and make sure the load name on the model row matches the files. See [Phone provisioning](Phone-Provisioning).

## 3. Extensions

**Phones Manager → SCCP Extension → Add.** Give it a number, a display name and a mailbox as for any FreePBX extension. The SCCP-specific fields (contexts, pickup groups, DND mode, music on hold) can stay at their defaults. Create at least two.

## 4. Phones

**Phones Manager → SCCP Phone → Add.** Enter the MAC address from the label on the back (12 hex digits, no separators), choose the model and, if present, the add-on. *Save + Continue* opens the device tabs:

- *Device configuration*: label, default line, softkey set (the default one), time zone offset if the phone is not in the PBX's zone.
- *Device Buttons*: put an extension on the first line button. Speed dials can carry a *hint*, the extension whose state the button lamp shows (busy lamp field, BLF); leave it empty for a plain speed dial.
- Submit, then Apply Config.

The module writes `/tftpboot/SEP<MAC>.cnf.xml` and the driver learns the device.

## 5. Point the phones at the PBX

Give the phone VLAN DHCP option 150 with the PBX address, or set *Alternate TFTP* by hand on each phone (Settings → Network Configuration, unlock with `**#`). Power-cycle the phones. They fetch their files, possibly upgrade firmware and reboot once or twice, and register:

```
asterisk -rx "sccp show devices"
```

lists them with their address and *OK (Registered)*.

## 6. First calls

Dial one phone from the other. Then check what matters to you: voicemail (the message lamp), a call from a SIP phone or a trunk, hold and resume, transfer, pickup between the two phones. Each softkey the phone shows is controlled by the softkey set; each button by the device's button page.

## 7. Before production

- Read [Security notes](Security-Notes): allow lists, Hotline off, no SSH credentials in the phone files, firewall.
- Review Server Config → SCCP Device for the vendor settings you want on every phone (web access, PC port, settings access).
- Decide on codecs under SCCP Codec; G.711 first is the safe default.
- Note the versions from Server Config → *SCCP info* for later support questions.

If a step fails, the [Troubleshooting](Troubleshooting) page is organised by symptom.

---
**Next:** a phone that does not come up is almost always [Phone provisioning](Phone-Provisioning). Once phones ring, the [GUI guide](GUI-Guide) explains every tab you skipped, and [Features](Features) shows what else the phones can do.
