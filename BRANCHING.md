# How work reaches `main`

This is the owner's rule for every Maekotech / Kansaratech repository (1 Dec 2026). It applies to everyone who changes this code: developers, Codex, Claude and any other tool.

1. **Start from `dev`.** Every piece of work (a feature, a bug fix, a refactor, even a one-line change) gets its own branch made from the latest `dev`, for example `feature/khata-filter` or `fix/login-otp`.
2. **Finish and test it on that branch.** Run the project's tests before asking for a merge.
3. **Merge it into `dev` with a pull request.** Tested work may go into `dev` at any time.
4. **`dev` → `main` only when the owner says so.** The pull request from `dev` into `main` is opened and merged only on the owner's word. Nobody pushes or merges straight into `main`, and no feature branch opens a pull request into `main`.
5. **Urgent fixes take the same road, only faster:** branch → `dev` → the owner's word → `main`.
6. **Keep `dev` complete.** If anything ever reaches `main` without `dev`, merge `main` back into `dev` the same day.

## Tag every release
Every time `dev` is merged into `main` and that code goes live (a server or website deploy, a Play / App Store release), whoever did the merge creates an **annotated git tag on that `main` commit** right after it is live, and pushes it. If nothing went live (deploy failed or was rolled back), no tag.
- Apps: the store version, `v<version>+<code>`, e.g. `v1.0.0+4`.
- Servers and websites: the time it went live in IST, `live-YYYY-MM-DD-HHMM`, e.g. `live-2026-12-08-2230`.
- Tag message: what went live (PRs or main items), the checks and their results, and for an app the commit its store build came from.
- Never move or delete a tag; a later release gets its own tag.
- The tracker sheet's row for that release gets the tag name.
