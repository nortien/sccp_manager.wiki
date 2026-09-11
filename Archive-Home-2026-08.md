> **Archived page.** It describes an earlier state of this fork or an upstream procedure that the current documentation replaces; start from [Home](Home). Kept for reference, not maintained.

# SCCP Manager — Wiki

![Demo](images/Demo_1s5.gif)

Private fork of [chan-sccp/sccp_manager](https://github.com/chan-sccp/sccp_manager) + [chan-sccp/chan-sccp](https://github.com/chan-sccp/chan-sccp), patched to work on **Asterisk 20 / FreePBX 16 and Asterisk 23 / FreePBX 17**, both from the same `work` branch in both repos.

## Pages

- [[Building and Installation Guide]] — full step-by-step build & install walkthrough (both repos)
- [[Usage]] — first-time GUI setup and getting a physical phone registered
- [[Patches]] — exactly what we changed in chan-sccp and why (Asterisk 20 detection fix, Asterisk 23 build + API-gap fix)
- [[Troubleshooting]] — every issue we hit during setup and how we fixed it
- [FreePBX 17 / Asterisk 23 Notes](FreePBX-17-Notes) — the Asterisk 23 driver patches, the PHP 8.2 compatibility fix list, and the later GUI/UX rewrite bug findings

## Current state (as of this writing)

| Component | Version | Repo | Branch |
|---|---|---|---|
| chan-sccp (driver) | 4.4 | [nortien/chan-sccp](https://github.com/nortien/chan-sccp) | `work` |
| sccp_manager (GUI) | 15.1.1 | [nortien/sccp_manager](https://github.com/nortien/sccp_manager) | `work` (UI rewrite in progress on [`ui-rewrite`](https://github.com/nortien/sccp_manager/pull/1)) |

Tested on: FreePBX 16 / Asterisk 20.17.0 (CentOS/Sangoma sng7), and FreePBX 17 / Asterisk 23.4.1 / PHP 8.2.33 (Debian 12 / Sangoma sng12).
