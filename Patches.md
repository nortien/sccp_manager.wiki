# Patches — what we changed and why

All patches live in [nortien/chan-sccp](https://github.com/nortien/chan-sccp), branch `work` (commit `7a8ef0a` and later). Nothing was changed in `sccp_manager` itself beyond version numbers and URLs — once the driver correctly reports its version, the installer works unmodified.

## The problem

Upstream chan-sccp `v4.3.5`'s official supported list tops out at **Asterisk 18 LTS**. Its `./configure` version-detection (`autoconf/asterisk.m4`) works by checking for specific header files and macro values, not by reading the actual Asterisk version:

1. Checks `AMI_VERSION` in `asterisk/manager.h` for the literal string `"8.0.0"` → if found, treats it as Asterisk 19 (`ASTERISK_VER_GROUP=119`).
2. Else checks for `asterisk/res_audiosocket.h` → Asterisk 18.
3. Else checks for `asterisk/iostream.h` + a specific function signature → falls back to a generic "TRUNK" bucket, `ASTERISK_VER_GROUP=117` (Asterisk 17!).

Our Asterisk 20.17.0 reports `AMI_VERSION "9.0.0"` — not `"8.0.0"` — so check #1 fails, and detection silently falls through to the **Asterisk 17 code path** (`src/pbx_impl/ast117/`), which is the oldest, most likely to be API-incompatible option. `./configure` still "succeeds" and `make` still compiles — the mismatch is silent.

## The fix

We did **not** try to patch the fragile `AC_EGREP_CPP` heuristic chain. Instead we used a much simpler, already-existing mechanism: `chan-sccp`'s `configure.ac` supports `--with-asterisk-version=MAJOR.MINOR` to bypass autodetection entirely and set the version numbers directly via a documented formula.

### 1. New `pbx_impl/ast120` implementation

There is no ast120-specific code — but there doesn't need to be: `ast119` itself is just a set of symlinks to `ast116`'s implementation (`ast119.c -> ../ast116/ast116.c`), meaning the implementation hasn't materially changed since Asterisk 16 as far as this driver is concerned. We created `src/pbx_impl/ast120/` the same way:

```
src/pbx_impl/ast120/ast120.c -> ../ast116/ast116.c   (symlink)
src/pbx_impl/ast120/ast120.h -> ../ast116/ast116.h   (symlink)
src/pbx_impl/ast120/Makefile.am                       (copy of ast119's, s/119/120/)
src/pbx_impl/ast120/Makefile.in                       (copy of ast119's, s/119/120/ — must be
                                                        hand-generated; these are checked into
                                                        git for every ast* dir and are NOT
                                                        auto-created by autoreconf when
                                                        ASTERISK_VER_GROUP is only known at
                                                        ./configure runtime, not at
                                                        aclocal/automake time)
```

### 2. `src/pbx_impl/ast/ast.h`

Added, right after the existing `ASTERISK_CONF_1_19` block:

```c
#ifdef ASTERISK_CONF_1_20
#	include "pbx_impl/ast120/ast120.h"
#endif
```

### 3. `autoconf/asterisk.m4`

Added a `120)` case to **both** existing `case "${ASTERISK_VER_GROUP}" in ...` switch statements (there are two — one for the `--with-asterisk-version` manual-override path, one for the legacy `asterisk/version.h`-based autodetection path, which never actually runs on modern Asterisk since that header is a deliberate `#error` stub):

```
120) AC_DEFINE([ASTERISK_CONF_1_20], [1], [Defined ASTERISK_CONF_1_20]);;
```

### 4. Always build with explicit version

```bash
./configure --with-asterisk-version=20.0 ...
```

This sets `ASTERISK_VERSION_NUMBER=12000` and `ASTERISK_VER_GROUP=120` via the formula already in `configure.ac` (`printf "1%d%02d" $major $minor`), which our patch above now knows how to handle.

## Version bump

Bumped `.version` from `4.3.5` to `4.4` to mark this as a distinct, patched build — not the same thing as upstream `4.3.5`. Source of truth for the version is the `.version` file at the repo root; `configure.ac`'s `AC_INIT` reads it directly (`m4_esyscmd([cat .version | tr -d '\n'])`).

## sccp_manager side

No code patches were required. We only updated:
- `module.xml`: `<version>`, changelog entry, `<location>`, `<updateurl>` — all pointed at our own repo instead of upstream.
- `sccpManagerUpdater.json`: `version`, `changelog`, `location` (tarball URL) — same reasoning.

Version bumped to `15.0.1` (a clean break from upstream's `14.5.0.4` numbering, since this now targets a different/patched driver).
