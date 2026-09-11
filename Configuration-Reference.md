# Configuration reference

The module generates `sccp.conf`; these pages explain what the generated options mean, and what you can do in `sccp.conf` by hand on a system without the module. They come from the upstream project and describe the driver as shipped in 4.4.0 unless a page says otherwise.

## Driver configuration

- [sccp.conf options](sccp.conf-options) — every option of the `[general]`, device and line sections with default, format and description. Long; use the browser search.
- [Button configuration](Button-Configuration) — `button = line|speeddial|feature|service|empty` lines, shared lines, subscription ids, feature buttons.
- [Softkeys](Softkeys) — softkey sets per call state and URI actions.
- [Set-up hints](Set-Up-Hints) — hints for BLF and speed dials.
- [Deprecated and obsoleted parameters](Deprecated---Obsoleted-Parameters) — options that still parse but do nothing, and their replacements.

## Dialplan

- [Dialplan](Dialplan) — the `SCCP/<line>` dial string, `SCCP/<line>/aa2w` and the other options, and the variables the driver sets.
- [Dialplan functions](Dialplan-Functions) — `SCCPDEVICE()`, `SCCPLINE()`, `SCCPCHANNEL()` and the rest.
- [Device state](DeviceState) — hints, custom device states and how the phones show them.

## Management

- [CLI functions](CLI-Functions) — `sccp show ...`, `sccp reload`, `sccp reset` and the debugging switches.
- AMI actions are listed in the driver itself: `asterisk -rx "manager show commands" | grep SCCP`.

## Phones

- [Cisco phone configuration files (SEP\<MAC\>.cnf.xml)](Cisco-phone-configuration-files-SEPXXXXXXXXX.cnf.xml) — every element of the file the phone fetches over TFTP.
- [Sample configuration for 7970/7971](Sample-Configuration---Cisco-7970-7971)
- [7916 sidecar configuration](7916-Sidecar-configuration)
- [Wireless phones 7921/7925/7926](Wireless-IP-Phones-7921-7925-7926)
- [Key ID reference for the 7900 series](Cisco™-7900-Series-Key-ID-Reference)
- [Keepalive and failover architecture](Keepalive-and-Failover-Architecture) — how Cisco phones decide a server is gone.
- [Network locale, tones and rings](Network-Locale--tones-and-rings-7961-7962-7970-and-7921-7925)

## Advanced

- [Multicast paging](Multicast-Paging)
- [Push CiscoIPPhoneExecute commands to a phone](Push-CiscoIPPhoneExecute-Commands-to-Phone) and [Cisco XML](Cisco-XML)
- [Dynamic config generation](Dynamic-Config-Generation)
- [Custom ringtones](Adding-custom-ringtones), [custom background images](Adding-custom-background-images), [custom phone book](Creating-a-custom-phone-book), [corporate directory from the SCCP config](Generate-the-corporate-directory-from-SCCP-config)
- [SCCP debugging](SCCP-Debugging) and [collecting phone logs over SSH](Use-SSH-to-connect-to-phone-and-collect-debug-logging)

A minimal hand-written `sccp.conf` for a driver-only install is in the source tree as `conf/sccp.conf.minimal`; `conf/sccp.conf.annotated` carries a comment for every option.

---
**Back to:** the [GUI guide](GUI-Guide) for where each option sits in the module, or [Features](Features) for what to configure in the first place.
