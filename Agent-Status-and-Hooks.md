switchboard combines three sources to know what an agent is doing:

1. **hooks** that the agent runs on its events,
2. messages sent with **`switchboard notify`**,
3. the **visible screen** of each session.

## Status values

| Status | Meaning |
|---|---|
| `waiting` | The agent needs input or a permission decision. |
| `working` | The agent is busy. |
| `idle` | The agent has finished its turn. |
| `exited` | The agent session has ended. |
| `unknown` | Marked as an agent, but nothing reported yet, or one of its menus is open. |
| `-` | A plain screen session without an agent. |

A session counts as an agent when it was started with `switchboard new`, when it reported
through hooks or `notify`, or when its screen looks like an agent.

## Hooks

Each hook calls `switchboard hook`, which stores the event for the screen session it runs in,
taken from `$STY` and `$WINDOW`. The hook

- never prints anything (some agents would read its output as input),
- always exits with status 0,
- does not call screen,

so it cannot block or slow down the agent. Problems go to `hook.log` in the state directory, see
[[Files and Directories]].

### Setting up hooks (Claude Code)

On every machine where agents run:

```sh
switchboard hooks install
```

It shows what it is going to change, asks, writes a backup and merges the hooks into the user
settings (`~/.claude/settings.json`, or `$CLAUDE_CONFIG_DIR/settings.json`). Existing hooks and
settings stay; running it again replaces older switchboard entries instead of adding duplicates.

- If the settings file changes while `hooks install` asks, for example because the agent wrote
  it, nothing is written; run the command again.
- `--command` sets another hook command. It must run `switchboard` or `swb` with the argument
  `hook` (any path, quoted if needed), so that later runs recognize the entries.
- For Claude Code it also sets `CLAUDE_CODE_DISABLE_MOUSE=1` in the `env` section, unless that
  section names the variable already. Claude Code otherwise keeps switching on mouse tracking,
  and inside screen every mouse movement reaches it as text such as `35;28;55M`. Agents that
  switchboard starts get the variable anyway; this covers those you start yourself, after a
  restart. `hooks uninstall` leaves it in place.
- `switchboard hooks print` shows the settings without changing anything.
- `switchboard hooks uninstall` removes them again.
- Running agents usually pick up the change on their own; otherwise restart them.
- The hooks contain the **absolute path** of the switchboard binary. If you move or replace the
  binary (for example when switching to a package), run `hooks install` again.

For Codex, Gemini CLI, Qwen Code, GitHub Copilot CLI and aider see [[Other Agents]].

### Which event means what

| Event | Status |
|---|---|
| prompt submitted, tool about to run, tool finished | working |
| permission requested, permission or question dialog shown | waiting |
| turn finished (also after an error) | idle |
| idle notification of the agent | idle |
| session ended | exited |

An interrupt with Esc sends no event; the screen detection covers that case.

## Usage limits

`hooks install` also makes `switchboard statusline` the status line command of Claude Code. The
agent runs it whenever its status line is redrawn and passes it the use of the account's usage
limits: the five-hour window and the weekly window, with the time each one resets. switchboard
stores them, and the overview shows them in the title of the session view, for example
`· 5h ██▏   42% · 7d ████▏ 83%`: a bar five cells wide, each full block 20 %, the rest to an
eighth of a cell, rounded down, in orange from 80 % and in red from 90 %. A window that has been reset since
is left out.

- An existing status line command keeps running: switchboard runs it with the same input and
  passes its output through; `hooks uninstall` puts it back. Without one, the status line stays
  empty, as the overview shows the limits.
- The limits come only for subscription accounts, not API keys, and only after the first response
  in a session.
- They belong to the account, not to the session. switchboard keeps the latest report of each
  account in `accounts/` in the state directory, and every session of the account shows it, also
  one that has been idle for hours. The account is the configuration directory on the host:
  `$CLAUDE_CONFIG_DIR` or `~/.claude`.
- An agent only learns new values from its own requests; switchboard does not ask for them and
  uses no tokens. When no session of the account has worked for more than ten minutes, the title
  says how old the values are, for example `· 2h old`.
- Codex writes the limits into its session log after every response; its hooks read them from
  there, for the account `$CODEX_HOME` or `~/.codex`.
- Any other agent or script reports them with
  `switchboard notify --account NAME --limit 5h=42 --limit 7d=83`.
- A `statusLine` in a project's own settings takes precedence over the user settings.

## notify

Agents and scripts without hooks report from inside their screen session:

```sh
switchboard notify --status waiting "Need a decision on the schema"
switchboard notify --status idle "Build finished"
switchboard notify --account myagent --limit 5h=42 --limit 7d=83@1764500000
```

See [[Other Agents]].

## Status from the screen

`list` and the overview also read the visible screen of every session and recognize Claude Code:

- **working**: the footer offers to interrupt with Esc,
- **waiting**: a permission, question or trust dialog; its question becomes the message,
- **idle**: the input line.

This covers what hooks cannot report: after an interrupt or a denied permission the agent sends
no further event, but the screen shows the input line again. It also finds agents in sessions
without hooks. While one of the agent's menus is open, such as `/config` or `/model`, the status
is `unknown`.

### Which source wins

- A hook event less than five seconds old takes precedence, because the screen lags behind.
- After that, a recognized screen wins.
- If the screen is not recognized, the status from hooks and `notify` stays.
- A session missing from `screen -ls` is gone, whatever was reported.

The recognition uses plain text in the bottom lines and was tested with Claude Code 2.1; other
versions may need adjustments.
