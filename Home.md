# SCCP Manager and chan-sccp

Run Cisco SCCP desk phones on FreePBX, without a CallManager.

![Demo](images/Demo_1s5.gif)

Two parts: **chan-sccp**, the Asterisk channel driver for the Skinny protocol, and **SCCP Manager**, the FreePBX module that manages phones, lines, buttons and provisioning files from the GUI. This fork keeps both current for FreePBX 16 and 17 and applied two full code reviews in 2026.

| Component | Release | Repository |
|---|---|---|
| chan-sccp (driver) | 4.4.0 | [nortien/chan-sccp](https://github.com/nortien/chan-sccp) |
| SCCP Manager (module) | 17.1.0 | [nortien/sccp_manager](https://github.com/nortien/sccp_manager) |

Supported: FreePBX 16 with Asterisk 18 or 20 on Sangoma sng7; FreePBX 17 with Asterisk 18, 20, 21, 22 or 23 on Sangoma sng12. Precompiled driver binaries ship with every module release.

## Start here

1. [Installation](Installation) — upload the module, run the driver installer once, install, enable TFTP.
2. [Getting started](Getting-Started) — server settings, models and firmware, extensions, phones, first call.
3. [Phone provisioning](Phone-Provisioning) — DHCP option 150, TFTP, firmware loads, the files the module writes.
4. [GUI guide](GUI-Guide) — every page and tab of the module.

## Reference

- [Configuration reference](Configuration-Reference) — `sccp.conf`, buttons, softkeys, dialplan, CLI, phone files.
- [Features](Features) — what SCCP phones can do here, with links to the detail pages.
- [Supported phones](Supported-Phones)
- [Updating](Updating) — module and driver, separately.
- [Troubleshooting](Troubleshooting) — by symptom.
- [Security notes](Security-Notes) — who can reach what, and the settings that matter.
- [FAQ](FAQ)

## The project

- [Changes vs upstream](Changes-vs-Upstream) — what differs from chan-sccp 4.3.5 and sccp_manager 14.5, and why.
- [Building and development](Building-and-Development) — build from source, regenerate configure, module layout, release procedure.
- [Release notes](Release-Notes)

Pages whose names start with `Archive-` describe older states of the project or upstream procedures the pages above replace. They are kept for reference and not maintained.

Credits: the driver and the module are the work of the [chan-sccp](https://github.com/chan-sccp) project and its contributors; this fork adds the FreePBX 16/17 work and the reviews. Both are GPL.
