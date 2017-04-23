## Working on a new feature
1. Create a new branch from `dev` using the `feat/` prefix (e.g. `feat/github-authentication`).
1. Implement the feature.
1. Merge to `dev` and push (Travis CI will build `dev` and merge to `master`).
1. Delete the feature branch.

## Fixing a bug
1. Create a new branch from `dev` using the `bug/` prefix (e.g. `bug/message-not-saved`).
1. Fix the bug.
1. Merge to `dev` and push (Travis CI will build `dev` and merge to `master`).
1. Delete the bug branch.