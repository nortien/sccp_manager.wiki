> **Archived page.** It describes an earlier state of this fork or an upstream procedure that the current documentation replaces; start from [Home](Home). Kept for reference, not maintained.

# Troubleshooting

Every issue we actually hit while getting this working, in the order we hit them.

## `configure` reports the wrong Asterisk version / "Asterisk Version: 11700 / TRUNK"

See [[Patches]] — this means you're building unpatched upstream chan-sccp, or you forgot `--with-asterisk-version=20.0`. Always pass that flag explicitly.

## `aclocal`/`autoconf` fails: `error: possibly undefined macro: AM_ICONV`

Missing `gettext-devel`. Install it, then re-run `./tools/bootstrap.sh`:

```bash
yum install -y gettext-devel
rm -rf autom4te.cache
./tools/bootstrap.sh
```

Verify the fix worked: `grep -n "AM_ICONV" configure` should return **nothing** (it should have been fully expanded into real shell code, not left as a bare, unresolved macro call).

## `config.status: error: cannot find input file: .../ast120/Makefile.in`

`Makefile.in` files for each `pbx_impl/astXXX/` directory are checked into git ahead of time — `automake` does **not** generate them fresh at bootstrap time for our new `ast120` directory, because the directory name (`ast${ASTERISK_VER_GROUP}`) is a shell variable only resolved at `./configure` runtime, not at `aclocal`/`automake` time. Fix: hand-create it as a copy of `ast119`'s:

```bash
cd src/pbx_impl/ast120
sed 's/119/120/g' ../ast119/Makefile.in > Makefile.in
```

## `chan-sccp not found. Install it before continuing !` in the sccp_manager installer

Misleading message. `sccp_manager`'s installer determines whether chan-sccp is "found" by querying it over **AMI** (the `SCCPConfigMetaData` manager action), not by checking whether the module is loaded. If chan-sccp's own `load_module()` bailed out partway through, the module will show as `Running` in `module show like sccp`, but will have **zero** CLI commands or AMI actions registered.

Root cause, confirmed via `/var/log/asterisk/full`:

```
ERROR[...] ast120.c: Chan_skinny is loaded. Please check modules.conf and remove chan_skinny before loading chan_sccp.
```

chan-sccp refuses full initialization if `chan_skinny.so` is loaded at all — even if its `module show` status is `Not Running` (both drivers want port 2000). Fix:

```bash
echo "noload = chan_skinny.so" >> /etc/asterisk/modules.conf
fwconsole restart
```

Then verify:
```bash
asterisk -rx "sccp show version"      # should print a real version string, not "No such command"
asterisk -rx "manager show command SCCPConfigMetaData"   # should show real docs, not blank
```

### Why not use FreePBX's "Asterisk Modules" GUI page to exclude chan_skinny?

It's broken for this exact use case. This is a known, longstanding upstream FreePBX bug ([chan-sccp/chan-sccp#490](https://github.com/chan-sccp/chan-sccp/issues/490)) — adding a module to "Excluded Modules" throws `Call to a member function noload() on null`. Also, `/etc/asterisk/modules_custom.conf` (the usual FreePBX "safe custom override" convention used for other `*_custom.conf` files) is **not** `#include`d by `modules.conf` on this build — check with `grep -i include /etc/asterisk/modules.conf` before relying on it. Editing `modules.conf` directly (despite its "auto-generated, do not edit" header) is the practical, commonly-used workaround and survives ordinary `fwconsole restart` / `fwconsole reload`.

## Asterisk segfaults after `make install`

```
segfault at 4 ... in chan_sccp.so (deleted)
```

`make install` replaces `chan_sccp.so` on disk while Asterisk still has the **old** file's pages mapped in memory (hence `(deleted)` in the crash log). If you then run `module unload chan_sccp.so`, it dereferences stale/freed memory and crashes. `safe_asterisk` will auto-restart it, which can mask the crash if you're not watching closely.

**Fix: never hot-swap.** After any `make install`, always do a full:

```bash
fwconsole restart
```

## FreePBX shows "Unsigned Module(s)" for sccp_manager

Expected for any module not signed by Sangoma's official key. To remove the warning by self-signing locally (this does **not** require Sangoma's master key):

```bash
cd /usr/src
git clone https://github.com/FreePBX/devtools.git
cd devtools

# Generate a key IN THE RIGHT KEYRING — must be under the AMPASTERISKWEBUSER's
# home directory (usually /home/asterisk/.gnupg), NOT /root/.gnupg. FreePBX's
# signature checker always runs gpg using that user's homedir.
sudo -u asterisk gpg --homedir /home/asterisk/.gnupg --batch --gen-key <<'EOF'
%no-protection
Key-Type: RSA
Key-Length: 2048
Name-Real: <your name> SCCP Manager
Name-Email: <you>@localhost
Expire-Date: 0
%commit
EOF

# Note the key ID from the output, then:
GNUPGHOME=/home/asterisk/.gnupg php sign.php /var/www/html/admin/modules/sccp_manager --local <KEYID>
fwconsole reload
```

### If you instead get a red "Security Warning: tampered" / "sccp_manager.sig missing"

This happens if the newly-generated GPG key has **owner-trust = ultimate** (GPG's default for a key you just generated yourself). FreePBX's local-signature verification code path (`processLocalSig()` in `GPG.class.php`) behaves differently depending on trust level, and with an "ultimate" trust key it fails to find the expected local signature file correctly. Fix: lower the key's owner-trust to "unknown" (not "don't trust" — actually option `1`, "I don't know or won't say"):

```bash
sudo -u asterisk gpg --homedir /home/asterisk/.gnupg --edit-key <KEYID> trust
# at the prompt, type: 1
# then: y (if asked to confirm)
# then: quit
fwconsole reload
```

After this, `fwconsole ma list` will show the module's signature column as `Unknown` (not `Sangoma`, not `Unsigned`) — this is the correct, expected state for a self-signed private module.

## `.version` file mysteriously emptied

Once, during our process, `.version` was found emptied (0 bytes) between a successful build and a `git commit`, alongside a stray empty file named `4.3...` appearing in the working directory. We were not able to pin down the exact cause (no script we found writes to `.version` directly — `tools/autorevision` only writes to a separate `.revision` file). We just restored the content and moved on; **if this happens to you too, check `cat .version` before every version-related commit.**
