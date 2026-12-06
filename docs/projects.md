# Projects

A project is a directory plus a tmux session. It need not be a git repository.
[Configuration](configuration.md#projects-and-groups) describes how projects
are declared.

```sh
shad projects                      # list all projects and groups
shad projects kb                   # open a new conversation
shad projects k                    # prefix: resolves to kb if unambiguous
shad projects kb --resume          # resume the most recent conversation
shad projects kb --resume <id>     # resume a specific conversation
shad projects kb --pick            # choose a conversation in a picker
shad projects alvr                 # list the projects in a group
shad projects alvr db              # open a grouped project
shad projects al d                 # prefix matching per level
shad projects kb --harness claude  # open with another harness, this once
shad projects kb status            # print the status; does not open
shad projects --json               # the projects as JSON
```

## Opening a project

By default `shad projects <name>` starts a **new conversation**: it creates or
attaches the tmux session named for a fresh conversation id, and runs the
harness there. There is no prompt and no picker without a flag.

- `--resume <id>` resumes that conversation.
- `--resume` with no id resumes the project's most recent recorded
  conversation.
- `--pick` shows a picker of the project's recorded conversations, plus
  **New session**. OpenCode reads them from
  `~/.local/share/opencode/opencode.db`; Claude Code from the transcripts in
  `~/.claude/projects/`. Each row shows the conversation's name and its first
  prompt; a transcript with no prompt is not offered. `↑` `↓` or `k` `j` move,
  `Enter` opens, `q` or `Esc` cancels — cancelling opens nothing. Without a
  terminal, `--pick` fails with `no_terminal`.

shad then attaches to the tmux session for that conversation, or creates it
with the [layout](#layout) and attaches. Inside tmux it runs `switch-client`;
outside tmux it runs `attach-session`.

## Session names

Each tmux session is named after the conversation it was opened with:

| Harness | tmux session |
|---|---|
| OpenCode | `<session>--oc-<conversation id>` |
| Claude Code | `<session>--cc-<conversation id>` |

`<session>` is the project's session name. Opening the same conversation again
attaches to its session, and different conversations of one project run side
by side. A new Claude Code conversation gets an id that shad chooses and passes
as `claude --session-id <id>`. OpenCode has no such option, so a new OpenCode
session is named `<session>--oc-fresh-<epoch seconds>`.

## Layout

shad builds the layout once, when it creates the tmux session; attaching never
rebuilds it. `git_panel` and `todo_panel` choose the panes, and `oc_position`
chooses where the harness sits. The panes run:

| Pane | Command |
|---|---|
| harness | `opencode` or `claude`, with the conversation picked above |
| bash | `shad projects <name> status`, then a shell |
| git panel | [`shad git panel <name>`](git.md#shad-git-panel) |
| todo | [`shad todo panel`](todo.md) |

The harness pane has focus.

**Both panels on, `oc_position = "top"` (the defaults)**

```
┌─────────────────────┬───────────┐
│  harness            │ todo      │  100 - panel_percent
├─────────────────────┼───────────┤
│  bash               │ git panel │  panel_percent
└─────────────────────┴───────────┘
   100 - todo_percent  todo_percent
```

The todo column runs down the right edge: the harness over bash on the left,
the todo panel over the git panel on the right, with the rows aligned.
`bottom` mirrors it vertically. `split_percent` is ignored, because the git
panel's width is the column's.

**Both panels on, `oc_position = "left"`**

```
┌──────────┬────────────┬─────────┐
│          │  bash      │         │
│ harness  ├────────────┤ todo    │
│          │  git panel │         │  split_percent of the bundle
└──────────┴────────────┴─────────┘
```

The bundle takes `panel_percent` of the width left of the todo column.

With `git_panel = false`, the todo pane fills the todo column (`top`,
`bottom`) and bash fills the bundle (`left`).

**`todo_panel = false`, `oc_position = "top"`**

```
┌─────────────────────────────────┐
│  harness                        │  100 - panel_percent
├─────────────────────┬───────────┤
│  bash               │ git panel │  panel_percent
└─────────────────────┴───────────┘
                       split_percent
```

**`todo_panel = false`, `oc_position = "bottom"`**

```
┌─────────────────────┬───────────┐
│  bash               │ git panel │  panel_percent
├─────────────────────┴───────────┤
│  harness                        │  100 - panel_percent
└─────────────────────────────────┘
                       split_percent
```

**`todo_panel = false`, `oc_position = "left"`**

```
┌──────────┬──────────────────────┐
│          │  bash                │
│ harness  ├──────────────────────┤
│          │  git panel           │  split_percent of the bundle
└──────────┴──────────────────────┘
             panel_percent
```

With `git_panel = false` as well, bash takes the whole bundle.

## Status

`shad projects <name> status` prints:

- **tmux**: every running tmux session of the project, including the
  sessions named after a conversation.
- **git**: the branch, the latest tag, the last three commits, and the number
  of uncommitted files, untracked files included.
- **runtimes**: Python, Node, Go, Rust, and Deno, for each one whose manifest
  file is in the project directory, with the installed version, the latest
  release, and the binary's path. The latest releases are fetched from
  endoflife.date, nodejs.org, go.dev, and the GitHub API.
- **opencode**: the installed `opencode` version, when `opencode` is on the
  `PATH`.

## tmux cheat sheet

`shad cheat` shows a tmux key-binding reference. Inside tmux it opens a
floating popup; dismiss it with `q`. Outside tmux it prints the reference.

To open it with `prefix + F12`, add this line to `~/.tmux.conf`:

```
bind-key F12 run-shell "shad cheat"
```

Then reload the config:

```sh
tmux source-file ~/.tmux.conf
```

Moving between panes:

- `Ctrl+b` `h/j/k/l`: move left/down/up/right (vim-style, if configured)
- `Ctrl+b` `o`: cycle through panes
- `Ctrl+b` `q`: show pane numbers; press a number to jump
