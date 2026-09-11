# Features

What running Cisco phones on SCCP gives you that SIP firmware does not, and what the driver supports. Each link goes to the detailed reference page.

| Feature | Notes |
|---|---|
| [Shared lines](Shared-Lines) | One extension on several phones with shared line appearance: every phone sees the line state, can pick up a held call, and joins with Barge. |
| [Busy lamp field](Busy-Lamp-Field) | Speed dials with hints show the state of the watched extension; with [dynamic speed dials](Dynamic-Speeddials) also who is talking to whom. |
| [Softkey sets](Softkeys) | Per-state softkey layouts, assigned per device from the GUI (System Parameters → SCCP Device Keyset). |
| [Feature buttons](Button-Configuration) | DND, call forward, privacy, park, monitor and custom device states as buttons with a state light. |
| [Transfer](Transfer) | Blind and attended transfer from the softkeys; transfer on hangup optional. |
| [Pickup and group pickup](Pickup-and-Gpickup) | Directed pickup, named call and pickup groups. |
| [Conferencing](Conferencing) | Phone-driven conferences with participant list, from the Conf softkey. |
| [Call parking](Visual-Parking-Lot) | Park and a visual parking lot button. |
| [Hotline and PLAR](Hotline) | Auto-dial on off-hook; also used for bringing up unconfigured phones. |
| [Enbloc dialing](Digit-timeout---Enbloc-Dialing) | Dial plan templates so the phone knows when a number is complete; simulated enbloc for older phones. |
| [Redial menu](Redial-Menu) | The Redial key opens the phone's placed-calls list (default since 4.4.0). |
| [Direct RTP](DirectRTP) | Media straight between phones when both sides allow it; excludes call recording. |
| [Early RTP](Early-RTP---Inband-Ringing---Progress) | In-band ringing and progress tones. |
| [NAT](NAT) | Phones behind NAT without STUN or ICE. |
| [Ringers and auto-answer](Ringer-RingType-Alert_Info-Auto_Answer) | Ring type per call from the dialplan, auto-answer with `aa1w`/`aa2w`. |
| [Call quality statistics](Call-Quality-Statistics) | Jitter, loss and MOS reported after each call. |
| [G.722](G722-Codec) | Wideband audio on phones that support it. |
| [Multiple languages and code pages](MultiLanguage---Codepage) | Locales and non-Latin caller names on the display. |
| [Dialplan functions](Dialplan-Functions) | Read and set device, line and channel properties from the dialplan. |
| [CLI](CLI-Functions) and AMI | Show, reset, restart and debug from the console or over the manager interface. |
| [Multicast paging](Multicast-Paging), [push XML](Push-CiscoIPPhoneExecute-Commands-to-Phone) | Paging and phone screen control through Cisco's XML services. |
| [Video](Video) | Experimental, between phones with a shared codec. |
| SIP Cisco phones | The module also provisions Cisco phones running SIP firmware, registered through PJSIP. |

Everything in the GUI is generated into `sccp.conf` and the phone files; there is nothing the module does that you could not do in the files by hand. See the [Configuration reference](Configuration-Reference).

---
**Next:** the [GUI guide](GUI-Guide) shows where each feature is switched on; the [Configuration reference](Configuration-Reference) has the options behind it.
