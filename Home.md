# SCCP Manager and chan-sccp

Cisco desk phones on FreePBX, speaking their native protocol, with no CallManager anywhere.

![Demo](images/Demo_1s5.gif)

## What this is

| Part | What it does | Release |
|---|---|---|
| **chan-sccp** | Asterisk channel driver for SCCP ("Skinny"), the protocol Cisco 79xx/89xx/69xx phones speak to a CallManager. It makes them speak to Asterisk instead. | 4.4.0 · [repo](https://github.com/nortien/chan-sccp) |
| **SCCP Manager** | FreePBX module. Phones, lines, buttons, softkeys, models and the phone configuration files, all from the FreePBX GUI. Its release tarball carries the driver binaries. | 17.1.0 · [repo](https://github.com/nortien/sccp_manager) |

Works on FreePBX 16 (Asterisk 18 or 20, Sangoma sng7) and FreePBX 17 (Asterisk 18 to 23, Sangoma sng12). [How it works](How-It-Works) explains the moving parts in five minutes.

## Where do I go?

| I want to... | Read |
|---|---|
| install it for the first time | [Installation](Installation) |
| get my first phone ringing | [Getting started](Getting-Started) |
| understand DHCP, TFTP, firmware and the `SEP<MAC>.cnf.xml` files | [Phone provisioning](Phone-Provisioning) |
| know what a page, tab or setting in the GUI does | [GUI guide](GUI-Guide) |
| set up BLF, shared lines, speed dials, softkeys, pickup, conferencing | [Features](Features), then the [Configuration reference](Configuration-Reference) |
| check whether my phone model is supported | [Supported phones](Supported-Phones) |
| update the module or the driver | [Updating](Updating) |
| fix a phone that will not register, no audio, a dead button | [Troubleshooting](Troubleshooting) |
| get a quick answer | [FAQ](FAQ) |
| lock it down before production | [Security notes](Security-Notes) |
| see what this fork changed and why | [Changes vs upstream](Changes-vs-Upstream) |
| build from source or work on the code | [Building and development](Building-and-Development) |
| see what came out when | [Release notes](Release-Notes) |
| understand a word on these pages (SCCP, BLF, softkey set, TFTP, sng12...) | [Glossary](Glossary) |

## Reading order for a new install

If Cisco phones are new to you, skim the [Glossary](Glossary) first; every other page assumes its words.

1. [How it works](How-It-Works): the parts, the ports, the files.
2. [Installation](Installation): about twenty minutes on a fresh FreePBX.
3. [Getting started](Getting-Started): server settings, one extension, one phone, first call.
4. [Phone provisioning](Phone-Provisioning): when a phone does not come up, the answer is usually here.
5. [Security notes](Security-Notes) before you let real users at it.

## How the wiki is organised

The sidebar groups pages by situation: *Start here* in reading order, *Every day* for running the system, *When something is wrong*, the *Driver reference* (option-by-option pages inherited from the upstream project, still accurate for this driver), and *The project* for changes, building and releases. Pages whose names start with `Archive-` describe earlier states of the fork or procedures the current pages replace; they are listed on the [Archive](Archive) page and are not maintained.

Credits: the driver and the module are the work of the [chan-sccp](https://github.com/chan-sccp) project and its contributors. This fork adds the FreePBX 16/17 work and the 2026 reviews. Both are GPL.
