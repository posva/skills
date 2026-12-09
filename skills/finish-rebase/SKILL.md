---
name: finish-rebase
description: Resolve conflicts and finish the current git rebase.
disable-model-invocation: true
---

# Finish a rebase

- Never hand-merge lock files. Take either side, then run the install command (e.g. `pnpm install`) to regenerate it.
- Skip lock files when checking for leftover conflict markers:

  ```sh
  # Adapt to the project's lock file (package-lock.json, yarn.lock, ...)
  git diff --name-only --diff-filter=U | grep -v 'pnpm-lock\.yaml$'
  ```

After resolving, `git add` the files and `GIT_EDITOR=true git rebase --continue` until no rebase is in progress.
