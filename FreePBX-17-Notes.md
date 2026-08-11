# FreePBX 17 / Asterisk 21 — Notes for Later

Not yet attempted. Documenting what we know before we get there.

## The blocker

[chan-sccp/chan-sccp#618](https://github.com/chan-sccp/chan-sccp/issues/618) — "Build chan_sccp with Freepbx 17/Asterisk 21". Reported Dec 2024, still open, zero replies, no labels, no milestone. `./configure` fails to even locate the Asterisk installation on Asterisk 21, regardless of `--with-asterisk=[path]`.

This is a **different, deeper problem** than the Asterisk 20 issue we already solved (which was just wrong version *detection*, an easy autoconf fix). This one is a genuine build-system failure to locate Asterisk 21 at all — likely a real API/path-layout change in Asterisk 21 that the old `autoconf/asterisk.m4` Asterisk-search logic doesn't understand, not just a version-string mismatch.

## What we'll need to do

1. Reproduce the failure ourselves on a FreePBX 17 test box once available.
2. Dig into `autoconf/asterisk.m4`'s Asterisk-path-search logic (`checking Search Path: /usr /usr/local /opt`) to see what specifically breaks against Asterisk 21's layout.
3. Once `./configure` can find Asterisk 21 and report a version, we'll likely need a **new** `pbx_impl/ast121` (following the same pattern as `ast120` — see [[Patches]]), *and* verify whether Asterisk 21's actual C API changed enough that we can't just symlink to `ast116`'s implementation this time. Asterisk 19→20→21 have historically not broken this driver's API surface much, but this needs verifying, not assuming.
4. Also verify PHP compatibility: FreePBX 17 moves to PHP 8.x, and community reports suggest PHP 8.3 works but PHP 8.4 has had install-breaking bugs — worth checking current status before starting, since this has likely changed since these reports.

## Do not assume

Past assistance patching Asterisk 20 support is not a guarantee the same approach (symlink to `ast116`, bypass autodetect with `--with-asterisk-version`) will work unmodified for Asterisk 21 — the upstream issue suggests something more fundamental is broken this time.
