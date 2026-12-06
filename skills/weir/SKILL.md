---
name: weir
description: Work with git repositories that weir mirrors locally and read-only. Use when you need to find or search a repository on this machine, when a checkout sits on a detached HEAD with read-only files, when a task needs a branch or a change in a mirrored repository (make a git worktree), when a push or fetch signs in as the wrong account, or when the user asks whether the mirrors are current or why one is not updating.
---

# weir mirrors

weir keeps a local copy of every repository the user tracks, under one root (`weir config list` shows it,
often `~/Repos`) as `<host>/<owner>/<repo>`. Each mirror sits on a detached HEAD at the tip of the
remote's default branch, with read-only files, and a background daemon keeps it current. The installed
binary is the reference for syntax: `weir --help`, `weir <command> --help`.

## Find and read

```
weir path <owner>/<repo>     # the mirror's directory
weir list [<owner>]          # every mirror, one per line
weir status                  # accounts, what is tracked, the last sync, mirrors needing attention
```

Mirrors are for reading and searching (`rg`, `git log`, `git show`). They are about one sync interval
behind the remote; run `git -C "$(weir path <owner>/<repo>)" fetch origin` when you need the latest now.

## Never change a mirror

Don't edit files in a mirror, check out or create a branch in it, commit, stash, reset or clean there.
weir never discards work, so a mirror someone edited is skipped by every later sync and listed under
"needs attention" in `weir status` until a person sorts it out.

## Changes go through a worktree

A worktree off a mirror is a writable checkout on its own branch, sharing the mirror's history and its
git config. Put it outside the mirror root:

```
m="$(weir path <owner>/<repo>)"
git -C "$m" fetch -q origin
git -C "$m" worktree add -b <branch> <worktrees-dir>/<repo>/<branch> origin/<default-branch>
```

Where worktrees go and how branches are named is the user's choice: follow their instructions, and ask
if there are none. A new worktree has none of the untracked build state (virtualenvs, `node_modules`,
`target/`), so install dependencies before running tests.

When the work is merged or dropped, remove the worktree and its local branch:

```
git -C "$m" worktree remove <path>
git -C "$m" branch -D <branch>
```

If a branch or an edit was made in a mirror by mistake, move it out: commit it on a branch there, add a
worktree for that branch, then put the mirror back with `git -C "$m" checkout --detach origin/<default-branch>`.
Ask before discarding anything.

## Accounts

Each owner goes through one account, and each mirror's git config carries a credential helper
(`weir credential --account <name>`) for it. Fetches, and pushes from a worktree, therefore sign in as
the right user whatever account other tools have active. Other tools don't use that helper: for `gh`,
select the matching account yourself (for example `GH_TOKEN="$(gh auth token --user <login>)"`).
`weir auth list` shows the accounts and whether each token still works.

## When mirrors look stale

- `weir status`: is the daemon running, when was the last successful sync, which mirrors need attention.
- `weir log`: past sync runs and what each changed. `weir watch` follows a running one.
- `weir doctor`: git repositories under the root that weir does not manage.
- A mirror listed as needing attention has local changes. Show the user `git -C <mirror> status`; don't
  reset it.
- Don't run `weir prune`, `weir untrack` or `weir auth` changes unless the user asks: they remove
  mirrors or change sign-ins.
