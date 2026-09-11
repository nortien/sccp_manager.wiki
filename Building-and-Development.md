# Building from source and development

Most installs never need this page: the release tarball ships binaries and the installer compiles only as a last resort. Build yourself when you run an Asterisk version without a shipped binary, a distribution other than Sangoma's, or when you work on the code.

## Build the driver

### Prerequisites

| | FreePBX 16 (sng7, CentOS 7) | FreePBX 17 (sng12, Debian 12) |
|---|---|---|
| Headers | `yum install asterisk20-devel` (use your major) | `apt install asterisk22-devel` (use your major) |
| Toolchain | `yum install gcc make git` | `apt install gcc make git` |

For a self-built Asterisk, point `--with-asterisk` at its prefix; the headers must belong to the Asterisk you will load the module into.

### Configure, make, install

```bash
git clone https://github.com/nortien/chan-sccp.git
cd chan-sccp
./configure --enable-conference --enable-advanced-functions \
  --enable-distributed-devicestate --enable-video
make -j"$(nproc)"
sudo make install
```

`configure` is committed, so no autotools are needed for a stock build. It finds the Asterisk version on its own, in this order:

1. `--with-asterisk-version=MAJOR.MINOR` if you pass it.
2. `PACKAGE_VERSION` in `asterisk/autoconfig.h`, when it carries a number (Sangoma packages and Asterisk 18+ builds).
3. The AMI protocol major in `asterisk/manager.h`, which maps to the Asterisk major for 13 through 23.
4. `asterisk -V` of the binary in the same prefix, only to refine the minor and only when its major agrees with the headers.

The output line to look for is `Found 'Asterisk Version 12300'` (here: 23.0). If you see a different major than you expected, pass `--with-asterisk-version` explicitly.

Other options: `--with-asterisk=PATH`, `--with-astmoddir=PATH`, `--enable-refcount-debug`, `--disable-debug`. `./configure --help` lists them all.

After `make install`, exclude `chan_skinny.so` in `/etc/asterisk/modules.conf` and restart Asterisk. See [Installation](Installation) for the reasons.

### Regenerating configure

Only needed after editing `configure.ac`, `autoconf/*.m4` or a `Makefile.am`:

```bash
./tools/bootstrap.sh     # aclocal, autoconf, autoheader, automake
```

`bootstrap.sh` needs `autoconf`, `automake` and the gettext macros (`gettext-devel` on CentOS, `autopoint` on Debian). Without them `aclocal` stops with `possibly undefined macro: AM_ICONV`. For a change to a single `.m4` file, plain `autoconf` over the committed `aclocal.m4` is enough and produces a much smaller diff; remove `autom4te.cache` first, or a changed `.version` is not picked up.

Two m4 traps met while writing the version detection: a `#` inside an `AC_DEFUN` body starts an m4 comment, so `[[0-9]]` after it stays double-bracketed in the generated script; and `AC_DEFINE(...); cmd;;` on one line yields a shell syntax error. Check the generated `configure` with `bash -n` and `grep`.

### Source layout

- `src/` — the driver. `sccp_actions.c` handles Skinny messages, `sccp_session.c` the TCP sessions, `sccp_device.c`/`sccp_line.c`/`sccp_channel.c` the objects, `sccp_config*.c` the configuration, `sccp_cli.c` and `sccp_management.c` the CLI and AMI surface.
- `src/pbx_impl/astNNN/` — one adapter per Asterisk major. 116 is the base; 117 to 123 reuse it through symlinks plus small compatibility headers (Asterisk 21+ lost the `macroexten`/`macrocontext` channel fields).
- `autoconf/` — the m4 macros, including `asterisk.m4` with the version detection.
- `conf/` — sample `sccp.conf` files and TFTP templates.
- `tests/` — test code; `tests/fuzz` holds the Skinny fuzzing client used for the 2026 sanitizer runs.
- `contrib/` — helper scripts: phone screenshots and logs, backtrace symbolisation, a config-to-SQL converter.

Review notes from 2026 sit in the code as comments beginning with `review 2026-09`. They mark dead, disabled or unfinished code and the reason it is left in place. Do not delete such code without reading the note.

## Work on the module

```bash
cd /var/www/html/admin/modules
git clone https://github.com/nortien/sccp_manager.git
fwconsole chown
fwconsole ma install sccp_manager
fwconsole reload
```

`fwconsole chown` resets ownership and the executable bit of everything under the module, which is why the scripts are run with `bash script.sh` rather than `./script.sh`.

The code has to run on PHP 7.4 (FreePBX 16) and PHP 8.2 (FreePBX 17). Check both before pushing: `php -l` on each file, and a click through the three pages on a FreePBX 16 and a FreePBX 17 box. The 2026 review included a PHPStan pass (commit `788ec5b`); keep new code free of the classes of warnings it fixed: undefined array keys, string interpolation of arrays, calls on possibly-null values.

Layout:

- `Sccp_manager.class.php` — module class: pages, tabs, settings load and save.
- `sccpManClasses/` — AMI client (`aminterface.class.php`), database layer (`dbinterface.class.php`), form generator (`formcreate.class.php`), `SEP<MAC>.cnf.xml` writer (`xmlinterface.class.php`).
- `sccpManTraits/` — helpers shared by pages and ajax handlers, including `ajaxHelper.php` for every GUI request.
- `conf/sccpgeneral.xml.v433` — the settings schema that drives the forms and the defaults.
- `views/` — page templates; `assets/js/sccp_manager.js` the client side.
- `install.php`, `uninstall.php` — schema migration, template seeding, driver detection.
- `scripts/` — the two installers.

## Release procedure

1. chan-sccp: bump `.version`, add the `debian/changelog` and `NEWS` entries, commit, tag `vX.Y.Z`, push. Publish a GitHub release for the tag; the workflow in `.github/workflows/build-release.yml` builds `chan_sccp-ast{18,20,21,22,23}-sng12.so` in Debian 12 containers with the Sangoma `asteriskNN-devel` packages and attaches them.
2. Build `chan_sccp-ast18-sng7.so` and `chan_sccp-ast20-sng7.so` on real sng7 machines and attach them by hand; there is no container image for sng7.
3. sccp_manager: bump `module.xml` and `sccpManagerUpdater.json`, commit, tag `vX.Y.Z`, push, publish the release. Its workflow downloads every `chan_sccp-ast*-*.so` from the latest chan-sccp release into `drivers/` and attaches `sccp_manager.tar.gz`.
4. Download the v-tag source archive, record its md5 in `sccpManagerUpdater.json` on `stable`. This is a separate commit by necessity: GitHub's archive embeds the commit hash, so the md5 exists only after the tag.

## Sanitizer builds

The 2026 reviews ran the driver under AddressSanitizer and ThreadSanitizer. Both need an Asterisk built from source with `--enable-dev-mode` and `CFLAGS=-fsanitize=address` or `-fsanitize=thread`, and the driver configured with the same flags against that Asterisk's headers; the packaged Asterisk cannot be used. `tests/fuzz` has the client that drove the Skinny port during those runs. Sanitizer builds are a development tool and are not part of the release process.

---
**See also:** [Installation](Installation) for the normal, binary path; [Changes vs upstream](Changes-vs-Upstream) for what the fork changed in the tree you are about to build.
