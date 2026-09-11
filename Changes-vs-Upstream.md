# Changes vs upstream

This fork started from [chan-sccp/chan-sccp](https://github.com/chan-sccp/chan-sccp) 4.3.5 (December 2021) and [chan-sccp/sccp_manager](https://github.com/chan-sccp/sccp_manager) 14.5.0.4 (January 2022). Upstream has been quiet since; this line carries the work needed to run Cisco phones on today's FreePBX. The version numbers moved to 4.4.0 and 17.1.0 because the trees no longer resemble the upstream releases.

## Driver: chan-sccp 4.4.0

### Asterisk and FreePBX support (August 2026)

- Asterisk 20, 21, 22 and 23 adapters. Asterisk 21 removed the `macroexten`/`macrocontext` channel fields; a compatibility header covers that.
- Static audio RTP payload types registered on Asterisk 20 and newer, where the driver used to send audio the far end could not decode.
- The driver declines to load when `chan_skinny.so` is present instead of pretending to run with no CLI or AMI.
- Nameless Register messages rejected; endpoint state change guarded.
- Line-button array handling and voicemail counting hardened (a line bound twice counted its messages twice).
- Session thread resources released on graceful disconnect.
- Caller-id charset conversion in all three `CallInfo` message versions.
- Aliased address output, ACL printing, configuration reload and value ranges fixed.
- `make dist` and the release path work again; CI builds release binaries.

### Two code reviews (September 2026)

The whole tree, about 74,500 lines across both projects, was read by independent reviewers with no shared context, then every finding was re-verified by hand before a fix. The first pass produced 549 distinct findings (7 critical, 104 high, 224 medium, 214 low); the second pass, after the first fixes, another 112 defects and 257 records of dead or disabled code. Fixes landed as one commit per subsystem so that each can be read on its own:

| Area | What was fixed | Commits |
|---|---|---|
| Skinny message handlers | bounds on every parsed field, unknown message ids no longer treated as keep-alives, register and token handlers repaired | `f5da07f4`, `0a9acf99`, `6d7d1ac7` |
| Sessions, sockets, TLS | request tracking and keepalive tolerance, failed TLS handshakes rejected, full receive buffer handled, session teardown ordering, peer address in log lines | `7be64797`, `7cf1f49d`, `c945d3f5`, `c3c9f522`, `884678ce` |
| Reference counting and locking | teardown races on refcounted objects, parking lot lock-order inversions, device shared state, thread-pool data races, no `exit()` on out-of-memory | `0c3192ee`, `63508be0`, `1683cf05`, `a9cf56ec`, `ed3e07f6` |
| Channels, transfer, hangup | transfer and channel lifetime, hangup without device, held-call handling, shared-line seizure notification | `06cc66a5`, `dcbf2313`, `17e3d394`, `72257f87`, `e7158e41`, `efeb2f26` |
| Lines, hints, MWI | four hint notification defects, line removal from the global list made idempotent, MWI and line defects | `a7848af4`, `d1f0c263`, `0bdda778` |
| Devices, buttons, softkeys | buttons and speed dials on older and smaller phones, packed softkey rows with only the keys the phone can use, feature and conference defects, on-phone findings | `5ed1301e`, `8d1d8e71`, `7bef8434`, `7fde842e`, `de777291` |
| Configuration, CLI, AMI | parsing defects, `permithost` that permitted nothing, codec preference removal, `port` before `bindaddr`, line requirements, AMI optional parameters and privilege classes, reload of a new device | `320ea427`, `dfc5d714`, `edb7b1bf`, `7c3f2589`, `6ffe9db4`, `49cbb195` |
| Dialplan functions and utilities | bounded and validated dialplan functions, utility, socket and debug helpers | `8fd7ff84`, `83102578` |
| Asterisk adapter | format handling, reference leaks, video capability copy size, caller TON; the 13, 14 and 15 adapters brought up to the same fixes | `9c9bc9a4`, `28b5ff63`, `eba84ab5` |
| Recording | MixMonitor instead of the removed Monitor application | `814bc1c1` |
| Logging | no warnings at load time and on every call for normal conditions | `bc73716a` |
| Experimental web service | document ownership, teardown and self-tests (off by default in every build) | `ac32ffe2`, `cdd686e2` |
| Build | Asterisk version detected without `--with-asterisk-version` on every release tarball from 13 to 23 | `176855ad` |

### Deliberate non-changes

Dead, disabled and unfinished code is annotated in place with a comment beginning `review 2026-09` and the reason it is off, rather than deleted: much of it is half-built features that a future release may want. A few behaviours were confirmed as long-standing upstream quirks and left alone on purpose, each with a note in the code: the remote hangup tone, the thread-pool auto-sizing, the codec negotiation lead, the privacy of an observing device on BLF, single barge, socket keepalive, `meetme=off` on a device, and the TLS server method.

### Defaults that changed

- `useRedialMenu` is on: the Redial softkey opens the phone's own placed-calls list.
- The device-level `directed_pickup*` options are marked obsolete; the line-level ones are the working ones.

## Module: sccp_manager 17.1.0

### Platform (August and September 2026)

- Runs on FreePBX 17 with PHP 8.2 and still on FreePBX 16 with PHP 7.4.
- Interface reworked to the native FreePBX form style; the click-to-reveal *Customise* toggle that silently froze driver defaults into the database is gone.
- The AMI client made reliable: it reads the JSON the driver actually sends, reconnects after a driver restart, and reports errors instead of fatal-erroring.
- Provisioning downloads, firmware lookup and the model table fixed; expansion modules provisioned correctly.
- Installer and uninstaller hardened: schema migrations keep data, realtime mappings removed on uninstall, timezone settings no longer rewritten on every page load.
- Russian translation completed.

### Security and correctness review

- SQL injection and stored XSS closed across the database layer, the views and the grid formatters; request values validated; file paths confined to the TFTP root.
- Shipped phone credentials removed from the templates and defaults; an empty SSH field stays empty.
- Settings that were saved but never reached the driver now do: `regcontext`, `pickupgroup`, `directed_pickup`, `directed_pickup_context`, the provisioner download switch, an explicit CallManager list in the phone files.
- Direct RTP and call recording exclude each other, and the interface says so.
- Dead code annotated, not deleted, as in the driver.

### Install path

- The release tarball bundles the driver binaries for every supported Asterisk and distro.
- `scripts/install-chan-sccp-driver.sh` installs the driver from the bundle, the latest release or source, excludes `chan_skinny.so`, restarts Asterisk and verifies.
- `scripts/install-sccp-stack.sh` does the whole stack on a box with internet access.
- The module can run the driver installer itself during Install when a sudoers rule allows it; see [Installation](Installation).

## Upstream issues

Of the 87 issues open upstream in September 2026, the ones reproducible on the fork were fixed (double voicemail count, session memory leak, group pickup, transfer consistency, direct RTP with and without hold, speed-dial caller name after transfer, the "Fields are Empty" error when adding an extension). Reports that need phone models not on hand (7940/7960 resume crash, 7942 idle, 7960 with devstate button, 7962 with 7914 hint updates) were reviewed by reading the protocol-version branches but could not be reproduced; they stay open in the fork's issue tracker and are welcome from anyone with the hardware.

---
**See also:** [Release notes](Release-Notes) for the timeline, [Building and development](Building-and-Development) for the code layout the changes live in.
