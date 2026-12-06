# Todo

`shad todo` keeps one todo list that is not tied to a project: one text file
per item, meant to be edited by hand as much as through the CLI. The todo pane
of every project session runs `shad todo panel`, unless `todo_panel = false`,
and every session shows the same list.

```
 todo  ·  2 open  ·  1 done
 ◐ Fix panel resize            chore
 ○ Write docs                  documentation
 ● Bump textual                chore
 ──────────────────────────────────────────
 Fix panel resize
 in-progress  chore
 created 2026-10-07T10:12:00+02:00  ·  updated 3h

 The resize handler fires twice on tmux zoom.
```

## Commands

| Command | Description |
|---|---|
| `shad todo add [--label L ...]` | Create the item from a template opened in the editor |
| `shad todo add "title" [--label L ...]` | Create the item; prints its key and path |
| `shad todo list [--keys]` | Print the items, or just their keys one per line |
| `shad todo status <key> <status>` | `todo`, `in-progress`, `done`, or `wont-do` |
| `shad todo edit <key>` | Open the file in the editor |
| `shad todo rm <key>` | Delete the file |
| `shad todo label add\|rm\|list [name]` | Manage `[todo] labels` in `shad.toml` |
| `shad todo panel` | The pane |

The editor is `$VISUAL`, else `$EDITOR`, else the first of `nvim`, `vim`,
`vi`, and `nano` that is installed. A key argument accepts any unique prefix
of an item key. Every command acts on the same list from any directory, so an
agent in the harness pane can use the same commands.

`add` without a title opens a template in the editor. The template is the
item file format with an empty title. `--label` fills in the `labels` header.
Lines that start with `#` above the first blank line are help, and shad does
not write them to the item. To cancel, save the template with an empty title
and an empty body. When shad cannot create the item from the saved text, it
shows the error and asks to open the editor again. If you decline, shad keeps
the draft in the temporary directory and prints its path. `add` without a
title needs a terminal; `add` with a title does not open an editor, so a
script or an agent can add an item.

`label rm` refuses while an item still carries the label, and says how many
items do; `--force` removes it anyway and the items then show the label in
red.

## Files

```
<todo dir>/<item key>.md
```

The todo dir is `[todo] path` when it is set:

```sh
shad config set todo.path ~/notes/todo   # the directory must exist; --force skips the check
shad config get todo.path                # prints the todo dir in use, set or default
```

Without `[todo] path`, the todo dir is `todo` in the per-OS data directory:

| OS | Path |
|---|---|
| Linux, BSD | `$XDG_DATA_HOME/shad/todo`, or `~/.local/share/shad/todo` |
| macOS | `~/Library/Application Support/shad/todo` |
| Windows | `%LOCALAPPDATA%\shad\todo` |

The default is kept apart from the config directory so a dotfiles repository
does not pick the files up.

shad reads only the `.md` files directly in the todo dir, not files in its
subdirectories. shad does not move existing files when the todo dir changes.
Move them with `mv`.

Each item is a header block, a blank line, and the body:

```
title: Fix panel resize
status: in-progress
labels: chore, investigation
created: 2026-10-07T10:12:00+02:00

Free text. Markdown is fine; the panel shows it as text.
```

The file name is the item key: a slug of the title, at most 40 characters. A
status change rewrites the headers and copies the body byte for byte. A header
shad does not know is kept. A hand edit that leaves an unknown status or label
is reported in the panel header and in `shad todo list`, never fatal.

## Panel keys

| Key | Action |
|---|---|
| `↑` `↓` or `k` `j` | Move the row cursor; the detail follows |
| `1` `2` `3` `4` | Set the status: todo, in-progress, done, wont-do |
| `a` | Add an item in the editor, as `shad todo add` without a title does. The cursor moves to the new item |
| `d` then `y` | Delete the item (`n` or `esc` cancels) |
| `e` | Open the item in the editor; the panel reloads on return |
| `r` | Reload |
| `q` | Quit |

Rows sort in-progress first, then todo, done, and wont-do. In-progress rows are
bold yellow, done rows dim green, and wont-do rows struck through. Label
colours follow the label's position in `[todo] labels`.

The panel polls the directory once a second, so an item added from the CLI, or
a file saved in another pane, appears without a keypress. Nothing in the panel
touches a file other than the one item a key acts on.
