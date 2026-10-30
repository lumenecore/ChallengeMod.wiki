# Challenges 37–51

These objectives rely on specific in-world events: applying effects, fire, projectile hits, villager progression, growth, harvesting and entity interactions.

## 37. Apply an effect to a mob

Apply the selected status effect to the selected mob. Completion is based on the effect being applied to the specified target, not on the player having the effect. Difficulty: Hard or Insane. Weight: 1.

The mob/effect combinations are selected from the configured `id37_40` parameter table.

## 38. Set a mob on fire

Set the selected mob on fire. Valid sources include flint and steel, lava, and fire-related weapon enchantments / ignition effects. Difficulty: Normal or Hard. Weight: 1.

The target choices are selected from the configured `id38` parameter table.

## 39. Make a skeleton shoot a mob

The skeleton must be triggered to attack the player, fire an arrow, and hit the specified mob with that shot. Merely making the skeleton shoot, without the arrow hitting the required target, is insufficient. Difficulty: Hard or Insane. Weight: 1.

The target choices are selected from the configured `id39` parameter table.

## 40. Kill a mob affected by an effect

Kill the selected mob while it has the required status effect. The effect must be present on the mob at the time it is killed. Difficulty: Hard or Insane. Weight: 1.

The mob/effect combinations are selected from the configured `id37_40` parameter table.

## 41. Obtain an effect

Obtain the selected status effect by any valid means, including potions and effect-providing foods such as suspicious stew where applicable. The effect is selected from the general eligible effect pool. Always Insane. Weight: 2.

## 42. Die from a specified cause

Die from the generated damage / death cause. The actual death cause must match the objective. Difficulty: Normal and above. Weight: 1.

The exact cause pool is maintained in the configured `id42` table.

## 43. Enchant an item with a specific enchantment

Apply the specified enchantment to the specified item. The enchantment level does not matter; the required enchantment must be present on the item. Difficulty: Hard or Insane. Weight: 2.

The item/enchantment combinations are selected from `id43`.

## 44. Take damage from a specified source

Receive damage from the generated source. The amount of damage is irrelevant; the source is what determines completion. Difficulty: Normal and above. Weight: 2.

The source pool is maintained in `id44`.

## 45. Level up a villager profession

Raise a villager of the specified profession to the required level. Difficulty: Hard or Insane. Weight: 1.

The profession/level combinations are selected from `id45`.

## 46. Hit a target with a projectile

Hit the specified target with the specified projectile. The projectile must have been thrown or fired by the player, and the impact target may be a block, mob or another supported target type. Difficulty: Hard or Insane. Weight: 2.

Projectile/target combinations are selected from `id46`.

## 47. Grow a tree

Plant the required sapling yourself and let that sapling grow into a tree. Growth may happen naturally or with bone meal. The player does not need to remain next to the sapling; they may move away as long as the planted sapling's chunk remains loaded so that growth can occur. Difficulty: Normal or Hard. Weight: 2.

Tree choices are selected from `id47`.

## 48. Harvest a crop

Harvest the required crop when its growth age is at the maximum value, and break it yourself. Natural growth and bone-meal-assisted growth are both valid. Melons and pumpkins are treated as blocks: breaking the mature block is the relevant event. Difficulty: Normal or Hard. Weight: 2.

Crop choices are selected from `id48`.

## 49. Put an item into storage

Move the required item into the specified storage container. Completion is based on the transfer event, not merely on the item already being present in a container. Difficulty: Normal or Hard. Weight: 1.

Item/container combinations are selected from `id49`.

## 50. Put a mob in a boat

Make the specified mob enter a boat while the player is within **10 blocks** of that mob. The mob must match the selected target. Difficulty: Normal and above. Weight: 1.

Mob choices are selected from `id50`.

## 51. Mount a mob

Mount the specified mob. Completion is based on the player actually becoming a passenger / rider of the selected mob. Difficulty: Normal and above. Weight: 1.

Mob choices are selected from `id51`.
