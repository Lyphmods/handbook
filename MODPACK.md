# The Lyph modpack

_Not started yet (2026-12-08)._

## Goal
A big, immersive and beautiful modpack, in the spirit of Sensible MC, on the latest version of the game (Vulkan era), with Lyph mods and third-party mods.

## Tool: packwiz
- The pack is a git repository in the organization (name to be decided, e.g. `Lyphmods/LyphPack`), managed with [packwiz](https://packwiz.infra.link/): each mod is a small `.pw.toml` file (source, version, hash), not a `.jar`.
- Commands: `packwiz init`, `packwiz modrinth add <mod>`, `packwiz update --all`, `packwiz remove <mod>`, `packwiz modrinth export` (`.mrpack` file for Prism or the Modrinth launcher).
- Each addition or update is a commit: we can go back if an update breaks the pack.
- Mod configuration (`config/`) is versioned in the same repository.
- Prefer mods published on Modrinth (export without manual download).

## The pack's `MODS.md`
For each mod: its role in the pack, its source, its licence, known conflicts, and an alternative if there is one.

## Loader choice: open
All the mods of a pack share the same loader, so the pack decides.
- **Fabric**: follows new versions within hours; ecosystem of performance and rendering mods (Sodium, Iris).
- **NeoForge**: most big content mods, including **Create**, which Lyphmeno likes a lot (its official Fabric port no longer follows the latest versions; only an unofficial port exists).
- Method: list the wanted mods, check each one's version, loader and licence, then decide. Lyph mods are written to follow either (ENGINEERING.md).

## Criteria for adding a mod
- Available on the pack's version, and maintained.
- Consistent with the art direction (STYLE.md): no flashy colours, respects the cubic look.
- Compatible with the pack's rendering (Sodium, shaders) and with Lyph mods.
