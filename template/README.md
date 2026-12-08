# Modèle de nouveau mod Lyph

Ce dossier contient ce qu'un nouveau mod reprend tel quel. La configuration Gradle n'est pas copiée ici : elle évolue avec chaque version de Minecraft, et la plus à jour est celle du mod Lyph le plus récent (aujourd'hui [LyphPortals](https://github.com/Lyphmods/LyphPortals)).

## Étapes
1. **Le créateur** crée le dépôt vide `Lyphmods/Lyph<Nom>` (privé). Un agent ne peut pas créer de dépôt.
2. Copier le contenu de ce dossier à la racine du nouveau dépôt, y compris `.github/`.
3. Reprendre de LyphPortals : `build.gradle`, `settings.gradle`, `gradle/`, `gradlew`, `gradlew.bat`, `gradle.properties`. Retirer ce qui est propre aux portails (dépendances Sodium et Iris, `runShaders`, tâches d'assets) s'il n'en a pas besoin, et vérifier les versions sur https://fabricmc.net/develop.
4. Remplacer partout les marqueurs : `{{NAME}}` (ex. `LyphPortals`), `{{MOD_ID}}` (ex. `lyph_portals`), `{{PACKAGE}}` (ex. `io.github.lyphmods.portals`), `{{PITCH}}` (une phrase : ce que fait le mod).
5. Arborescence de départ : `src/main/java/{{PACKAGE}}/core/` (logique pure, testée), `src/main/java/{{PACKAGE}}/`, `src/client/java/{{PACKAGE}}/client/`, `src/test/java/` (JUnit sur `core/`).
6. Premier commit : `build: set up {{MOD_ID}} from the lyph template`, au nom du créateur.
7. Ajouter le mod dans `BRAND.md` du handbook.

## Contenu
| Fichier | Rôle |
|---|---|
| `CLAUDE.md` | Instructions pour les agents ; renvoie au handbook pour les règles communes |
| `docs/` | Docs de départ : index, roadmap, décisions, architecture, compatibilité, portage, tests en jeu |
| `.github/workflows/build.yml` | CI : `./gradlew build` à chaque push |
| `.github/workflows/commit-lint.yml` | CI : vérifie le format des messages et l'auteur des commits (GIT.md) |
