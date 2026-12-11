# Marque Lyph

Lyph regroupe les mods Minecraft de Lyphmeno (Lyphmeno), sur le modèle des développeurs qui publient plusieurs mods sous un même nom (Alex's Mobs…). Objectif final : un **gros modpack immersif** réunissant les mods Lyph et des mods tiers (voir MODPACK.md).

## Les mods
| Mod | Dépôt | État |
|---|---|---|
| LyphCore | [Lyphmods/LyphCore](https://github.com/Lyphmods/LyphCore) | En développement (2026-12-10), Minecraft 26.3 : bibliothèque commune embarquée dans chaque mod Lyph (configuration, gestionnaire de mods dans le menu Échap, voir plus bas). Configuration, synchronisation et gestionnaire codés, CI verte ; à vérifier en jeu. Version 0.1.0 publiée dans Lyphmods/maven (2026-12-11) ; une nouvelle version part dès que `version` monte sur `main`. Intégration dans un mod : son docs/API.md |
| LyphEssentials | [Lyphmods/LyphEssentials](https://github.com/Lyphmods/LyphEssentials) | En développement (2026-12-11), Minecraft 26.3 : petits ajouts de confort en modules. Premier module, la poubelle : codé, CI verte, LyphCore 0.1.0 embarqué et chargé sur les deux loaders ; à vérifier en jeu. Prochain module : le zoom |
| LyphPortals | [Lyphmods/LyphPortals](https://github.com/Lyphmods/LyphPortals) | **En pause** (2026-12-08) jusqu'à la version de Minecraft qui ajoutera la nouvelle dimension annoncée pour 2027, probablement la version jouée ; voir son docs/TODO.md |
| LyphBackpack | [Lyphmods/LyphBackpack](https://github.com/Lyphmods/LyphBackpack) | En développement, Minecraft 26.3 ; spécification dans son docs/SPEC.md. Codé, CI verte sur les deux loaders, à vérifier en jeu (2026-12-11) : sac à dos objet, posé, porté sur le dos (touche B) et dessiné sur le dos ; emplacements spécialisés longue-vue (zoom en maintenant C, options dans LyphCore 0.1.0 embarqué) et lanterne (pendue au sac ; éclaire posé, et porté avec LambDynamicLights). À venir : sac de couchage si LyphSleepingBag est installé (dépendance optionnelle, attend son jar d'API dans Lyphmods/maven), mods d'emplacements, améliorations sur un thème propre (améthyste ?) plutôt que fer, diamant, netherite. Premier mod Fabric + NeoForge dès le départ |
| LyphSleepingBag | [Lyphmods/LyphSleepingBag](https://github.com/Lyphmods/LyphSleepingBag) | En développement (2026-12-09), Minecraft 26.3 ; spécification dans son docs/SPEC.md : sac de couchage en 16 couleurs, pour dormir n'importe où et passer la nuit sans changer son point de réapparition. Autonome ; LyphBackpack l'accroche sur le sac s'il est présent, par une API publique |

## LyphCore : bibliothèque commune et gestionnaire de mods
Décision de Lyphmeno (2026-12-10) : `Lyphmods/LyphCore` (mod ID `lyph_core`) est la bibliothèque commune à tous les mods Lyph. Rôle, et rien d'autre tant que deux mods n'ont pas besoin d'autre chose :
- la configuration de chaque mod Lyph ;
- un bouton « Lyph » dans le menu Échap, qui ouvre un gestionnaire listant les mods Lyph installés et leurs options ;
- la synchronisation serveur → client des réglages.

Trois sortes d'options dans le gestionnaire :
1. **Client** (affichage, sons…) : chaque joueur décide pour lui, effet immédiat.
2. **Gameplay serveur** (ex. la tombe) : le propriétaire du monde décide pour tous ; en solo c'est le joueur, sur un serveur seul un op peut les changer (grisées pour les autres).
3. **Contenu enregistré** (blocs, objets) : ne se retire pas en partie ; au plus on coupe sa recette ou son comportement. Le désinstaller, c'est retirer le `.jar`.

Chaque mod Lyph **embarque** LyphCore (jar-in-jar, Fabric et NeoForge) : le joueur n'a rien à installer en plus, et le loader garde la version la plus récente quand plusieurs mods l'embarquent. Son API ne fait donc qu'ajouter entre deux versions, jamais retirer ni changer (sinon version majeure et `BREAKING CHANGE`). Raison : un menu unique pour tous les mods Lyph, même installés seuls, sans l'erreur « dépendance manquante » des bibliothèques à télécharger à part.

## Petits mods de confort : LyphEssentials
Règle de Lyphmeno (2026-12-10) : un **petit ajout de confort** (quelques classes, sans nouveaux blocs, objets ni textures) ne prend pas son propre dépôt. Il devient un **module de LyphEssentials** (dépôt `Lyphmods/LyphEssentials`, mod ID `lyph_essentials`), qu'on active ou désactive dans la configuration, sur le modèle de Quark. Un ajout qui prend de l'ampleur (blocs, objets, textures, API dont d'autres mods dépendent) a son propre dépôt `Lyphmods/Lyph<Nom>`, comme LyphSleepingBag. Raison : le montage Fabric + NeoForge et les docs obligatoires coûtent plus cher que le code d'un petit mod.

Liste de Lyphmeno (2026-12-11), classée selon cette règle :
- **Modules de LyphEssentials** : poubelle (une amélioration « poubelle » pour LyphBackpack plus tard).
- **Dans LyphBackpack** (décision de Lyphmeno, 2026-12-11) : un emplacement longue-vue, qui donne le zoom tant qu'elle y est rangée, et un emplacement lanterne, à côté de l'emplacement sac de couchage.
- **Mods à part** (blocs, objets ou textures) : la tombe (LyphGraves, nom provisoire) ; un système de tri complet (tri, tout déplacer, vider dans les coffres proches selon des catégories modifiables, coffres assignés à une catégorie : LyphSorting, nom provisoire) ; un artefact de stockage d'expérience dans la direction artistique Lyph (à regrouper avec d'autres artefacts s'il y en a).

Idée (2026-12-08) : des mods Lyph « de base » (essentials), dont une **tombe** qui protège l'inventaire à la mort ; LyphBackpack laisse donc tomber le sac à la mort, comme un objet.

Idée en cours : refaire des mods appréciés qui ne sont plus disponibles sur les versions récentes ou pas sur le bon loader. Avant d'en reprendre un, **vérifier sa licence** : une licence libre (MIT, LGPL, MPL…) permet de le porter ; « All Rights Reserved » interdit de reprendre son code ou ses textures, on recode alors l'idée de zéro, avec nos propres assets.

## Conventions de nommage
| Élément | Convention | Exemple |
|---|---|---|
| Nom affiché | `Lyph<Nom>` | LyphPortals |
| Dépôt GitHub | `Lyphmods/Lyph<Nom>` | Lyphmods/LyphPortals |
| Mod ID | `lyph_<nom>` (minuscules, tiret bas) | `lyph_portals` |
| Package Java | `io.github.lyphmods.<nom>` (ou un domaine, si Lyphmeno en achète un) | `io.github.lyphmods.portals` |
| Fichier jar | `lyph_<nom>-<version>+<mc>` | `lyph_portals-0.1.0+26.2.jar` |

Le mod ID se fixe **avant toute sortie** : le changer ensuite change l'identifiant de tous les objets et blocs, et les mondes existants les perdent.

## Plus tard
- Organisation « Lyph » sur Modrinth, qui regroupe les mods et le pack.
- Une icône commune déclinée par mod, et un motif signature (voir STYLE.md).
