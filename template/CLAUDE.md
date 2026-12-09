# {{NAME}} — instructions pour Claude

Mod Fabric + NeoForge de la marque Lyph : {{PITCH}}

## Règles communes à tous les mods Lyph
Elles vivent dans le dépôt **[Lyphmods/handbook](https://github.com/Lyphmods/handbook)** et s'appliquent ici sans exception :
- `ENGINEERING.md` : architecture multiloader (`core/` en Java pur), compatibilité avec les autres mods, mises à jour, qualité, doc.
- `GIT.md` : **commits et push au nom de Lyphmeno uniquement**, sans ligne d'attribution ; messages en **Conventional Commits** ; `main` toujours testable ; branche `ci-check`.
- `BRAND.md` (nommage) et `STYLE.md` (direction artistique, avant de toucher aux visuels).

Dans une session cloud, rattacher aussi `Lyphmods/handbook` en lecture et le lire avant de commencer. Sur le PC de Lyphmeno, le lire sur GitHub ou dans un clone voisin.

## Avant de commencer une tâche
1. Lire `docs/TODO.md` (vue courte) puis `docs/ROADMAP.md` : l'étape en cours.
2. Lire `docs/SPEC.md` pour le comportement attendu, `docs/ARCHITECTURE.md` si la tâche touche à plusieurs modules.
3. Lire `docs/DECISIONS.md` avant de remettre en cause un choix.

## Modules
- `common/` : tout ce qui ne dépend pas d'un loader. Package `core` = Java pur (vérifié par `CoreIsolationTest`) ; package `client` = client uniquement.
- `fabric/`, `neoforge/` : minces. Seulement les entrées du loader, ses événements, son réseau et ses enregistrements.
- `compat/` : intégrations avec d'autres mods, chargées seulement s'ils sont présents.

## Commandes
- `./gradlew :common:test` : tests unitaires (rapides, sans Minecraft). **À lancer avant de déclarer une tâche finie.**
- `./gradlew build` : compilation des trois modules, tests et jars.
- `./gradlew :fabric:runClient` / `:neoforge:runClient` (et `runServer`) : lancer le jeu (vérifications visuelles par Lyphmeno).
- Sources de Minecraft : celles du module `common` (NeoForm). Vérifier une classe ou une méthode plutôt que deviner.

## Travailler sans pouvoir lancer Gradle (session cloud sans réseau)
- Pousser sur `ci-check` (`git push --force origin HEAD:ci-check`), puis lire le résultat avec `gh api repos/Lyphmods/{{NAME}}/actions/runs?branch=ci-check` et les logs des jobs (`gh api .../actions/jobs/<id>/logs`).
- Référence d'API : les sources de Fabric API (`git clone --depth 1 -b <mc> https://github.com/FabricMC/fabric`) et de NeoForge (`git clone --depth 1 -b <mc>.x https://github.com/neoforged/NeoForge`) ; les patchs NeoForge (`patches/net/minecraft/...`) et les mixins de Fabric API montrent la forme des méthodes vanilla.

## Ce qui est propre à ce mod
_(À compléter au fil du projet : commandes de lancement particulières, pièges, règles spécifiques. Créer un doc dans `docs/` plutôt que d'allonger ce fichier.)_

## Fin de tâche
1. `./gradlew :common:test` passe (ou la CI est verte, en session cloud).
2. `docs/ROADMAP.md` et `docs/TODO.md` à jour.
3. Toute décision → `docs/DECISIONS.md` ; tout point de contact avec Minecraft → `docs/PORTING.md` ; tout mixin → `docs/COMPATIBILITY.md`.
4. Ce qui doit être vérifié en jeu : le dire à Lyphmeno, avec quoi regarder, **sur les deux loaders**, et l'écrire dans `docs/IN_GAME_TESTING.md`.
