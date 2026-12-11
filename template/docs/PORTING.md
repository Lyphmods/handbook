# Porting to a new Minecraft version

## Procedure
1. Update `gradle.properties`: Minecraft, NeoForm, Fabric (https://fabricmc.net/develop) and NeoForge (https://projects.neoforged.net/neoforged/neoforge).
2. `./gradlew build`: fix the compile errors, `common` first then each loader, following the inventory below.
3. Check each mixin in the new sources: does the target still exist, in the same place?
4. Go through `IN_GAME_TESTING.md` again on both loaders and the target mods of `COMPATIBILITY.md`.
5. Note in `DECISIONS.md` what changed.

## Inventory of contact points with Minecraft
| Class or method | Module | Used by | Why |
|---|---|---|---|
