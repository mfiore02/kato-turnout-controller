# Hub

Splits one 5 V I2C bus from the command station into 8 independent channels with a TCA9548A, for
layouts that need more than one bus. Each channel carries up to 4 full turnout controllers or 8
driver-only ones.

**Status: Rev A ready to order, not yet built or tested.** Schematic ERC clean, PCB DRC clean.

## Board

- 84 × 45 mm, 2 layers, 1.6 mm, HASL lead-free
- GND pour on both layers, stitched with vias
- All parts on the top side
- Four M3 mounting holes (3.5 mm, unplated), 4 mm in from each corner
- ESD protection (SRV05-4) at every connector
- Top silkscreen labels the channels and connectors and carries a QR code to this repo; the bottom
  labels the pins and lists what each jumper does

## Connectors

All JST-XH connectors use the standard pinout: 1 GND, 2 5V, 3 SDA, 4 SCL, 5 INT.

| Ref | Label | Type | Notes |
|---|---|---|---|
| J1 | UPSTREAM | JST-XH 5-pin | To the command station. Pin 5 is INT_COM, the joined interrupt line. |
| J2–J9 | CH0–CH7 | JST-XH 5-pin | One per channel. Pin 2 carries 5 V only when JP7 is closed. |
| J10 | INT OUT | 1x10 2.54 mm header | 1 GND, 2–9 INT0–INT7, 10 GND |
| J11 | 5V IN | 5.08 mm screw terminal | Alternative 5 V supply, marked + and − on the bottom |

## Jumpers

| Ref | Function | As shipped | Notes |
|---|---|---|---|
| JP1 | UP 5V LINK | bridged | Powers the hub from J1 pin 2. Cut it if J11 has its own supply. |
| JP2, JP3 | SDA, SCL pull-ups | open | 4.7 kΩ pull-ups on the upstream bus (J1). Close them only if nothing else on that bus has pull-ups. |
| JP4–JP6 | MUX A0–A2 | open | TCA9548A address = 0x70 + A0 + 2·A1 + 4·A2. Close to set the bit to 1. |
| JP7 | 5V OUT | open | Feeds 5 V to pin 2 of every channel connector, for example to power differential adapters. |
| JP8–JP15 | INT0–INT7 JOIN | bridged | Joins each channel's INT onto INT_COM (J1 pin 5). Cut a channel's jumper to bring that channel's INT out on J10 to its own Mega pin. Any mix is fine. |

Each channel has its own SDA/SCL (4.7 kΩ) and INT (10 kΩ) pull-ups on the hub, so leave JP2, JP3 and
JP6 open on every turnout controller behind it.

## DCC-EX

- Behind the hub, each MCP23017's HAL address becomes `{I2CMux_n, SubBus_n, addr}`:
  `HAL(MCP23017, vpin, 16, {I2CMux_n, SubBus_n, addr}, intPin)`. Copy the exact path from the
  startup I2C scan.
- `intPin` is whichever Mega pin that chip's INT reaches: the INT_COM pin for joined channels, or
  the channel's own pin if its JOIN jumper is cut.

## Ordering (JLCPCB)

1. Upload `fab/turnout-hub_gerbers.zip`.
2. Choose 2 layers, 1.6 mm.
3. For assembly (top side), upload `fab/turnout-hub_BOM_JLC.csv` and `fab/turnout-hub_CPL_JLC.csv`.
4. In the placement preview, check each part's pin-1 marker and fix rotations as needed. The
   SOT-23-6 ESD chips and the resistor arrays are the likeliest to need it.
5. The JLC BOM/CPL cover the SMD parts only. Through-hole parts (J1–J11) are soldered by hand: order
   them from LCSC with `fab/turnout-hub_BOM_THT.csv`.
6. Choose the standard build time.

## Files

| Path | Contents |
|---|---|
| `turnout-hub.kicad_*` | KiCad 10 project |
| `turnout-hub-bom.csv`, `turnout-hub-schematic.pdf` | Full BOM and schematic |
| `fab/` | Gerbers and drill, zipped upload, JLC BOM and CPL, THT BOM |
