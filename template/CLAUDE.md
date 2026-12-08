# {{NAME}} — instructions pour Claude

Mod Fabric de la marque Lyph : {{PITCH}}

## Règles communes à tous les mods Lyph
Elles vivent dans le dépôt **[Lyphmods/handbook](https://github.com/Lyphmods/handbook)** et s'appliquent ici sans exception :
- `ENGINEERING.md` : architecture (`core/` en Java pur), compatibilité avec les autres mods, mises à jour, qualité, doc.
- `GIT.md` : **commits et push au nom du créateur uniquement**, sans ligne d'attribution ; messages en **Conventional Commits** ; `main` toujours testable ; branche `ci-check`.
- `BRAND.md` (nommage) et `STYLE.md` (direction artistique, avant de toucher aux visuels).

Dans une session cloud, rattacher aussi `Lyphmods/handbook` en lecture et le lire avant de commencer. Sur le PC du créateur, le lire sur GitHub ou dans un clone voisin.

## Avant de commencer une tâche
1. Lire `docs/ROADMAP.md` : l'étape en cours et ce qui reste à faire.
2. Lire `docs/ARCHITECTURE.md` si la tâche touche à plusieurs packages.
3. Lire `docs/DECISIONS.md` avant de remettre en cause un choix.

## Commandes
- `./gradlew test` : tests unitaires (rapides, sans Minecraft). **À lancer avant de déclarer une tâche finie.**
- `./gradlew build` : compilation complète, tests et jar.
- `./gradlew genSources` : sources de Minecraft, pour vérifier une classe ou une méthode plutôt que deviner.
- `./gradlew runClient` / `runServer` : lancer le jeu (vérifications visuelles par le créateur).

## Ce qui est propre à ce mod
_(À compléter au fil du projet : commandes de lancement particulières, pièges, règles spécifiques. Créer un doc dans `docs/` plutôt que d'allonger ce fichier.)_

## Fin de tâche
1. `./gradlew test` passe.
2. `docs/ROADMAP.md` à jour.
3. Toute décision d'architecture → `docs/DECISIONS.md`.
4. Ce qui doit être vérifié en jeu : le dire au créateur, avec quoi regarder, et l'écrire dans `docs/IN_GAME_TESTING.md`.
