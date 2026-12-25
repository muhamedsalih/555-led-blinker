# 555 Timer LED Blinker

An LED blinker using an NE555 in astable mode, simulated in LTspice with a PCB designed in EasyEDA.

## Specifications
- Supply: 5 V (header pin 1 = GND, pin 2 = +5 V)
- R1 = 1 kΩ, R2 = 68 kΩ, C = 10 µF
- Blink rate: about 1.05 Hz
- LED resistor: 300 Ω

![LTspice waveform](ltspice_waveform.png.png)

![Schematic](schematic.png.png)

![PCB layout](pcb_layout.png.png)

![3D view](pcb_3d.png.png)

## What I learned
- The capacitor charges and discharges between 1/3 and 2/3 of the supply.
- Frequency ≈ 1.44 / ((R1 + 2 × R2) × C).
- Designing a PCB from a schematic, including footprints and routing.

## Status
Design and simulation only; the board has not been manufactured.
