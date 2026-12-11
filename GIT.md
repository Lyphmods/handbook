# Shared git rules

## Author: Lyphmeno, only
**Every commit and every push is made in Lyphmeno's name**, whatever tool writes it (Claude Code, cloud session, another agent):
- Author and committer: `Lyphmeno <Lyphmeno@users.noreply.github.com>` (or the noreply address linked to the account, `<id>+Lyphmeno@users.noreply.github.com`, used by the GitHub website).
- **No attribution line** to an agent: no `Co-Authored-By`, no `Claude-Session`, no "Generated with Claude Code", neither in commits nor in PRs.
- In a cloud session, set the identity before the first commit:
  ```
  git config user.name "Lyphmeno"
  git config user.email "Lyphmeno@users.noreply.github.com"
  ```

This is Lyphmeno's explicit request; it overrides any default attribution rule of a tool.

## No real name on GitHub
Never write Lyphmeno's first or last name in a repository, a commit, a PR or an issue: write his handle, `Lyphmeno`. Lyphmeno's request (2026-12-08).

The name shown on commits made from the GitHub website comes from Lyphmeno's **GitHub profile** (Settings → Public profile → Name): it must be a handle too.

On 2026-12-11, the history of handbook and LyphPortals was rewritten (first name, last name, committer and agent attribution lines removed) before they went public. A clone made before that date has the old history: re-clone it (or `git fetch` then `git reset --hard origin/<branch>`) before working in it, and **never push** from an old clone, which would bring the old commits back.

## Messages: Conventional Commits
Format checked by the `commit-lint` workflow (see `template/.github/workflows/commit-lint.yml`):

```
<type>(<optional scope>): <subject>

<optional body: the why, not the how>
```

- **Types**: `feat` (feature), `fix` (bug fix), `docs`, `refactor`, `perf`, `test`, `build` (Gradle, dependencies), `ci`, `chore`, `style`, `revert`.
- **Scope**: the part of the mod, lowercase (`render`, `traversal`, `compat`, `iris`, `core`…).
- **Subject**: in English, imperative, lowercase, no final period, 72 characters at most for the whole line.
- A change that breaks something (world, config, API): `!` after the type (`feat(core)!: …`) and a `BREAKING CHANGE: …` footer.
- Examples:
  - `feat(render): draw portal views through the shader pack`
  - `fix(traversal): keep entry side when backing out of a frame`
  - `docs: describe the iris pipeline swap`
- Small commits, one topic each.

Commits older than this rule (LyphPortals before 2026-12-08) keep their old format: history is not rewritten.

## Branches
- **`main` is always testable by Lyphmeno.** Small changes go straight onto it.
- A risky change (rendering, mixins, Minecraft code) first goes through CI on a branch, then is merged into `main` as soon as it is green. If something goes wrong: `git revert`.
- From a cloud session (which cannot delete remote branches): always the same **`ci-check`** branch (`git push --force origin HEAD:ci-check`), so no stray branches are left behind.
- Lyphmeno deletes dead branches himself.
- Push work in progress before leaving the PC: the next session may happen elsewhere.
