# Release notes

Releases are published on GitHub: [chan-sccp](https://github.com/nortien/chan-sccp/releases) and [sccp_manager](https://github.com/nortien/sccp_manager/releases). The module release carries the driver binaries of the matching chan-sccp release in its tarball.

## 2026-09-11: sccp_manager 17.1.1

- Bundles chan-sccp 4.4.1.
- The driver installer's fallback build from source uses a plain `./configure`.
- Releases are created by CI from a pushed tag.

## 2026-09-11: chan-sccp 4.4.1

- Conferencing and video on by default in `configure`; a plain `./configure` matches the release binaries. `--disable-conference` and `--disable-video` opt out.
- `--enable-advanced-functions` and `--enable-distributed-devicestate` dropped from the documented build: nothing usable, and a no-op on Asterisk 13 and later, respectively.
- Releases are made by CI from a pushed signed tag: release text from the tag message, all seven binaries built and attached, sng7 included.

## 2026-09-11: chan-sccp 4.4.0 and sccp_manager 17.1.0

The first release of the fork line under its own version numbers.

**chan-sccp 4.4.0**

- Builds and runs on Asterisk 13 through 23; `configure` detects the version by itself.
- Asterisk 20 to 23 adapters, the 13 to 15 adapters brought up to the same fixes.
- Two full security and correctness reviews applied (see [Changes vs upstream](Changes-vs-Upstream)).
- `useRedialMenu` on by default.
- Dead, disabled and unfinished code annotated in place.
- Binaries: sng7 for Asterisk 18 and 20; sng12 for Asterisk 18, 20, 21, 22 and 23.

**sccp_manager 17.1.0**

- Security and correctness review applied throughout.
- Saved-but-unused settings now take effect: `regcontext`, `pickupgroup`, `directed_pickup`, `directed_pickup_context`, the provisioner download switch, the explicit CallManager list.
- No phone credentials shipped in templates.
- Installer prefers the bundled driver binary; offline install works.
- Wiki rebuilt; both READMEs rewritten.

## 2026-08-17: chan-sccp 4.3.5, fork build

Precompiled binaries of the patched 4.3.5 tree for FreePBX 16 and 17 (sng7: Asterisk 18, 20; sng12: 18, 20, 21, 22, 23), so the module installer could stop compiling on every box.

## 2026-08-14: sccp_manager 17.0.1

Version numbering switched to track the target FreePBX major. FreePBX 17 and PHP 8.2 support, SQL injection and stored XSS fixes, the missing assets symlink that broke every JS-driven control, PHP 8 fatal errors in AMI responses and settings writes, IS-type field defaults, the 7937 template, and the rewritten `install-sccp-stack.sh`.

## Earlier

- sccp_manager 15.0.1: first fork release, Asterisk 20 on FreePBX 16.
- chan-sccp 4.4 (work branch, 2026-08): Asterisk 20 support through a new adapter directory and `--with-asterisk-version`; superseded by 4.4.0.
- Upstream history: chan-sccp `NEWS` in the source tree, sccp_manager `module.xml` changelog.

---
**See also:** [Updating](Updating) to move to the current release, [Changes vs upstream](Changes-vs-Upstream) for the full story behind 4.4.0 and 17.1.0.
