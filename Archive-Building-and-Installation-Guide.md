> **Archived page.** It describes an earlier state of this fork or an upstream procedure that the current documentation replaces; start from [Home](Home). Kept for reference, not maintained.

# Building and Installation Guide

These instructions cover building chan-sccp from source on UNIX-like systems (Linux, BSD). The steps below apply generally, with call-outs for what's specific to **this fork** (Asterisk 20 / FreePBX 16) versus what's true for any version.

## Prerequisites

Whatever platform you're on, you'll need:

* A Bourne shell (`/bin/sh`) capable of running the supplied `configure` script
* An installed Asterisk (this fork targets **20.x**; upstream supports back to 1.2)
* `make`, plus the usual POSIX utilities (`awk`, `sed`, `tr`, …)
* A recent GNU C compiler (≥ 4.3)
* `libiconv`, if you plan to use non-Latin characters (e.g. Cyrillic) on the phones
* `autoconf`, `automake`, and `gettext-devel` — needed to regenerate the build system after any patch to `.m4`/`Makefile.am` files. Without `gettext-devel` specifically, `aclocal`/`autoconf` fails with `error: possibly undefined macro: AM_ICONV`.
* Matching Asterisk `-devel` headers for **your exact installed Asterisk version** — this driver is only ABI-compatible with the version it was compiled against (e.g. `asterisk20-devel` on Sangoma/CentOS-based systems: `yum install -y asterisk20-devel autoconf automake gcc git gettext-devel`)

## Getting the source

```bash
git clone https://github.com/nortien/chan-sccp.git
cd chan-sccp
git checkout work   # or a tagged release, e.g. v4.4
```

To update an existing checkout later: `git pull origin work` (or `git fetch --tags && git checkout vX.Y.Z`).

## Configuring

```bash
./tools/bootstrap.sh
```

`bootstrap.sh` regenerates `configure` and the `Makefile`s from the `.m4`/`.am` sources — always run it after pulling changes that touch `autoconf/`, `configure.ac`, or any `Makefile.am`.

Then run `configure`. **On this fork, always pass the Asterisk version explicitly:**

```bash
./configure --with-asterisk-version=20.0 \
  --enable-conference --enable-advanced-functions \
  --enable-distributed-devicestate --enable-video
```

Here's why that flag matters specifically for Asterisk 20: chan-sccp's automatic version detection works by pattern-matching specific header values rather than reading the real Asterisk version, and its patterns don't recognize anything past Asterisk 18. Left to autodetect, it silently falls back to a much older, incompatible code path — `configure` and `make` both "succeed," but the driver is built against the wrong internal APIs. `--with-asterisk-version=20.0` bypasses that detection entirely and sets things up correctly. (Full technical explanation, if you're curious why: [[Patches]].)

Useful `configure` flags, upstream and fork-specific alike:

| Flag | Description |
|---|---|
| `--with-asterisk-version=MAJOR.MINOR` | Skip autodetection, set the Asterisk version explicitly (**always use this on Asterisk 20**) |
| `--with-asterisk` | Path to a non-standard Asterisk install (lib/include dirs) |
| `--enable-conference` | Enable conferencing support |
| `--enable-advanced-functions` | Enable extra dialplan functions |
| `--enable-distributed-devicestate` | Enable distributed device state |
| `--enable-video` | Enable streaming video (experimental) |
| `--enable-devstate-feature` / `--disable-...` | Device state feature button |
| `--enable-dynamic-speeddial` / `-cid` | Dynamic speed dials, with or without caller ID |
| `--with-hash-size` | Refcount hash table size — bump this (to the next prime) on larger installs; check the fill factor with `sccp show refcount` and keep it under 1.00 |
| `--enable-devdoc`, `--enable-doxygen-pdf` | Developer documentation generation |
| `--enable-refcount-debug`, `--disable-debug` | Debug builds |

Run `./configure --help` for the full list — some flags have changed across releases, so it's worth checking rather than assuming.

## Building and installing

```bash
make -j2
make install
```

`make reload` is available too (unload + load the previously installed module) but **don't rely on it after replacing the `.so` file** — see the next section.

## chan_skinny conflict

`chan_sccp.so` and `chan_skinny.so` both want the same port. If `chan_skinny.so` is loaded — even just loaded, not necessarily "Running" — chan-sccp refuses to fully initialize: it'll show as `Running` in `module show`, but register no CLI commands or AMI actions. Exclude it:

```bash
echo "noload = chan_skinny.so" >> /etc/asterisk/modules.conf
```

(On some FreePBX builds, the GUI's "Asterisk Modules" exclusion page doesn't work reliably for this — editing `modules.conf` directly, despite its "auto-generated" header, is the practical fix and survives ordinary restarts. See [[Troubleshooting]] for the specific error this produces if missed.)

## Always restart, never hot-swap

After `make install` replaces `chan_sccp.so` on disk, Asterisk may still have the *old* file's pages mapped in memory. Running `module unload chan_sccp.so` against a freshly-replaced file will segfault Asterisk. Always do a full restart instead:

```bash
fwconsole restart      # FreePBX systems
# or: asterisk -rx "core restart now"
```

## Verify

```bash
asterisk -rx "sccp show version"
```

Should print a real version string (e.g. `Skinny Client Control Protocol (SCCP). Release: 4.4 work - <hash> ...`). If you get `No such command`, the module loaded but didn't finish initializing — almost always the `chan_skinny` conflict above.

## For source maintainers

If you change anything in a `Makefile.am` or `configure.ac`, run `./tools/bootstrap.sh` before committing — it regenerates the derived build files that are checked into the repository alongside the sources.

## Next: the GUI module

Once the driver builds and `sccp show version` reports correctly, install the companion FreePBX module — see [[Usage]] for first-time GUI setup, or [nortien/sccp_manager](https://github.com/nortien/sccp_manager) for the module itself.
