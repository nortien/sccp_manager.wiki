> **Archived page.** It describes an earlier state of this fork or an upstream procedure that the current documentation replaces; start from [Home](Home). Kept for reference, not maintained.

# Usage & Configuration

Installation gets the driver and the module running — this page covers what to do once `sccp_manager` is actually installed: first-time setup in the FreePBX GUI, and the basics of getting a physical Cisco phone talking to it.

## First-time setup in FreePBX

> *Screenshots below are temporary placeholders from the upstream project's wiki — will be replaced with screenshots from our own install.*

Once `sccp_manager` is installed, you'll see a new **"SCCP Connectivity"** menu in FreePBX. Go through these in order:

1. **SCCP Connectivity → Server Config** — set this up for your actual environment: NTP server, locale/timezone, and the IP range your phones will be on. Submit and Apply Config.

   ![Server Config page](images/FreePBX-General.png)

2. **SCCP Connectivity → System Parameters** — check that your phone models are enabled. By default only a subset show; switch the "Show Enabled" dropdown to "Show All" to see and enable additional models.

   ![Phones list](images/FreePBX-Phones.png)
   ![Expansion modules](images/FreePBX-Expansion.png)

3. **SCCP Connectivity → Phones Manager** — create an extension first, then create a device (phone), and on the device's "Save + Continue" screen assign the extension to one of its lines.

   ![Device configuration](images/FreePBX-SCCPDevice.png)

4. Once you have a couple of working devices, turn **off** the "Hotline" option under Server Config. It's convenient during initial setup (any unrecognized SCCP device gets auto-registered), but leaving it on in production means any phone that reaches your Asterisk box on the SCCP port can register itself.

   ![Codec settings](images/FreePBX-SCCPCodec.png)

## Getting a physical phone talking to it

The FreePBX side above only matters once the phone can actually reach your TFTP server, pull its config, and register. Roughly:

1. **Identify the phone model** (printed on the back / visible in a corner of the screen) and get the matching **SCCP firmware** for it — note this is different from the SIP firmware some of these phones ship with; the file names differ (SCCP archives are usually named with "sccp" in them or start with `P00`, not `P0S`). Extract the firmware into your TFTP root.
2. **Create the model-specific boot files** telling the phone which firmware to load (e.g. `OS79XX.TXT` for 7940/7960-series phones, `term7x.default.loads` for 7970-series) and an `XMLDefault.cnf.xml` pointing at your Asterisk server's IP.
3. **Create a per-device config**, named `SEP<MACADDRESS>.cnf.xml` (MAC address from the sticker on the back of the phone), so each phone pulls its own individual config on boot.

This part is genuinely hardware- and model-specific, and the original chan-sccp wiki already documents it well with example template files — see their **[Getting started](https://github.com/chan-sccp/chan-sccp/wiki/Getting-started)** and **[Cisco phone configuration files](https://github.com/chan-sccp/chan-sccp/wiki/Cisco-phone-configuration-files-SEPXXXXXXXXX.cnf.xml)** pages. Template files ship in this repo too, under `conf/tftp/` in the chan-sccp source tree.

## Notes specific to this fork

- TFTP setup on our tested distro (Sangoma/CentOS-based) is socket-activated — see [[Installation]] for the one-line `systemctl enable --now tftp.socket` fix if the installer complains TFTP is unreachable.
- Everything above is standard chan-sccp/sccp_manager behavior, untouched by our Asterisk 20 patches — if a phone won't register, the cause is almost always TFTP/DHCP/network, not the driver. Check [[Troubleshooting]] first for anything install-related (like the `chan_skinny` conflict), then fall back to the upstream wiki pages linked above for phone-specific quirks.
