# Scripting

## Exit codes and errors

Every command exits `0` on success, `2` on an invalid invocation, and `1` on
every other failure. A failure prints one line on stderr, `<code>: <message>`,
and nothing on stdout:

```
$ shad projects nope status
no_such_project: no project or group matching 'nope'
$ echo $?
1
```

`code` is a stable word a script can match on; the message is for people and
may change. stderr otherwise holds only what a command reports about its run:
a session `sessions save` could not record, a tab `sessions restore` could not
open, a problem `todo edit` found in the saved file. On failure the error line
comes last. `--debug`, given before or after the subcommand, adds the
traceback of the failure and shad's diagnostics (a version fetch that failed,
a `git sync` project that failed) to stderr. stdout is the same with and
without it.

An invocation the parser itself rejects (an unknown flag, a value outside the
allowed set) prints argparse's usage line and `shad: error: ...` and exits `2`;
it carries no `code`.

Ctrl-C prints `Aborted.` and exits `130`. A command that hands the terminal to
tmux, `shad projects <name>` and `sessions restore`, exits with tmux's exit
status once you detach.

## JSON

Every read command accepts `--json`, before or after the subcommand, and then
prints one JSON document on stdout and nothing else: no color, no table, no
progress.

| Command | The document |
|---|---|
| `shad projects [<group>] --json` | `group` (null for every project) and `projects`: `key`, `group`, `path`, `session`, `harness` per project |
| `shad projects [<group>] <name> status --json` | `project`, `tmux` (`server`, `sessions`), `git` (`branch`, `tag`, `changed`, `untracked`, `commits`) or null, `runtimes`, `opencode` |
| `shad config [show] --json` | `path`, `defaults` (`value` and `origin` per setting), `projects` (`project`, `exists`), `todo` (`labels`, `path`, `path_set`) |
| `shad config get <key> --json` | `key`, `value` (a scalar, a list, or a table as an object), `source` (`file` or `default`) |
| `shad config validate --json` | `path`, `valid`, `projects`, `groups` |
| `shad todo list --json` | `labels` (the vocabulary) and `items`: `key`, `title`, `status`, `labels`, `created`, `updated`, `body`, `problems` per item |
| `shad sessions show --json` | `saved_at` and `sessions`, as the snapshot file spells them |

A document's shape is stable across patch releases: a field may be added, and
none is removed or renamed without a minor version bump. A failure is never
JSON; it is the stderr line and the exit code above.

The output of `shad config path`, `shad config keys`, `shad todo list --keys`,
`shad todo label list` and `shad completion bash` is the machine form as it
is: one value per line, or the script. `shad config show --raw` prints the
file. These, every command that changes something, and the full-screen panels
reject `--json` with the usage error `no_json`.
