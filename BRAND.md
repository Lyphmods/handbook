# Marque Lyph

Lyph regroupe les mods Minecraft de Lyphmeno (Lyphmeno), sur le modèle des développeurs qui publient plusieurs mods sous un même nom (Alex's Mobs…). Objectif final : un **gros modpack immersif** réunissant les mods Lyph et des mods tiers (voir MODPACK.md).

## Les mods
| Mod | Dépôt | État |
|---|---|---|
| LyphPortals | [Lyphmods/LyphPortals](https://github.com/Lyphmods/LyphPortals) | **En pause** (2026-12-08) jusqu'à la version de Minecraft qui ajoutera la nouvelle dimension annoncée pour 2027, probablement la version jouée ; voir son docs/TODO.md |
| LyphBackpack | [Lyphmods/LyphBackpack](https://github.com/Lyphmods/LyphBackpack) | En développement (2026-12-08), Minecraft 26.3 ; spécification dans son docs/SPEC.md : sac à dos porté sur le dos, posable ; améliorations sur un thème propre (améthyste ?) plutôt que fer, diamant, netherite. Porte un sac de couchage si LyphSleepingBag est installé (dépendance optionnelle). Premier mod Fabric + NeoForge dès le départ |
| LyphSleepingBag | [Lyphmods/LyphSleepingBag](https://github.com/Lyphmods/LyphSleepingBag) | En développement (2026-12-09), Minecraft 26.3 ; spécification dans son docs/SPEC.md : sac de couchage en 16 couleurs, pour dormir n'importe où et passer la nuit sans changer son point de réapparition. Autonome ; LyphBackpack l'accroche sur le sac s'il est présent, par une API publique |

## Petits mods de confort : LyphEssentials
Règle de Lyphmeno (2026-12-10) : un **petit ajout de confort** (quelques classes, sans nouveaux blocs, objets ni textures) ne prend pas son propre dépôt. Il devient un **module de LyphEssentials** (dépôt `Lyphmods/LyphEssentials`, mod ID `lyph_essentials`), qu'on active ou désactive dans la configuration, sur le modèle de Quark. Un ajout qui prend de l'ampleur (blocs, objets, textures, API dont d'autres mods dépendent) a son propre dépôt `Lyphmods/Lyph<Nom>`, comme LyphSleepingBag. Raison : le montage Fabric + NeoForge et les docs obligatoires coûtent plus cher que le code d'un petit mod.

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
- Une bibliothèque partagée, **seulement** quand deux mods auront vraiment du code en commun.
