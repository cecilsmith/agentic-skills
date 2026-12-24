---
name: pcb-emc
description: >-
  PCB layout for electromagnetic compatibility and protection. Use for ESD,
  TVS diode placement, surge, EFT, radiated or conducted emissions, immunity,
  common-mode chokes, connector filtering, cable shields, chassis bonding, or
  a board that fails FCC, CE, or CISPR tests or resets when touched.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# EMC and ESD layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Think source, path, antenna.** Below about 300 MHz the antenna is usually a
   cable carrying common-mode current.
2. **Find the frequency before proposing a fix.** The spacing of harmonics
   identifies the source clock.
3. **Put the TVS first in line at the connector.** Route the signal through its
   pad, with no stub and no via before it.
4. **Ground the TVS with vias at the pad.** At 8 kV, 0.25 nH adds about 10 V, so
   the connection matters more than the part.
5. **Keep filtered and unfiltered copper apart**, with no overlap between
   layers.
6. **Bond the shield and chassis at the connectors**, wide and short.
7. **Do not recommend split grounds, the 20H rule, or guard traces as EMC
   fixes.** The reference explains why.

## Where to look

| Task | Read |
| --- | --- |
| Emissions, filters, ESD, surge, immunity, shielding, myths, or debugging a failed test | `references/emc-and-esd.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| The source is a switching converter | `pcb-power` |
| The source is a clock or fast bus | `pcb-high-speed` |
| Mains filters or Y capacitors are involved | `pcb-high-voltage` |
| Chassis or ground structure is undecided | `pcb` |

Skill names may carry a prefix, such as `agentic-skills:pcb-emc`.
