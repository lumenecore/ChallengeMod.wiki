# Game System

## Run structure

A ChallengeMod run is a sequence of objectives played under one set of run-wide rules. Before starting, the player chooses:

- a difficulty tier;
- a global modifier, or no modifier / random selection;
- a seed (random or manually supplied);
- the number of objectives in the run.

The available objective counts in the current interface are **1, 3, 5, 10, 25, 50, 75 and 100**.

After the run begins, the current objective is shown in the HUD. The player completes it under its own requirements and any attached complication. The run proceeds through the configured sequence until all objectives are complete or the run is ended.

## Three independent layers

ChallengeMod uses three separate layers. They should not be confused with one another.

| Layer | Scope | Purpose |
|---|---|---|
| Difficulty | Entire run | Selects the difficulty tier and influences eligible targets / parameter values |
| Challenge | Current step | Defines the main action and its target or quantity |
| Complication | Current step | Adds an extra requirement that must be true when the challenge is completed |
| Global modifier | Entire run | Changes a gameplay rule for the run |

A challenge can have no complication. A global modifier can still be active even when the current challenge has no complication.

## Completion and run time

The current result model is based on **elapsed run time**. The completion screen displays the time and run details. The previous score and C–SS rank system is no longer part of the result model. ChallengeMod does not claim that a run was completed without cheats or external assistance, so it does not present a verified competitive record.

## Objective selection weight

Every challenge type has a frequency value from **1 to 3**:

| Weight | Meaning |
|---:|---|
| 1 | Lower relative selection frequency |
| 2 | Medium relative selection frequency |
| 3 | Higher relative selection frequency |

These values are relative weights, not percentages or guaranteed probabilities. The actual chance of a challenge depends on the eligible pool for the selected difficulty and run state.

## Rerolls

A reroll replaces the currently displayed objective with another objective. The HUD shows how many rerolls remain. A reroll is separate from completing an objective: it changes the active challenge rather than satisfying it.

The exact reroll allowance is determined by the current run configuration. The wiki does not assign a fixed number where the run configuration may differ.
