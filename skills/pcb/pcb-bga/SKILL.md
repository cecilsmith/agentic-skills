---
name: pcb-bga
description: >-
  PCB layout for BGA packages and high-density boards. Use for BGA fanout or
  escape routing, dogbones, via-in-pad, VIPPO, microvias, blind or buried
  vias, HDI stackups, 0.8, 0.65, 0.5, or 0.4 mm pitch parts, or deciding how
  many layers a processor or FPGA needs.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# BGA and HDI layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Read the ball map before choosing technology.** A partly populated package
   is often far easier than its pitch suggests.
2. **Plan the escape by row and layer** before fixing the stackup.
3. **Fan out in quadrants** and leave a via-free cross for planes and power.
4. **Fill and cap any via in a BGA pad.** An open via drains the solder.
5. **Check that anti-pads do not merge** and cut the planes.
6. **Keep microvia depth within 0.75× the diameter**, and stagger them instead
   of stacking.
7. **Try to avoid HDI first.** Each extra lamination cycle is a large cost step.

## Where to look

| Task | Read |
| --- | --- |
| Any fanout, land size, via-in-pad, microvia, or HDI question | `references/bga-and-hdi.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| The BGA has DDR or multi-gigabit links | `pcb-high-speed` |
| The core supply draws amps at about 1 V | `pcb` |
| Via fill or drill limits need checking | `pcb-manufacturing` |

Skill names may carry a prefix, such as `agentic-skills:pcb-bga`.
