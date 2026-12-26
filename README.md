# nano-io-shield

An IO breakout shield for Nano-format boards (Arduino Nano, Nano Every and pin-compatible boards):
ground/power/signal rows for every digital and analog pin, I2C, UART and SPI module sockets,
barrel-jack and screw-terminal power input, and a separate servo supply. 68 × 53 mm, two layers.

**Board:** KiCad project in [`hardware/`](hardware/) · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r2, tagged at e07b3d9, not yet ordered. **Do not order r1**: the barrel jack's rear terminal does not fit its
  slot ([#35](https://github.com/feastorg/nano-io-shield/issues/35)). Ordered from JLC as a bare PCB,
  with no JLC assembly, and hand-assembled.
- Known issues: [open issues](https://github.com/feastorg/nano-io-shield/issues).

## Building and using

- **The Nano must sit in sockets:** standard 8.5 mm female headers, not low-profile ones. U1
  (3.3 V regulator), C9, C10, R1 and C11 (the servo rail's 220 µF bulk capacitor, 6.2 mm tall)
  are under it. Solder them before the two 1×15 female sockets for A1. C11 sits under the Nano's USB
  end: check its 6.2 mm against the underside of the Nano in use, since some CH340 clones carry
  a crystal about 4.2 mm tall over that spot. Solder Q1 before J7 and C3, which leave little
  room beside it. Solder D1 and R2, on the other side of C3, before C3 too. D1's cathode band points
  at the "D1" on the board, toward the Nano.
- **VIN, J7 or J33:** the barrel jack or the screw terminal, 7–12 V (7–9 V keeps the Nano's
  regulator cool), one at a time: they are joined ahead of Q1, which protects the board from a
  reversed input on either, but not one supply from the other. J25 ("VIN") and J26 ("GND")
  give access to the protected input. J7 takes a 5.5 × 2.1 mm plug; its centre pin is 2.0 mm,
  so the plug sits slightly loose.
- **Servo supply, J5:** "+" (the pin toward the Nano) and "-" are marked beside it. J5 has no reverse
  protection, so check the polarity before connecting. The rail's 0.8 mm tracks and 2.54 mm
  headers carry about 2-3 A in total across all servo outputs.
- **Swapped supply wires with USB connected:** Q1 is only in the + line. Reversed wires at J5, J7 or
  J33 put the supply's + on the board's ground. If the supply shares a ground with the computer on
  USB, or with a second supply, that shorts it through their ground, and Q1 does not stop it. Fuse
  the supply at its +, and check the polarity with only that supply connected.
- **Servo rail source, J37:** shunt on 1-2 (5V) runs the servos from the Nano's 5 V; on 2-3 (EXT),
  from the servo supply on J5. On 1-2 the servos share the Nano's 5 V: from USB about 500 mA,
  less what the Nano, U1 and the modules draw, which one servo's stall current can exceed. Run
  servos from J5, with the shunt on 2-3.
- **Module VCC, SW2:** slide toward "5V" for 5 V; toward "3V3" for 3.3 V from U1, about 250 mA at
  most, and within what the Nano's 5 V supply can give. SW2 (C&K JS202011JCQN) carries the whole
  module rail in both positions, and its contacts are rated 0.3 A at 6 V DC (C&K JS Series
  datasheet, revised 01/14/26): keep the modules' total on VCC under 0.3 A, at 5 V or 3.3 V. The
  module sockets' data lines stay at the Nano's 5 V logic in both positions.
- **J22 (RST–IO2):** a shunt (JP2) ties UART_IO2 to RESET through R1.
- **J29 (FTDI):** FTDI-adapter order, the adapter's GND on pin 1; its TXD drives the Nano's RX and
  its DTR resets the Nano for uploads. J29 is a female socket, like the adapter's end, so use a
  male-male header or jumper wires. Leave the adapter's VCC unconnected: J29's VCC is the module
  rail SW2 selects. Unplug the Nano's USB while an adapter is on J29.

## Bill of materials

The schematic is the BOM: each part carries its manufacturer and MPN, and J38/J39 (the Nano's
two 1×15 female sockets) and JP1/JP2 (the shunts for J37 and J22) are BOM-only parts, not on the
board. `just bom` writes `build/bom.csv`, one row per value, footprint and MPN; without `just`:

```sh
kicad-cli sch export bom --fields "Reference,Value,Footprint,Manufacturer,MPN,QUANTITY" \
  --labels "Refs,Value,Footprint,Manufacturer,MPN,Qty" --group-by "Value,Footprint,MPN" \
  --ref-range-delimiter "" -o build/bom.csv hardware/nano_shield.kicad_sch
```

## Ordering

The shield is a bare PCB: JLC makes the board and places no part. Every SMD part has
`LCSC` set to `hand` and the through-hole parts have no `LCSC`, so bread-infra's pipeline
treats it as a bare board: the Gerber zip is the board itself, with no panel or rails, and the
order sheet's "PCB assembly" line reads "none, a bare board".

The Docs Pipeline's `make pcb_fab` writes the order files to `hardware/Generated/JLC/`, in each
run's `kibot-site` artifact; a release (bread-infra's
[Releasing a board](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#releasing-a-board))
packs them as `nano-io-shield-r2-jlc.zip`. To order:

1. Read `nano-io-shield_JLC_order.md`: it must start `Ready to order`.
2. Upload `nano-io-shield_JLC_gerbers.zip`, with the delivery format "Single PCB", and set the
   rest of the form from the order sheet. Leave PCB Assembly off.
3. Buy the parts from `nano-io-shield_hand_assembly.csv`. It lists every part, the ones on the
   board and J38, J39 (the Nano's sockets) and JP1, JP2 (the shunts for J37 and J22), which are
   only in the schematic.

## Before ordering

The pre-fab checklist is in bread-infra's
[jlc-ordering.md](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#pre-fab-checklist).

- [x] Pre-fab checklist passed on commit e07b3d9, 2026-12-26, tagged `r2`

1. Build and order sheet: main's Docs Pipeline run
   [51983049290](https://github.com/feastorg/nano-io-shield/actions/runs/51983049290) is green, and its
   order sheet starts `Ready to order`: a bare board, with 59 parts by hand.
2. BOM: every line of the hand-assembly list has an MPN.
3. DRC and ERC: 0 errors, 0 unconnected, 0 parity. DRC's 19 warnings are 11 lib_footprint_mismatch
   and 8 silk_edge_clearance.
4. Case and outline: does not apply. A Grain has no case format.
5. Footprints: J7 matches Same Sky's PJ-002AH drawing (rev 1.09, page 2) in slot sizes, positions,
   orientation and pin numbers, on the board and in the order's drill file. Its terminals are at most
   3.10 mm (1) and 2.60 mm (2 and 3) wide, in slots of 3.50 and 3.00 mm. The drawing does not label
   slot 2's length. The other through-hole parts fit their holes by their makers' drawings.
6. Silkscreen: D1's cathode bar is at its +VIN pad, and D1, R2 and Q1 are legible.
7. Open issues: only #35, fixed by this revision.
8. Renders: signed off on 2026-12-26 from the same board files, before the commit in the source stamp
   changed: [board top](https://feastorg.github.io/nano-io-shield/renders/board_top.png),
   [board bottom](https://feastorg.github.io/nano-io-shield/renders/board_bottom.png).

r2 changes two things on r1's board:

- J7 pad 1 has a 1.0 x 3.5 mm slot in a 3.5 x 4.3 mm pad, as Same Sky's PJ-002AH drawing asks (rev 1.09,
  page 2), instead of the 3.0 mm slot of KiCad's stock footprint. Keep the edit when updating footprints.
- Q1's gate goes to ground through R2 (10k), with D1 (BZT52C15, a 15 V zener) from gate to source
  ([#29](https://github.com/feastorg/nano-io-shield/issues/29)). r1 tied the gate straight to ground, so the
  whole input voltage was on it, and the AO3407A allows 20 V. D1 holds it under 17 V. It protects Q1's gate
  only: the Nano still gets whatever is on VIN, so the input stays 7–12 V. Calculated and simulated, not
  tried on a board.

The record of r1, kept for reference. Its footprint check missed J7:

- Pre-fab checklist passed on commit edd43d8, 2026-12-23, tagged `r1`. PR #28's pre-order fixes
  (J5 and J33 turned to face off the board, the copper and silk cleanup, the D8/CS3 net name and
  J22's shunt) supersede the board files checked at 136957c.
- Check 1 passed on commit edd43d8, 2026-12-17: main's Docs Pipeline run 50216029244 is green,
  and its order sheet starts `Ready to order`, stamped `github.com/feastorg/nano-io-shield r1
  edd43d8`: a bare board, the Gerber zip the board alone, ordered as "Single PCB", 57 parts by
  hand.
- Check 6 (silkscreen) passed on the board files as merged by PR #28: the J5 and J33 "+"/"-"
  legends and the connector references.
- Check 8 passed on 2026-12-23: I signed off the renders of main's build at edd43d8 on the
  board's site, [board top](https://feastorg.github.io/nano-io-shield/renders/board_top.png)
  and [board bottom](https://feastorg.github.io/nano-io-shield/renders/board_bottom.png).
- On the board files as merged by PR #19, 2026-12-15: checks 2, 3 and 5 to 7 (BOM, DRC and
  ERC, footprints, silkscreen, open issues) passed; check 4 (case and outline) does not apply,
  since a Grain has no case format.

Superseded by PR #28, kept for the record:

- Check 6 (silkscreen) passed again on the board files as merged by PR #21, 2026-12-15, which
  renamed the centre legend and printed the VIN rating once.
- Check 1 passed on commit 136957c, 2026-12-15: main's Docs Pipeline run 49564249992 (bread-infra
  v1.21.2) is green, and its order sheet starts `Ready to order`, stamped
  `github.com/feastorg/nano-io-shield r1 136957c`, with the Gerber zip the board alone, ordered
  as "Single PCB".
- Check 8 passed on 2026-12-15: the owner signed off the renders of main's build at 136957c on
  the board's site, [board top](https://feastorg.github.io/nano-io-shield/renders/board_top.png)
  and [board bottom](https://feastorg.github.io/nano-io-shield/renders/board_bottom.png).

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
