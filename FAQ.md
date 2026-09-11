# FAQ

**Do I need a Cisco CallManager or a license?**
No. The driver speaks SCCP to the phones directly and Asterisk does the rest. You need the SCCP firmware for your phones, which Cisco distributes under a support contract; the module can also fetch firmware from the provisioning repository if you enable that.

**SIP or SCCP firmware?**
Cisco desk phones run either. SIP firmware works with plain PJSIP and needs no driver, but loses shared lines, BLF with call information, the phone's own directory and history, softkey control, and most feature buttons. This project exists for the SCCP side. The [Phone provisioning](Phone-Provisioning) page explains how to switch a phone.

**Which FreePBX and Asterisk versions work?**
FreePBX 16 with Asterisk 18 or 20, FreePBX 17 with Asterisk 18 to 23. The driver compiles on Asterisk 13 and later, but the module and the binaries target the Sangoma distributions.

**FreePBX says the module is unsigned.**
Expected. Only Sangoma signs modules. The warning is cosmetic; if you want it gone, sign the module with a local key:

```bash
cd /usr/src && git clone https://github.com/FreePBX/devtools.git && cd devtools
sudo -u asterisk gpg --homedir /home/asterisk/.gnupg --batch --gen-key <<'EOK'
%no-protection
Key-Type: RSA
Key-Length: 2048
Name-Real: SCCP Manager local
Name-Email: sccp@localhost
Expire-Date: 0
%commit
EOK
GNUPGHOME=/home/asterisk/.gnupg php sign.php /var/www/html/admin/modules/sccp_manager --local <KEYID>
sudo -u asterisk gpg --homedir /home/asterisk/.gnupg --edit-key <KEYID> trust   # choose 1, then quit
fwconsole reload
```

The key must live in the web user's keyring, and its owner trust must be lowered to "unknown", or FreePBX reports the module as tampered. Repeat the `sign.php` step after every module update.

**Where are the phone configuration files?**
In the TFTP root, `/tftpboot` on both Sangoma distributions, as `SEP<MAC>.cnf.xml`. The module rewrites them when you save a device. Do not edit them by hand.

**Does updating the module update the driver?**
No. Run `scripts/install-chan-sccp-driver.sh` again after a module upgrade; see [Updating](Updating).

**The driver is loaded but `sccp show version` says "No such command".**
`chan_skinny.so` is loaded too. Add `noload = chan_skinny.so` to `/etc/asterisk/modules.conf` and restart Asterisk. The installer does this for you.

**Can I use the driver without FreePBX?**
Yes. Build it, write `sccp.conf` by hand (start from `conf/sccp.conf.minimal`) and provision the phones yourself with the templates in `conf/tftp/`. The [Configuration reference](Configuration-Reference) covers the options.

**Can phones on another subnet register?**
Yes, if routing and the TFTP address allow it. Add the subnet to the allow list and to *Local Networks* when it is not behind NAT. For phones behind NAT enable NAT on the device and give the PBX an external address on the first tab.

**Is video supported?**
The driver has experimental video support (`--enable-video`, on in the shipped binaries). It works between phones that share a codec; expect rough edges.

**What about Cisco Jabber, IM and Presence?**
Not part of this project. Jabber and the IM&P server talk to CUCM, not to Asterisk.

**Is it safe to replace `chan_sccp.so` while Asterisk runs?**
No. Asterisk keeps the old file mapped and crashes on the next unload. Always `fwconsole restart` after installing a driver.

**Where do I report a bug?**
On GitHub, in [sccp_manager](https://github.com/nortien/sccp_manager/issues) for the GUI and provisioning, in [chan-sccp](https://github.com/nortien/chan-sccp/issues) for calls, registration and phone behaviour. Include the versions, the phone model and firmware, and the lines from `/var/log/asterisk/full` around the event. `sccp show version`, `sccp show devices` and `sccp show device <SEP...>` output helps.

---
**Not answered here?** Try [Troubleshooting](Troubleshooting) by symptom, or open an issue with the details listed above.
