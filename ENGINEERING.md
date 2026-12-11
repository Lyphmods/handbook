# Shared technical rules

Three requirements for every Lyph mod, because it will end up in a big modpack:
1. **Compatible with the other mods of the pack.** Checking it is part of development, not a final step.
2. **Easy to update**, ideally working as is on later versions of the game.
3. **Docs written for AI**, so an agent can resume, port or fix without asking anything again.

## Platform
- Fabric to start with (quick to follow new versions, Sodium and Iris ecosystem). Java and Minecraft version: the latest.
- **Every Lyph mod runs on Fabric and on NeoForge**, on a shared `core/` base (Lyphmeno's rule, 2026-12-08). Not the old Forge: modern content and big modpacks moved to NeoForge; to be revisited only if a mod the pack can't do without exists only for Forge. Each mod must therefore **move easily between Fabric and NeoForge** (Lyphmeno's request, 2026-12-08): a common module (`core/` logic and Minecraft code without loader API) and a thin module per loader (events, networking, registration, loader-specific mixins), following the usual "multiloader" model (Fabric Loom and ModDevGradle). No embedded third-party abstraction layer such as Architectury. A new mod starts directly from this layout; LyphPortals will move to it when ported to the next version.
- The modpack's loader will be chosen from the mods we want in it (MODPACK.md).
- A small quality-of-life addition is a LyphEssentials module, not a separate mod (see BRAND.md, rule of 2026-12-10). Each module: its own package, its switch in the configuration and its section in the repository's docs.
- **Every Lyph mod embeds LyphCore** (jar-in-jar) and declares its configuration through its API, so it shows up in the Escape-menu manager (see BRAND.md, decision of 2026-12-10). No third-party configuration library.
- **Sharing jars between Lyph mods** (LyphCore, API jars): through the public Maven repository [Lyphmods/maven](https://github.com/Lyphmods/maven) (Lyphmeno's decision, 2026-12-10). Each mod publishes its versions there from its CI; nobody writes to it by hand; a mod that depends on one declares the wanted version in `gradle.properties`. The write token is the organization secret `MAVEN_TOKEN`, reserved for public repositories (see "Public repositories" below). Rejected: copying jars into `libs/` (to be re-copied into every repository at every version), GitHub Packages (token needed even to read).

## Architecture
- `core/`: pure Java, **no `net.minecraft.*` or `net.fabricmc.*` import** (JOML allowed). All the logic that can live there lives there, with JUnit tests. This code does not move from one game version to the next.
- `src/main`: code shared by server and client; `src/client`: client only. Never a reference to the client from `src/main`.
- A thin adaptation layer is the only one touching the game.
- Data-driven content (tags, JSON recipes, configuration) rather than hard-coded.
- Rendering: through Minecraft's GPU abstraction (OpenGL and Vulkan), never direct OpenGL calls.

## Keys
- **Every key added by a mod is a game key**, rebindable by the player in Options › Controls, filed in a category named after the mod (`KeyMapping`, registered through each loader's API). Never a hard-coded key. A default key that conflicts with the game or with a target mod is changed (Lyphmeno's rule, 2026-12-10).

## Compatibility with other mods
- **Fabric API before mixins.** A mixin only as a last resort, commented with the reason no API fits. Never `@Overwrite`. Prefer MixinExtras (`@WrapOperation`, `@ModifyExpressionValue`) over `@Redirect`, which prevents other mods from changing the same spot.
- Integrations with other mods go in a `compat/` package, loaded only if the mod is present (`FabricLoader.isModLoaded`, conditional mixin plugin). Their APIs are **compile-only** dependencies: nothing is embedded.
- Each repository keeps `docs/COMPATIBILITY.md`: every mixin (target, type, reason, conflict risk), the target mods and their tested state per version.
- Default target mods: Sodium, Iris with a shader pack (reference: Bliss), ImmediatelyFast, Entity Culling, Lithium, Distant Horizons or Voxy, and the pack's mods as they come.
- A development launch with these mods (e.g. `./gradlew runShaders`), so every in-game test also tests compatibility.

## Updates
- Each repository keeps `docs/PORTING.md`: the inventory of every contact point with Minecraft (mixins, classes, methods, why), and the porting procedure an agent can follow alone.
- Versions pinned in `gradle.properties`.
- Always check a Minecraft class or method in the sources (`./gradlew genSources`) rather than guessing its name.

## Quality
- Clean code, readable over time: small single-responsibility classes, explicit names, no dead code or "just in case" code.
- Every public class has a short Javadoc saying **why** it exists.
- Duplication or temporary shortcut: fixed right away, or noted in the "Technical debt" section of the roadmap.
- `./gradlew test` passes before a task is declared done; CI runs `./gradlew build` on every push.
- Tab indentation.

## Languages
Lyphmeno's decision (2026-12-11): **everything written in a repository is in English** (code, comments, identifiers, commits, README, `CLAUDE.md`, `docs/`, handbook), because the repositories are public. **Conversations with Lyphmeno are in French.** Docs written before that date were translated on 2026-12-11. In-game text is translated through the lang files (`en_us`, `fr_fr` at least).

## AI-oriented documentation
- `CLAUDE.md` at the root: short, it points to this handbook and to `docs/`.
- `docs/README.md` indexes all of the repository's docs. At minimum: `ROADMAP.md`, `DECISIONS.md`, `ARCHITECTURE.md`, `COMPATIBILITY.md`, `PORTING.md`, `IN_GAME_TESTING.md`.
- A decision taken → an entry in `DECISIONS.md`, with the date and the reason. What is decided there does not change without Lyphmeno's agreement.
- What must be checked in game is told clearly to Lyphmeno, with what to look at, and written in `IN_GAME_TESTING.md`.
- A correction Lyphmeno had to make twice becomes a short rule in `CLAUDE.md`.
- One Claude Code session per task, then `/clear`: the docs are the memory, not the conversation history.

## Public repositories
Lyphmeno's decision (2026-12-11): Lyph repositories are **public**, under an All Rights Reserved licence (the code can be read, not reused). Reasons: free CI with no minute limit (the free plan limits private repositories to 2,000 minutes a month for the whole organization), and organization secrets usable (the free plan refuses them to private repositories). Consequences:
- Nothing personal or secret in a repository, a commit or a message (GIT.md, "No real name on GitHub"): what is pushed can be read by anyone, and a commit removed from history can still be viewed by its id.
- A secret is never written in a file: it goes into GitHub secrets (organization level preferably).
- Before making a still-private repository public, check its whole history (names, addresses, tokens) and rewrite it if needed, **before** it goes public. Done on 2026-12-11 for handbook and LyphPortals.
