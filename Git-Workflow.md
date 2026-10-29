# Git Workflow

There are **three places** where this project lives:

| What | Where | Remote name |
|---|---|---|
| Code (the project repo) | `github.com/Mesima-co-op/ai_cli_workstation` | `origin` |
| This wiki (a separate repo) | `github.com/Mesima-co-op/ai_cli_workstation.wiki` | its own `origin` |
| Personal mirror of the code | a personal repo | `personal` |

Features, issues and pull requests happen in the org. The personal repo is kept up to date by hand.

```mermaid
flowchart LR
  L[local clone] -- "git push origin feature/x" --> O[(org code repo)]
  O -- "pull request, merge" --> O
  O -- "git pull origin main" --> L
  L -- "git push personal main" --> P[(personal mirror)]
  LW[local wiki clone] -- "git push origin master" --> W[(org wiki repo)]
```

## Suggested folder layout

Keep the two clones side by side:

```text
ai_cli_project/
  Ai_Cli_workstation/          <- code (branches: main, feature/..., docs/...)
  ai_cli_workstation.wiki/     <- wiki (branch: master)
```

## One-time setup: code repo

```powershell
git clone https://github.com/Mesima-co-op/ai_cli_workstation.git Ai_Cli_workstation
cd Ai_Cli_workstation
git remote add personal https://github.com/<you>/<your-repo>.git
git remote -v                       # origin = org, personal = your mirror
```

## Everyday flow: code

```powershell
git switch main
git pull origin main
git switch -c feature/my-feature

# ... edit, test ...
cargo test
git add -A
git commit -m "Add my feature"

git push -u origin feature/my-feature     # then open a pull request in the org
```

After the pull request is merged:

```powershell
git switch main
git pull origin main
git push personal main                    # keep the personal mirror current
```

If the org allows direct pushes to `main`, push to `origin` first, then `personal`.

### Push to both with one command (optional)

```powershell
git remote set-url --add --push origin https://github.com/Mesima-co-op/ai_cli_workstation.git
git remote set-url --add --push origin https://github.com/<you>/<your-repo>.git
git push origin main
```

This fails if either repo has commits the other lacks, so two named remotes are the safer default.

## Before every push

- `git status` lists only source files, `Cargo.toml`, `Cargo.lock`, docs and Docker files.
- `git diff --cached` shows no keys, tokens, `.env` or `secrets.env`. The `.gitignore` blocks these, but check.
- `cargo test` passes.
- If a secret was ever committed, **rotate it**. Deleting the commit is not enough once it has been pushed.

## The wiki

A GitHub wiki is a **separate git repository**. Pushing the code repo does not change it, and it does not sync to the personal mirror.

```powershell
git clone https://github.com/Mesima-co-op/ai_cli_workstation.wiki.git ai_cli_workstation.wiki
cd ai_cli_workstation.wiki
```

Edit pages, then publish by pushing the default branch (`master`):

```powershell
git add -A
git commit -m "docs: explain the pipeline fallbacks"
git push origin master
```

The page shows up on the wiki straight away. Wikis have no pull requests, so anyone with write access publishes directly: pull first (`git pull --rebase origin master`) and keep commits small.

### Page conventions

| Rule | Detail |
|---|---|
| File name = page title | `Hermes-Setup.md` appears as "Hermes Setup"; use hyphens, not spaces |
| Links between pages | `[Hermes Setup](Hermes-Setup)` (no `.md`) |
| Navigation | `_Sidebar.md` (left menu) and `_Footer.md` (bottom of every page) |
| Diagrams | Mermaid blocks (` ```mermaid `) render on GitHub |
| Home page | `Home.md` is the landing page |
| Secrets | never in a wiki: it may be public even if the code is private. No keys, tokens or real hostnames |

Add every new page to `_Sidebar.md` and to the table on [Home](Home).

### Keep docs in step with code

When a code change lands, update the pages it touches in the same sitting:

| Code change | Page to update |
|---|---|
| new or changed setting (`src/config.rs`) | [Configuration Reference](Configuration-Reference) |
| new provider (`src/provider.rs`) | [Providers](Providers), and [Development](Development) if the steps change |
| pipeline or fallback behavior (`src/engine.rs`) | [Pipeline](Pipeline) |
| new TUI key or tab (`src/tui.rs`) | [TUI Guide](TUI-Guide) |
| new endpoint or event (`src/server.rs`, `src/stream.rs`) | [Daemon and API](Daemon-and-API) |
| key handling (`src/secrets.rs`, `src/check.rs`) | [Keys and Security](Keys-and-Security) |
| Hermes or Jev protocol change | [Hermes Setup](Hermes-Setup) / [Jev Setup](Jev-Setup) |
| a new error people will hit | [Troubleshooting](Troubleshooting) |

## Branch names

`feature/...` for features, `fix/...` for bug fixes, `docs/...` for documentation that changes the code repo (for example the README).
