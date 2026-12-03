# Kato Turnout Controller

An I2C turnout controller for Kato Unitrack turnouts (single-coil, polarity-reversing), driven from
[DCC-EX](https://dcc-ex.com/) (Arduino Mega + EX-MotorShield8874) through the MCP23017 HAL driver.

- 8 turnouts per board: TB67H450FNG H-bridges fed from a 10,000 µF coil reservoir
- Optional control panel I/O: 8 momentary buttons + 8 bicolor LED pairs on a 2x10 IDC header
  (second MCP23017)
- One shared, diode-ORed interrupt line for button events, so the command station doesn't poll
- 5 V I2C bus on 5-pin JST-XH, daisy-chained between boards; optional PCA9615 differential I2C
  on an RJ45 for long runs (not fitted by default)
- `hub/`: TCA9548A hub board for layouts needing more than one bus (more than 32 turnouts with
  panels, or 64 without)

Designed by Mike Fiore.

## Status

**Rev A (2026-12-01): design complete, not yet built or tested.**

| Item | State |
|---|---|
| Controller schematic | Done, ERC clean |
| Controller PCB | Done, DRC clean |
| Fab outputs | Gerbers, drill, JLC BOM and CPL in `fab/` |
| Hub schematic and BOM | Done, ERC clean |
| Hub PCB | Not laid out yet |

## Board

- 100 × 80 mm, 4 layers, 1.6 mm, JLCPCB stackup **JLC04161H-7628**, HASL lead-free
- Layers: top (parts and signals), In1 (solid GND plane), In2 (+5V plane, with a VCOIL bus zone
  under the driver row), bottom (signals)
- All parts on the top side
- Four M3 mounting holes (3.5 mm, unplated) at (4, 4), (96, 4), (4, 67.5) and (96, 67.5) mm,
  measured from the bottom-left corner. They are not a symmetric rectangle; measure from the board.
- Bottom silkscreen labels every connector and pin; a QR code on top links to this repo

## Connectors

| Ref | Label | Type | Pinout |
|---|---|---|---|
| J1 | 12V IN | 5.08 mm screw terminal | marked + and − on the bottom silkscreen |
| J2, J3 | I2C | JST-XH 5-pin | 1 GND, 2 BUS_5V, 3 SDA, 4 SCL, 5 INT |
| J4 | I2C (DIFF) | RJ45, Amphenol 54602-908LF (not fitted) | 1/2 DSCL+/−, 3/6 DSDA+/−, 4 BUS_5V, 5 INT, 7/8 GND. See [Differential I2C](#differential-i2c-option). |
| J5–J12 | T1–T8 | 3.5 mm pluggable terminal | turnout coil pair; plug is DB2EK-3.5-2P-GN-S (LCSC C395828), order separately |
| J13 | PANEL | 2x10 IDC header | 1, 19 +3V3; 2, 20 GND; odd pins 3–17 BTN1–8; even pins 4–18 LED1–8 |

Coil polarity at J5–J12 doesn't matter electrically. If a turnout throws the wrong way, swap its
two wires or swap the turnout's states in DCC-EX.

Panel wiring, per turnout:
- Button: momentary switch from the BTN pin to GND (the MCP23017's internal pull-up is used)
- LEDs: 3V3 → first LED → LED pin → second LED → GND. Pin high lights the GND-side LED, pin low
  lights the 3V3-side LED, and high impedance turns both off. The on-board 330 Ω resistor sets the
  current for both.

## Jumpers

All are solder jumpers, open as shipped.

| Ref | Function | Notes |
|---|---|---|
| JP1 | BUS 5V LINK | Lets this board supply BUS_5V through D11 (for example to power a remote PCA9615). D11 blocks the bus from back-feeding the board, so several boards can close JP1. Leave it open if the command station or hub already supplies BUS_5V. |
| JP2, JP3, JP6 | SDA, SCL, INT pull-ups | Close on exactly **one** device per bus. Leave open on every board behind the hub; the hub has its own pull-ups. With a differential link, SDA/SCL (JP2, JP3) need one per *segment*; see below. |
| JP4, JP5 | Address A1, A2 | Shared by both MCP23017s on the board. Close to set the bit to 1. |
| JP7 | U1 A0 | Open = 0, closed = 1 |
| JP8 | U2 A0 | Open = 1, closed = 0 |

## Addressing

MCP23017 address = 0x20 + A0 + 2·A1 + 4·A2.

With default A0 settings, each board uses an adjacent pair:

| JP5 (A2) | JP4 (A1) | U1 (drivers) | U2 (panel) |
|---|---|---|---|
| open | open | 0x20 | 0x21 |
| open | closed | 0x22 | 0x23 |
| closed | open | 0x24 | 0x25 |
| closed | closed | 0x26 | 0x27 |

That gives 4 full boards (32 turnouts with panels) per bus. A driver-only build can leave out U2,
D5–D9, R12–R27 and J13. JP7 then sets U1's A0 freely, allowing 8 driver-only boards (64 turnouts)
per bus. Use the hub board for more.

## DCC-EX

- One HAL line per MCP23017: `HAL(MCP23017, vpin, 16, addr)`. For U2 (the panel expander), add the
  interrupt pin: `HAL(MCP23017, vpin, 16, addr, intPin)`.
- Turnout *n* uses two U1 outputs: VPIN base + 2(*n* − 1) and the next one up.
- U2 VPINs: BTN1–4 = GPA0–3, LED1–4 = GPA4–7, BTN5–8 = GPB0–3, LED5–8 = GPB4–7.
- INT is active low. Each board diode-ORs its U2 interrupts (D9) onto the shared line, so one Mega
  pin serves every board on the bus.
- Behind the hub, the HAL address becomes `{I2CMux_n, SubBus_n, addr}`. Copy the exact path from the
  startup I2C scan.

## Differential I2C option

For long runs, J4 carries the bus over Cat5/6 cable as differential I2C (PCA9615, U5). It isn't
fitted by default; to use it, fit U5, C12, J4, D12 (ESD) and the termination resistors R42–R47.

- **Direction doesn't matter.** The PCA9615 is a two-way bridge, so J4 works as either the input or
  the output. Link two boards' J4 ports (or a board and a differential hub port) and they behave as
  one bus.
- **Termination:** each pair gets 620 Ω bias to 5 V and to GND plus 120 Ω across it, at both ends of
  the cable, following NXP's application circuit. A board has only one RJ45, so it is always at an
  end: fit the termination whenever J4 is fitted.
- **Pull-ups:** each PCA9615 splits SDA/SCL into separate segments, and every segment needs its own
  pull-ups. Close JP2/JP3 on one device per segment. INT travels as a plain signal on pin 5, so it
  stays one line and needs only one pull-up (JP6) for the whole bus.
- A board can't sit between two long runs, since it has only one RJ45. Use a short JST link between
  two boards with J4 fitted instead.

## Power and wiring rules

- **12 V regulated only.** C8 is rated 16 V. Input is protected by D1 (reverse polarity) and
  D2 (TVS). The 5 V rail comes from an on-board buck (TPS54202); 3.3 V for the panel LEDs comes
  from an LDO.
- **Power every board on a bus together, ideally from one 12 V supply.** An unpowered board on a
  live bus is back-fed through SDA, SCL and INT and can hang the bus.
- The I2C bus is **5 V logic**. It isn't compatible with Qwiic or other 3.3 V I2C.
- **Coil timing:** one Kato coil (~22 Ω) draws about 0.55 A at 12 V. A 25 ms throw drops the
  reservoir to about 10.8 V; a 4-machine double crossover (15 ms) to about 9.4 V. C8 recharges
  through R4 with a ~1 s time constant, so space route throws at least 250 ms apart.
- Each channel's current limit is about 3.0 A (VREF 2.98 V, 0.1 Ω sense resistor), so one channel
  can drive a whole double crossover (~2.2 A).
- R4 limits a stuck-on output to about 100 mA.

## Ordering (JLCPCB)

1. Upload `fab/turnout-controller_gerbers.zip`.
2. Choose 4 layers, 1.6 mm, stackup JLC04161H-7628.
3. For assembly (top side), upload `fab/turnout-controller_BOM_JLC.csv` and
   `fab/turnout-controller_CPL_JLC.csv`.
4. In the placement preview, check each part's pin-1 marker and fix rotations as needed.
5. Decide whether JLC fits the through-hole parts (C8 and the connectors) or you solder them.

Not fitted by default: the differential I2C option (U5, C12, J4, D12, R42–R47).

## Bring-up

- Check each turnout's coil resistance before connecting it (about 22 Ω per Kato machine).
- Tune the throw pulse length on a real turnout and record it here.

## Repository layout

| Path | Contents |
|---|---|
| `turnout-controller.kicad_*`, `*.kicad_sch` | Controller project (KiCad 10): root sheet plus Power, Turnout Drivers, I2C Bus & Expanders, Panel I/O |
| `turnout-controller-schematic.pdf` | Controller schematic, all sheets |
| `turnout.kicad_sym`, `sym-lib-table` | Project symbol library |
| `3d/` | STEP model for the RJ45 (J4) |
| `bom/` | Full BOMs with LCSC numbers, including not-fitted parts and mating plugs |
| `fab/` | Rev A fabrication outputs: gerbers and drill, zipped upload, JLC BOM and CPL |
| `hub/` | TCA9548A hub board: schematic, PDF, empty PCB |
