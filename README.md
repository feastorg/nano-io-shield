# nano-io-shield

An IO breakout shield for Nano-format boards (Arduino Nano, Nano Every and pin-compatible boards):
ground/power/signal rows for every digital and analog pin, I2C, UART and SPI module sockets,
barrel-jack and screw-terminal power input, and a separate servo supply. 68 × 53 mm, two layers.

**Board:** KiCad project in [`hardware/`](hardware/) · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r1, not yet ordered. Built as a bare PCB and hand-assembled.
- Known issues: [open issues](https://github.com/feastorg/nano-io-shield/issues).

## Before ordering

The pre-fab checklist and how to order from JLC are in bread-infra's
[jlc-ordering.md](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#pre-fab-checklist).

- [ ] Pre-fab checklist passed on commit <sha>, <YYYY-MM-DD>

## Development

`just check` runs ERC and DRC (with schematic parity) on the board and fails on any error.

## References

- [DFRobot Nano IO Shield (DFR0012)](https://wiki.dfrobot.com/Arduino_Nano_IO_Shield__SKU__DFR0012_)
- [DFRobot Nano Expansion V1.1 schematic](https://raw.githubusercontent.com/Arduinolibrary/DFRobot_Nano_shield/master/Nano%20Expansion%20V1.1.pdf)

## License

Hardware under CERN-OHL-S-2.0, software under GPL-3.0-or-later: see [LICENSING.md](LICENSING.md).
