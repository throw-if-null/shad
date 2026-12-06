# Configuration

shad reads one TOML file. [shad.example.toml](../shad.example.toml) is an
annotated example.

## Where the config lives

Every command resolves the config file the same way. Highest precedence first:

| Source | Notes |
|---|---|
| `--config PATH` | Must come before the subcommand: `shad --config ./scratch.toml git sync` |
| `$SHAD_CONFIG` | A full path to a file. `~` is expanded. |
| The per-OS default | See below |

The per-OS default:

| OS | Path |
|---|---|
| Linux, BSD | `$XDG_CONFIG_HOME/shad/shad.toml`, or `~/.config/shad/shad.toml` |
| macOS | `~/Library/Application Support/shad/shad.toml` |
| Windows | `%APPDATA%\shad\shad.toml` |

`XDG_CONFIG_HOME` is used only when it is an absolute path, as the XDG spec
requires.

On macOS and Windows, if the per-OS default does not exist but
`~/.config/shad/shad.toml` does, shad uses that file, so an existing config is
not shadowed. A fresh install always writes to the per-OS default.

Run `shad config path` to print the file the current environment resolves to.

## First time setup

Add your first project:

```sh
shad init --path ~/gh/myproject
```

This creates the config file at the path `shad config path` prints, with a
commented `[defaults]` block and the project entry, deriving the key from the
directory name. Pass `--group`, `--key`, `--session` or `--harness` to set
them explicitly, or `shad init --wizard` to be prompted for each field.

Adding the same project again is a no-op; a different path for an existing
key is reported as a conflict. To add more projects later, run
`shad init --path ...` again.

On Fedora, `shad init --install-deps` first installs the dependencies the
harness in use needs — `tmux` via `dnf`, and, when opencode is the harness, a
pinned opencode release checked against a known SHA-256 — then adds the
project. It needs root:

```sh
sudo shad init --install-deps
```

Claude Code is never downloaded: when it is the harness and `claude` is not
on `PATH`, the command points at the official installer instead.

To write the file by hand instead, create it at the path `shad config path`
prints and start from [shad.example.toml](../shad.example.toml).

## Fields

| Field | Required | Default | Description |
|---|---|---|---|
| `[defaults] harness` | no | `"opencode"` | Harness for projects that do not set one: `opencode` or `claude` |
| `[defaults] oc_position` | no | `"top"` | Side the harness pane occupies: `top`, `bottom`, or `left` |
| `[defaults] panel_percent` | no | `35` | % of the window the git+bash bundle takes |
| `[defaults] split_percent` | no | `20` | % of the bundle that the git panel takes (bash gets the rest) |
| `[defaults] git_panel` | no | `true` | `false` leaves the git panel out of new sessions |
| `[defaults] todo_panel` | no | `true` | `false` leaves the todo pane out of new sessions |
| `[defaults] todo_percent` | no | `20` | % of the window width the todo column takes. With `oc_position` `top` or `bottom` the git panel shares that column, so `split_percent` is ignored |
| `[todo] labels` | no | `[]` | The labels `shad todo add --label` accepts; managed by `shad todo label` |
| `[todo] path` | no | `<data dir>/todo` | Directory that holds the todo files. Absolute, or starts with `~`. See [Todo files](todo.md#files) |
| `path` | **yes** | — | Absolute path to the project root, or one that starts with `~` |
| `session` | no | key or `<group>-<key>` | tmux session name; must be unique across all projects |
| `harness` | no | `[defaults] harness` | Harness for this project |

`git_panel` and `todo_panel` must be TOML booleans: a quoted `"false"` is
rejected. The percentages are integers from 1 to 99. [Projects](projects.md#layout)
shows how the layout settings place the panes.

## Projects and groups

A table under `projects` with a `path` key is a project. A table without one is
a group, and its sub-tables are projects. Groups are one level deep.

```toml
[projects.kb]                     # shad projects kb
path = "~/gh/kb"

[projects.alvr.db]                # shad projects alvr db
path = "~/gh/alvr/db"
harness = "claude"
```

The session name is the key for a top-level project (`kb`) and
`<group>-<key>` for a grouped one (`alvr-db`). `session = "my-name"` overrides
either. The tmux session that `shad projects` opens adds the conversation to
this name; see [Session names](projects.md#session-names).

Two projects must not name the same directory. Paths are compared after
expanding `~` and resolving symlinks and `..`, so the collision cannot be
hidden by spelling the path differently. Every command rejects such a config
at load time, and `shad config set` and `shad init` validate the result before
they write it.

Two projects on *different* directories that are one repository — worktrees —
are legal. See [One repository, two projects](git.md#one-repository-two-projects).

## `shad config`

`shad config` reads and edits the resolved config file.

| Command | Description |
|---|---|
| `shad config` / `shad config show` | Print a rendered summary of defaults and projects |
| `shad config show --raw` | Print the file contents as-is |
| `shad config path` | Print the resolved config file path |
| `shad config keys` | Print every settable key, one per line |
| `shad config get <key>` | Print one value; a table is expanded into dotted lines |
| `shad config set <key> <value>` | Set one value |
| `shad config unset <key>` | Remove a key, or a whole project table |
| `shad config edit` | Open the file in `$VISUAL`, `$EDITOR`, or the first editor found, then validate it |
| `shad config validate` | Check that the file parses and loads |

`get` prints the effective value: a key that is absent from the file falls
back to what shad uses, for example `defaults.oc_position`, a project's
derived `session`, or the default todo dir for `todo.path`. `show` marks which
defaults are set in the file and which are built in.

Keys are dotted TOML paths:

```
defaults.harness                 opencode | claude
defaults.oc_position             top | bottom | left
defaults.panel_percent           integer 1-99
defaults.split_percent           integer 1-99
defaults.git_panel               true | false
defaults.todo_panel              true | false
defaults.todo_percent            integer 1-99
projects.<key>.path              directory path
projects.<key>.session           string
projects.<key>.harness           opencode | claude
projects.<group>.<key>.path      directory path
projects.<group>.<key>.session   string
projects.<group>.<key>.harness   opencode | claude
todo.path                        directory path
```

`[todo] labels` is not a `set` key; `shad todo label` manages it.

Behaviour of `set` and `unset`:

- Values are validated against the field before they are written.
- Comments, ordering, and alignment in the file are preserved.
- `~` in path values is expanded.
- A new project table is created when the key does not exist yet. Set its `path` first.
- The result is parsed and loaded in a temporary file before it replaces the config, so a rejected edit never damages a working config.
- Unknown keys are rejected. `--force` writes them anyway.
- A path that does not exist is rejected. `--force` writes it anyway.
- `unset projects.<key>.path` is rejected because it would drop the project silently. Use `shad config unset projects.<key>` to remove the project, or `--force`.

```sh
shad config set defaults.oc_position left
shad config set projects.alvr.db.session alvr-db
shad config unset projects.alvr.db
```
