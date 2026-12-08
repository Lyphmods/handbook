# Le modpack Lyph

_Pas encore commencé (2026-12-08)._

## Objectif
Un gros modpack immersif et beau, dans l'esprit de Sensible MC, sur la dernière version du jeu (ère Vulkan), avec les mods Lyph et des mods tiers.

## Outil : packwiz
- Le pack est un dépôt git dans l'organisation (nom à fixer, ex. `Lyphmods/LyphPack`), géré avec [packwiz](https://packwiz.infra.link/) : chaque mod est un petit fichier `.pw.toml` (source, version, hash), pas un `.jar`.
- Commandes : `packwiz init`, `packwiz modrinth add <mod>`, `packwiz update --all`, `packwiz remove <mod>`, `packwiz modrinth export` (fichier `.mrpack` pour Prism ou le launcher Modrinth).
- Chaque ajout ou mise à jour est un commit : on revient en arrière si une mise à jour casse le pack.
- La configuration des mods (`config/`) est versionnée dans le même dépôt.
- Préférer les mods publiés sur Modrinth (export sans téléchargement manuel).

## `MODS.md` du pack
Pour chaque mod : son rôle dans le pack, sa source, sa licence, les conflits connus, et une alternative si elle existe.

## Choix du loader : ouvert
Tous les mods d'un pack partagent le même loader, donc c'est le pack qui décide.
- **Fabric** : suit les nouvelles versions en quelques heures ; écosystème des mods de performance et de rendu (Sodium, Iris).
- **NeoForge** : la plupart des gros mods de contenu, dont **Create**, que le créateur aime beaucoup (son portage Fabric officiel ne suit plus les dernières versions ; seul un portage non officiel existe).
- Méthode : lister les mods voulus, vérifier pour chacun sa version, son loader et sa licence, puis trancher. Les mods Lyph sont écrits pour pouvoir suivre l'un ou l'autre (ENGINEERING.md).

## Critères pour ajouter un mod
- Disponible sur la version du pack, et maintenu.
- Cohérent avec la direction artistique (STYLE.md) : pas de couleurs flashy, respect du cubique.
- Compatible avec le rendu du pack (Sodium, shaders) et avec les mods Lyph.
