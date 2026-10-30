# Difficulty and Generation

ChallengeMod has three difficulty tiers: **Normal**, **Hard** and **Insane**. Difficulty controls which challenge parameters and targets may be selected. It is distinct from a complication and from the global modifier.

## Difficulty tiers

| Tier | General role |
|---|---|
| Normal | Baseline objectives and lower-tier target / parameter pools |
| Hard | More demanding targets, actions or parameter values |
| Insane | The most demanding target and parameter pools |

The exact tier is fixed for some challenges and selected from the target's rarity for others. See the [challenge catalogue](Challenge-Catalogue) and the individual challenge pages for the specific rule.

## Rarity-driven difficulty

For some objectives, difficulty follows the rarity assigned to the selected target in the challenge categories. This applies to objectives such as:

- obtaining an item;
- breaking a tool;
- killing a mob;
- standing on a block;
- eating a particular food.

Other objectives have fixed or explicitly enumerated tier values. For example, the dimension objective uses the Nether for Hard and the End for Insane; the damage objective uses different thresholds for Normal, Hard and Insane.

## Selection frequency

The frequency setting is a relative weight from 1 to 3, not a displayed percentage. A value of 3 is selected more often than a value of 1 when the corresponding challenge is eligible. It does not override difficulty restrictions or challenge/complication compatibility.

## Compatibility-table checks

The supplied compatibility matrix contains several pairs where a Normal-only challenge is paired with a complication whose own minimum tier is Hard. These entries are preserved in the reference table, but the combined eligibility rule needs maintainer confirmation:

- Challenge 1 (Jump) + complication 5 (While burning).
- Challenge 8 (Go underwater) + complication 9 (Wearing a pumpkin).
- Challenge 10 (Eat) + complication 5 (While burning) or 13 (Riding a saddled pig).
- Challenge 24 (Travel by boat) + complication 17 (Under effect).

If both the challenge tier and the complication tier are enforced, these pairings cannot occur on the listed Normal-only challenges. This wiki does not silently remove them from the supplied compatibility table; their intended behavior should be confirmed before treating them as valid random combinations.

## Eligibility order

A generated objective must satisfy all relevant filters:

1. The challenge type must be enabled for the selected difficulty.
2. Its target or parameter must come from the relevant configured pool.
3. The target must exist in the running Minecraft version where the objective depends on a registry entry.
4. A complication can be selected only if its ID is listed as compatible with that challenge.
5. The resulting objective must be valid for the current run context.

This means that a challenge or complication being defined in the mod does not make every possible combination valid.

## Registry-backed targets

Items, blocks, mobs and effects are selected from curated category data. The category data assigns the intended target pool and rarity; Minecraft's runtime registries determine whether an ID exists in the current game version. Entries that do not exist in the running version must not be selected.

Biome and structure target groups are separately defined by the challenge rules rather than inferred from the item / mob category lists.
