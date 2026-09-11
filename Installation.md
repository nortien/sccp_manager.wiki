# Installation

Three parts make a working system: the **driver** (`chan_sccp.so` inside Asterisk), the **module** (SCCP Manager inside FreePBX) and a **TFTP server** for the phones. The release tarball of the module carries the driver binaries, so a PBX without internet access installs everything from one file.

## Which path is yours?

| Situation | Path |
|---|---|
| Fresh Sangoma FreePBX 16 or 17, may have no internet access | **Standard install** below: tarball, one driver command, Install. |
| Sangoma FreePBX with internet access, you like one command | **One command** below: `install-sccp-stack.sh`. |
| You only want the driver, no GUI | **Driver only** under *Other orders and other systems*. |
| Not a Sangoma distribution, or an Asterisk without a shipped binary | **Not a Sangoma distribution** under *Other orders and other systems*, plus [Building and development](Building-and-Development). |
| Already installed, new version out | [Updating](Updating), not this page. |

## How to read the commands

Commands in a `bash` block run in a shell on the PBX, over SSH, as root (or with `sudo`). Commands shown as `asterisk -rx "..."` run one Asterisk console command from that same shell; you can also type them inside the console after `asterisk -r`. GUI paths are written as Menu → Page → Tab.

## Before you start

| | FreePBX 16 | FreePBX 17 |
|---|---|---|
| Distribution | Sangoma sng7 (CentOS 7 based) | Sangoma sng12 (Debian 12 based) |
| Asterisk with a shipped binary | 18, 20 | 18, 20, 21, 22, 23 |
| PHP | 7.4 | 8.2 |
| TFTP server | shipped, off by default | shipped (`tftpd-hpa`), on by default |

You need root on the PBX for the driver step. Check your Asterisk version with `asterisk -V`; an Asterisk without a shipped binary is compiled on the spot, which needs the matching `asteriskNN-devel` package and a compiler (the installer fetches them).

## Standard install

### 1. Upload the module

Admin → Module Admin → Upload Modules. Choose *Download (From Web)*, paste the link, press Download. The module appears under Manage Local Modules as *Not Installed*; do not press Install yet.

```
https://github.com/nortien/sccp_manager/releases/latest/download/sccp_manager.tar.gz
```

Behind a proxy or on an isolated network, fetch the tarball elsewhere and use *Upload (From Hard Disk)* instead.

### 2. Install the driver

On the PBX, as root:

```bash
sudo bash /var/www/html/admin/modules/sccp_manager/scripts/install-chan-sccp-driver.sh
```

What it does, in order:

1. Reads the Asterisk version and the distribution.
2. Installs `drivers/chan_sccp-ast<major>-<distro>.so` from the module directory into the Asterisk module directory. If there is none for your combination, it downloads one from the [latest chan-sccp release](https://github.com/nortien/chan-sccp/releases/latest); if that fails too, it installs the build dependencies and compiles the driver from source.
3. Appends `noload = chan_skinny.so` to `/etc/asterisk/modules.conf`. Asterisk's own Skinny driver holds the same TCP port, and chan-sccp refuses to initialise while it is loaded.
4. Switches on the TFTP server FreePBX ships when it is installed but off (`tftp.socket` on FreePBX 16, `tftpd-hpa` on FreePBX 17). The module installer checks that TFTP actually serves files and stops otherwise.
5. Writes a two-line placeholder `/etc/asterisk/sccp.conf` if there is none yet: the driver does not load without the file, and the module has not written it at this point. The module replaces it in full at step 3.
6. Runs `fwconsole restart`. A full restart is required; a module reload would crash Asterisk on a replaced `.so`.
7. Checks that `sccp show version` answers.

A successful run ends with the version line of the driver. Keep the output if anything goes wrong later.

### 3. Install the module

Module Admin → Manage Local Modules → SCCP Manager → Install → Process → Apply Config. From a shell instead:

```bash
fwconsole ma install sccp_manager
fwconsole reload
```

The installer creates the database tables, seeds the phone model table and the softkey sets, and checks that it can see the driver over AMI. The **SCCP Connectivity** menu appears; continue with [Getting started](Getting-Started).

### 4. Check TFTP

FreePBX 17 runs `tftpd-hpa` out of the box; on FreePBX 16 the driver installer switched `tftp.socket` on in step 2. Check with `systemctl is-active tftp.socket` (16) or `systemctl is-active tftpd-hpa` (17). If you skipped the driver installer, enable it yourself:

```bash
systemctl enable --now tftp.socket
```

The root on both is `/tftpboot`, owned by the `asterisk` user, which is what the module writes to. If your firewall module is active, allow UDP 69 and TCP 2000 from the phone network (they appear as custom services).

## One command, with internet access

`install-sccp-stack.sh` does the four steps above on a box that can reach GitHub: driver (bundled binary, release download or build), TFTP enabled, the module checked out from git into the FreePBX modules directory, `fwconsole ma install`, `fwconsole reload`. It is safe to run again later; existing checkouts are updated in place.

```bash
curl -fsSLO https://raw.githubusercontent.com/nortien/sccp_manager/stable/scripts/install-sccp-stack.sh
sudo bash install-sccp-stack.sh
```

If the module directory already exists from a tarball upload, the script turns it into a git checkout without deleting anything in it.

## Other orders and other systems

**Module first.** If you press Install before the driver is in place, the installer tries to run the driver script itself through `sudo` (see below), and when that is not allowed it stops with the exact command to run and asks you to Install again afterwards. Nothing is lost.

**Driver only.** To add the driver to a FreePBX that will not run the module, use the same script standalone; it then downloads the binary from GitHub or compiles:

```bash
curl -fsSLO https://raw.githubusercontent.com/nortien/sccp_manager/stable/scripts/install-chan-sccp-driver.sh
sudo bash install-chan-sccp-driver.sh
```

**Not a Sangoma distribution.** Build the driver as described in [Building and development](Building-and-Development), exclude `chan_skinny.so`, restart Asterisk, then install the module from git:

```bash
cd /var/www/html/admin/modules
git clone https://github.com/nortien/sccp_manager.git
fwconsole chown
fwconsole ma install sccp_manager
fwconsole reload
```

## Unattended driver install from the GUI

`install.php` can run the driver installer by itself when a sudoers rule permits the web user to do so without a password. Because `fwconsole chown` gives the module tree to the web user, a rule pointing at a file that user can edit would hand it root; the installer therefore runs the script only when it is owned by root and writable by nobody else, and prints a notice otherwise.

```bash
chown root:root /var/www/html/admin/modules/sccp_manager/scripts/install-chan-sccp-driver.sh
chmod 755      /var/www/html/admin/modules/sccp_manager/scripts/install-chan-sccp-driver.sh
cat > /etc/sudoers.d/sccp_manager <<'EOS'
asterisk ALL=(root) NOPASSWD: /usr/bin/bash /var/www/html/admin/modules/sccp_manager/scripts/install-chan-sccp-driver.sh
EOS
```

Every later `fwconsole chown` resets the ownership and the rule stops applying until you repeat the `chown`. This is convenient on a lab box; on a production PBX run the driver script by hand.

## Verify

```bash
asterisk -rx "sccp show version"
asterisk -rx "manager show command SCCPConfigMetaData"
fwconsole ma list | grep sccp_manager
```

The first prints the driver version, the second the documentation of an AMI action the module relies on, the third the module with status *Enabled*. In the GUI, Server Config → *SCCP info* shows the same driver version.

## Uninstall

Module Admin → SCCP Manager → Uninstall removes the module, its tables and the realtime mappings it added. The driver stays installed; remove `/usr/lib/asterisk/modules/chan_sccp.so` (or `/usr/lib64/...` on sng7) and the `noload` line by hand if you no longer want it, then restart Asterisk. Phone files in the TFTP root are left in place.

---
**Next:** [Getting started](Getting-Started) takes you from an installed module to the first call. If the driver step failed, [Troubleshooting](Troubleshooting) starts with exactly that.
