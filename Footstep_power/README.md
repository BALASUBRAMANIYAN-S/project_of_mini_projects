# Piezoelectric Energy Harvesting Phone Charger

Dec 3, 2026 · @BALA

## Aim and introduction

The aim is to show how pressure on a piezoelectric disc can be converted into stored electrical energy for a phone charger.

A piezoelectric disc produces an AC voltage when it is pressed and released. The voltage is rectified, regulated and fed to a battery charger. The battery then supplies 5V to a phone through a boost converter.

This is a concept demonstration, because the discs produce very little power.

## Block diagram

&#91;embedded content: piezo phone charger block diagram\]

The pictures are drawn illustrations of each part, not photographs.

## Circuit connections and working

1. Connect each piezo disc to the AC inputs of a full-wave bridge made of four 1N4007 diodes.
2. With several discs, give each its own bridge and join the DC outputs in parallel.
3. Connect the 1000µF 25V capacitor across the DC output, matching its polarity.
4. Connect the 24V 1W zener across the capacitor, with its cathode (banded end) to positive.
5. Connect the capacitor to IN+ and IN− of the MP1584 buck module. Its output is set to 5V.
6. Connect the buck output to IN+ and IN− of the TP4056 module with protection.
7. Connect the 18650 cell to B+ and B−.
8. Connect OUT+ and OUT− to the MT3608 boost module. Its output is set to 5V.
9. Connect the boost output to a USB female socket for the phone.

The buck converter steps the rectified voltage down to 5V. The boost converter steps the 3.7V cell voltage up to 5V.

## Components list

| Component | Specification | Quantity | Purpose |
| --- | --- | --- | --- |
| Piezo disc | 27 or 35 mm | 4–10 | Generates AC when pressed |
| Diode | 1N4007 | 4 per bridge | Full-wave rectification |
| Capacitor | 1000µF, 25V | 1 | Stores and smooths pulses |
| Zener diode | 24V, 1W | 1 | Limits voltage |
| Buck module | MP1584 | 1 | Steps down to 5V |
| Charger module | TP4056 with protection | 1 | Charges and protects the cell |
| Battery and holder | 18650 Li-ion, 3.7V | 1 | Stores energy |
| Boost module | MT3608 | 1 | Steps up to 5V |
| USB socket | Female | 1 | Phone connection |

## Testing, limitations and future scope

**Testing**

- [ ] Measure the voltage across the capacitor while pressing the discs.
- [ ] Set both converters to 5V with a multimeter before connecting the charger or phone.
- [ ] Check battery polarity before connecting the cell.
- [ ] Charge the 18650 over USB beforehand to demonstrate phone charging.

**Limitations**

The discs cannot realistically charge a phone, which would need hundreds of millions of presses. The charger and converter modules can also draw more power than the discs supply.

**Future scope**

Use more or larger piezo elements under a footstep tile. Replace the buck and charger stages with an energy-harvesting charger IC such as the BQ25504, with a redesigned circuit.
