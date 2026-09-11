> **Archived page.** It describes an earlier state of this fork or an upstream procedure that the current documentation replaces; start from [Home](Home). Kept for reference, not maintained.

The installation of Chan-SCCP from source has been simplified to the point that the preferred method is always installation from source.

> **A note on automatic version detection:** versions since 4.1 detect *most* Asterisk versions correctly on their own. **Asterisk 20 is an exception** — its internal version marker changed in a way the autodetection logic doesn't recognize, so it silently falls back to a much older, incompatible build target instead of erroring out. On Asterisk 20 (and possibly later), always pass the Asterisk version explicitly — see the universal `configure` command below, which does this automatically for you regardless of version. Full technical explanation: [[Patches]].

> ***Note: Centos 5 / 6 Only***
>
> ---
> You have to update the compiler suite on your system before compiling chan-sccp-b. Gcc >= 4.4 is required.
> Follow the instructions on [Update Compiler - Devtools on CentOS](Update-Compiler---Devtools-on-CentOS). If you skip this step, you will experience problems with both asterisk as well as chan-sccp-b!

## Requirements

[#requirements](#requirements)

To compile a module like chan-sccp against Asterisk, the Asterisk header files must be installed on your system — package name `asterisk-devel` or `asterisk-dev` depending on distro, and it **must exactly match your installed Asterisk version**. On CentOS/Sangoma-based systems:

```bash
yum update && yum upgrade
yum install git asterisk-devel autoconf automake gcc gettext-devel
```

Or for a specific version (check yours with `rpm -qa | grep asterisk`), e.g. Asterisk 20:

```bash
yum install git asterisk20-devel autoconf automake gcc gettext-devel
```

> ***Why does the version have to match exactly?*** During compilation, Asterisk embeds a `RANDOM` value into its binaries, and every module has to be compiled against a matching value or Asterisk will refuse to load it. The `-devel` package for your exact installed Asterisk version is what makes that match happen. `gettext-devel` is also required — without it, regenerating the build system (`./tools/bootstrap.sh`) fails with `error: possibly undefined macro: AM_ICONV`.

If `configure` warns `astsbindir could not be found in /etc/asterisk/asterisk.conf`, that's a separate, usually harmless, known issue — see [[astmoddir could not be found]] if it stops the build entirely rather than just warning.

## DHCP

[#dhcp](#dhcp)

If you're running a DHCP server on the FreePBX server itself:

```bash
yum install dhcp

cat > /etc/dhcp/dhcpd.conf << EOF
default-lease-time 86400;
max-lease-time 172800;

option cisco-tftp code 150 = array of ip-address;
subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.150 192.168.1.200;
    option domain-name-servers 192.168.1.1;
    option routers 192.168.1.1;
    option cisco-tftp 192.168.1.2;
    next-server 192.168.1.2;                      # this is the 66 option
}
EOF

systemctl enable --now dhcpd
```

Adjust the IP addresses to your network. See [[setup dhcp service]] for more detail.

## TFTP

[#tftp](#tftp)

Phones pull their config from a TFTP server. Which service manages it depends on your distro and FreePBX version — check which one you actually have before picking a method:

**Modern systemd-based systems (current Sangoma/CentOS 7+ distros, socket-activated):**

```bash
systemctl enable --now tftp.socket
```

That's it — no config file editing needed; `in.tftpd` starts on demand when something connects to UDP/69. Verify with `systemctl status tftp.socket`.

**Older systems using xinetd (FreePBX 15 and earlier, or distros without systemd socket units):**

```bash
yum install tftp tftp-server* xinetd*
```

Edit `/etc/xinetd.d/tftpd` and set `disable = no`:

```
service tftp
{
    id              = tftp
    socket_type     = dgram
    protocol        = udp
    user            = root
    wait            = no
    disable         = no
    server          = /usr/sbin/in.tftpd
    server_args     = /tftpboot
    FLAGS           = IPv6 IPv4
}
```

Then:

```bash
systemctl restart xinetd
```

If you're not sure which applies: run `systemctl list-unit-files | grep tftp` — if `tftp.socket` shows up, use the systemd method; if not, check for `/etc/xinetd.d/tftpd` and use the xinetd method instead.

## Source Based Installation

[#source-based-installation](#source-based-installation)

```bash
cd /usr/src
git clone https://github.com/nortien/chan-sccp chan-sccp
cd chan-sccp
```

`git pull` later on to get updates. Continue with "Quick Installation" below to configure and compile.

## Quick Installation

[#quick-installation](#quick-installation)

1. Get the source (above), `cd` into it.
2. Configure and build. **Use this universal form** — it detects your installed Asterisk's major version and passes it explicitly, so it works correctly whether you're on an old version the autodetection handles fine, or Asterisk 20 where it doesn't:

```bash
./tools/bootstrap.sh
ASTERISK_MAJOR=$(asterisk -V | grep -oP 'Asterisk \K[0-9]+')
./configure --with-asterisk-version=${ASTERISK_MAJOR}.0 \
  --enable-conference --enable-video     # check './configure --help' for more options
make -j2
make install
```

If you hit `astmoddir could not be found`, see [[astmoddir could not be found]].

3. **Exclude `chan_skinny.so`.** Both channel drivers try to bind the same port, and chan-sccp will refuse to fully initialize if `chan_skinny.so` is loaded at all (it'll show `Running` in `module show` but register no CLI commands or AMI actions). Two ways to do this — try the GUI first, fall back to the console method if it doesn't stick:

   **Via the FreePBX GUI:** Admin → Asterisk Modules → under "Excluded Modules" add `chan_skinny.so`, and under "Manually Loaded Modules" add `chan_sccp.so`.

   **Via the console** (needed if the GUI page doesn't work — this is a known bug on some FreePBX versions, see [chan-sccp/chan-sccp#490](https://github.com/chan-sccp/chan-sccp/issues/490); it's also just the faster option if you're already at a terminal):

   ```bash
   echo "noload = chan_skinny.so" >> /etc/asterisk/modules.conf
   fwconsole restart
   ```

   Either way, verify it worked:

   ```bash
   asterisk -rx "sccp show version"   # should print a real version string, not "No such command"
   ```

   > If you're on FreePBX 15 specifically and the GUI page won't let you change Asterisk Modules settings at all, that's [a known FreePBX 15 core-module bug](https://github.com/chan-sccp/chan-sccp/issues/490#issuecomment-558239903) fixed in core module 15.0.9.47+; until your `core` module is updated past that, use the console method above.

4. **Create/copy an `sccp.conf`.** `make install` already installs a minimal sample. If you're using `sccp_manager`, you only need the `[general]` section — the module manages the rest.

5. **Open the firewall.** Recent FreePBX versions block incoming port 2000/TCP (SCCP) by default — see [[FreePBX_Firewall]] to add an exception. If you changed the port in `sccp.conf`, open that port instead.

6. Go to [[FreePBX_SCCP modules]] and install the `sccp_manager` plugin.
