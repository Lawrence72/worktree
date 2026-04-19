# worktree

A shell script that wraps Git worktrees to give every feature branch its own isolated directory — and when combined with Vagrant + wildcard DNS, its own URL automatically.

## What are Git worktrees?

Normally, switching branches means checking out new files over the top of your current work. Git worktrees let you check out multiple branches at the same time, each in its own separate folder. You can be actively working on `feature-payments` in one directory while `feature-api` sits ready in another — no stashing, no switching, no waiting for builds to re-run. Each worktree shares the same `.git` history, so commits and branches are all visible from anywhere.

## What it does

- `worktree create <branch>` — creates a new git worktree, copies shared config files in, optionally runs composer/npm install, and drops you into it
- `worktree commit <branch> [msg]` — stages everything and commits in the named worktree
- `worktree merge <branch>` — merges into main with a no-ff commit, optionally pushes
- `worktree close <branch>` — guided close: offers to commit, merge, remove the worktree, and delete the branch
- `worktree close <branch> --discard` — force close, discarding uncommitted changes
- `worktree list` — shows all active worktrees and their paths

## Quick start

1. Copy the script to `~/bin/worktree` and make it executable
2. Add a shell function so `cd` works in your current shell (see setup guide)
3. Copy `.worktree-config.example` to `.worktree-config` in your repo and set your local paths
4. Run `worktree create my-feature` from your repo root

## Setup guides

Full setup instructions — including wildcard DNS with dnsmasq, Vagrantfile config, and Apache virtual hosts — are in the platform-specific guides:

- [macOS setup guide](worktree-setup-mac.md)
- [Linux setup guide](worktree-setup-linux.md)
