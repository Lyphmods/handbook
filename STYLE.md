# Direction artistique

_En cours de définition (2026-12-08). Les règles marquées « proposé » attendent les références visuelles pour être validées._

## Décidé
- **Pas de texture pack** : un style proche du vanilla, qui s'intègre partout, à côté du jeu de base comme des autres mods.
- **Référence positive : Create**, qui « passe parfaitement » à côté du vanilla.
- **Anti-référence : les mods aux couleurs flashy et aux formes qui ne respectent pas le cubique du jeu** (nombre de mods de RLCraft, par exemple).
- La compagne de Lyphmeno aide sur le design : planche de références, motif signature.

## Règles techniques (proposé)
- **16×16**, comme le vanilla. Create est lui aussi en 16×16 : ce n'est pas la résolution qui fait un objet « cheap », c'est l'usage des pixels.
- **Densité de pixels uniforme** : 1 pixel = 1/16 de bloc, y compris sur les modèles 3D. Pas de cubes étirés, pas de petites pièces en résolution plus fine. C'est ce qui respecte le « cubique ».
- **Matériaux pris au vanilla** : partir des teintes des matériaux du jeu (cuivre, deepslate, améthyste…) pour qu'un objet s'intègre sans effort. Couleurs légèrement désaturées ; un seul accent de couleur par objet.
- **Ombrage** : 4 à 5 nuances par matériau, du très sombre au très clair. Ombres plus froides, lumières plus chaudes (hue shifting), plutôt que la même teinte assombrie. Lumière venant du haut à gauche.
- **Contours** en teinte foncée du matériau, pas en noir. Aplats groupés plutôt que pixels de bruit.
- **Validation en contexte** : chaque texture montrée en taille réelle, dans l'inventaire et posée, à côté d'objets vanilla et d'autres mods Lyph. Un objet beau seul peut détonner dans un inventaire.

## Sons (décidé, 2026-12-11)
Décision de Lyphmeno : un mod Lyph est **immersif comme le jeu de base**. Ce qu'on fait s'entend, et les autres l'entendent comme en vanilla.
- **Entendu par tous** : une action qui fait un son en vanilla en fait un chez nous, et les joueurs autour l'entendent. Le serveur joue le son pour les autres ; le joueur qui agit l'entend tout de suite de son côté, sans attendre le serveur (`Level#playSound` avec ce joueur en entité exclue). Un son purement client n'est réservé qu'à l'interface (clic de bouton, par exemple).
- **Sons du jeu d'abord** : reprendre un son vanilla proche (longue-vue, bundle, coffre, armure…). Il est déjà dans le style, sous-titré dans toutes les langues, et les packs de ressources le changent partout.
- **Son nouveau seulement si rien ne convient** : déclaré dans `sounds.json`, avec un sous-titre (en_us et fr_fr) et la bonne catégorie de volume (`SoundSource` : joueurs, blocs, ambiance…). Format Ogg Vorbis, mono pour un son placé dans le monde.
- **Licence** : uniquement des sons libres, de préférence **CC0** (aucune obligation) ; CC-BY accepté si on crédite l'auteur. Chaque son ajouté est noté dans `docs/CREDITS.md` du dépôt : fichier, source, auteur, licence. Jamais de son pris dans un autre jeu ou un autre mod. Sources sûres : Freesound (filtre « Creative Commons 0 »), Kenney (packs audio en CC0), OpenGameArt (filtre CC0).
- **Choisir à l'oreille** : l'agent propose des sons vanilla ou des candidats avec leur lien, Lyphmeno écoute et choisit.

## Ce que l'agent sait faire, et pas
- Un agent dessine par code et vérifie le rendu par capture : il est fiable pour la palette, la silhouette, la cohérence et la déclinaison d'un style. Il est moyen pour l'ombrage fin fait main.
- Circuit réaliste : l'agent produit une base cohérente ; Lyphmeno (ou un humain) retouche les détails dans Blockbench ou Aseprite, ou décrit précisément ce qui ne va pas.
- Exemple de ce qu'on veut éviter : l'objet du Lieur de failles (LyphPortals), jugé « cheap » par manque d'ombrage, de texture et de contraste.

## À venir
- `refs/` : planche de 5 à 10 références, **une phrase par image** sur ce qui plaît.
- Mots d'ambiance, et mots contre (ce qu'on ne veut pas).
- Motif signature commun aux mods Lyph.
- Palette de la marque (fichier `.gpl` ou `.hex`).
