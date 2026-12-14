# Kato Turnout Controller

I2C turnout control for Kato Unitrack turnouts (single-coil, polarity-reversing), driven from
[DCC-EX](https://dcc-ex.com/) (Arduino Mega + EX-MotorShield8874) through the MCP23017 HAL driver.

Three KiCad 10 boards share one 5 V I2C bus on 5-pin JST-XH connectors:

| Board | Folder | Purpose |
|---|---|---|
| [Turnout controller](controller/README.md) | `controller/` | 8 turnout drivers (TB67H450FNG) plus optional control-panel I/O for 8 buttons and 8 bicolor LED pairs |
| [Hub](hub/README.md) | `hub/` | TCA9548A splitter: one bus from the command station into 8 channels, for layouts that outgrow a single bus |
| [Differential I2C adapter](adapter/README.md) | `adapter/` | PCA9615 board, JST-XH ↔ RJ45, one at each end of a long Cat5/6 run |

Each board's README covers its status, connectors, jumpers, ordering and bring-up.

Designed by Mike Fiore.

## How the boards fit together

```
Command station ── JST ── controller ── JST ── controller ── ...          (small layouts)

Command station ── JST ── hub ─┬─ CH0 ── controller ── controller ── ...  (large layouts)
                               ├─ CH1 ── adapter ══ Cat5/6 ══ adapter ── controller ── ...
                               └─ ... CH7
```

- **One bus** carries up to 4 full controllers (32 turnouts with panels) or 8 driver-only
  controllers (64 turnouts). Beyond that, use the hub: each of its 8 channels is a separate bus.
- **Long runs** go through a pair of differential adapters on a straight-through Cat5/6 cable.
- **Interrupts:** every controller diode-ORs its panel interrupts onto the shared INT line, so a
  single Mega pin can serve the whole layout. The hub can also bring INT out per channel.

## Bus conventions

- **JST-XH 5-pin pinout** on every board: 1 GND, 2 5V, 3 SDA, 4 SCL, 5 INT.
- **5 V logic.** Not compatible with Qwiic or other 3.3 V I2C.
- **Pull-ups on exactly one device per bus segment.** Each board has solder jumpers for this; see
  its README.
- **Power every board on a bus together.** An unpowered board on a live bus is back-fed through
  SDA, SCL and INT and can hang the bus.

## Repository layout

| Path | Contents |
|---|---|
| `controller/` | Turnout controller project, BOM, schematic PDF, symbol library; `fab/` holds the order files |
| `hub/` | Hub project, BOM, schematic PDF; `fab/` holds the order files |
| `adapter/` | Differential I2C adapter project, BOM, schematic PDF, RJ45 STEP model (`3d/`); `fab/` holds the order files |
