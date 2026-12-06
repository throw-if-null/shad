# Git

Both commands need git 2.36 or newer.

## `shad git sync`

`shad git sync` brings repositories up to date and deletes branches and
worktrees that are finished. It runs over every configured project by default,
or over the projects you name.

| Command | Description |
|---|---|
| `shad git sync` | Sync every configured project |
| `shad git sync <name>` | Sync one top-level project, or a whole group |
| `shad git sync <group> <name>` | Sync one grouped project |
| `shad git sync --switch` | Also check out the default branch in each project |
| `shad git sync --dry-run` | Report what would change; delete nothing |
| `shad git sync --yes` | Apply the branch and worktree deletions |

Prefix matching works at each level, as it does for `shad projects`.

### What it does

For each project, in order:

1. `git fetch --prune`.
2. Fast-forward the default branch. The branch is detected from
   `origin/HEAD`, falling back to asking the remote, then to `main`/`master`.
   The fast-forward is skipped, with the reason, when the local branch has
   diverged, does not exist, is checked out in another worktree, or is checked
   out with uncommitted changes.
3. Delete local branches that are finished.
4. Prune worktree records whose directory is gone, and remove clean worktrees
   whose branch is being deleted.

Steps 1 and 2 are applied immediately. Steps 3 and 4 happen only with
`--yes`: without it, `shad git sync` lists the deletions it would make and
deletes nothing. There is no confirmation prompt — a run with no terminal
behaves the same as one with. A run where any project fails exits `1`
(`partial_failure`, or `sync_failed` when every project failed); the
per-project report says which failed and why.

**Without `--yes`, the fetch and the fast-forward still happen.** Only the
deletions are withheld, and they are listed so you can re-run with `--yes`.

### Checking out the default branch

By default `shad git sync` never touches a working tree. It advances the
default branch ref underneath you; if you are on `feat/x`, you stay on
`feat/x`.

Pass `--switch` to also check out the default branch in each project's main
worktree. It runs after the fast-forward, so the checkout lands directly on
the new tip.

A project is skipped, with the reason, when it cannot be switched safely:

- The working tree has uncommitted changes. Nothing is stashed or discarded.
- `HEAD` is detached.
- The default branch is checked out in another worktree.
- There is no local copy of the default branch. It is never created.

Switching also **un-pins the branch it leaves behind**. A branch is normally
kept because the main worktree has it checked out; once you are on the default
branch, that branch is a deletion candidate like any other, and can be removed
in the same run if it qualifies. It still appears in the pending-deletions
table first, and the deletion rules do not change.

### What it never deletes

A branch is deleted only when losing work is impossible: either its commits
are already on the default branch, or its upstream was deleted on the server
during this run after every commit had been pushed. The second rule makes
squash-merged pull request branches removable; `git branch -d` refuses them,
because by commit ancestry a squashed branch is unmerged.

These branches are never deleted:

- The default branch.
- A branch checked out in a worktree that is staying. With `--switch`, the
  branch you were on stops counting as checked out.
- A branch with commits that are not on its upstream.
- A branch that never had an upstream, or that tracks another local branch.
- A branch whose upstream disappeared before this run, because whether its
  commits reached the server can no longer be proven.
- Any branch in a shallow clone, where ancestry is truncated.

These worktrees are never touched:

- The main worktree.
- A locked worktree. Its directory being absent is expected.
- A worktree with local changes, including untracked files.
- A worktree containing submodules, or one with a rebase or merge in progress.

Every deleted branch is reported with the commit it pointed at and the command
to restore it. Deleting a branch also deletes its reflog, so that line is the
recovery path until the next `git gc`.

A repository is skipped, with the reason, when it is not a git repository, is
bare, is a path inside a repository rather than its root, or has an operation
in progress. One project failing never stops the others.

`--dry-run` still fetches, so the report is accurate, but it does not prune,
so a preview never consumes the evidence the real run needs.

### One repository, two projects

Two configured projects can be one repository: a linked worktree shares its
ref store, object store and branch list with the main worktree.

```toml
[projects.myproj]
path = "~/src/myproj"          # main worktree

[projects.login]
path = "~/src/myproj-login"    # git worktree add, on feat/login
```

Both are valid projects and both get their own tmux session. `shad git sync`
syncs the repository once and reports the other:

```
  ● login  same repository as myproj
```

Identity is `git rev-parse --git-common-dir`, so two *clones* of the same
remote are two repositories and both are synced; they have separate local
branches. The project configured at the repository root is preferred over one
configured at a linked worktree.

Two projects pointing at the *same directory* are a config error, rejected at
load time by every command.

## `shad git panel`

`shad git panel` is a read-only view of one repository. shad runs it in the
git pane of every project session, unless `git_panel = false`.

```
 main  ·  ↓2  ·  shad  ·  git 2.55.0
 branches   5  │ branch                            upstream
 worktrees  1  │   chore/dependabot                origin
 stashes    0  │ ● main                         =  origin
```

| Command | Description |
|---|---|
| `shad git panel` | The repository in the current directory |
| `shad git panel <name>` | A configured top-level project |
| `shad git panel <group> <name>` | A configured grouped project |
| `shad git panel --no-fetch` | Skip the fetch on open; show local state only |

Unlike `sync`, no name means the current directory rather than every configured
project, because the panel shows one repository. A name matching more than one
project is an error.

The header shows the active branch, how far it is ahead of and behind its
upstream, the repository name, and the git version, in that order, because a
narrow pane truncates the tail and the branch matters most. A branch with no
upstream says so rather than reporting itself up to date.

Three sections sit behind the left nav:

- **branches**: name, tracking symbol (`=` `↑` `↓` `↕`), and upstream. A `●`
  marks a branch some worktree has checked out. An upstream with the same name
  as its branch shows just the remote.
- **worktrees**: directory, branch, and any locked, prunable or bare flag.
- **stashes**: ref, the branch it was made on, message, and age.

| Key | Action |
|---|---|
| `↑` `↓` or `k` `j` | Move the row cursor |
| `tab` | Move focus between the section list and the table |
| `r` | Fetch and reload |
| `q` | Quit |

The panel fetches on open so the counts are accurate. The fetch runs in the
background: the sections appear immediately and fill in when it returns. A
fetch that fails is reported in the header and the local sections still
populate, so the panel works offline.

Nothing in the panel changes the repository. The fetch never passes `--prune`:
pruning a remote-tracking ref deletes its reflog, and `shad git sync` needs
those last-known OIDs to prove a gone-upstream branch was fully pushed.
