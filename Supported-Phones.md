# Supported phones

The driver knows the models below and provisions them through `SEP<MAC>.cnf.xml`. Support means the driver has the model's button layout and protocol quirks; it does not mean every model was tried against this fork. The 2026 reviews and the on-phone tests used the 7975; other models were checked by reading the protocol-version branches, and reports from real hardware are welcome as issues.

## Desk phones

| Series | Models |
|---|---|
| 7900 legacy | 7902, 7905, 7906, 7910, 7911, 7912 |
| 7900 classic | 7940, 7941, 7941 GE, 7942, 7945, 7960, 7961, 7961 GE, 7962, 7965, 7970, 7971, 7975, 7985 |
| 7900 other | 7931, 7935 and 7936 and 7937 conference stations |
| 6900 | 6901, 6911, 6921, 6941, 6945, 6961 |
| 8900 | 8941, 8945, 8961 |
| Wireless | 7920, 7921, 7925, 7926; see [Wireless phones](Wireless-IP-Phones-7921-7925-7926) |
| Small business (SPA, SCCP firmware) | SPA 302D, 303G, 501G, 502G, 504G, 508G, 509G, 512G, 514G, 521S, 524SG, 525G, 525G2 |
| Software | Cisco IP Communicator |
| Analog adapters | ATA 186, ATA 188 |
| Historic | Selsius 12, 12SP, 12SP+, 30SP+, 30 VIP |

## Expansion modules

7914, 7915 (12 and 24 buttons), 7916 (12 and 24 buttons), SPA500DS and SPA932DS (32 buttons). Enable the add-on on the phone's device page; see [7916 sidecar configuration](7916-Sidecar-configuration).

## Firmware

Phones must run SCCP firmware, not SIP. The module's model table (System Parameters → SCCP Model information) carries a known-good load name per model, and *Update Files from Provisioner* downloads it. The [Phone provisioning](Phone-Provisioning) page explains loads, the `XMLDefault.cnf.xml` file and how to convert a SIP phone.

Cisco's newer 7800 and 8800 series phones do not speak SCCP to third-party servers and are outside this project.

---
**Next:** [Phone provisioning](Phone-Provisioning) for firmware and files; [Troubleshooting](Troubleshooting) if a listed model misbehaves.
