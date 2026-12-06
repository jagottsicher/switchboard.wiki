Every command has `--help`. `swb` is the same program under a shorter name. `SESSION` is the full
screen ID (`12345.api`), the PID, or a unique name, with `HOST:` in front for a configured host.

## Overview of all commands

```sh
switchboard                                     # the interactive overview
switchboard list [-a] [--json] [--all|--host H] # sessions with agent status
switchboard peek SESSION [-n 40] [-w WINDOW]    # last lines of a screen, without attaching
switchboard send SESSION "text" [--no-enter]    # type text and press Enter; "-" reads stdin
switchboard answer SESSION [CHOICE] [-t TEXT]   # answer a dialog by the label of a choice
switchboard attach SESSION                      # screen -x; detach with Ctrl-a d
switchboard restore [NAME...] [-n] [--forget]   # start the sessions again that ran before a restart
switchboard history SESSION [-n 20]             # when the agent worked, waited and was idle
switchboard new NAME [-C DIR] [-e N=V] -- CMD   # start an agent in a new detached session
switchboard notify [--status S] [--limit W=P] "text"  # report status, message, usage limits
switchboard notifications test                  # send a test alert to every channel
switchboard hooks print|install|uninstall       # manage the agent hooks
switchboard hosts check                         # check the configured hosts
switchboard hosts install HOST                  # install switchboard and its hooks on a host
switchboard team [add|remove|list]              # teams of agents that see each other and talk
switchboard talk [send|inbox|log|pause|resume|relay|relay-key]  # messages between agents and hosts
switchboard talk relay                          # carry messages between agents of different hosts
switchboard mcp [install|uninstall]             # the tools for agents that talk
switchboard guests [add|remove|list|log]        # guests of the SSH server
switchboard share SESSION GUEST... [--allow A]  # share sessions: view, send or attach
switchboard unshare SESSION [GUEST...]          # take shares back
switchboard serve --ssh [--listen ADDR]         # the SSH server for guests
switchboard chat [ROOM] [-n 50]                 # chat rooms with unread counts, or one room
switchboard chat post ROOM "text"               # write in a chat room; "-" reads stdin
switchboard chat send-file ROOM PATH            # share a file of up to 25 MB in a chat room
switchboard chat save ID [DEST]                 # save a file shared in the chat
switchboard --version
```

## Exit status

| Status | Meaning |
|---|---|
| `0` | everything worked |
| `1` | the command failed |
| `2` | wrong arguments or flags |
| `3` | a host could not be reached |
| `4` | part of the work was done, the rest failed (see stderr), e.g. `list --all` with an offline host |

`hook`, `statusline` and `mcp` are called by agents and keep their own statuses: `hook` always ends with
0 (`hook wake` and `hook remind` use 2 to hand a message to the agent).

## Sessions

### `list`

| Flag | Meaning |
|---|---|
| `-a`, `--agents` | only sessions with agents |
| `--all` | this machine and all configured hosts |
| `--host H` | only this configured host (repeatable) |
| `--json` | JSON output for scripts |

Sessions that need attention come first. Status values are explained in
[[Agent Status and Hooks]]. The `GIT` column shows the branch and changes of the session's
directory, as in the [overview](Interactive-Overview#git); `--json` includes the full git state
under `git`.

### `peek SESSION`

| Flag | Meaning |
|---|---|
| `-n`, `--lines N` | number of lines; `0` = all, including the scrollback (default 40) |
| `-w`, `--window N` | screen window (default: the window the agent reported, else 0) |

### `send SESSION [TEXT...]`

Types the text and presses Enter; several words are joined with spaces. A window that does not
exist is refused, instead of letting screen drop the text. With `-` as the text, it
reads standard input. Without text, only Enter is sent. Characters screen interprets (`\`, `^`,
`$`) are escaped and long text is sent in chunks. Two senders never mix their text: each one
types its text and its Enter before the next one starts.

Text with Enter is refused while the agent shows a dialog, because Enter or a digit would pick one
of its choices. This works for the dialogs switchboard can read from the screen, which are those
of Claude Code; for other agents, text is sent as before. Answer the dialog with `answer` first, or send anyway with `--force`. Only Enter,
and text with `--no-enter`, are sent as before.

| Flag | Meaning |
|---|---|
| `--no-enter` | do not press Enter |
| `--force` | send even while the agent shows a dialog |
| `-w`, `--window N` | screen window |

### `answer SESSION [CHOICE...]`

Without a choice it prints the question and the choices. With one it picks the choice with
exactly that label. See [[Answering Dialogs]].

| Flag | Meaning |
|---|---|
| `-t`, `--text TEXT` | text that goes with the choice |
| `-w`, `--window N` | screen window |

### `attach SESSION`

Attaches with `screen -x` (or `ssh -t HOST screen -x` for a remote session). `Ctrl-a d` detaches.

### `history SESSION`

| Flag | Meaning |
|---|---|
| `-n`, `--lines N` | number of entries; `0` shows all (default 20) |

### `new NAME [-C DIR] [-e NAME=VALUE]... -- COMMAND [ARGS...]`

Starts the command in a new detached screen session named `NAME` and marks it as an agent. Run
from a terminal, the new window gets the size of that terminal instead of 80×24.

```sh
switchboard new api -C ~/src/api -- your-agent --resume
switchboard new build -- make watch
switchboard new api -C ~/src/api -e ANTHROPIC_BASE_URL=http://127.0.0.1:8787 -- claude
```

`-e` sets an environment variable for the command and can be repeated. The last example sends
the agent's requests through a proxy on the same machine; any variable works the same way.

When the command ends, the session asks `Close this screen session? [y/N]`. `y` closes it;
anything else keeps it open with a login shell, so quitting an agent does not lose the terminal.

### `restore [NAME...] [-n] [--forget] [--all|--host H]`

Starts the sessions again that ran before the machine restarted, or only those named: each in its
old directory and under its old name. An agent resumes its conversation, any other session gets a
login shell with its command typed in again. Sessions without an agent come first. `-n` shows what
would be started, `--forget` forgets the sessions instead. `--host` and `--all` work as with
`list`. See [[Restoring After a Restart]].

## Status and alerts

### `notify [--status STATUS] [--limit WINDOW=PERCENT[@RESET]]... [TEXT...]`

Reports the status of the agent in the current screen session, see [[Other Agents]].

| Flag | Meaning |
|---|---|
| `--status S` | `working`, `waiting`, `idle`, `exited` or `unknown` |
| `--limit W=P[@R]` | use of a usage-limit window, e.g. `5h=42` or `7d=83@1764500000` (reset as Unix time or RFC 3339); repeatable |
| `--account NAME` | account the limits belong to; all sessions of the account show the latest |
| `--session ID` | screen session (default: `$STY`) |
| `--window W` | screen window (default: `$WINDOW`) |

### `notifications test`

Sends a test alert to every channel configured in `[notify]` and reports what failed.

### `hooks print`, `hooks install`, `hooks uninstall`

| Flag | Meaning |
|---|---|
| `--agent A` | `claude` (default), `codex`, `gemini` or `aider` |
| `--command CMD` | hook command (default: absolute path of switchboard + ` hook`); must run `switchboard` or `swb` with the argument `hook`; `print` and `install` |
| `--settings FILE` | settings file (default: the agent's user settings); `install` and `uninstall` |
| `-y`, `--yes` | do not ask; `install` and `uninstall` |

`install` shows the change, asks, writes a backup and merges; running it again replaces older
switchboard entries. For Claude Code it also sets `CLAUDE_CODE_DISABLE_MOUSE=1` in the `env`
section, unless the variable is there already; `uninstall` leaves it. See [[Agent Status and Hooks]].

### `hook` and `statusline`

Called by the agents, not by you: `hook` stores a hook event, `statusline` stores the usage limits
and prints nothing, or with `--then COMMAND` runs your previous status line command with the same
input and prints its output.

## Hosts

### `hosts check`

Connects to every configured host, starts switchboard there and lists its sessions, reporting
for each host whether this works.

### `hosts install HOST`

Installs switchboard on `HOST` through ssh: this binary if the platform is the same, otherwise
the release of the same version for that platform, checked against the release checksums. Then it
runs `hooks install` there.

| Flag | Meaning |
|---|---|
| `--no-hooks` | do not set up the hooks |
| `-y`, `--yes` | set up the hooks without asking |

See [[Several Hosts]].

### `serve --stdio`

The remote end that another switchboard starts through ssh. You never run it by hand.

## Agents that talk

See [[Agents That Talk]] for the full picture.

### `team add TEAM SESSION... [--allow see|talk] [--no-wake]`

Creates a team or adds members. Members are session names or patterns, `HOST:PATTERN` for
sessions of another host. `--allow` defaults to
`talk`; `--no-wake` keeps messages from waking idle members.

### `team remove TEAM [SESSION...]`, `team list`

Removes members, or the whole team without members; lists the teams.

### `talk send SESSION TEXT... [--file FILE]... [--reply ID]`

Sends a message as the session it runs in, or as a shell outside any session.

### `talk inbox [--all] [--keep]`, `talk log [-n 50] [--session ID]`

The messages of the session it runs in (`--keep` leaves them unread); the log of all messages,
refusals, wakes and pauses.

### `talk pause`, `talk resume`

Stop all messages and wakes, and allow them again.

### `talk relay [--interval 3s] [--once]`

Carries messages between the agents of this machine and of the configured hosts until it is
stopped, as the overview does while it runs. Only one relay runs per machine; a second one, or
the overview, leaves it to the first. Packaged as the user service `switchboard-relay`.

### `mcp install [--agent claude|codex|gemini] [--yes] [--no-allow]`, `mcp uninstall`

Registers the MCP server for an agent; for the default agent it also offers an allow rule for its
tools.

### `mcp`

The MCP server on standard input and output; the agent starts it.

### `hook wake`, `hook remind`

Called by the agents: wait for mail after a turn and wake the agent, or remind it at the end of
a turn.

## Guests

See [[Guests]] for the full picture.

### `serve --ssh`

Runs the SSH server for guests until it is stopped.

| Flag | Meaning |
|---|---|
| `--listen ADDR` | address, such as `:2222` or `100.64.0.1:2222` (default: `[guests] listen`, else `:2222`) |

### `guests` and `guests list`

Shows whether the server runs, its address and host key fingerprint, and every guest with the
number of keys, the shares and the current connections.

### `guests add NAME [KEYFILE|-]`

Adds the public keys in `KEYFILE` (`-` for standard input) to the guest, creating the guest if
needed. Lines in the format of `authorized_keys`, without options.

| Flag | Meaning |
|---|---|
| `--github USER` | take the keys from `https://github.com/USER.keys` |

```sh
switchboard guests add anna anna_ed25519.pub
switchboard guests add tom --github tom-codes
ssh-add -L | switchboard guests add me-laptop -
```

### `guests remove NAME`

Removes the guest and its shares. A connected guest is disconnected.

### `guests log`

| Flag | Meaning |
|---|---|
| `-n`, `--lines N` | number of entries (default 50) |

### `share SESSION GUEST... [--allow view|send|attach]`

`SESSION` is a session name without the PID, or a pattern such as `'api-*'`. Sharing again changes
the access. `--allow` defaults to `view`.

```sh
switchboard share payments-api anna --allow send
switchboard share 'api-*' anna tom
```

### `unshare SESSION [GUEST...]`

Removes the shares of `SESSION`, written exactly as shared, for the given guests or for everyone.

## Chat

See [[Chat]] for the full picture.

### `chat [ROOM]`

Without `ROOM`, lists the chat rooms with the number of messages you have not read. With `ROOM`,
prints its latest messages and marks them read. `ROOM` is a session of this machine, `@NAME` for the direct room
with the guest `NAME`, or the name of a room as `chat` lists it.

| Flag | Meaning |
|---|---|
| `-n`, `--lines N` | number of messages to print, 0 for all (default 50) |

### `chat post ROOM TEXT...`

Writes a message; `-` as the text reads it from standard input. At most 4 KB.

### `chat send-file ROOM PATH`

Shares a regular file of up to 25 MB; links are not followed. Prints the ID of the message.

### `chat save ID [DEST]`

Copies the file shared with the message `ID` to `DEST`, or into the current directory. An
existing file is never overwritten.

### `chat clear ROOM`

Hides the messages the room holds now from you; the others still see them.

### `chat reset ROOM`

Removes every message of the room and the files shared in it, for everyone. One message is left
that says you cleared the room, and the guest log records it.

| Flag | Meaning |
|---|---|
| `-y`, `--yes` | do not ask first |

### `chat who ROOM`

Lists who may read the room: you, and the guests the session is shared with, or the two people of
a direct room.

