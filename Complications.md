# Complications

A **complication** adds a requirement to the active challenge. The main objective and the complication must both be satisfied. A complication is not a global modifier: it does not change the rules of the whole run.

A complication can only be selected for a challenge when its ID appears in that challenge's compatibility list. The fact that a complication exists does not make it compatible with every challenge.

## Complication catalogue

| ID | Name | Completion requirement / parameter | Difficulty | Weight | Punctuation |
|---:|---|---|---|---:|---|
| 1 | `n` times | Adds a required count to the objective. The number is shown in the challenge text; Russian wording uses the correct singular / plural form. If `n = 1`, the extra “1 time” wording is omitted. | Normal and above | 3 | No comma |
| 2 | While holding Shift | Keep Shift pressed when completing the objective. | Normal and above | 3 | No comma |
| 3 | While eating | Complete the objective during the eating action. | Normal and above | 3 | Comma |
| 4 | Using a shield | Complete the objective while using a shield. | Normal and above | 2 | Comma |
| 5 | While burning | The player must be on fire when completing the objective. | Hard and above | 2 | Comma |
| 6 | Facing `<direction>` | Face north, south, west or east when completing the objective. | Normal and above | 2 | Comma |
| 7 | Looking `<up/down>` | Look upward or downward when completing the objective. | Normal and above | 2 | Comma |
| 8 | While aiming | Complete the objective while aiming with a bow or trident. | Normal and above | 2 | No comma |
| 9 | Wearing a pumpkin | Wear a carved pumpkin on the head when completing the objective. | Hard and above | 2 | No comma |
| 10 | Near `<mob>` | Be within **10 blocks** of the selected mob when completing the objective. | Normal and above | 1 | Comma |
| 11 | `<time>` | Complete the objective during the selected time: day or night. | Normal and above | 1 | No comma |
| 12 | In water | Be in water when completing the objective. | Normal and above | 3 | Comma |
| 13 | Riding a saddled pig | Be riding a pig with a saddle. A carrot-on-a-stick is not required. | Hard and above | 2 | Comma |
| 14 | In a boat | Be seated in a boat; the boat does not need to be in water. | Normal and above | 2 | Comma |
| 15 | Empty main hand | The main hand must be empty. | Normal and above | 2 | No comma |
| 16 | Full armor / no armor | Wear all four armor pieces or no armor pieces, according to the generated variant. | Hard and above | 1 | No comma |
| 17 | Under effect `<effect>` | Have the selected status effect active when completing the objective. The effect is selected from the eligible effect list. | Hard and above | 1 | No comma |
| 18 | In `<structure>` | Be inside the selected village, temple, fortress, mansion or bastion. | Hard and above | 1 | Comma |
| 19 | In `<dimension>` | Be in the selected Overworld, Nether or End dimension. | Insane | 1 | Comma |
| 20 | Without moving | Do not change the player's X, Y or Z position while satisfying the objective. | Normal and above | 1 | Comma |
| 21 | In the air | Do not be standing on a block when completing the objective. | Normal and above | 2 | Comma |
| 22 | In `<camera perspective>` | Use one of the three supported views: first person, third-person rear view or third-person front view. | Normal | 1 | No comma |
| 23 | Looking at `<mob/block>` | The player's crosshair / target must be on the selected mob or block when completing the objective. | Normal and Hard | 2 | Comma |

## Challenge compatibility

The supplied challenge table currently lists these complication IDs for random generation:

| Challenge IDs | Allowed complications |
|---|---|
| 1 | 2, 3, 4, 5, 6, 7, 8, 9, 10 |
| 2 | 1 |
| 5 | 2, 4, 7, 8, 9, 10 |
| 6 | 15, 17 |
| 8 | 9 |
| 10 | 2, 5, 12, 13, 14 |
| 11 | 1 |
| 12 | 1, 2, 10 |
| 14 | 1 |
| 15 | 9, 13, 16, 17 |
| 23 | 2, 3, 8 |
| 24 | 4, 17 |

All other challenge IDs have no complication listed in the supplied compatibility matrix. In particular, complication IDs **18–23 are defined but are not currently paired with a challenge** in that matrix. They should not be described as randomly available until a compatible challenge pairing is added.

## Punctuation in generated text

The “comma” column controls how the complication is joined to the challenge description in the localized objective text. It is a text-formatting rule, not an extra gameplay requirement.
