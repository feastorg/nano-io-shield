# nano-io-shield

An IO breakout shield for Nano-format boards (Arduino Nano, Nano Every and pin-compatible boards):
ground/power/signal rows for every digital and analog pin, I2C, UART and SPI module sockets,
barrel-jack and screw-terminal power input, and a separate servo supply. 68 × 53 mm, two layers.

**Board:** KiCad project in [`hardware/`](hardware/) · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r1, not yet ordered. Ordered from JLC as a bare PCB, with no JLC assembly, and
  hand-assembled.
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
  give access to the protected input. J7 takes a 5.5 × 2.1 mm plug; its centre pin is 2.0 mm,
  so the plug sits slightly loose.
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

The schematic is the BOM: each part carries its manufacturer and MPN, and J38/J39 (the Nano's
two 1×15 female sockets) and JP1 (J37's shunt) are BOM-only parts, not on the board. `just bom`
writes `build/bom.csv`, one row per value, footprint and MPN; without `just`:

```sh
kicad-cli sch export bom --fields "Reference,Value,Footprint,Manufacturer,MPN,QUANTITY" \
  --labels "Refs,Value,Footprint,Manufacturer,MPN,Qty" --group-by "Value,Footprint,MPN" \
  --ref-range-delimiter "" -o build/bom.csv hardware/nano_shield.kicad_sch
```

## Ordering

The shield is a bare PCB: JLC makes the board and places no part. Every SMD part has
`LCSC` set to `hand` and the through-hole parts have no `LCSC`, so the JLC BOM and CPL are
empty and the order sheet's "PCB assembly" line reads "none, a bare board".

The Docs Pipeline's `make pcb_fab` writes the order files to `hardware/Generated/JLC/`, in each
run's `kibot-site` artifact; a release (bread-infra's
[Releasing a board](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#releasing-a-board))
packs them as `nano-io-shield-r1-jlc.zip`. To order:

1. Read `nano-io-shield_JLC_order.md`: it must start `Ready to order`.
2. Upload `nano-io-shield_JLC_gerbers.zip` and set the form from the order sheet. Leave PCB
   Assembly off: the sheet's BOM, CPL and "BOM and CPL" lines and its by-hand steps 2 to 5 are
   for assembled boards, and do not apply here.
3. The Gerbers are a 1 x 1 panel with 5 mm rails on the two long edges, joined by mouse bites:
   snap the rails off and sand the stubs before assembly.
4. Buy the parts from `nano-io-shield_hand_assembly.csv`, plus J38, J39 (the Nano's sockets)
   and JP1 (J37's shunt), which are not on the board and so only in `just bom`'s list.

## Before ordering

The pre-fab checklist is in bread-infra's
[jlc-ordering.md](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#pre-fab-checklist).

- [ ] Pre-fab checklist passed on commit <sha>, <YYYY-MM-DD>
- On the board files as merged by PR #19, 2026-12-15: checks 2, 3 and 5 to 7 (BOM, DRC and
  ERC, footprints, silkscreen, open issues) passed; check 4 (case and outline) does not apply,
  since a Grain has no case format.
- Check 6 (silkscreen) passed again on the board files as merged by PR #21, 2026-12-15, which
  renamed the centre legend and printed the VIN rating once.
- Check 1 passed on commit 254f4d7, 2026-12-15: main's Docs Pipeline run 49483853853 is green,
  and its order sheet starts `Ready to order`, stamped `github.com/feastorg/nano-io-shield r1
  254f4d7`.
- Check 8 waits for the owner's sign-off on the renders on the board's site:
  [board top](https://feastorg.github.io/nano-io-shield/renders/board_top.png),
  [board bottom](https://feastorg.github.io/nano-io-shield/renders/board_bottom.png),
  [panel top](https://feastorg.github.io/nano-io-shield/kibot/nano-io-shield_JLC_panel_top.png)
  and [panel bottom](https://feastorg.github.io/nano-io-shield/kibot/nano-io-shield_JLC_panel_bottom.png).
  Once it is signed off, the line above takes commit 254f4d7 and the date.

## Development

`just check` runs ERC and DRC (with schematic parity) on the board and fails on any error.
On every pull request the Docs Pipeline runs bread-infra's manifest and board validators, KiBot's
ERC, DRC and fabrication outputs, and the `ok` gate over them.

A1 uses the fleet's Nano footprint from KiCad-Master-Lib: point `${KICAD_MASTER_LIB}` at a
[feastorg/KiCad-Master-Lib](https://github.com/feastorg/KiCad-Master-Lib) checkout, or ERC and DRC
each show one library warning.

## References

- [DFRobot Nano IO Shield (DFR0012)](https://wiki.dfrobot.com/Arduino_Nano_IO_Shield__SKU__DFR0012_)
- [DFRobot Nano Expansion V1.1 schematic](https://raw.githubusercontent.com/Arduinolibrary/DFRobot_Nano_shield/master/Nano%20Expansion%20V1.1.pdf)

## License

Hardware under CERN-OHL-S-2.0, software under GPL-3.0-or-later: see [LICENSING.md](LICENSING.md).
