# ChallengeMod Wiki

> A reference for the systems, objectives, conditions and run modifiers in **ChallengeMod**.

ChallengeMod turns a Minecraft world into a sequence of generated objectives. A run is built from a selected difficulty, a global modifier, a world seed and a chosen number of challenges. Each objective can add its own target, count or completion condition; eligible objectives can also receive an additional **complication**.

This wiki documents the current ruleset supplied by the project maintainer. It is intended as a reference for how the systems fit together, not as a step-by-step tutorial.

## Wiki index

| Section | Contents |
|---|---|
| [Run system](Game-System) | Run structure, generation, time and completion |
| [Difficulty and generation](Difficulty-and-Generation) | Difficulty tiers, rarity and selection weights |
| [Challenge catalogue](Challenge-Catalogue) | Quick reference for all 51 challenge types |
| [Challenges 1–17](Challenges-01-17) | Core objectives: movement, items, combat and progression |
| [Challenges 18–36](Challenges-18-36) | Exploration, inventory and v1.2 objectives |
| [Challenges 37–51](Challenges-37-51) | Expanded interaction, combat and world objectives |
| [Complications](Complications) | Additional requirements attached to an objective |
| [Global modifiers](Global-Modifiers) | Rules that affect the whole run |
| [Seed and rerolls](Seed-and-Rerolls) | Run reproducibility and objective replacement |
| [Interface and customization](Interface-and-Customization) | Start screen, HUD, result screen and layout customization |
| [Developer mode](Developer-Mode) | Testing command and developer-only tools |
| [Compatibility](Compatibility) | Loader, dependencies and supported game versions |
| [Troubleshooting](Troubleshooting) | Common issues and diagnostic information |

## Core terminology

- **Run** — one complete sequence of challenges generated from the run settings.
- **Challenge / objective** — the primary task currently displayed to the player.
- **Difficulty** — the run's difficulty tier: Normal, Hard or Insane.
- **Complication** — an extra requirement that must be satisfied when completing an objective.
- **Global modifier** — a rule that changes gameplay for the duration of the run.
- **Reroll** — an attempt to replace the currently assigned objective.
- **Seed** — the value used with the other run settings to reproduce the generated sequence.

## Current ruleset

The supplied ruleset contains **51 challenge types** and **23 complication types**. Global modifiers are independent of complications: a global modifier affects the run, while a complication changes the requirements of one challenge.

The current result model is time-focused. ChallengeMod no longer uses the old C–SS rank or score calculation as the run result. The completion screen reports the run outcome and elapsed time instead.

> **Version note**  
> The public Modrinth listing currently advertises Fabric and Minecraft Java 1.21.5–1.21.10, with singleplayer support. The expanded challenge tables on this wiki reflect the newer ruleset supplied by the maintainer and may be ahead of the public project description. Check the [Modrinth project page](https://modrinth.com/mod/challengemod) for the release attached to a specific game version.

## Related links

- [Source repository](https://github.com/lumenecore/ChallengeMod)
- [Modrinth project](https://modrinth.com/mod/challengemod)
- [Issue tracker](https://github.com/lumenecore/ChallengeMod/issues)
