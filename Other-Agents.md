Besides Claude Code, switchboard integrates with Codex, Gemini CLI and aider, and any other agent
or script can report through `switchboard notify`.

## Codex and Gemini CLI

`--agent` picks the agent for `hooks print`, `hooks install` and `hooks uninstall`:

```sh
switchboard hooks install --agent codex
switchboard hooks install --agent gemini
```

| Agent | Where the hooks go | What it reports |
|---|---|---|
| Codex | `~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`) | working, waiting for approval, idle after a turn or an interrupt, exited |
| Gemini CLI | `~/.gemini/settings.json` | working, waiting for approval (its `ToolPermission` notification), idle after a turn, exited |

**Codex runs new hooks only after you trust them:** open `/hooks` in Codex once after
installing.

## aider

aider has no hooks, only a command it runs when it waits for input. `hooks print --agent aider`
prints the two lines to add to `~/.aider.conf.yml` yourself:

```sh
switchboard hooks print --agent aider
```

switchboard then learns when aider is idle; it does not see aider working or asking for
confirmation. `hooks install --agent aider` refuses and shows the lines instead.

## Any other agent or script

Run `switchboard notify` inside the screen session of the agent:

```sh
switchboard notify --status working "Running the migration"
switchboard notify --status waiting "Need a decision on the schema"
switchboard notify --status idle "Build finished"
```

The status is one of `working`, `waiting`, `idle`, `exited` and `unknown`. Without `--status`,
only the message is updated. `--session` and `--window` override `$STY` and `$WINDOW` when the
command does not run inside the session. `notify --status waiting` and `notify --status idle`
also trigger [[Notifications]].

A session started with `switchboard new` counts as an agent from the start, so a long-running
script started that way appears in the agents-only view (`a`) as well.

## What only works with Claude Code so far

- the status from the screen,
- answering dialogs by label.

For the other agents, attach or use `send`. Codex reports its usage limits through its session
log, and any agent can report them with `notify --limit` (see
[Usage limits](Agent-Status-and-Hooks#usage-limits)). The integration with Codex, Gemini CLI and aider
follows their documentation and has not yet been tried with each of them running; reports are
welcome.
