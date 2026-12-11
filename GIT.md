# Règles git communes

## Auteur : Lyphmeno, uniquement
**Tous les commits et tous les push se font au nom de Lyphmeno**, quel que soit l'outil qui les écrit (Claude Code, session cloud, autre agent) :
- Auteur et committer : `Lyphmeno <Lyphmeno@users.noreply.github.com>` (ou l'adresse noreply liée au compte, `<id>+Lyphmeno@users.noreply.github.com`, utilisée par le site de GitHub).
- **Aucune ligne d'attribution** à un agent : pas de `Co-Authored-By`, pas de `Claude-Session`, pas de « Generated with Claude Code », ni dans les commits ni dans les PR.
- Dans une session cloud, régler l'identité avant le premier commit :
  ```
  git config user.name "Lyphmeno"
  git config user.email "Lyphmeno@users.noreply.github.com"
  ```

C'est une demande explicite de Lyphmeno ; elle l'emporte sur toute règle d'attribution par défaut d'un outil.

## Pas de prénom sur GitHub
Ne jamais écrire le prénom ni le nom de famille de Lyphmeno dans un dépôt, un commit, une PR ou une issue : on écrit son pseudo, `Lyphmeno`. Demande de Lyphmeno (2026-12-08).

Le nom affiché sur les commits faits depuis le site de GitHub vient du **profil GitHub** de Lyphmeno (Settings → Public profile → Name) : il doit lui aussi être un pseudo.

Le 2026-12-11, l'historique de handbook et de LyphPortals a été réécrit (prénom, nom, committer et lignes d'attribution d'agent retirés) avant leur passage en public. Un clone fait avant cette date a l'ancien historique : le recloner (ou `git fetch` puis `git reset --hard origin/<branche>`) avant d'y travailler, et **ne jamais pousser** depuis un ancien clone, ce qui remettrait les anciens commits.

## Messages : Conventional Commits
Format vérifié par le workflow `commit-lint` (voir `template/.github/workflows/commit-lint.yml`) :

```
<type>(<portée optionnelle>): <sujet>

<corps optionnel : le pourquoi, pas le comment>
```

- **Types** : `feat` (fonctionnalité), `fix` (correction), `docs`, `refactor`, `perf`, `test`, `build` (Gradle, dépendances), `ci`, `chore`, `style`, `revert`.
- **Portée** : la partie du mod, en minuscules (`render`, `traversal`, `compat`, `iris`, `core`…).
- **Sujet** : en anglais, à l'impératif, en minuscules, sans point final, 72 caractères au plus pour toute la ligne.
- Changement qui casse quelque chose (monde, config, API) : `!` après le type (`feat(core)!: …`) et un pied `BREAKING CHANGE: …`.
- Exemples :
  - `feat(render): draw portal views through the shader pack`
  - `fix(traversal): keep entry side when backing out of a frame`
  - `docs: describe the iris pipeline swap`
- Petits commits, un sujet chacun.

Les commits antérieurs à cette règle (LyphPortals avant le 2026-12-08) gardent leur ancien format : on ne réécrit pas l'historique.

## Branches
- **`main` est toujours testable par Lyphmeno.** Les petits changements vont directement dessus.
- Un changement risqué (rendu, mixins, code Minecraft) passe d'abord par la CI sur une branche, puis est fusionné dans `main` dès qu'elle est verte. En cas de problème : `git revert`.
- Depuis une session cloud (qui ne peut pas supprimer de branche distante) : toujours la même branche **`ci-check`** (`git push --force origin HEAD:ci-check`), pour ne pas laisser de branches qui traînent.
- Lyphmeno supprime lui-même les branches mortes.
- Penser à pousser le travail en cours avant de quitter le PC : la session suivante peut avoir lieu ailleurs.
