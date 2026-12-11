# The Lyph brand

Lyph gathers Lyphmeno's Minecraft mods, like developers who publish several mods under one name (Alex's Mobs…). End goal: a **big immersive modpack** bringing together Lyph mods and third-party mods (see MODPACK.md).

## The mods
| Mod | Repository | State |
|---|---|---|
| LyphCore | [Lyphmods/LyphCore](https://github.com/Lyphmods/LyphCore) | In development (2026-12-10), Minecraft 26.3: shared library embedded in every Lyph mod (configuration, mod manager in the Escape menu, see below). Configuration, sync and manager coded, CI green; to be checked in game. Version 0.1.0 published in Lyphmods/maven (2026-12-11); a new version goes out as soon as `version` is bumped on `main`. Integrating it into a mod: its docs/API.md |
| LyphEssentials | [Lyphmods/LyphEssentials](https://github.com/Lyphmods/LyphEssentials) | In development (2026-12-11), Minecraft 26.3: small quality-of-life additions as modules. First module, the trash can: coded, CI green, LyphCore 0.1.0 embedded and loaded on both loaders; to be checked in game. Next module: the zoom |
| LyphPortals | [Lyphmods/LyphPortals](https://github.com/Lyphmods/LyphPortals) | **Paused** (2026-12-08) until the Minecraft version that adds the new dimension announced for 2027, probably the version played; see its docs/TODO.md |
| LyphBackpack | [Lyphmods/LyphBackpack](https://github.com/Lyphmods/LyphBackpack) | In development, Minecraft 26.3; specification in its docs/SPEC.md. Coded, CI green on both loaders, to be checked in game (2026-12-11): backpack as an item, placed, worn on the back (B key) and drawn on the back; specialized slots for a spyglass (zoom by holding C, options in the embedded LyphCore 0.1.0, sounds heard by everyone) and a lantern (hanging on the backpack and swinging as its wearer moves, switched off and on with a right-click; lights up when placed, and when worn with LambDynamicLights). Coming: sleeping bag if LyphSleepingBag is installed (optional dependency, waiting for its API jar in Lyphmods/maven), slot mods, crafting grid, upgrades on a theme of their own (amethyst?) rather than iron, diamond, netherite. First mod on Fabric + NeoForge from the start |
| LyphSleepingBag | [Lyphmods/LyphSleepingBag](https://github.com/Lyphmods/LyphSleepingBag) | In development (2026-12-09), Minecraft 26.3; specification in its docs/SPEC.md: a sleeping bag in 16 colours, to sleep anywhere and skip the night without changing the respawn point. Standalone; LyphBackpack hangs it on the backpack if present, through a public API |

## LyphCore: shared library and mod manager
Lyphmeno's decision (2026-12-10): `Lyphmods/LyphCore` (mod ID `lyph_core`) is the library shared by all Lyph mods. Its role, and nothing else until two mods need something else:
- the configuration of each Lyph mod;
- a "Lyph" button in the Escape menu, opening a manager that lists the installed Lyph mods and their options;
- server → client sync of settings.

Three kinds of options in the manager:
1. **Client** (display, sounds…): each player decides for themselves, immediate effect.
2. **Server gameplay** (e.g. the grave): the world owner decides for everyone; in single player it's the player, on a server only an op can change them (greyed out for the others).
3. **Registered content** (blocks, items): cannot be partly removed; at most its recipe or behaviour is turned off. Uninstalling it means removing the `.jar`.

Every Lyph mod **embeds** LyphCore (jar-in-jar, Fabric and NeoForge): the player has nothing extra to install, and the loader keeps the newest version when several mods embed it. Its API therefore only adds between versions, never removes or changes (otherwise major version and `BREAKING CHANGE`). Reason: a single menu for all Lyph mods, even installed alone, without the "missing dependency" error of libraries downloaded separately.

## Small quality-of-life mods: LyphEssentials
Lyphmeno's rule (2026-12-10): a **small quality-of-life addition** (a few classes, no new blocks, items or textures) does not get its own repository. It becomes a **LyphEssentials module** (repository `Lyphmods/LyphEssentials`, mod ID `lyph_essentials`), switched on or off in the configuration, like Quark. An addition that grows (blocks, items, textures, an API other mods depend on) gets its own repository `Lyphmods/Lyph<Name>`, like LyphSleepingBag. Reason: the Fabric + NeoForge setup and the mandatory docs cost more than the code of a small mod.

Lyphmeno's list (2026-12-11), sorted by this rule:
- **LyphEssentials modules**: trash can (a "trash" upgrade for LyphBackpack later).
- **In LyphBackpack** (Lyphmeno's decision, 2026-12-11): a spyglass slot, which gives the zoom while a spyglass is stored in it, and a lantern slot, next to the sleeping bag slot.
- **Separate mods** (blocks, items or textures): the grave (LyphGraves, working name); a full sorting system (sort, move all, empty into nearby chests by editable categories, chests assigned to a category: LyphSorting, working name); an experience-storage artefact in the Lyph art direction (to be grouped with other artefacts if there are any).

Idea (2026-12-08): "basic" Lyph mods (essentials), including a **grave** that protects the inventory on death; LyphBackpack therefore drops the backpack on death, as an item.

Idea in progress: remake well-liked mods that are no longer available on recent versions or not on the right loader. Before taking one up, **check its licence**: a free licence (MIT, LGPL, MPL…) allows porting it; "All Rights Reserved" forbids reusing its code or textures, so the idea is recoded from scratch, with our own assets.

## Naming conventions
| Element | Convention | Example |
|---|---|---|
| Display name | `Lyph<Name>` | LyphPortals |
| GitHub repository | `Lyphmods/Lyph<Name>` | Lyphmods/LyphPortals |
| Mod ID | `lyph_<name>` (lowercase, underscore) | `lyph_portals` |
| Java package | `io.github.lyphmods.<name>` (or a domain, if Lyphmeno buys one) | `io.github.lyphmods.portals` |
| Jar file | `lyph_<name>-<version>+<mc>` | `lyph_portals-0.1.0+26.2.jar` |

The mod ID is fixed **before any release**: changing it afterwards changes the id of every item and block, and existing worlds lose them.

## Later
- A "Lyph" organization on Modrinth, grouping the mods and the pack.
- A shared icon declined per mod, and a signature motif (see STYLE.md).
