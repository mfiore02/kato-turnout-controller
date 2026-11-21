# Turnout Controller

I2C turnout controller for Kato Unitrack (single-coil, polarity-reversing) turnouts,
driven from DCC-EX (Arduino Mega + EX-MotorShield8874) via the MCP23017 HAL driver.

- 8 turnouts per board (TB67H450FNG H-bridges, 10,000 µF coil reservoir)
- Optional panel I/O: 8 buttons + 8 bicolor LED pairs on a 2x10 IDC header (second MCP23017)
- Shared, diode-ORed interrupt line for button events
- 5-pin JST-XH I2C bus (5 V), daisy-chained; optional PCA9615 differential I2C (DNP)
- `hub/`: TCA9548A hub board for chains beyond 32 turnouts

## Status
- Schematics: done, ERC clean (`turnout-controller.kicad_sch`, `hub/`)
- PCB: 100 x 65 mm, 2-layer. Placement done; power, coil drive, U1 fan-out and VREF
  hand-routed and locked. Remaining logic/panel/bus routing in progress.
- BOMs with LCSC part numbers in `bom/`
