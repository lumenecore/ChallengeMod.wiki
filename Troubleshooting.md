# Troubleshooting

## The mod does not appear in the Mod Menu

Confirm that Mod Menu is installed and that the installed Mod Menu build supports the current Minecraft / Fabric version. The mod's configuration integration is exposed through Mod Menu.

## The game reports a missing dependency

Check that Fabric API is installed and matches the Minecraft version. Also verify that Fabric Loader is compatible with the mod release.

## A challenge target is missing or cannot be selected

Some targets depend on the current Minecraft registry. A target that does not exist in the running version is excluded from that version's eligible pool. Check the mod version and Minecraft version before reporting this as a bug.

## A complication does not appear with a challenge

Complications are not universally compatible. Check the allowed complication IDs for the objective in the [Challenge Catalogue](Challenge-Catalogue). A complication can be defined by the mod and still be unavailable for a specific challenge.

## A challenge does not complete

First compare the action with the exact completion rule on the relevant challenge page. Several objectives check an event rather than inventory state. For example:

- milking a cow checks the milking action, not the presence of a milk bucket;
- tilling checks the successful hoe action, not a block that was already farmland;
- obtaining an advancement checks that it was earned after the challenge appeared;
- dungeon loot checks natural generation, not an item placed into a chest by a player.

## Reporting a bug

Open an issue on the [GitHub issue tracker](https://github.com/lumenecore/ChallengeMod/issues) and include:

- Minecraft version;
- ChallengeMod version;
- Fabric Loader version;
- Fabric API version;
- Mod Menu version, if relevant;
- logs or crash report;
- exact challenge ID, complication ID and global modifier, if relevant;
- steps needed to reproduce the issue.
