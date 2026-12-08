# Architecture

```
core/        Java pur (aucun import Minecraft ni Fabric), testé par JUnit
src/main     code commun serveur et client
src/client   code client uniquement (rendu, entrées)
  compat/    adaptations à d'autres mods, chargées seulement s'ils sont présents
```

_(Décrire chaque package et chaque classe importante au fur et à mesure : une ligne, sa responsabilité.)_
