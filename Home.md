# SCCP Manager — Wiki

![Demo](images/Demo_1s5.gif)

Private fork of [chan-sccp/sccp_manager](https://github.com/chan-sccp/sccp_manager) + [chan-sccp/chan-sccp](https://github.com/chan-sccp/chan-sccp), patched to work on **Asterisk 20 / FreePBX 16**. FreePBX 17 / Asterisk 21 support is planned but not yet done.

## Pages

- [[Building and Installation Guide]] — full step-by-step build & install walkthrough (both repos)
- [[Usage]] — first-time GUI setup and getting a physical phone registered
- [[Patches]] — exactly what we changed in chan-sccp and why
- [[Troubleshooting]] — every issue we hit during setup and how we fixed it
- [[FreePBX-17-Notes]] — what's known about the FreePBX 17 / Asterisk 21 blocker, for when we tackle it

## Current state (as of this writing)

| Component | Version | Repo | Branch |
|---|---|---|---|
| chan-sccp (driver) | 4.4 | [nortien/chan-sccp](https://github.com/nortien/chan-sccp) | `work` |
| sccp_manager (GUI) | 15.0.1 | [nortien/sccp_manager](https://github.com/nortien/sccp_manager) | `work` |

Tested on: FreePBX 16, Asterisk 20.17.0, CentOS/Sangoma sng7 distro.
