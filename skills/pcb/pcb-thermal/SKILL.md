---
name: pcb-thermal
description: >-
  PCB layout for heat and high current. Use for hot components, thermal vias,
  exposed pads, copper area per watt, junction temperature, trace width for
  amps, via current, voltage drop, 2 oz or heavy copper, busbars, thermal
  relief, LED boards, or metal-core PCBs.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# Thermal and high-current layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Start from watts.** List the dissipation of each part, add parts that share
   copper, and compare with the board area.
2. **Allow about 15 cm² per watt** for a 40 °C rise in still air, with copper on
   both sides. An enclosure makes it worse.
3. **Use 0.3 mm thermal vias at 1.0-1.2 mm pitch** under the pad, joined solidly
   to every ground plane.
4. **More vias rarely fix a hot part** that already has a full array. Copper
   area and airflow usually limit it.
5. **Size high-current copper by voltage drop first**, then by temperature rise.
   Check the necks and the return path.
6. **Plan 0.5 A per 0.3 mm via**, in a row across the current.
7. **Datasheet θJA is for a JEDEC board**, not this one. State the ambient
   temperature you assume.

## Where to look

| Task | Read |
| --- | --- |
| Any temperature, copper area, thermal via, trace current, or heavy-copper question | `references/thermal-and-current.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| The heat comes from a converter or motor stage | `pcb-power` |
| Stencil windows or filled vias need specifying | `pcb-manufacturing` |

Skill names may carry a prefix, such as `agentic-skills:pcb-thermal`.
