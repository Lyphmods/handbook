# Portage vers une nouvelle version de Minecraft

## Procédure
1. Mettre à jour les versions dans `gradle.properties` (https://fabricmc.net/develop).
2. `./gradlew build` : corriger les erreurs de compilation en suivant l'inventaire ci-dessous.
3. Vérifier chaque mixin dans les nouvelles sources (`./gradlew genSources`) : la cible existe-t-elle encore, au même endroit ?
4. Repasser la liste de `IN_GAME_TESTING.md` et les mods cibles de `COMPATIBILITY.md`.
5. Noter dans `DECISIONS.md` ce qui a changé.

## Inventaire des points de contact avec Minecraft
| Classe ou méthode Minecraft | Utilisée par | Pourquoi |
|---|---|---|
