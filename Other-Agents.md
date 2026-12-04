Besides Claude Code, switchboard integrates with Codex, Gemini CLI, Qwen Code, GitHub Copilot CLI
and aider, and any other agent or script can report through `switchboard notify`.

## Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI

`--agent` picks the agent for `hooks print`, `hooks install` and `hooks uninstall`:

```sh
switchboard hooks install --agent codex
switchboard hooks install --agent gemini
switchboard hooks install --agent qwen
switchboard hooks install --agent copilot
```

| Agent | Where the hooks go | What it reports |
|---|---|---|
| Codex | `~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`) | working, waiting for approval, idle after a turn or an interrupt, exited |
| Gemini CLI | `~/.gemini/settings.json` | working, waiting for approval (its `ToolPermission` notification), idle after a turn, exited |
| Qwen Code | `~/.qwen/settings.json` | working, waiting for approval, idle after a turn, exited, errors |
| GitHub Copilot CLI | a file of its own, `~/.copilot/hooks/switchboard.json` (or under `$COPILOT_HOME`) | working, waiting for approval, idle after a turn, exited, errors |

**Codex skips new or changed hooks without a word until you trust them:** open `/hooks` in Codex
and trust them after installing, and again whenever `hooks install` changed them, for example
after an update of switchboard. Codex runs its hooks through `$SHELL -lc`, so your login profile
must not print anything and should start quickly.

`switchboard mcp install --agent …` sets up the tools for [[Agents That Talk]] for each of them.
For GitHub Copilot CLI, the entry passes `STY` and `WINDOW` as `${STY}` and `${WINDOW}`, because
it does not pass the environment on by itself.

## DeepSeek and other models through Claude Code

DeepSeek documents how to run its models in Claude Code by setting `ANTHROPIC_BASE_URL` and
`ANTHROPIC_AUTH_TOKEN`. Started that way, the agent is Claude Code and reports through its hooks
like any other. Give the variables to the one session with `-e` instead of putting them into the
user settings, which would change every session:

```sh
switchboard new ds -C ~/src/api -e ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic \
  -e ANTHROPIC_AUTH_TOKEN="$DEEPSEEK_API_KEY" -- claude
```

Such a session shows no usage limits, because Claude Code reports them only for subscription
accounts.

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
[Usage limits](Agent-Status-and-Hooks#usage-limits)). The integration with Codex, Gemini CLI,
Qwen Code, GitHub Copilot CLI and aider follows their documentation and has not yet been tried
with each of them running; reports are welcome.
