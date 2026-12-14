# nano-io-shield

An IO breakout shield for Nano-format boards (Arduino Nano, Nano Every and pin-compatible boards):
ground/power/signal rows for every digital and analog pin, I2C, UART and SPI module sockets,
barrel-jack and screw-terminal power input, and a separate servo supply. 68 × 53 mm, two layers.

**Board:** KiCad project in [`hardware/`](hardware/) · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r1, not yet ordered. Built as a bare PCB and hand-assembled.
- Known issues: [open issues](https://github.com/feastorg/nano-io-shield/issues).

## Building and using

- **The Nano must sit in sockets:** standard 8.5 mm female headers, not low-profile ones. U1
  (3.3 V regulator), C9, C10, R1 and C11 (the servo rail's 220 µF bulk capacitor, 6.2 mm tall)
  are under it. Solder them before the two 1×15 female sockets for A1. C11 sits under the Nano's USB
  end: check its 6.2 mm against the underside of the Nano in use, since some CH340 clones carry
  a crystal about 4.2 mm tall over that spot. Solder Q1 before J7 and C3, which leave little
  room beside it.
- **VIN, J7 or J33:** the barrel jack or the screw terminal, 7–12 V (7–9 V keeps the Nano's
  regulator cool), one at a time: they are joined ahead of Q1, which protects the board from a
  reversed input on either, but not one supply from the other. J25 ("VIN") and J26 ("GND")
  give access to the protected input.
- **Servo supply, J5:** "+" (the pin toward J37) and "-" are marked beside it. J5 has no reverse
  protection, so check the polarity before connecting. The rail's 0.8 mm tracks and 2.54 mm
  headers carry about 2-3 A in total across all servo outputs.
- **Servo rail source, J37:** shunt on 1-2 (5V) runs the servos from the Nano's 5 V; on 2-3 (EXT),
  from the servo supply on J5.
- **Module VCC, SW2:** slide toward "5V" for 5 V; toward "3V3" for 3.3 V from U1, about 250 mA at
  most, and within what the Nano's 5 V supply can give. The module sockets' data lines stay at the
  Nano's 5 V logic in both positions.
- **J29 (FTDI):** FTDI-adapter order, the adapter's GND on pin 1; its TXD drives the Nano's RX and
  its DTR resets the Nano for uploads. J29 is a female socket, like the adapter's end, so use a
  male-male header or jumper wires. Leave the adapter's VCC unconnected: J29's VCC is the module
  rail SW2 selects. Unplug the Nano's USB while an adapter is on J29.

## Bill of materials

The schematic is the BOM: each part carries its MPN, and J38/J39 (the Nano's two 1×15 female
sockets) and JP1 (J37's shunt) are BOM-only parts, not on the board. `just bom` writes
`build/bom.csv`, one row per value, footprint and MPN; without `just`:

```sh
kicad-cli sch export bom --fields "Reference,Value,Footprint,MPN,QUANTITY" \
  --labels "Refs,Value,Footprint,MPN,Qty" --group-by "Value,Footprint,MPN" \
  --ref-range-delimiter "" -o build/bom.csv hardware/nano_shield.kicad_sch
```

Still to choose (MPN empty in the schematic):

- the male pin headers: 1×02, 1×03, 1×04 and 1×05, 2.54 mm, vertical, through-hole;
- J7: a DC barrel jack matching `Connector_BarrelJack:BarrelJack_Horizontal`;
- JP1: a 2.54 mm shunt rated at least 3 A, since it carries the whole servo current.

## Before ordering

The pre-fab checklist and how to order from JLC are in bread-infra's
[jlc-ordering.md](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#pre-fab-checklist).

- [ ] Pre-fab checklist passed on commit <sha>, <YYYY-MM-DD>

## Development

`just check` runs ERC and DRC (with schematic parity) on the board and fails on any error.

A1 uses the fleet's Nano footprint from KiCad-Master-Lib: point `${KICAD_MASTER_LIB}` at a
[feastorg/KiCad-Master-Lib](https://github.com/feastorg/KiCad-Master-Lib) checkout, or ERC and DRC
each show one library warning.

## References

- [DFRobot Nano IO Shield (DFR0012)](https://wiki.dfrobot.com/Arduino_Nano_IO_Shield__SKU__DFR0012_)
- [DFRobot Nano Expansion V1.1 schematic](https://raw.githubusercontent.com/Arduinolibrary/DFRobot_Nano_shield/master/Nano%20Expansion%20V1.1.pdf)

## License

Hardware under CERN-OHL-S-2.0, software under GPL-3.0-or-later: see [LICENSING.md](LICENSING.md).
