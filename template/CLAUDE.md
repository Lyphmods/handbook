# {{NAME}} — instructions for Claude

Fabric + NeoForge mod of the Lyph brand: {{PITCH}}

## Rules shared by all Lyph mods
They live in the **[Lyphmods/handbook](https://github.com/Lyphmods/handbook)** repository and apply here without exception:
- `ENGINEERING.md`: multiloader architecture (`core/` in pure Java), compatibility with other mods, updates, quality, docs, languages (docs in English, conversations with Lyphmeno in French).
- `GIT.md`: **commits and pushes in Lyphmeno's name only**, without attribution lines; messages in **Conventional Commits**; `main` always testable; `ci-check` branch.
- `BRAND.md` (naming) and `STYLE.md` (art direction and sounds, before touching visuals or sounds).

In a cloud session, also attach `Lyphmods/handbook` read-only and read it before starting. On Lyphmeno's PC, read it on GitHub or in a neighbouring clone.

## Before starting a task
1. Read `docs/TODO.md` (short view) then `docs/ROADMAP.md`: the current step.
2. Read `docs/SPEC.md` for the expected behaviour, `docs/ARCHITECTURE.md` if the task touches several modules.
3. Read `docs/DECISIONS.md` before questioning a choice.

## Modules
- `common/`: everything that doesn't depend on a loader. Package `core` = pure Java (checked by `CoreIsolationTest`); package `client` = client only.
- `fabric/`, `neoforge/`: thin. Only the loader's entry points, events, networking and registration.
- `compat/`: integrations with other mods, loaded only if they are present.

## Commands
- `./gradlew :common:test`: unit tests (fast, without Minecraft). **Run before declaring a task done.**
- `./gradlew build`: compiles the three modules, tests and jars.
- `./gradlew :fabric:runClient` / `:neoforge:runClient` (and `runServer`): launch the game (visual checks by Lyphmeno).
- Minecraft sources: those of the `common` module (NeoForm). Check a class or method rather than guessing.

## Working without Gradle (cloud session without network)
- Push to `ci-check` (`git push --force origin HEAD:ci-check`), then read the result with `gh api repos/Lyphmods/{{NAME}}/actions/runs?branch=ci-check` and the job logs (`gh api .../actions/jobs/<id>/logs`).
- API reference: the sources of Fabric API (`git clone --depth 1 -b <mc> https://github.com/FabricMC/fabric`) and NeoForge (`git clone --depth 1 -b <mc>.x https://github.com/neoforged/NeoForge`); the NeoForge patches (`patches/net/minecraft/...`) and Fabric API's mixins show the shape of vanilla methods.

## Specific to this mod
_(To be filled in as the project goes: special launch commands, pitfalls, specific rules. Create a doc in `docs/` rather than growing this file.)_

## End of task
1. `./gradlew :common:test` passes (or CI is green, in a cloud session).
2. `docs/ROADMAP.md` and `docs/TODO.md` up to date.
3. Every decision → `docs/DECISIONS.md`; every contact point with Minecraft → `docs/PORTING.md`; every mixin → `docs/COMPATIBILITY.md`.
4. What must be checked in game: tell Lyphmeno, with what to look at, **on both loaders**, and write it in `docs/IN_GAME_TESTING.md`.
