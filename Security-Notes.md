# Security notes

SCCP was designed for a trusted, isolated voice network (in practice a separate VLAN, a virtual network segment for the phones) and has no authentication of its own: a phone is whatever it says it is, and configuration files travel over TFTP in clear text. The driver and the module were reviewed in 2026 with that in mind. This page says what the review assumed, what you should configure, and what the software cannot protect you from.

## Who can attack what

| Position | What they can reach | What limits them |
|---|---|---|
| A device on the phone VLAN | TCP port 2000 (Skinny) and the TFTP server | the allow and deny lists, Hotline off, the phone's own configuration file being the only secret it holds |
| A FreePBX administrator | everything the module does, through the GUI and AMI | FreePBX's own login and user permissions |
| The internet | nothing, if port 2000 and TFTP are not exposed | your firewall |

The reviews assumed the voice network is not reachable from the internet, IPv4 only, no anonymous registration, and the driver built with its defaults. Under those assumptions the remaining unfixed findings are not reachable; see [Changes vs upstream](Changes-vs-Upstream) for what was fixed.

## Settings that matter

- **Hotline off.** Site Default Settings → *SCCP Hot Line config* → Hotline. With it on, any phone that reaches port 2000 registers on the hotline line without being configured. The module default is off; the driver's own default, on a hand-written `sccp.conf`, is on. Use it only while bringing up the first phones.
- **Allow and deny networks.** Site Default Settings → *SCCP Networks*. These are access lists checked at registration: put `0.0.0.0/0.0.0.0` under Deny (refuse everyone), then list the phone subnets under Allow (except these). The same lists exist per device.
- **Firewall.** Allow TCP 2000 and UDP 69 (TFTP) from the phone VLAN only. FreePBX's firewall module treats them as custom services; add them to the internal zone. Never publish them to the internet.
- **Phone vendor settings.** Site Default Settings and SCCP Device carry the phone's own switches: Web Access, Settings Access, PC Port, Span to PC Port, SSH. They are off by default. Web access on a phone exposes its configuration and call logs to anyone on the VLAN.
- **SSH user and password fields.** Leave them empty. Cisco phones only accept these values in clear text inside `SEP<MAC>.cnf.xml`, which any host on the VLAN can fetch over TFTP. The module no longer fills in `cisco`/`cisco` for you, and an empty field writes nothing.
- **TLS.** The TLS transport for SCCP (port 2443) is marked experimental by the build system, was not exercised by the reviews, and the server method selection in the code is still commented out. Treat it as unsupported and keep the phones on plain SCCP inside the VLAN.

## The module and root

The module runs as the web server user and never needs root, with one exception: installing the driver. `install.php` tries `sudo -n` on `scripts/install-chan-sccp-driver.sh` and only proceeds when the script is owned by root and writable by nobody else; otherwise it prints the command for you to run. A sudoers rule that points at a file the web user can edit would give that user root, so the module refuses that case. Details in [Installation](Installation).

`fwconsole chown` changes the module tree back to the web user on every run, which resets a root-owned copy of the script. Keep the unattended path for lab boxes, and run the script by hand on production.

## AMI

The module talks to the driver through FreePBX's own manager account (`AMPMGRUSER`). Since 4.4.0 the driver's AMI actions carry privilege classes (reporting, call, system, config): a manager account limited to `reporting` can list devices and lines but cannot reset a phone or change its state, which the driver answers with *Permission denied*.

## Files on disk

`sccp.conf` and the phone files are written with the web user's permissions inside `/etc/asterisk` and the TFTP root. The TFTP root is world-readable by design; `in.tftpd` drops to its own user after start, so tightening file modes there breaks provisioning. Treat the whole TFTP root as public to the VLAN.

## Reporting a problem

Open an issue on [nortien/sccp_manager](https://github.com/nortien/sccp_manager/issues) or [nortien/chan-sccp](https://github.com/nortien/chan-sccp/issues) with the driver version, Asterisk and FreePBX versions, the phone model and firmware, and the relevant lines of `/var/log/asterisk/full`. For something you believe is exploitable, say so in the title and leave the details out of the public text; a maintainer will follow up.

---
**See also:** [Installation](Installation) for the sudoers detail, the [GUI guide](GUI-Guide) for where the allow lists and vendor switches live.
