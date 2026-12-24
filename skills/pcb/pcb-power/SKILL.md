---
name: pcb-power
description: >-
  PCB layout for switching regulators and power stages. Use for buck, boost,
  flyback, or inverting converters, LDOs, hot loops, switch nodes, feedback
  routing, snubbers, half-bridges, motor drivers, gate drive, bootstrap
  circuits, GaN, or SiC, or when a converter rings, runs noisy, or destroys
  its FETs.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# Power stage layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Find the hot loop first.** Draw the current with the switch on, then off.
   Segments in only one drawing form the hot loop. In a buck it includes the
   input capacitor; in a boost, the *output* capacitor.
2. **Close the hot loop on one layer**, with no vias in its path and solid
   ground directly beneath.
3. **Keep the switch node compact.** Cool through ground or input copper, not by
   enlarging it.
4. **Put the feedback divider at the IC.** Sense after the output capacitor and
   route away from the inductor and switch node.
5. **Route each gate trace with its own source return.** For a high-side FET,
   the return is the switch node, not ground.
6. **Give every half-bridge its own ceramic capacitor** across the bus.
7. **Check which net the thermal pad is on** before adding copper. It is not
   always ground.
8. **Compare with the evaluation board** for the exact part before proposing a
   different arrangement.

## Where to look

| Task | Read |
| --- | --- |
| Buck, boost, inverting, flyback, LDO, charge pump, or multiphase layout; input filters | `references/switching-regulators.md` |
| Half-bridge, three-phase, integrated motor driver, gate drive, GaN, SiC, parallel FETs | `references/motor-drives-and-gan.md` |
| A built converter or bridge rings, oscillates, resets, runs hot, or kills FETs | `references/switching-regulators.md`, section 14 |

Each reference ends with a checklist for reviews.

## Load as well

| When | Skill |
| --- | --- |
| The stage dissipates over ~1 W or carries over ~3 A | `pcb-thermal` |
| The bus exceeds ~50 V or the supply is isolated | `pcb-high-voltage` |
| The problem is a failed emissions test | `pcb-emc` |
