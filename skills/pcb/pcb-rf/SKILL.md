---
name: pcb-rf
description: >-
  PCB layout for radio circuits and antennas. Use for Bluetooth, Wi-Fi, LoRa,
  cellular, GNSS, or radar boards; ESP32 or nRF antenna placement; antenna
  keep-outs, 50-ohm feeds, CPWG, pi matching networks, baluns, via stitching,
  radio modules, shield cans, poor range, or desense.
license: MIT
metadata:
  version: 0.1.0
  parent: pcb
---

# RF and antenna layout

A branch of the `pcb` skill, which holds the rules every board needs: return
paths, stackup, decoupling, grounding, and which source wins. If `pcb` is not
loaded yet and the task goes beyond one narrow question, load it too.

## Rules

1. **Prefer a certified module** for a first product, and follow its keep-out
   exactly.
2. **Copy the vendor's reference design**, including stackup, part positions,
   and ground vias. Matching values depend on them.
3. **Keep the antenna area empty on every layer**, and in the enclosure around
   it: no copper, traces, parts, screws, or battery.
4. **Put the antenna at a board edge or corner**, never in the middle over
   ground.
5. **Run the feed at 50 Ω on one layer**, short, with solid ground beneath and
   no vias in the path.
6. **Give each shunt matching part its own ground via at the pad.**
7. **Always provide a pi network footprint** at the antenna, and tune it inside
   the final enclosure.
8. **Do not promise range or a tuned match from layout alone.** Both need
   measurement.

## Where to look

| Task | Read |
| --- | --- |
| Any radio, antenna, matching, GNSS, shielding, or millimetre-wave layout | `references/rf-and-antennas.md` |

The reference ends with a checklist where one applies. Use it for reviews.

## Load as well

| When | Skill |
| --- | --- |
| USB 3, DDR, or HDMI shares the board with a radio | `pcb-high-speed` |
| A DC/DC converter supplies the radio | `pcb-power` |
| The board needs emissions certification | `pcb-emc` |
| Impedance width or laminate is undecided | `pcb` |

Skill names may carry a prefix, such as `agentic-skills:pcb-rf`.
