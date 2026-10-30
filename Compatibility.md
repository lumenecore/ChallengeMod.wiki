# Compatibility

## Loader and dependencies

ChallengeMod is a Fabric mod.

| Component | Requirement |
|---|---|
| Minecraft Java Edition | Check the current [Modrinth release page](https://modrinth.com/mod/challengemod) for the exact supported version range |
| Fabric Loader | Required |
| Fabric API | Required |
| Mod Menu | Required to access the mod configuration through its Mod Menu integration |
| Java | Java 21 or newer for the public source build configuration |

## Published compatibility

The public Modrinth project listing currently advertises Minecraft Java **1.21.5–1.21.10**, Fabric and **singleplayer** support. Check the release page before installing because the downloadable files and supported versions are defined per release.

## Multiplayer status

The public project listing identifies the currently published mod as singleplayer-only. Do not assume that the challenge state, timer, seed or objective completion is synchronized for multiplayer unless a future release explicitly announces multiplayer support.

## Registry-dependent content

Some objectives select items, blocks, mobs and effects from curated ID lists. The selected ID must exist in the running Minecraft version. A curated ID that is unavailable in an older game version is excluded from the runtime selection pool; it must not be treated as a valid target for that version.

The presence of newer registry entries in the data file does not, by itself, mean the mod has been ported to that Minecraft version. A version port also requires compatible code, mappings, APIs and mixins.

## Version and release information

- [Modrinth versions](https://modrinth.com/mod/challengemod/versions)
- [GitHub source](https://github.com/lumenecore/ChallengeMod)
- [GitHub issues](https://github.com/lumenecore/ChallengeMod/issues)
