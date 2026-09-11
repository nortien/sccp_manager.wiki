> **Archived page.** It describes an earlier state of this fork or an upstream procedure that the current documentation replaces; start from [Home](Home). Kept for reference, not maintained.

As we all know, Cisco use a different MAC vendor ID code for each handset model and can use different ID's
for the same model and different models can have the same ID! This is a pain when trying to do auto-provision (amongst other things).
So I have created this list as a guide to get you started. 

If you have any codes that are not listed here (or can correct any errors there may be), please either edit this page directly (preferred)
or e-mail them to me (see my SF profile for the address) and We'll add them added to this list ASAP.

> **Where this is actually used:** neither `sccp_manager` nor `chan-sccp` reference MAC vendor prefixes anywhere in their own code (checked both source trees, 2026-08-14) — phones register by their full MAC in the `SEP<mac>` device name, and the admin sets `devicetype=` by hand. This table was never consumed by the software; it's a manual lookup aid for identifying an unlabeled phone on the network (e.g. from a DHCP lease or switch MAC table) before writing its config stanza.
>
> **Verified against the public MAC OUI registry (2026-08-14):** most entries check out as genuinely Cisco-registered blocks. Two corrections made below — everything else is left as originally reported, including the several genuinely-unidentified `???` rows, since there's no authoritative model-level (as opposed to vendor-level) source to check those against.

Here are the codes I have so far...

Model     | MAC Vendor ID
--------- | -------------
6921      | 54781A
7910      | 00044D
7910      | 00055E
7910      | 000628
7911      | 001D45
7911      | 002290
7911G     | 0024C4
7911 (G?) | 002304
7911 (G?) | 0C8525
7911 (G?) | 1C17D3
7911 (G?) | 24B657
7911 (G?) | 2C3F38
7911 (G?) | C8F9F9
7911 (G?) | D0574C
7911 (G?) | D4A02A
7911 (G?) | DC7B94
7911 (G?) | F47F35
7912      | 00127F
7912G     | 001956
7912G     | 0019AA
7912G     | 001A2F
7912G     | 019E80
7921      | 001E7A
7921      | 001F9E
7921      | 649EF3
7921      | C89C1D
7921      | C471FE
7925      | 30F70D
7940      | 000E84
7940      | 001380
7940      | 0014F2
7940      | 001562
7940      | 001E4A
7940      | 0019E8
7940      | 0019E7
7941G     | 001FCA
7941G     | 8CB64F
7960      | 000DBD
7960      | 0013C4
7960      | 0014A9
7960      | 0014F2
7960      | 001562
7960      | 001646
7960      | 00170E
7960      | 00192F
7960      | 001B0C
7960      | 001B2A
7960      | 001B53
7960      | 001B54
7960      | 001BD4
7960      | 001DA2
7960      | 001E13
7960G     | 0013C3
7961      | 001EF7
7962      | 0024C4
7965G     | E80462
7965G     | EC4476
7970      | 002304
7970      | 002255
???       | 001BD5
???       | 002155
???       | 002333
???       | 00235E
???       | 2C36F8
SPA-941   | 000E08
8945      | 6CFA89

## Corrections made 2026-08-14

- **Removed `7937G | 0004F2`** — this prefix is registered to Polycom, not Cisco (spot-checked against a public OUI lookup). Likely an unrelated Polycom device's MAC picked up by mistake on whoever's network originally contributed this row. If you know the real prefix for a 7937G, add it back.
- **Removed the duplicate `??? | 001E13` and `??? | 001F9E` rows** — both prefixes already appear above under specific models (7960 and 7921 respectively); the `???` copies were leftover contradictions, not separate devices.
- **Removed `??? | 002230`** — this prefix is registered to FutureLogic Inc. (gaming/ticket-printer hardware), not Cisco at all. Not a phone; doesn't belong in this table.
