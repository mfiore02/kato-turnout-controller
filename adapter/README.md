# Differential I2C adapter

Carries the 5 V I2C bus over a long Cat5/6 cable. A PCA9615 converts the JST-XH bus to differential
I2C on an RJ45 jack; use one adapter at each end of a straight-through cable:

```
board or hub channel ── JST ── adapter ══ Cat5/6 ══ adapter ── JST ── board
```

**Status: Rev A ready to order, not yet built or tested.** Schematic ERC clean, PCB DRC clean.

## Board

- 50 × 30 mm, 2 layers, 1.6 mm, HASL lead-free
- GND pour on both layers, stitched with vias
- All parts on the top side; the RJ45 jack faces the right-hand board edge
- Four M3 mounting holes (3.5 mm, unplated) in the corners, 5 mm in from the short edges and 3.25 mm from the long ones
- Order from the jack inward: J2 → D1 (ESD) → R1–R6 (termination) → U1; D2 protects J1
- Top silkscreen labels the connectors, jumpers and power LED; the bottom carries the title, pinouts,
  a jumper key and a QR code to this repo

## How it works

- **Same board at both ends.** The PCA9615 is a two-way bridge, so there's no input or output side.
- **Power:** each adapter runs from the 5 V on its own JST connector (pin 2), so each end is powered
  locally. At the hub, close JP7 to put 5 V on the channel connectors; at a turnout controller, close
  JP1. The PCA9615 tolerates ground offsets between the two ends. If one end has no 5 V, the other
  adapter's JP3 can send it over the cable (RJ45 pin 4).
- **Termination** (620 Ω bias to 5 V and GND, 120 Ω across each pair, per NXP) is always fitted, since
  an adapter is always at one end of the cable.
- **Pull-ups:** each adapter splits SDA/SCL into separate segments, and every segment needs pull-ups on
  exactly one device. Use the adapter's own (JP1/JP2), or close JP2/JP3 on one turnout controller in
  that segment.
- **INT is not a differential signal:** it passes straight through on RJ45 pin 5, so the whole chain
  keeps one INT pull-up.
- A green LED (D3) shows the adapter has power.

## Connectors

| Ref | Label | Type | Pinout |
|---|---|---|---|
| J1 | I2C (5V) | JST-XH 5-pin | 1 GND, 2 5V, 3 SDA, 4 SCL, 5 INT |
| J2 | CABLE | RJ45 (Amphenol 54602-908LF) | 1/2 DSCL+/−, 3/6 DSDA+/−, 4 cable 5 V (only if JP3 closed), 5 INT, 7/8 GND |

## Jumpers

All are solder jumpers, open as shipped.

| Ref | Function | Notes |
|---|---|---|
| JP1, JP2 | SDA, SCL pull-ups | 4.7 kΩ on this adapter's JST side. Close if nothing else on that segment has pull-ups. |
| JP3 | CABLE 5V | Sends this end's 5 V over RJ45 pin 4, to power an adapter whose own end has none. Close on one end only. |

## Parts

- Use the **PCA9615DPZ**. The older PCA9615DPJ ordering code is obsolete; the DPZ is the same chip and
  package. It isn't stocked at LCSC, so buy it from DigiKey/Mouser and hand-solder it, or consign it
  to JLC.
- D1 and D2 (SRV05-4) provide ESD protection on the signal lines.

## Ordering (JLCPCB)

1. Upload `fab/i2c-diff-adapter_gerbers.zip`.
2. Choose 2 layers, 1.6 mm.
3. For assembly (top side), upload `fab/i2c-diff-adapter_BOM_JLC.csv` and
   `fab/i2c-diff-adapter_CPL_JLC.csv`. Check each part's pin-1 marker in the placement preview.
4. U1 and the connectors are soldered by hand: `fab/i2c-diff-adapter_BOM_HAND.csv` lists them. Order
   J1 and J2 from LCSC, and U1 (PCA9615DPZ) from DigiKey or Mouser.
5. Choose the standard build time.

## Files

| Path | Contents |
|---|---|
| `i2c-diff-adapter.kicad_*` | KiCad 10 project |
| `i2c-diff-adapter-bom.csv`, `i2c-diff-adapter-schematic.pdf` | BOM and schematic |
| `3d/54602-908LFc.stp` | RJ45 STEP model |
| `fab/` | Gerbers and drill, zipped upload, JLC BOM and CPL, hand-solder BOM |
