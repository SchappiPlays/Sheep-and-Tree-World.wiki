# Day/Night Cycle & Shooting Stars

## Day/Night Cycle

The world has a full day/night cycle that takes **10 minutes** to complete.

| Time | Phase |
|------|-------|
| 0.22-0.28 | Dawn (orange sky) |
| 0.28-0.72 | Day (blue sky) |
| 0.72-0.78 | Dusk (orange sky) |
| 0.78-0.22 | Night (dark sky) |

- The sun orbits across the sky, rising and setting
- Lighting dims at night — ambient, hemisphere, and directional lights all reduce
- Sky color transitions smoothly between phases
- The sun turns orange at dawn and dusk
- Use `/time day`, `/time night`, or `/time 0.5` to set the time manually

## Shooting Stars

During nighttime, a **shooting star** falls near the player approximately once per minute.

- The star streaks across the sky with a glowing trail
- It lands within 5-20 units of the player
- Once landed, it glows and bobs on the ground
- **Walk over it** to collect a **Star Fragment**
- Landed stars despawn after 5 minutes if not collected

## Star Fragments & Mana Crystals

**Star Fragment** — a golden star-shaped item collected from fallen shooting stars.

**Mana Crystal** — crafted at a Workbench from 5 Star Fragments.

Using a Mana Crystal (left-click while holding) **permanently increases your maximum mana by 1 star** (2 mana points). Your mana is fully restored on use.

This is the only way to increase your maximum mana beyond the starting 5 stars.
