# Règles techniques communes

Trois exigences pour chaque mod Lyph, parce qu'il finira dans un gros modpack :
1. **Compatible avec les autres mods du pack.** La vérification fait partie du développement, pas d'une étape finale.
2. **Facile à mettre à jour**, voire fonctionnel tel quel sur les versions suivantes du jeu.
3. **Une doc pensée pour l'IA**, pour qu'un agent puisse reprendre, porter ou corriger sans rien redemander.

## Plateforme
- Fabric pour commencer (rapide à suivre les nouvelles versions, écosystème Sodium et Iris). Java et version de Minecraft : les plus récentes.
- **Tous les mods Lyph tournent sur Fabric et sur NeoForge**, sur une base `core/` commune (règle de Lyphmeno, 2026-12-08). Pas l'ancien Forge : le contenu moderne et les gros modpacks sont passés à NeoForge ; à revoir seulement si un mod indispensable au pack n'existe que pour Forge. Chaque mod doit donc **passer facilement de Fabric à NeoForge** (demande de Lyphmeno, 2026-12-08) : un module commun (logique `core/` et code Minecraft sans API de loader) et un module fin par loader (événements, réseau, enregistrements, mixins propres au loader), sur le modèle « multiloader » courant (Fabric Loom et ModDevGradle). Pas de couche d'abstraction tierce embarquée comme Architectury. Un nouveau mod part directement de cette organisation ; LyphPortals y passera au portage vers la prochaine version.
- Le loader du modpack sera choisi d'après les mods qu'on veut y mettre (MODPACK.md).
- Un petit ajout de confort est un module de LyphEssentials, pas un mod à part (voir BRAND.md, règle du 2026-12-10). Chaque module : son package, son interrupteur dans la configuration et sa section dans la doc du dépôt.
- **Chaque mod Lyph embarque LyphCore** (jar-in-jar) et déclare sa configuration par son API, pour apparaître dans le gestionnaire du menu Échap (voir BRAND.md, décision du 2026-12-10). Pas de bibliothèque de configuration tierce.
- **Partage de jars entre mods Lyph** (LyphCore, jars d'API) : par le dépôt Maven public [Lyphmods/maven](https://github.com/Lyphmods/maven) (décision de Lyphmeno, 2026-12-10). Chaque mod y publie ses versions depuis sa CI ; personne n'y écrit à la main ; un mod qui en dépend déclare la version voulue dans `gradle.properties`. Le jeton d'écriture est le secret d'organisation `MAVEN_TOKEN`, réservé aux dépôts publics (voir « Dépôts publics » ci-dessous). Écarté : copier les jars dans `libs/` (à recopier dans chaque dépôt à chaque version), GitHub Packages (jeton même pour lire).

## Architecture
- `core/` : Java pur, **aucun import `net.minecraft.*` ni `net.fabricmc.*`** (JOML autorisé). Toute la logique qui peut y vivre y vit, avec des tests JUnit. Ce code ne bouge pas d'une version du jeu à l'autre.
- `src/main` : code commun serveur et client ; `src/client` : client uniquement. Jamais de référence au client depuis `src/main`.
- Une couche d'adaptation mince est la seule à toucher le jeu.
- Contenu piloté par données (tags, recettes JSON, configuration) plutôt que codé en dur.
- Rendu : par l'abstraction GPU de Minecraft (OpenGL et Vulkan), jamais d'appels OpenGL directs.

## Touches
- **Toute touche ajoutée par un mod est une touche du jeu**, modifiable par le joueur dans Options › Commandes, rangée dans une catégorie au nom du mod (`KeyMapping`, enregistré par l'API de chaque loader). Jamais de touche codée en dur. Une touche par défaut qui entre en conflit avec le jeu ou avec un mod cible est changée (règle de Lyphmeno, 2026-12-10).

## Compatibilité avec les autres mods
- **Fabric API avant les mixins.** Un mixin seulement en dernier recours, commenté avec la raison pour laquelle aucune API ne convient. Jamais `@Overwrite`. Préférer MixinExtras (`@WrapOperation`, `@ModifyExpressionValue`) à `@Redirect`, qui empêche les autres mods de modifier le même endroit.
- Intégrations avec d'autres mods dans un package `compat/`, chargé seulement si le mod est présent (`FabricLoader.isModLoaded`, plugin de mixins conditionnel). Leurs API en dépendance de **compilation seulement** : rien n'est embarqué.
- Chaque dépôt tient `docs/COMPATIBILITY.md` : chaque mixin (cible, type, raison, risque de conflit), les mods cibles et leur état testé par version.
- Mods cibles par défaut : Sodium, Iris avec un pack de shaders (référence : Bliss), ImmediatelyFast, Entity Culling, Lithium, Distant Horizons ou Voxy, et les mods du pack au fur et à mesure.
- Un lancement de développement avec ces mods (ex. `./gradlew runShaders`), pour que chaque test en jeu teste aussi la compatibilité.

## Mises à jour
- Chaque dépôt tient `docs/PORTING.md` : l'inventaire de chaque point de contact avec Minecraft (mixins, classes, méthodes, pourquoi), et la procédure de portage qu'un agent peut suivre seul.
- Versions épinglées dans `gradle.properties`.
- Toujours vérifier une classe ou une méthode de Minecraft dans les sources (`./gradlew genSources`) plutôt que de deviner son nom.

## Qualité
- Code propre et lisible sur la durée : petites classes à une responsabilité, noms explicites, pas de code mort ni de code « au cas où ».
- Chaque classe publique a une Javadoc courte qui dit **pourquoi** elle existe.
- Duplication ou raccourci temporaire : corrigé tout de suite, ou noté dans la section « Dette technique » de la roadmap.
- `./gradlew test` passe avant de déclarer une tâche finie ; la CI lance `./gradlew build` à chaque push.
- Code, commentaires et noms en anglais ; docs en français ; indentation par tabulations.

## Documentation pensée pour l'IA
- `CLAUDE.md` à la racine : court, il renvoie vers ce handbook et vers `docs/`.
- `docs/README.md` indexe toute la doc du dépôt. Au minimum : `ROADMAP.md`, `DECISIONS.md`, `ARCHITECTURE.md`, `COMPATIBILITY.md`, `PORTING.md`, `IN_GAME_TESTING.md`.
- Une décision prise → une entrée dans `DECISIONS.md`, avec la date et la raison. Ce qui y est décidé ne se change pas sans accord de Lyphmeno.
- Ce qui doit être vérifié en jeu est dit clairement à Lyphmeno, avec quoi regarder, et écrit dans `IN_GAME_TESTING.md`.
- Une correction que Lyphmeno a dû faire deux fois devient une règle courte dans `CLAUDE.md`.
- Une session de Claude Code par tâche, puis `/clear` : la doc sert de mémoire, pas l'historique de la conversation.

## Dépôts publics
Décision de Lyphmeno (2026-12-11) : les dépôts Lyph sont **publics**, sous licence All Rights Reserved (le code se lit, il ne se réutilise pas). Raisons : CI gratuite et sans limite de minutes (le plan gratuit limite les dépôts privés à 2 000 minutes par mois pour toute l'organisation), et secrets d'organisation utilisables (le plan gratuit les refuse aux dépôts privés). Conséquences :
- Rien de personnel ni de secret dans un dépôt, un commit ou un message (GIT.md, « Pas de prénom sur GitHub ») : ce qui est poussé est lisible par tous, et un commit retiré de l'historique reste consultable par son identifiant.
- Un secret ne s'écrit jamais dans un fichier : il va dans les secrets GitHub (organisation de préférence).
- Avant de rendre public un dépôt resté privé, vérifier tout son historique (noms, adresses, jetons) et le réécrire si besoin, **avant** le passage en public. Fait le 2026-12-11 pour handbook et LyphPortals.
