# Installation (FreePBX 16 / Asterisk 20)

This is the full sequence we used to get a working install from a fresh FreePBX 16 server. Run everything as root on the FreePBX server.

## 0. Prerequisites

- FreePBX 16 already installed, Asterisk 20.x running (`asterisk -V`)
- PHP 7.4.x (FreePBX 16's own requirement — **do not** use PHP 8.x on FreePBX 16)
- SSH access, root shell

## 1. Build dependencies

```bash
yum install -y asterisk20-devel autoconf automake gcc git gettext-devel
```

- `asterisk20-devel` **must match your installed Asterisk version exactly** (check with `rpm -qa | grep asterisk20`). chan-sccp is only ABI-compatible with the exact Asterisk version it was compiled against.
- `gettext-devel` is required or `aclocal`/`autoconf` will fail with `error: possibly undefined macro: AM_ICONV` when regenerating the build system.

## 2. Build and install chan-sccp

```bash
cd /usr/src
git clone https://github.com/nortien/chan-sccp.git
cd chan-sccp
git checkout work   # or a tagged version, e.g. v4.4

./tools/bootstrap.sh          # regenerates configure/Makefiles from our patched .m4 files
./configure --with-asterisk-version=20.0 \
  --enable-conference --enable-advanced-functions \
  --enable-distributed-devicestate --enable-video

make -j2
make install
```

**Important:** always pass `--with-asterisk-version=20.0` explicitly. Upstream's automatic version-detection does not recognize Asterisk 20 and will silently build against the wrong, much older code path — see [[Patches]] for why.

### Exclude chan_skinny.so

chan-sccp refuses to fully initialize (no CLI commands, no AMI actions get registered, even though the module shows "Running") if `chan_skinny.so` is loaded — even if it's not actively `Running`. This FreePBX build's GUI page for excluding Asterisk modules doesn't work reliably (known upstream issue, see [[Troubleshooting]]), so add it directly:

```bash
echo "noload = chan_skinny.so" >> /etc/asterisk/modules.conf
fwconsole restart
```

### Always restart, never hot-swap

After any `make install` that replaces `chan_sccp.so` on disk while Asterisk is running, **always run a full `fwconsole restart`**. Do **not** run `module unload chan_sccp.so` / `module load chan_sccp.so` against a freshly-replaced `.so` file — Asterisk will hold the old (now-deleted) file in memory and segfault when you try to unload it.

### Verify

```bash
asterisk -rx "sccp show version"
```

Should print something like `Skinny Client Control Protocol (SCCP). Release: 4.4 work - <hash> (built by ...)`. If you instead get `No such command`, chan-sccp loaded but didn't fully initialize — check for the `chan_skinny` issue above.

## 3. Install sccp_manager

```bash
cd /var/www/html/admin/modules/
git clone https://github.com/nortien/sccp_manager.git sccp_manager
cd sccp_manager
git checkout work   # or a tagged version, e.g. v15.0.1

fwconsole chown
fwconsole ma install sccp_manager
```

If this fails with `chan-sccp not found. Install it before continuing!`, go back and fix step 2's `chan_skinny` exclusion — this error is misleading; it does **not** mean chan-sccp isn't installed, just that it isn't reporting a version over AMI.

## 4. TFTP server (phone provisioning)

The installer also checks that TFTP is reachable. On this distro, TFTP is socket-activated and disabled by default:

```bash
systemctl enable --now tftp.socket
```

`/tftpboot` is created automatically by the sccp_manager installer with the correct ownership.

## 5. (Optional) Sign the module locally

FreePBX will show an "Unsigned Module" warning for any module not signed by Sangoma's official key. You can self-sign it to remove that warning — see [[Troubleshooting]] for the exact steps (there's a specific gotcha with GPG key trust level).
