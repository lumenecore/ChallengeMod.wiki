# Global Modifiers

A **global modifier** changes a rule for the duration of the entire run. It is separate from challenge complications, which apply only to one objective.

The run setup offers two selection modes in addition to the individual modifiers:

- **No modifier** — the run uses the normal game rules.
- **Random** — one modifier is selected from the available global modifier pool.

## Modifier catalogue

| Modifier | Effect |
|---|---|
| **Giantism** | Increases the player's height to approximately 4 blocks. |
| **Dwarfism** | Reduces the player's height to approximately 1 block. |
| **Chaos** | Each crafting result is randomly replaced with another item. |
| **Hangover** | Applies a random status effect every 30 seconds. |
| **Leaky Pockets** | Each inventory slot can contain at most one item. |
| **Pacifist** | The player cannot damage mobs unless dealing damage is required by the active challenge. |
| **Obesity** | Slows player movement and makes hunger accumulate faster. |
| **Cataclysm** | At random intervals, gravity is disabled for 10 seconds. |
| **Exhaustion** | Reduces the player's maximum health to 5 hearts. The reduced health is already active during the run countdown. |
| **Wear** | Every 3 seconds, each inventory item that has durability loses 1 durability point. Items without durability are unaffected. All eligible items are affected independently during the same interval. |
| **Inversion** | Inverts the player's movement controls. |

## Modifier behavior and scoring

Global modifiers no longer provide score multipliers. The former score / rank calculation is not part of the current result model; the run result focuses on elapsed time and the run configuration.

A modifier remains active for the run unless the run ends or its own implementation defines a temporary interval. For example, Cataclysm applies temporary 10-second gravity-loss periods, while Hangover applies a new random effect every 30 seconds.

## Modifier vs. complication

| Global modifier | Complication |
|---|---|
| Applies across the entire run | Applies to one objective |
| Selected during run setup | Selected with an eligible challenge |
| Changes a general gameplay rule | Adds a condition for objective completion |
| Examples: Wear, Inversion, Cataclysm | Examples: While burning, In water, Empty main hand |
