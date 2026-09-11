# Troubleshooting

Symptoms first, then how to dig deeper. Most problems are provisioning, not the driver: if `sccp show version` answers and a phone still does not register, start at [Phone provisioning](Phone-Provisioning).

Commands in `bash` blocks run in a root shell on the PBX. Lines shown like `sccp show devices` are Asterisk console commands: type them after `asterisk -r`, or run one at a time with `asterisk -rx "sccp show devices"`. Words you do not know are in the [Glossary](Glossary).

## Driver

**`sccp show version` says "No such command" although `module show like sccp` lists the module as Running.**
`chan_skinny.so` is loaded. Both drivers want TCP port 2000, and chan-sccp stops its initialisation when it finds Skinny present. `/var/log/asterisk/full` says so: `Chan_skinny is loaded. Please check modules.conf`. Fix:

```bash
echo "noload = chan_skinny.so" >> /etc/asterisk/modules.conf
fwconsole restart
```

FreePBX's *Asterisk Modules* page cannot do this for you (a long-standing FreePBX bug), and `modules_custom.conf` is not included by `modules.conf` on the Sangoma builds. Editing `modules.conf` directly survives reloads and restarts.

**Asterisk crashes right after a driver install, log shows `chan_sccp.so (deleted)`.**
The `.so` was replaced on disk while the old one was loaded, and then unloaded. Always `fwconsole restart` after installing a driver; never `module unload`/`load` a replaced file.

**`./configure` reports a different Asterisk version than installed.**
Several sets of headers are present. Pass `--with-asterisk-version=MAJOR.0` or `--with-asterisk=PREFIX`. The line to check is `Found 'Asterisk Version 1MMmm'`.

**The driver loads, then unloads on the first phone.**
Usually a `sccp.conf` the driver cannot parse: look for `Unknown param` or `missing one of the required options` in the log. With the module, resave the device; by hand, compare with `conf/sccp.conf.minimal`.

## Module

**Install says "chan-sccp 4.x.y answered over AMI but this module does not accept it".**
The driver is older than 4.3.3, or newer than the module knows how to map (17.1.0 accepts 4.3.3 and every later 4.x and 5.x). Install the driver that ships with the module tarball and run the install again.

**Install says "chan-sccp driver is not installed" although the driver is loaded.**
The module asks the driver over AMI (`SCCPConfigMetaData`). Check that `manager show command SCCPConfigMetaData` prints documentation (if not, see the chan_skinny item above), that Asterisk is running, and that FreePBX's manager credentials work (`fwconsole setting AMPMGRUSER`). The message also appears when the driver was installed but Asterisk was not restarted.

**Buttons, plus and minus rows, checkboxes or the provisioner download do nothing, with no error.**
The `/admin/assets/sccp_manager` symlink is missing, so the module's JavaScript never loads. `fwconsole reload` recreates it; `fwconsole ma install` alone does not always.

**"Unsigned module" warning.**
Expected for a module Sangoma did not sign. Harmless. The [FAQ](FAQ) has a recipe to sign it locally.

**Settings saved in the GUI do not appear in `sccp.conf`.**
Press Apply Config after Submit. If they still do not appear, check that the web user can write `/etc/asterisk/sccp.conf` (`fwconsole chown` fixes ownership). Since 17.1.0 every setting the GUI shows reaches the file; earlier versions silently dropped `regcontext`, `pickupgroup` and the directed pickup options.

**"Fields are Empty" when adding an extension.**
Fixed in 17.0.1 and later. Upgrade the module.

**The SCCP info tab is empty.**
The module cannot talk to the driver over AMI. Same checks as the install message above.

## Phones

**The phone shows "Registration Rejected" or "Error DBConfig".**
Its `SEP<MAC>.cnf.xml` does not exist on the TFTP server, or the MAC in the module differs from the one on the label. The MAC must be 12 uppercase hex digits without separators. Check with `tftp <pbx> -c get SEP<MAC>.cnf.xml` from another machine.

**The phone stays at "Configuring IP" or "TFTP timeout".**
No option 150 from DHCP, or the TFTP server is off (FreePBX 16 ships it disabled), or the firewall drops UDP 69. Settings → Status → Network on the phone shows the TFTP address it is using.

**The phone reboots in a loop, or says "Upgrading" and comes back with the old firmware.**
The load named in the model table is not in the TFTP root, or the phone cannot jump to it from its current firmware. Put the files in place or install an intermediate release; see [Phone provisioning](Phone-Provisioning).

**The phone registers, then drops every minute.**
Keepalive answers are not reaching it: NAT without the NAT setting, or an allow list that lets the registration through and blocks the address the phone actually uses. `sccp show device SEP<MAC>` shows the address the driver sees. See also [Keepalive and failover architecture](Keepalive-and-Failover-Architecture).

**The phone is not in `sccp show devices` and the log says "Rejecting device: ... not allowed".**
The phone's address is outside the allow list, or Hotline is off and the device is not configured. Add the device or the network.

**Only the first line rings; buttons are missing or shifted.**
The model or the add-on on the device page does not match the phone; older phones have fewer buttons than the layout assigns. Check the device type in `sccp show device`, then fix the model in Phones Manager. 4.4.0 fixed several of these on the 7940/7960 and the small models.

## Audio

**One-way or no audio.**
RTP is not reaching one side. With phones behind NAT: NAT = on for the device and an external address on Site Default Settings. Across subnets without NAT: add the subnet to *Local Networks*. On the PBX firewall allow UDP 10000 to 20000 (the Asterisk RTP range) from the phone network. Direct RTP sends media phone to phone; turn it off for a test.

**Poor audio, choppy, robotic.**
Codec mismatch or transcoding (`sccp show channels` shows the codec in use), QoS not honoured on the switch, or a phone on a port without enough PoE budget. Set the ToS/CoS values under Advanced SCCP Settings and let G.711 lead the codec list.

**DTMF not recognised by IVRs or voicemail.**
Force the DTMF mode on the device (Device SCCP Advanced → DTMF): RFC 2833 for most trunks, in-band for analog gateways. The default is auto.

**Recording does not work with Direct RTP.**
By design: direct media never passes through Asterisk. The GUI says so next to the option since 17.1.0.

## Digging deeper

```
asterisk -rvvv
sccp show version
sccp show devices
sccp show device SEP<MAC>
sccp show lines
sccp show channels
sccp set debug device SEP<MAC>
sccp set debug core,device,line,action
sccp set debug off
```

Debug output goes to the console and to `/var/log/asterisk/full`. Keep debugging switched on only while reproducing the problem; it is verbose. Categories are listed under `debug` in the [sccp.conf options](sccp.conf-options). Phone-side logs can be collected over SSH when SSH is enabled on the phone, see [Use SSH to collect phone logs](Use-SSH-to-connect-to-phone-and-collect-debug-logging).

For a bug report, gather the driver version, Asterisk and FreePBX versions, the phone model and load, the device's `sccp show device` output, and the lines from `full` around the event.

---
**See also:** the [FAQ](FAQ) for short answers, [How it works](How-It-Works) for what talks to what, [Phone provisioning](Phone-Provisioning) for everything between DHCP and registration.
