---
name: pcb-manufacturing
description: >-
  PCB design for manufacture, assembly, and test, in any EDA tool. Use for fab
  limits, minimum trace, space, or drill, annular rings, surface finish,
  footprint checks, solder mask and paste, tombstoning, cracked ceramic
  capacitors, fiducials, panels, V-score, mouse bites, test points,
  silkscreen, or preparing order files.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# Manufacturing, assembly, and test

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

For KiCad file edits, DRC, and gerber export, use the `kicad` skill.

## Rules

1. **Check every new footprint against its datasheet.** Look for bottom-view
   drawings, pin 1, and the total span. These errors cause more respins than
   signal integrity.
2. **Design to the fabricator's normal rules**, not its limits. Use tight rules
   only where needed.
3. **Fabricator limits change.** The table in the reference is dated. Check the
   live capability page before quoting a limit as current.
4. **Keep ceramic capacitors at least 5 mm** from break lines, screws, and
   connectors, with the long side parallel to the break line.
5. **Put a test point on every supply rail**, with ground nearby.
6. **Inspect the output files in an independent viewer**, one layer at a time,
   before ordering.

## Where to look

| Task | Read |
| --- | --- |
| Any fabrication, footprint, assembly, panel, test, or release question | `references/manufacturing.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| Impedance or stackup notes are needed | `pcb` |
| The board has a BGA or filled vias | `pcb-bga` |
| The board is flexible | `pcb-flex` |

Skill names may carry a prefix, such as `agentic-skills:pcb-manufacturing`.
