# How work reaches `main`

This is the owner's rule for every Maekotech / Kansaratech repository (1 Dec 2026). It applies to everyone who changes this code: developers, Codex, Claude and any other tool.

1. **Start from `dev`.** Every piece of work (a feature, a bug fix, a refactor, even a one-line change) gets its own branch made from the latest `dev`, for example `feature/khata-filter` or `fix/login-otp`.
2. **Finish and test it on that branch.** Run the project's tests before asking for a merge.
3. **Merge it into `dev` with a pull request.** Tested work may go into `dev` at any time.
4. **`dev` → `main` only when the owner says so.** The pull request from `dev` into `main` is opened and merged only on the owner's word. Nobody pushes or merges straight into `main`, and no feature branch opens a pull request into `main`.
5. **Urgent fixes take the same road, only faster:** branch → `dev` → the owner's word → `main`.
6. **Keep `dev` complete.** If anything ever reaches `main` without `dev`, merge `main` back into `dev` the same day.
