# Modèle de nouveau mod Lyph

Ce dossier contient ce qu'un nouveau mod reprend tel quel. Tous les mods Lyph tournent sur **Fabric et NeoForge** (ENGINEERING.md), en organisation multiloader :

```
build-logic/   plugins Gradle partagés (lyph-common, lyph-loader)
common/        Minecraft vanilla (NeoForm), aucun import de loader ; package core = Java pur
fabric/        point d'entrée et code propre à Fabric (Fabric Loom)
neoforge/      point d'entrée et code propre à NeoForge (ModDevGradle)
```

La configuration Gradle n'est pas copiée ici : elle évolue avec chaque version de Minecraft, et la plus à jour est celle du mod Lyph multiloader le plus récent (aujourd'hui [LyphBackpack](https://github.com/Lyphmods/LyphBackpack), 2026-12-08).

## Étapes
1. **Lyphmeno** crée le dépôt vide `Lyphmods/Lyph<Nom>` (public : ENGINEERING.md, « Dépôts publics »). Un agent ne peut pas créer de dépôt.
2. Copier le contenu de ce dossier à la racine du nouveau dépôt, y compris `.github/`.
3. Reprendre de LyphBackpack : `settings.gradle`, `build.gradle`, `gradle.properties`, `build-logic/`, `gradle/`, `gradlew`, `gradlew.bat`, `.gitignore`, `.gitattributes`, et les `build.gradle` de `common/`, `fabric/`, `neoforge/`. Vérifier les versions (https://fabricmc.net/develop, https://projects.neoforged.net/neoforged/neoforge, NeoForm pour `common`) : la dernière version de Minecraft **disponible sur les deux loaders**.
4. Remplacer partout les marqueurs (y compris dans `.github/smoke-server.sh`) : `{{NAME}}` (ex. `LyphBackpack`), `{{MOD_ID}}` (ex. `lyph_backpack`), `{{PACKAGE}}` (ex. `io.github.lyphmods.backpack`), `{{PITCH}}` (une phrase : ce que fait le mod).
5. Arborescence de départ :
   - `common/src/main/java/{{PACKAGE}}/` : `<Nom>.java` (identifiant, journal, `init()`) ; `core/` (Java pur) ; `client/` (client uniquement).
   - `common/src/test/java/{{PACKAGE}}/core/` : tests JUnit, dont `CoreIsolationTest` repris de LyphBackpack (vérifie que `core` n'importe ni Minecraft ni un loader).
   - `fabric/src/main/java/{{PACKAGE}}/fabric/` + `fabric.mod.json` ; `neoforge/src/main/java/{{PACKAGE}}/neoforge/` + `META-INF/neoforge.mods.toml`.
6. Si le dépôt est vide, pousser d'abord les docs sur `main` (`docs: …`) avec `commit-lint.yml` seulement (sans Gradle, `build.yml` serait rouge), puis la configuration Gradle et `build.yml` sur `ci-check` (`build: set up the fabric and neoforge multiloader build`), et la fusionner dans `main` quand la CI est verte sur les deux loaders. Commits au nom de Lyphmeno (GIT.md).
7. Ajouter le mod dans `BRAND.md` du handbook.

## Contenu
| Fichier | Rôle |
|---|---|
| `CLAUDE.md` | Instructions pour les agents ; renvoie au handbook pour les règles communes |
| `docs/` | Docs de départ : index, vue courte, roadmap, décisions, architecture, compatibilité, portage, tests en jeu. Ajouter `SPEC.md` (comportement et cas limites) avant de coder |
| `.github/workflows/build.yml` | CI : un job par loader (`:common:build :<loader>:build`, puis démarrage d'un serveur) à chaque push |
| `.github/smoke-server.sh` | CI : démarre un serveur dédié sur chaque loader et échoue s'il n'atteint pas « Done » ou si son journal signale une erreur du mod (enregistrement, états de blocs, JSON) ; ajouté le 2026-12-09 avec LyphSleepingBag |
| `.github/workflows/commit-lint.yml` | CI : vérifie le format des messages et l'auteur des commits (GIT.md) |
