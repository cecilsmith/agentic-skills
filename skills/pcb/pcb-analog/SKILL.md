---
name: pcb-analog
description: >-
  PCB layout for analog and mixed-signal circuits. Use for op-amps, ADCs,
  DACs, voltage references, sensor front ends, strain gauges, thermocouples,
  photodiodes, transimpedance amplifiers, guard rings, picoamp leakage,
  microvolt offsets, AGND and DGND questions, audio, or a noisy measurement.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# Analog and mixed-signal layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Work out one LSB, or the smallest signal, in volts first.** Then decide
   what limits it: noise, leakage, offset, or bandwidth. Each has a different
   remedy.
2. **Keep inverting inputs and other high-impedance nodes a few millimetres
   long.**
3. **Use one solid ground plane.** Join AGND and DGND pins to it at the
   converter. Keep digital traces and heavy currents out of the analog area on
   every layer.
4. **Treat the reference as an analog input.** Its capacitor goes at the REF
   pin, same layer, no vias.
5. **Use C0G capacitors in the signal path**, not X7R.
6. **Below about 1 nA, guard the node** at its own potential, on every layer,
   with solder mask removed over the guard.
7. **Below about 10 µV at DC, match the solder joints** in both input paths and
   keep them at the same temperature.
8. **Do not add a guard ring to a low-impedance source.** Symmetry matters
   there, not leakage.

## Where to look

| Task | Read |
| --- | --- |
| Any op-amp, converter, reference, sensor, low-leakage, microvolt, or audio layout | `references/analog.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| A current shunt or crystal is involved | `pcb` |
| A switching converter feeds the analog rails, or the amplifier is class D | `pcb-power` |
| Interference enters through a cable | `pcb-emc` |

Skill names may carry a prefix, such as `agentic-skills:pcb-analog`.
