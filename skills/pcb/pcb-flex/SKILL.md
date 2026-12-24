---
name: pcb-flex
description: >-
  PCB layout for flexible and rigid-flex circuits. Use for FPC or FFC tails,
  ZIF connectors, polyimide, coverlay, stiffeners, bend radius, dynamic
  hinges, foldable or wearable boards, hatched ground, or cracked traces in a
  flex.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# Flex and rigid-flex layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Ask whether the bend is static or dynamic.** The minimum radius differs by
   about ten times.
2. **Plan at least 10× thickness for a static bend** of one or two layers and
   100× for a dynamic one, measured on the inside. Sources disagree, so confirm
   with the fabricator.
3. **Run traces perpendicular to the bend line**, evenly spaced, at constant
   width, and staggered between layers.
4. **Keep vias, pads, parts, and stiffener edges out of the bend**, at least 2.5
   mm away.
5. **Use one copper layer in a dynamic hinge** where possible, with rolled
   annealed copper.
6. **Confirm thickness and contact side** for a ZIF tail against the connector
   drawing.

## Where to look

| Task | Read |
| --- | --- |
| Any flex, rigid-flex, stiffener, ZIF, or bend question | `references/flex-and-rigid-flex.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| The flex carries USB, MIPI, or another fast pair | `pcb-high-speed` |
| An antenna is on or near the flex | `pcb-rf` |

Skill names may carry a prefix, such as `agentic-skills:pcb-flex`.
