# Template for a new Lyph mod

This folder holds what a new mod takes as is. Every Lyph mod runs on **Fabric and NeoForge** (ENGINEERING.md), in a multiloader layout:

```
build-logic/   shared Gradle plugins (lyph-common, lyph-loader)
common/        vanilla Minecraft (NeoForm), no loader import; package core = pure Java
fabric/        entry point and Fabric-specific code (Fabric Loom)
neoforge/      entry point and NeoForge-specific code (ModDevGradle)
```

The Gradle configuration is not copied here: it changes with every Minecraft version, and the most up-to-date one is that of the most recent multiloader Lyph mod (currently [LyphBackpack](https://github.com/Lyphmods/LyphBackpack), 2026-12-08).

## Steps
1. **Lyphmeno** creates the empty repository `Lyphmods/Lyph<Name>` (public: ENGINEERING.md, "Public repositories"). An agent cannot create a repository.
2. Copy the contents of this folder to the root of the new repository, `.github/` included.
3. Take from LyphBackpack: `settings.gradle`, `build.gradle`, `gradle.properties`, `build-logic/`, `gradle/`, `gradlew`, `gradlew.bat`, `.gitignore`, `.gitattributes`, and the `build.gradle` files of `common/`, `fabric/`, `neoforge/`. Check the versions (https://fabricmc.net/develop, https://projects.neoforged.net/neoforged/neoforge, NeoForm for `common`): the latest Minecraft version **available on both loaders**.
4. Replace the markers everywhere (including in `.github/smoke-server.sh`): `{{NAME}}` (e.g. `LyphBackpack`), `{{MOD_ID}}` (e.g. `lyph_backpack`), `{{PACKAGE}}` (e.g. `io.github.lyphmods.backpack`), `{{PITCH}}` (one sentence: what the mod does).
5. Starting tree:
   - `common/src/main/java/{{PACKAGE}}/`: `<Name>.java` (id, logger, `init()`); `core/` (pure Java); `client/` (client only).
   - `common/src/test/java/{{PACKAGE}}/core/`: JUnit tests, including `CoreIsolationTest` taken from LyphBackpack (checks that `core` imports neither Minecraft nor a loader).
   - `fabric/src/main/java/{{PACKAGE}}/fabric/` + `fabric.mod.json`; `neoforge/src/main/java/{{PACKAGE}}/neoforge/` + `META-INF/neoforge.mods.toml`.
6. If the repository is empty, first push the docs to `main` (`docs: …`) with `commit-lint.yml` only (without Gradle, `build.yml` would be red), then the Gradle configuration and `build.yml` to `ci-check` (`build: set up the fabric and neoforge multiloader build`), and merge it into `main` when CI is green on both loaders. Commits in Lyphmeno's name (GIT.md).
7. Add the mod to the handbook's `BRAND.md`.

## Contents
| File | Role |
|---|---|
| `CLAUDE.md` | Instructions for agents; points to the handbook for shared rules |
| `docs/` | Starter docs: index, short view, roadmap, decisions, architecture, compatibility, porting, in-game tests. Add `SPEC.md` (behaviour and edge cases) before coding |
| `.github/workflows/build.yml` | CI: one job per loader (`:common:build :<loader>:build`, then a server start) on every push |
| `.github/smoke-server.sh` | CI: starts a dedicated server on each loader and fails if it doesn't reach "Done" or if its log reports a mod error (registration, block states, JSON); added on 2026-12-09 with LyphSleepingBag |
| `.github/workflows/commit-lint.yml` | CI: checks the message format and the author of commits (GIT.md) |
