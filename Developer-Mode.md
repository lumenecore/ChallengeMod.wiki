# Developer Mode

Developer Mode exposes testing tools intended for checking challenge generation and completion behavior. It is disabled by default and can be enabled in the mod settings through Mod Menu.

## Force a challenge

When Developer Mode is enabled, the `/challenge` command is registered and appears in command suggestions.

```text
/challenge <challengeId> [complicationId]
```

Examples:

```text
/challenge 30
/challenge 6 17
```

- `challengeId` is the objective ID from the [Challenge Catalogue](Challenge-Catalogue).
- `complicationId` is optional. If supplied, it selects a complication ID from the [Complication Catalogue](Complications).
- Omitting the complication ID requests the challenge without an additional complication.

The command replaces the currently active challenge for testing. Forced combinations are a development tool and should not be treated as proof that the same pairing is eligible for normal random generation. Normal generation follows the compatibility matrix.

## Why the command is developer-only

The command can force rare objectives that are otherwise infrequent. Keeping it behind Developer Mode avoids exposing a testing command during ordinary play and makes its presence in command suggestions conditional on the setting.
