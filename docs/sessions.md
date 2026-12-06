# Sessions

`shad sessions` records which shad sessions are running and recreates them
later, for example after a reboot. It also stops running sessions.

| Command | Description |
|---|---|
| `shad sessions save <name>...` | Record the named running sessions (tmux session or project names) |
| `shad sessions save --all` | Record every running session |
| `shad sessions save --pick` | Choose the sessions in a picker (needs a terminal) |
| `shad sessions restore` | Create each saved session that is not running, resuming its conversation, then attach |
| `shad sessions restore --no-attach` | Create the sessions and return, for a script |
| `shad sessions stop <name>...` | Kill the named running sessions |
| `shad sessions stop --all` | Kill every running session |
| `shad sessions stop --pick` | Choose the sessions to kill in a picker |
| `shad sessions show` | Print the saved sessions; `--json` prints the snapshot |

`save` and `restore` support Claude Code only. A session running OpenCode is
listed on stderr with the reason it cannot be saved, and is not written; when
no session can be saved, the error line names each one. `stop` kills it like
any other.

The snapshot is `sessions.json` in the per-OS data directory
(`$XDG_DATA_HOME/shad`, or `~/.local/share/shad` on Linux), beside the default
todo dir.

## The picker

With `--pick`, `save` and `stop` show the same picker: one row per running
shad session. There is no prompt and no picker without `--pick`, so the named
forms and `--all` work without a terminal.

| Column | Content |
|---|---|
| project | The configured project |
| harness | `claude` or `opencode` |
| id | The first eight characters of the conversation id |
| name | The conversation's name: from `/rename`, or the one Claude Code gave it |
| first prompt | The first thing typed in it |
| state | `attached` or `detached`; then `busy`, or `idle` and for how long, or `harness exited` when the harness is gone and a shell is left in its pane; `duplicate` when another live session holds the same conversation |

| Key | Action |
|---|---|
| `↑` `↓` or `k` `j` | Move the cursor |
| `space` | Toggle the row |
| `a` | Check every row, or clear them all when every row is checked |
| `Enter` | Accept: save the checked rows, or stop them |
| `q` or `Esc` | Cancel; nothing is written or killed |

## save

The snapshot becomes exactly the sessions you select: the named ones, every
running one with `--all`, or the checked rows with `--pick`. A name is a tmux
session name or a project name, and a project name selects every running
session of that project. A name that matches no running session is an error
(`no_such_session`) and nothing is written.

With `--pick`, a row whose conversation is already in the snapshot starts
checked; with no snapshot yet, every row starts checked. Accepting with
nothing checked writes an empty snapshot, which is how to restore nothing
without deleting the file. A saved session that is no longer running is
dropped on the next `save`. `show` is always what `restore` will do.

For Claude Code, the conversation comes from the record Claude Code keeps for
each running process in `~/.claude/sessions/<pid>.json`: its id, its name, and
whether it is busy or idle. The record follows `/clear` and `/resume`, so a
switched conversation is saved as it is now, not as it was opened. When the
record is missing, the id in the tmux session name is used. A session whose
conversation cannot be found is saved without one and restores as a new
conversation; the saved table says so.

`save` reads tmux at that moment. Nothing keeps the snapshot current, and
`stop` does not change it. Run `save` before a reboot.

## restore

`restore` creates each saved session with the usual
[layout](projects.md#layout) and runs `claude --resume <id>` in the harness
pane. The session picker is not shown. A conversation that is already running,
under any tmux session name, is left alone, so a second harness process is
never started on it. A saved conversation with no transcript, and a saved
session without an id, start a new conversation; the table says why. A project
that is no longer in the config is skipped. Afterwards `restore` attaches the
terminal it runs in to the session that was attached when the snapshot was
saved, else the first one.

In kitty, every other session that was attached at save gets a tab of its
own, opened behind the current tab and attached to that session, with the
project directory as the tab's working directory. A session that was detached
at save stays detached. A session that already has a client gets no tab,
because a second client would mirror the first. When a tab cannot be opened,
`restore` prints, on stderr, the `tmux attach-session` command for each
session without one. `--no-attach` opens no tabs.

The tabs need this line in `kitty.conf`:

```
allow_remote_control yes
```

If `restore` reports that kitty did not answer, restart kitty so that it reads
the line. Through the tty, kitty's remote control does not reach past tmux, so
run `restore` from a shell outside tmux. To run it from a tmux pane too, add
`listen_on unix:@kitty` to `kitty.conf`: `kitten` then reads the socket from
`KITTY_LISTEN_ON`, which kitty sets in the shells it starts.

## stop

`stop <name>...` kills the named sessions, `--all` kills every running one,
and `--pick` opens the picker. Killing a session takes its panes with it: an
editor open in the bash pane dies with the session. The conversation is kept
by its harness, so `shad projects <name> --pick` offers it again. A name that
matches no running session is reported and the run exits `1`, after killing
the ones that did match. The session the command runs in is left out, because
killing it would detach you mid-command.
