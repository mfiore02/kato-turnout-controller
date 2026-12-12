# Kato Turnout Controller

An I2C turnout controller for Kato Unitrack turnouts (single-coil, polarity-reversing), driven from
[DCC-EX](https://dcc-ex.com/) (Arduino Mega + EX-MotorShield8874) through the MCP23017 HAL driver.

- 8 turnouts per board: TB67H450FNG H-bridges fed from a 10,000 µF coil reservoir
- Optional control panel I/O: 8 momentary buttons + 8 bicolor LED pairs on a 2x10 IDC header
  (second MCP23017)
- One shared, diode-ORed interrupt line for button events, so the command station doesn't poll
- 5 V I2C bus on 5-pin JST-XH, daisy-chained between boards

Three boards live in this repo:

| Board | Folder | Purpose |
|---|---|---|
| Turnout controller | `controller/` | 8 turnout drivers + optional panel I/O |
| Hub | `hub/` | TCA9548A splitter for layouts needing more than one bus (more than 32 turnouts with panels, or 64 without) |
| Differential I2C adapter | `adapter/` | Small PCA9615 board: JST-XH ↔ RJ45, one at each end of a long Cat5/6 run |

Designed by Mike Fiore.

## Status

**Rev A: design complete and ready to order, not yet built or tested.**

| Item | State |
|---|---|
| Controller schematic | Done, ERC clean |
| Controller PCB | Done, DRC clean |
| Controller fab outputs | Gerbers, drill, JLC BOM and CPL in `controller/fab/` |
| Hub schematic and BOM | Done, ERC clean |
| Hub PCB | Done, DRC clean |
| Hub fab outputs | Gerbers, drill, JLC BOM and CPL in `hub/fab/` |
| Adapter schematic and BOM | Done, ERC clean |
| Adapter PCB | Not started |

### Hub PCB to-do (before fab)

- [x] Move ESD arrays D1–D5 next to the connectors they protect (each between its connector pair,
      traces routed through the ESD pads, short GND via at each GND pin); re-route the centre
- [x] Add a GND pour on F.Cu with stitching vias (only B.Cu has one today)
- [x] Silkscreen: CH0–CH7, UPSTREAM (J1), 5V IN +/− (J11), INT OUT pins (J10), jumper functions,
      board title/attribution and repo QR code
- [x] Delete the leftover auto-placement rule areas
- [x] Fab outputs, JLC BOM/CPL

### Design review changes (done)

Coil-current path fixes, from a design review. The peak pulse current (up to ~3 A for ~25 ms) flows
C8 → VCOIL → driver → coil → sense resistor → GND → C8, not through J1/D1 (R4 limits the input
path to ~120 mA, so D1, an SS34 rated 3 A, has ample margin). Aim for one via per amp:

- [x] Remove the old differential parts (U5, C12, J4, D12, R42–R47) from the board: Update PCB from
      Schematic with "delete footprints with no symbol" ticked, then delete their leftover tracks.
      The differential option moved to the separate adapter board.
- [x] Extend the In2 VCOIL zone down to C8 so its + pin (through-hole) connects directly, replacing
      the single 0.3 mm via and 0.8 mm top trace that every pulse now passes through
- [x] 3 vias from each driver's VM pin to the VCOIL zone; wider output traces to J5–J12
- [x] Sense resistor ground: tied straight to each driver's exposed pad (4 vias into the GND plane),
      which also gives the driver a local sense reference. The pin 7 trace stays 0.2 mm, so the
      current limit is ~2.8 A as built (worst load ~2.2 A).
- [x] Refill zones, DRC, regenerate gerbers/drill and the upload zip

## Controller board

- 100 × 70 mm, 4 layers, 1.6 mm, JLCPCB stackup **JLC04161H-7628**, HASL lead-free
- Layers: top (parts and signals), In1 (solid GND plane), In2 (+5V plane, with a VCOIL bus zone
  under the driver row), bottom (signals)
- All parts on the top side
- Three M3 mounting holes (3.5 mm, unplated) at (4, 4), (96, 4) and (4, 57.5) mm, measured from the
  bottom-left corner. There's no top-right hole (T8's coil-supply vias are there), so support the
  board behind J12 when plugging in T8.
- Bottom silkscreen labels every connector and pin; a QR code on top links to this repo

## Connectors

| Ref | Label | Type | Pinout |
|---|---|---|---|
| J1 | 12V IN | 5.08 mm screw terminal | marked + and − on the bottom silkscreen |
| J2, J3 | I2C | JST-XH 5-pin | 1 GND, 2 BUS_5V, 3 SDA, 4 SCL, 5 INT |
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
| JP1 | BUS 5V LINK | Lets this board supply BUS_5V through D11, for example to power a differential I2C adapter plugged into J2/J3. D11 blocks the bus from back-feeding the board, so several boards can close JP1. Leave it open if the command station or hub already supplies BUS_5V. |
| JP2, JP3, JP6 | SDA, SCL, INT pull-ups | Close on exactly **one** device per bus. Leave open on every board behind the hub; the hub has its own pull-ups. With differential adapters, SDA/SCL (JP2, JP3) need one per *segment*; see below. |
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

## Differential I2C (long runs)

For long runs, use the differential I2C adapter (`adapter/`), one at each end of a straight-through
Cat5/6 cable: board or hub channel → JST → adapter → Cat5/6 → adapter → JST → board.

- **Same board at both ends.** The PCA9615 is a two-way bridge, so there's no input or output side.
- **Power:** each adapter runs from the 5 V on its own JST connector (pin 2), so each end is powered
  locally. At the hub, close JP7 to put 5 V on the channel connectors; at a turnout controller, close
  JP1. The adapter's JP3 can instead send 5 V over the cable (RJ45 pin 4) if one end has none.
- **Termination** (620 Ω bias to 5 V and GND, 120 Ω across each pair, per NXP) is always fitted, since
  an adapter is always at one end of the cable.
- **Pull-ups:** each adapter splits SDA/SCL into separate segments, and every segment needs pull-ups on
  exactly one device. The adapter has its own (JP1/JP2), or close JP2/JP3 on one board in that
  segment. INT is not a differential signal: it passes straight through on RJ45 pin 5, so the whole
  chain keeps one INT pull-up.
- RJ45 pinout: 1/2 DSCL+/−, 3/6 DSDA+/−, 4 cable 5 V (only if JP3 closed), 5 INT, 7/8 GND.
- Use the **PCA9615DPZ**. The older PCA9615DPJ ordering code is obsolete; the DPZ is the same chip and
  package. It isn't stocked at LCSC, so buy it from DigiKey/Mouser and hand-solder it (or consign it to JLC).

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

1. Upload `controller/fab/turnout-controller_gerbers.zip`.
2. Choose 4 layers, 1.6 mm, stackup JLC04161H-7628.
3. For assembly (top side), upload `controller/fab/turnout-controller_BOM_JLC.csv` and
   `controller/fab/turnout-controller_CPL_JLC.csv`.
4. In the placement preview, check each part's pin-1 marker and fix rotations as needed.
5. The JLC BOM/CPL cover the SMD parts only. Through-hole parts (C8, J1–J3, J5–J13) are soldered by hand:
   order them from LCSC with `controller/fab/turnout-controller_BOM_THT.csv`, which also lists the 8 J5–J12 mating plugs.
6. Choose the standard build time; the faster option added about $66 to a 10-board order.

The hub is ordered the same way with the files in `hub/fab/`, except: choose **2 layers**, 1.6 mm (no
stackup to pick), and the through-hole parts are J1–J11 (`hub/fab/turnout-hub_BOM_THT.csv`).

## Bring-up

- Check each turnout's coil resistance before connecting it (about 22 Ω per Kato machine).
- Tune the throw pulse length on a real turnout and record it here.

## Repository layout

| Path | Contents |
|---|---|
| `controller/` | Turnout controller project (KiCad 10): root sheet plus Power, Turnout Drivers, I2C Bus & Expanders, Panel I/O; project symbol library (`turnout.kicad_sym`); full BOM; schematic PDF |
| `controller/fab/` | Fabrication outputs: gerbers and drill, zipped upload, JLC BOM and CPL |
| `hub/` | TCA9548A hub project, BOM and schematic PDF |
| `hub/fab/` | Hub fabrication outputs: gerbers and drill, zipped upload, JLC BOM and CPL, THT BOM |
| `adapter/` | Differential I2C adapter project, BOM, schematic PDF, and the RJ45 STEP model (`3d/`) |
