## Installation

### The version is wrong after installing a package

`switchboard --version` shows `0.0.0` or a self-built version: an older binary, for example in
`~/.local/bin` or `~/go/bin`, comes before `/usr/bin` in your `PATH`.

```sh
which -a swb switchboard                         # shows every copy in PATH order
rm ~/.local/bin/swb ~/.local/bin/switchboard     # only the copies outside /usr/bin
rm -f ~/go/bin/switchboard
hash -r
switchboard --version
switchboard hooks install                        # the hooks still point to the removed binary
```

Also remove or fix `binary = "~/.local/bin/switchboard"` for hosts in `config.toml` that now use
the package.

### `swb: command not found`

Archives and `go install` do not create the short name; see
[Installation](Installation#the-short-name-swb).

## Status

### Agents show no status, or `unknown`

- Run `switchboard hooks install` on the machine where the agent runs, and restart the agent if it
  does not pick up the change.
- The hooks contain the absolute path of the binary. After moving or replacing switchboard, run
  `hooks install` again; otherwise every hook call fails.
- Look into `hook.log` in the state directory (`~/.local/state/switchboard/hook.log`).
- `unknown` while one of the agent's menus (`/config`, `/model`) is open is expected.
- Codex runs new or changed hooks only after you trusted them under `/hooks`, also after an
  update of switchboard changed them.
- `hooks install` says the settings `changed in the meantime`: the agent wrote them while the
  question was open. Run it again.
- `--command … must run switchboard or swb with the argument hook`: give the path of the binary
  followed by ` hook`.

### The status is `idle` although the agent works, or the other way round

A hook event wins for five seconds, then the screen. After an interrupt with Esc there is no hook
event, so only the screen tells. The screen recognition was tested with Claude Code 2.1; other
versions may need adjustments. Please open an issue with a `switchboard peek SESSION -n 0` of the
screen.

### No usage limits in the session view

Only for subscription accounts, only after the first response in a session, and only if the
agent's status line is switchboard's (`hooks install`). Check that the user settings
(`~/.claude/settings.json`) still contain `statusLine` with `switchboard statusline` and the
switchboard hooks; a tool that rewrites the file may drop them. If not, run `switchboard hooks
install` again. A `statusLine` in a project's own settings
wins over the user settings. Values marked `old` are the last ones any session of the account
received; they are updated with its next request.

## Overview

### `… has no window N; nothing was typed`

The window switchboard knows for the session does not exist any more, for example because the
agent now runs in another window. Pass the right one with `-w`; once the agent reports through
its hooks again, switchboard knows the new window.

### `… was chosen, but the input line holds unsent text`

The dialog was answered, but text you left in the agent's input line kept switchboard from typing
yours, so the two did not go out together. Attach and send or clear the draft.

### `the interactive overview needs a terminal`

Over ssh, use `ssh -t host switchboard`.

### Box-drawing characters look garbled

The live screen of the overview shows them correctly; `peek` and the scrollback rely on a hardcopy, and
screen 4.09 stores only the low byte of each character in a hardcopy. Latin-1 characters come out
right, other symbols do not. screen 5 does not have this problem.

### Mouse movements show up as `35;28;55M` in a session

A program in that session switched on mouse tracking and did not switch it off, for example
because it crashed. screen keeps the mode for the session and switches it on in your terminal
each time you attach, so your terminal reports every mouse movement. Select the session in the
overview and press `M`: switchboard switches the tracking off from outside, without typing into
the program. `M` again switches it back on.

Claude Code is different: it switches mouse tracking on by itself and keeps switching it on while
it runs, so the mouse comes back soon after `M`, and the status line says so. Agents started with
`n` or `switchboard new` get `CLAUDE_CODE_DISABLE_MOUSE=1` and do not do this. For agents you
start yourself, run `switchboard hooks install` on that machine: it adds
`"env": {"CLAUDE_CODE_DISABLE_MOUSE": "1"}` to `~/.claude/settings.json`. Then restart the agent,
for example with `claude --resume`. For a single run, `CLAUDE_CODE_DISABLE_MOUSE=1 claude --resume`
does the same.

### `PgUp` shows only a few lines

screen keeps 100 lines of scrollback by default. Put `defscrollback 10000` into `~/.screenrc`; it
applies to windows opened afterwards.

### A dialog cannot be answered

See [Answering Dialogs](Answering-Dialogs#what-cannot-be-answered-from-switchboard). Attach with
`enter` and answer it there.

### `Answering … failed: the dialog changed`

The screen no longer showed the dialog you confirmed, so nothing was sent. Look again and answer
the current dialog.

## Hosts

### A host is `offline`

- `switchboard hosts check` tells what fails for each host.
- ssh must work without a password prompt: try `ssh -o BatchMode=yes HOST true`.
- The binary must be in the `PATH` of a non-interactive shell there, or set `binary`.
- Both ends need the same version; `hosts install HOST` brings the host up to date.
- A host that failed is tried again after 30 seconds.

### `no answer in time; the request may still have been carried out there`

The host did not answer within 20 seconds. The request may have run anyway, so look (for example
with `peek`) before you repeat a `send` or start an agent again.

### `the switchboard there is too old for this; update it`

The remote switchboard does not know a newer operation. Install the same version on both ends.

## Notifications

- `switchboard notifications test` reports what failed for each channel.
- Problems with real alerts go to `hook.log`.
- `desktop` does not work under WSL; use ntfy.
- An older switchboard refuses a configuration with unknown settings; update it first.

## Guests

### The guest gets `Permission denied (publickey)`

- `switchboard guests` shows whether the guest exists and how many keys it has.
- `switchboard guests log` lists rejected connections with the fingerprints of the offered keys;
  compare them with `ssh-keygen -lf KEY.pub` on the guest's side.
- With many keys in the ssh agent, the server may give up before the right one comes (6 attempts);
  the guest can pick the key with `ssh -i KEY -o IdentitiesOnly=yes`.

### ssh warns that the host identification has changed

The host key file `~/.config/switchboard/ssh_host_ed25519_key` was removed or replaced, so a new
one was created. Tell the guest the new fingerprint (`switchboard guests`) and let them remove the
old entry with `ssh-keygen -R "[your-machine]:2222"`.

### The guest sees no sessions

- A share names the session **without the PID**: `payments-api`, not `52310.payments-api`.
  `switchboard share` prints the running sessions that match.
- A server started as a service may see other sessions than you if `SCREENDIR` or `XDG_*`
  directories differ; see [Guests](Guests#running-the-server-permanently).

### `this server shows the overview and needs a terminal`

The guest connected without a terminal (`ssh -T`, or a command). Connect with plain
`ssh -p 2222 host`, or `ssh -t`.

### The server does not start

- `guests.toml … may be changed by other users`: `chmod go-w ~/.config/switchboard/guests.toml`.
- `… other users may write to its directory`: `chmod go-w ~/.config/switchboard`.
- `… belongs to another user`: the file must belong to the user the server runs as.
- `… may be read by other users` for the host key: `chmod 600` on it.
- `address already in use`: another program uses the port; set another with `--listen`.
- `already runs (PID …)`: one server per user is enough.
- `must not run as root`: start it as the user whose sessions it shares.

## Agents that talk

### The agent says the switchboard tools are not there

Run `switchboard mcp install` (with `--agent` for Codex, Gemini CLI, Qwen Code or GitHub Copilot CLI) and restart the agent; a
running agent loads new MCP servers only when it starts.

### `switchboard mcp does not know your terminal session`

The agent runs outside screen, or does not pass `$STY` to its MCP servers. Start it inside a
screen session; for Codex, `mcp install --agent codex` adds `env_vars = ["STY", "WINDOW"]`.

### A message arrives, but the agent is not woken

- `switchboard hooks install` sets up the hook that waits after each turn; restart the agent.
- The team may have `--no-wake`, or talking may be paused (`switchboard team` says so).
- An agent is woken at most 20 times an hour, and only for mail it was not woken for yet.
- Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI are not woken while idle; they hear of mail at the end of their next turn.

### The woken agent stops at a permission prompt

Allow the tools of switchboard: `switchboard mcp install` offers it, or answer the prompt from the
overview.

### `this conversation went back and forth too often`

The limit on answers stopped a conversation, to avoid a loop. The agents can start a new one if it
really needs to go on.

## Still stuck?

Open an [issue](https://github.com/jagottsicher/switchboard/issues) with the output of
`switchboard --version`, what you did and what happened. Leave out secrets and the contents of
screens you do not want to share. Security problems go through the private channel described in
[[Security]].
