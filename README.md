# Lyph — handbook

The shared source of truth for **all Lyph mods** and the modpack. Each mod has its own repository in the [Lyphmods](https://github.com/Lyphmods) organization, with its `CLAUDE.md` and its `docs/`; what applies to all of them lives here, and nowhere else.

## For an agent (Claude Code, Claude on claude.ai)
- Read this handbook **before** working on a Lyph mod: `BRAND.md`, `ENGINEERING.md`, `GIT.md`, then `STYLE.md` if the task touches visuals or sounds.
- Nothing written here changes without Lyphmeno's explicit agreement. A new shared decision is added here, not in a mod's repository.
- The rules of a specific mod (its roadmap, its decisions) stay in its repository.

## Index
| Document | Contents |
|---|---|
| [BRAND.md](BRAND.md) | The Lyph brand, the list of mods, naming conventions |
| [ENGINEERING.md](ENGINEERING.md) | Architecture, compatibility with other mods, updates, AI-oriented docs, languages |
| [GIT.md](GIT.md) | Commit author, message format (Conventional Commits), branches, CI |
| [STYLE.md](STYLE.md) | Art direction: textures, models, palette (being defined), sounds |
| [MODPACK.md](MODPACK.md) | The modpack: packwiz, loader choice, criteria for adding a mod |
| [template/](template/) | Starting point for a new mod: `CLAUDE.md`, starter docs, CI |

## Creating a new mod
Follow [template/README.md](template/README.md).
