# Challenges 18–36

This group adds dimension travel, exploration, inventory objectives and the first v1.2 event-driven challenges.

## 18. Teleport to a dimension

Travel to the selected destination dimension. The challenge cannot be generated for a dimension the player is already in. **Hard:** Nether. **Insane:** End. Weight: 1. No complication is listed.

## 19. Reach a Y level

Reach the generated Y coordinate. The configured range is **Y = -50 to 180**, limited by what is physically reachable in the running world. Always Normal. Weight: 2.

## 20. Trade with a villager

Complete any trade with a villager. The trade itself is what matters. Always Hard. Weight: 2.

## 21. Find a structure

Enter the generated structure's area. The check is based on the player's coordinates being within the structure's territory.

- **Hard:** village, temple, pillager outpost or shipwreck.
- **Insane:** fortress or bastion.

Weight: 2. No complication is listed.

## 22. Visit a biome group

Enter a biome belonging to the selected group. The groups are:

| Group | Included biome IDs | Difficulty |
|---|---|---|
| Ocean | `ocean`, `deep_ocean`, `warm_ocean`, `lukewarm_ocean`, `deep_lukewarm_ocean`, `cold_ocean`, `deep_cold_ocean`, `frozen_ocean`, `deep_frozen_ocean` | Normal |
| Desert | `desert` | Hard |
| Forest | `forest`, `flower_forest`, `birch_forest`, `old_growth_birch_forest`, `dark_forest`, `windswept_forest`, `taiga`, `old_growth_pine_taiga`, `old_growth_spruce_taiga`, `snowy_taiga`, `jungle`, `bamboo_jungle`, `sparse_jungle`, `cherry_grove` | Normal |
| Mountains | `windswept_hills`, `windswept_gravelly_hills`, `frozen_peaks`, `jagged_peaks`, `stony_peaks`, `snowy_slopes`, `grove`, `meadow` | Normal |
| Swamp | `swamp`, `mangrove_swamp` | Hard |
| River | `river`, `frozen_river` | Normal |

Weight: 2. No complication is listed.

## 23. Walk `x` blocks

Travel the required horizontal distance **on foot**. Walking, sprinting, sneaking and swimming count. Boats, elytra, minecarts, horses, pigs and other mounts do not count. Distance is calculated on X/Z; Y movement is ignored.

Values: **50, 150, 200 or 250 blocks**. Always Normal. Weight: 2.

Allowed complications: **8, 2, 3**.

## 24. Travel by boat `x` blocks

Travel the required distance while seated in a boat. Values: **100, 150, 200, 250 or 300 blocks**. Always Normal. Weight: 2.

Allowed complications: **4, 17**.

## 25. Tame an animal

Tame the selected animal. The available animals are dog, cat, horse, donkey, mule and parrot.

- **Normal:** horse, donkey or dog.
- **Hard:** cat, mule or parrot.

Weight: 2. No complication is listed.

## 26. Empty the inventory

Empty the inventory. If it is already empty when the challenge is generated, it can complete immediately. Always Normal. Weight: 1.

## 27. Fill the inventory

Fill all storage slots. Only the **hotbar and the 27 main inventory slots** count; armor slots and the offhand are excluded. If the counted inventory is already full, the challenge can complete immediately. Always Normal. Weight: 1.

## 28. Hook yourself with a fishing rod

Use a fishing rod while targeting the player who cast it. The action must target the caster themselves. Always Normal. Weight: 2.

## 29. Put a mob on a lead

Attach a lead to a mob that can be leashed. This includes mobs such as iron golems where leash interaction is supported. Always Hard. Weight: 1.

## 30. Die

The player must die by any cause after the challenge becomes active. Always Normal. Weight: 1.

## 31. Restore a ruined portal

Repair and activate a naturally generated ruined portal at its original location. Building and lighting a portal elsewhere does not satisfy the objective. Always Hard. Weight: 1.

## 32. Find an item in dungeon loot

Find the selected item in a naturally generated loot container belonging to an eligible dungeon / structure. The item and the loot container must originate from natural world generation; placing the item into a chest or obtaining it by another route does not count.

- **Hard — Category A:** golden apple, bread, carrot, map, string, gunpowder or emerald.
- **Insane — Category B:** smithing template, diamond, echo shard, enchanted golden apple or diamond armor.

For diamond armor, **any one piece** is sufficient, regardless of durability or enchantments. Weight: 2.

## 33. Obtain an advancement

Complete any advancement **after** this challenge becomes active. Advancements already completed before the challenge appeared do not count. Always Hard. Weight: 2.

## 34. Make a creeper explode

Cause a creeper to begin its explosion through the player's own trigger. The player must be less than **16 blocks** from the creeper. An explosion triggered by another mob or unrelated event does not count. Always Hard. Weight: 1.

## 35. Milk a cow

Successfully milk a cow while the challenge is active. The event of milking is checked; simply having a milk bucket in the inventory is insufficient. Always Normal. Weight: 1.

## 36. Till soil with a hoe

Use a hoe to turn a suitable block into farmland while the challenge is active. The successful block transformation is checked; performing the action before the objective appears does not count. Always Normal. Weight: 1.
