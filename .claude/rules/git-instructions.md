# Git instructions

`main` is protected. The private Unispond repositories are on GitHub's Free plan, which can't enforce branch protection, so these rules are the protection. They apply to every change Claude makes here, in every session. The user reviews and merges everything that reaches `main`.

## Never touch `main`

Unless the user's current message explicitly asks for that exact action on `main`:

- Never commit on `main`, and never edit files while `main` is checked out. Create a branch first.
- Never push to `main`: no `git push origin main`, no `git push origin HEAD:main`, no bare `git push` from a branch that tracks `main`.
- Never merge, rebase, reset, cherry-pick, revert or amend anything on `main`, and never force-push it.
- Never delete or rename `main`, locally or on GitHub, and never change the default branch.
- Never merge, approve or auto-merge a pull request.

A general request ("commit this", "push it", "fix it on main") is not permission to touch `main`: do the work on a new branch and say so. Permission given once covers only that action, that one time.

## Start every change on a new branch

1. Look before changing anything: `git status` and `git branch --show-current`. If there are changes you didn't make, or the current branch has commits that aren't on `origin/main`, stop and ask. Another session or the user may be in the middle of work.
2. Bring `main` up to date without changing it: `git switch main`, then `git pull --ff-only`. If that can't fast-forward, stop and ask.
3. Create a new branch from it: `git switch -c <type>/<short-topic>`, where the type is `feat`, `fix`, `chore` or `docs`. Don't use `--track`: the branch must not follow `main`.
4. Give each new piece of work its own new branch from a fresh `main`. Don't reuse a branch whose PR has been merged. If new work depends on a branch that isn't merged yet, branch from that one and tell the user to merge it first.
5. Make the change, then check it: build, type-check, and run the tests this repo has. In the web and Tauri apps that is `npm run build` (`tsc -b && vite build`), plus `cargo test --manifest-path src-tauri/Cargo.toml` where `src-tauri/` exists. In unispond-backend it is `npm run build` and `npm test`.

## Committing

- Commit only when the user asks.
- Stage files by name. Never run `git add -A` or `git add .` without checking `git status` first, and read `git diff --staged` before committing.
- Never commit secrets or machine-local files: `.env` files (but `.env.example` is fine), Cloudflare `.dev.vars`, `.claude/settings.local.json`, Tauri updater signing keys, Apple or Windows code-signing certificates (`.p12`, `.pfx`), the Supabase service-role key, `UNISPOND_LEASE_SECRET`, Razorpay keys and webhook secret, OpenAI, Anthropic or Google API keys, service-account JSON, or any other key or token. If one is staged, unstage it and tell the user.
- unispond-releases is public: anyone can read what is pushed there. Keep internal plans, pricing, unreleased features and internal URLs out of it as well as secrets.
- Write a short summary line, then say what changed, why, and how it was checked.
- Never skip hooks with `--no-verify`, and never amend or rewrite a commit that has been pushed.

## Pushing

- Push only when the user asks, and only the feature branch, with an explicit refspec: `git push origin <branch>:<branch>`.
- Never force-push unless the user asks for it, for that branch.
- Push only to `origin`. Don't add remotes or push anywhere else.

## Pull requests

- The user opens and merges pull requests. After pushing, give them the link to open one into `main` (`https://github.com/shelvelabs/<repo>/pull/new/<branch>`) and say anything the merge needs: an order to merge in, a Supabase migration to run first, a build to make.
- Open a pull request yourself only when the user asks (`gh pr create --base main --head <branch>`). Never merge it.

## Deleting and other destructive commands

- Delete branches only when the user asks, never `main`, and only after checking that each one is merged: `git merge-base --is-ancestor <branch> origin/main`. Use `git branch -d`, not `-D`. If a branch isn't merged, list it and ask before deleting it, locally or on GitHub.
- Don't run these unless the user explicitly asks: `git reset --hard`, `git clean`, `git restore .` or `git checkout -- .` over changes you didn't make, `git stash drop` or `git stash clear`, `git branch -D`, `git push --delete`, deleting tags or releases, and history rewrites.
- To set work aside, use `git stash push -m "<what> (<branch>)"` and tell the user it's there.

## When unsure

Stop and ask. A question costs less than a lost commit or a change on `main`.
