# shad

A CLI that opens a tmux session per project from the current terminal. The
first open creates the session with a fixed layout: an AI coding harness
(OpenCode or Claude Code), a bash shell, a read-only git panel, and a todo
pane. Later opens attach to it.

shad also syncs the git repositories of every configured project, keeps one
todo list across projects, and saves and restores the running sessions, for
example across a reboot.

## Requirements

- Python 3.11+
- tmux
- git 2.36+, for `shad git sync` and `shad git panel`
- A harness: `opencode` (the default) or `claude`
- Optional: kitty, for the tabs `shad sessions restore` opens

## Install

From GitHub, without cloning:

```sh
pipx install git+https://github.com/throw-if-null/shad.git
```

`pip install` works the same way. Append `@<commit>` to the URL to pin a
commit.

From a local clone:

```sh
pip install -e /path/to/shad
```

The package installs its Python dependencies, `rich` and `textual`.

On Fedora, `shad init --install-deps` installs the dependencies the harness
in use needs: `tmux` via `dnf`, and, when opencode is the harness, a pinned
Linux x64 opencode release checked against a known SHA-256 into
`/usr/local/bin/opencode`. It needs root:

```sh
sudo shad init --install-deps
```

Claude Code is never downloaded: when it is the harness and `claude` is not
on `PATH`, the command points at the official installer instead.

## Quick start

```sh
shad init --path ~/gh/myproject   # add a project; creates the config file if needed
shad projects                     # list the configured projects
shad projects kb                  # open a new conversation; prefixes work: shad projects k
```

Bash completion: add this line to `~/.bashrc`:

```sh
source <(shad completion bash)
```

Source the script; do not paste its text into a startup file. A pasted copy
keeps completing the commands that existed when it was written. Completion
covers subcommands, project and group names, actions, config keys and values,
todo keys, and labels. It reads them from the config that `--config PATH`
names when that option precedes the subcommand.

## Commands

| Command | Description | Docs |
|---|---|---|
| `shad projects [<group>] <name>` | Open a project's session — a new conversation by default, or `--resume [id]` / `--pick` | [Projects](docs/projects.md) |
| `shad projects [<group>] <name> status` | Print the project's tmux, git, and runtime status | [Projects](docs/projects.md#status) |
| `shad git sync [<group>] [<name>]` | Fetch, fast-forward, and delete finished branches and worktrees | [Git](docs/git.md#shad-git-sync) |
| `shad git panel [<group>] [<name>]` | Read-only view of one repository's branches, worktrees, and stashes | [Git](docs/git.md#shad-git-panel) |
| `shad todo <action>` | One todo list, one file per item | [Todo](docs/todo.md) |
| `shad sessions save\|restore\|stop\|show` | Save the running sessions, recreate them, or stop them | [Sessions](docs/sessions.md) |
| `shad config <action>` | Show, get, set, and validate the config file | [Configuration](docs/configuration.md) |
| `shad init` | Add a project: `--path DIR` and flags, or `--wizard` to be prompted | [Configuration](docs/configuration.md#first-time-setup) |
| `shad cheat` | tmux key-binding reference | [Projects](docs/projects.md#tmux-cheat-sheet) |
| `shad completion bash` | Print the bash completion script | [Quick start](#quick-start) |

Every command accepts `--config PATH` before the subcommand, and
`shad <command> --help` describes its options.

## Scripting

Every read command accepts `--json`, before or after the subcommand, and then
prints one stable JSON document on stdout. A failure prints one
`<code>: <message>` line on stderr and exits nonzero. [Scripting](docs/scripting.md)
lists the document per command, the exit codes, and the error codes.

## Trust boundary

`shad` is a single-user tool. It trusts the person who runs it and the files
that person owns: `shad.toml`, the todo files, and the saved-sessions
snapshot. A mistake in one of those is a configuration error, reported as
such; it is not a security boundary.

`shad` does not trust what other programs and the network produce, and it
validates each at the point it reads it:

- **Conversation ids** come from the snapshot and from Claude Code's process
  records. An id becomes part of the command line a harness pane runs, so a
  value that is not a conversation id (a UUID) is rejected where it is read:
  the snapshot fails to load with `invalid_snapshot`, and a process record
  with a malformed `sessionId` is ignored. No file-sourced id reaches a pane.
- **Claude Code transcripts and process records, and the opencode database**
  are parsed defensively: a line that is not the expected shape is skipped,
  not trusted, and a store that cannot be read is reported rather than
  assumed empty.
- **Network responses** (the latest-version lookups in `shad projects <name>
  status`) are advisory. A failed or unexpected response leaves the version
  blank; it never changes what a command does.

`shad init --install-deps` runs as root. When `opencode` is the harness in
use, it downloads a pinned `opencode` release, checks the archive against a
known SHA-256 before installing, and refuses architectures other than x86_64,
so a tampered download does not install. It downloads no Claude Code: when
`claude` is the harness it points at the official installer instead.

## Development

```sh
make install    # pip install -e ".[dev]"
make check      # ruff, mypy, pytest
```

[AGENTS.md](AGENTS.md) describes the architecture and conventions.
