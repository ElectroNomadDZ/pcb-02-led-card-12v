# 12 V LED Strip Driver (MOSFET)

A small 2-layer PCB that switches a 12 V LED strip from a 5 V logic signal (Arduino or similar). Designed and simulated in KiCad 9.

![3D view](images/pcb-3d.png)

## 1. Goal

A microcontroller pin cannot power a 12 V LED strip directly: it only provides 5 V and a few milliamps. This board uses an N-channel MOSFET as an electronic switch, so a small 5 V signal controls a 12 V, 1 A load.

| Parameter | Value |
| :-- | :-- |
| Supply voltage | 12 V DC |
| Control signal | 0 / 5 V |
| Design load current | 1 A |
| Layers | 2 (GND plane on the bottom) |

## 2. My approach

1. Draw the schematic and choose the component values
2. Simulate the circuit to check that it works before designing the board
3. Replace the simulation sources with real connectors and run the ERC
4. Assign footprints, place the components and route the PCB
5. Run the DRC and generate the Gerber files

## 3. Schematic

![Schematic](images/schematic.png)

| Part | Value | Role |
| :-- | :-- | :-- |
| Q1 | AO3400A | Low-side switch for the LED strip (30 V, 5.7 A max) |
| R1 | 100 Ω | Limits the gate current |
| R2 | 10 kΩ | Pull-down: keeps the strip off when there is no signal |
| C1 | 100 µF | Smooths the 12 V supply |
| R3 | 2.2 kΩ | Limits the current in D1 |
| D1 | LED | Power indicator |

**Calculations**

- Indicator LED current: (12 V - 2 V) / 2.2 kΩ ≈ 4.5 mA
- Gate voltage: 5 V × 10 kΩ / (10 kΩ + 100 Ω) ≈ 4.95 V, enough to turn Q1 fully on

**Connectors**

| Connector | Pin 1 | Pin 2 |
| :-- | :-- | :-- |
| J1 (control) | SIG | GND |
| J2 (power input) | +12V | GND |
| J3 (LED strip) | LED+ | LED- |

## 4. Simulation

### Test circuit

![Simulation circuit](images/simulation-schematic.png)

The connectors are replaced by simulation parts:

- **V2**: 12 V DC supply
- **V1**: 0 / 5 V square wave, 100 Hz, which plays the role of the microcontroller
- **R4**: 12 Ω resistor in place of the LED strip (12 V / 12 Ω = 1 A)

I ran a transient analysis over 30 ms with a 10 µs step. Q1 uses a simplified VDMOS model.

### Result 1: gate and drain voltages

![Gate and drain voltages](images/simulation-voltages.png)

- Gate (blue) at 0 V: the drain (red) stays at 12 V, so the MOSFET is **off**
- Gate at about 4.95 V: the drain drops close to 0 V, so the MOSFET is **on**

The gate voltage matches the calculated value.

### Result 2: load current

![Load current](images/simulation-current.png)

- MOSFET off: 0 A
- MOSFET on: about 1 A, as expected

The current appears negative only because of the orientation of R4 in the simulation.

### Conclusion

| Input signal | MOSFET | Drain voltage | Load current |
| :-- | :-- | :-- | :-- |
| 0 V | Off | 12 V | 0 A |
| 5 V | On | ≈ 0 V | ≈ 1 A |

The circuit switches the 1 A load as intended, so I moved on to the PCB.

## 5. PCB layout

![PCB layout](images/pcb-layout.png)

- **1.5 mm tracks** for the 1 A path, **0.3 mm tracks** for signals
- **GND plane** on the bottom layer for the return current
- **3 vias** at the MOSFET source, where the 1 A goes down to the GND plane
- **Pin names** on the silkscreen to avoid wiring mistakes

## 6. Files

- `led-card-transistor.kicad_pro` / `.kicad_sch` / `.kicad_pcb`: KiCad 9 project
- `led-card-transistor-gerber.zip`: Gerber and drill files

## 7. Status

Schematic, simulation and layout are complete, with no ERC or DRC errors. The board has not been manufactured or tested yet.
