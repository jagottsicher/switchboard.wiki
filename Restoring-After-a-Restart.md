screen sessions end when the machine restarts. switchboard remembers what ran in them and starts
them again: each in its old directory and under its old name, agents resuming their conversation,
other commands typed into a new shell. This works for sessions started with switchboard, for those
started by hand with `screen`, and on every configured host.

## How switchboard remembers

Whenever switchboard lists the sessions of a host, it writes down for each session:

- its name and the directory of what runs in it,
- what runs in its main window: a command that screen runs directly, or the job in the foreground
  of the shell in the window,
- for an agent, its own session ID from its hooks, and the exact command line switchboard started
  it with, including environment variables.

The processes come from `ps`, the directory from `/proc` or, on macOS and the BSDs, from `lsof`.
switchboard reads them when a session appears and otherwise at most once a minute. In between, an
agent's hooks keep its session ID and directory current, also when no overview runs.

A host is listed by the overview, by `switchboard list`, and by an overview on another machine
that has it as a host: the `serve` process there writes the file on the host itself.

## How switchboard knows the machine restarted

The file also holds the start of the machine its sessions belong to: on Linux the boot ID of the
kernel together with the start time of process 1, elsewhere the start time of process 1 from `ps`.
The start time of process 1 also changes when only the system around the kernel restarts, as with
`wsl --terminate` under WSL.

When the start differs, the sessions of the earlier start become restorable. A session that ends
while the machine keeps running was ended on purpose and is forgotten. A restorable session whose
name runs again is no longer offered, except for names that screen gives by default, such as
`pts-0.host`: the next screen on that terminal gets the same name without being the same session.

The file is named after the machine (`restore-HOSTNAME.json`), so that machines that share their
home directory keep their own.

## Restoring

In the overview, the key line shows `R restore N` while a host has something to restore. `R` asks:

```
Restore 3 sessions from before the restart: y restores, f forgets them (other key cancels): proxy-sh, api-claude, box:web
```

On the command line:

```sh
switchboard restore -n                 # show what would be started, and how
switchboard restore                    # start all of them on this machine
switchboard restore api-claude         # start one
switchboard restore --host box         # on a configured host
switchboard restore --all              # on this machine and all configured hosts
switchboard restore --forget [NAME...] # forget them instead
```

Sessions without an agent start first, so that a proxy or server the agents use runs before them.
Then:

| What ran | How it starts again |
|---|---|
| Claude Code | its command with `--resume` and the session ID from its hooks, or `--continue` without one; options that chose a conversation before are replaced, and a prompt it was started with is left out |
| Codex | `codex resume` with its session ID, or `codex resume --last`, with `-C .` so that it does not ask about the directory, and without the prompt it was started with |
| Qwen Code | like Claude Code |
| GitHub Copilot CLI | `--resume=` with its session ID, or `--continue` |
| another agent | its command as it was |
| a command in a shell, such as `npm run dev` | a login shell in the old directory, into which the command is typed with Enter; the shell stays when it ends |
| a shell alone | a login shell in the old directory |
| an agent that had ended, with the session kept as a shell | a login shell in the old directory |

A restored agent asks, like a new one, whether to close its session when it ends.

Each session keeps its name. A name that screen does not take for a new session, such as
`pts-0.host`, has its dots replaced (`pts-0-host`); if the name is taken, a number is added. A
directory that no longer exists is replaced by the home directory, with a warning.

A command is typed without Enter, for you to check and start, when its directory is gone, or when
it comes from `ps` instead of `/proc`, as on macOS and the BSDs: `ps` shows the arguments without
their quotes, so the line may not be the one that ran. Two restores never run at the same time on
one machine, so no session is started twice.

## Limits

- Only the main window of a session is started again: the window of its agent, or the first. The
  restore says so when there were more.
- A session is only known once switchboard has listed its host after the session started.
- For a session switchboard did not start, only the command line of the process is known.
  Environment variables set in front of it, as in `ANTHROPIC_BASE_URL=… claude`, are not part of
  it. Start such agents from the overview or with `switchboard new -e`, and they come back with
  their variables.
- Resuming Codex follows its documentation and has not been tried with a running Codex yet.
- Guests cannot restore sessions.

See also [[Interactive Overview]], [[Command Reference]] and [[Files and Directories]].
