# Architecture

Multiloader layout (handbook, ENGINEERING.md).

```
build-logic/   shared Gradle plugins: lyph-common, lyph-loader
common/        vanilla Minecraft (NeoForm), no loader import
  core/        pure Java (no Minecraft or loader import), tested with JUnit
  client/      client-only code (rendering, input)
  compat/      adaptations to other mods, loaded only if they are present
fabric/        entry point and Fabric-specific code
neoforge/      entry point and NeoForge-specific code
```

_(Describe each package and each important class as you go: one line, its responsibility.)_
