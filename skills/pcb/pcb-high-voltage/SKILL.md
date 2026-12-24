---
name: pcb-high-voltage
description: >-
  PCB layout for high voltage and safety isolation. Use for mains or line
  voltage, any net above about 50 V, creepage and clearance, isolation
  barriers, optocouplers, digital isolators, isolated DC/DC converters, slots,
  CTI, Y capacitors, or IPC-2221 and IEC 62368-1 spacing.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# High-voltage and isolation layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Mains and high voltage can kill.** Say that the design needs review by a
   qualified person against the standard that applies.
2. **Separate the two kinds of spacing.** IPC-2221 and IPC-9592 make a circuit
   work. Only a safety standard such as IEC 62368-1 or 60601-1 protects people.
3. **The figures here are for planning.** They come from secondary sources.
   Never state that a board is compliant because it meets them.
4. **Establish the inputs first:** working voltage, insulation type, pollution
   degree, overvoltage category, material group, altitude, and standard. Ask if
   they are missing.
5. **Check creepage and clearance separately.** A slot lengthens creepage only.
6. **Clear the barrier on every layer**, including beneath the isolator and
   around screws and heatsinks.
7. **Put the fuse first** after the mains inlet.

## Where to look

| Task | Read |
| --- | --- |
| Any spacing, isolation, slot, or mains input question | `references/spacing-and-isolation.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| The circuit is an isolated or off-line converter | `pcb-power` |
| Conducted emissions or surge matter | `pcb-emc` |
| Laminate CTI or finished-board order notes are needed | `pcb-manufacturing` |

Skill names may carry a prefix, such as `agentic-skills:pcb-high-voltage`.
