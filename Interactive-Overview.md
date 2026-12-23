Run `switchboard` (or `swb`) without a command. Over ssh, use `ssh -t host switchboard`; without
a terminal the overview refuses to start.

## Layout

```
switchboard · 8 sessions · 2 waiting (tab) · guests: anna (payment-gateway)     ← title
  SESSION                    STATUS   AGE   SCREEN    GIT                      MESSAGE / DIRECTORY  ← list
› 41207.billing-api          waiting  4s    detached  feature/rounding ↑2 ~3 !1  Do you want to proceed?
  agents:8812.inventory-svc  waiting  52s   detached  feature/reorder ↑1 ~4 ?2   Do you want to create…
  …
── 41207.billing-api · window 0 · 5h ████▏ 84% · 7d ███   61% · ! Money.java also changed in payment-gateway ──  ← session view
⏺ Line items are rounded before they are summed now, and the new test passes.
 …
── 1-3 answer  enter attach  s send  n/N new  / filter  a agents  q quit  (back: Ctrl-a d) ─  ← keys
```

- **Title:** number of sessions, how many agents wait (`tab` jumps to them), active filter,
  hosts that are offline, "talk paused" while messages between agents are paused, and the [[Guests]] connected to this machine with the session each one
  looks at.
- **List:** all sessions of this machine and of the [configured hosts](Several-Hosts), mixed
  together regardless of host. Agents that wait come first, then working and idle ones, plain
  screen sessions last. Within each of those groups, the one that changed most recently comes
  first: for an agent with a status report, when it last changed status (so an idle agent that
  just finished its turn is above one that has been idle longer); for a plain screen session, or
  an agent known only from its screen, when its screen last visibly changed. `agents:` in front of
  a name means the session runs on the host `agents`. The list takes at most two fifths of the
  terminal and scrolls.
  - `overview.group_by_host` (see [[Configuration]]) restores the sort switchboard used before
    0.12.1: by host (this machine first), then by session ID, ignoring recency. `switchboard list`
    uses the same setting.
  - Recency is each host's own clock: a session on a host whose clock runs ahead can show as more
    recent than one that actually changed later on a different host.
- **Columns:** `STATUS` (see [[Agent Status and Hooks]]), `AGE` of the last report, `SCREEN`
  (`attached`, `detached`, `multi`, `dead`), `GIT` (see [Git](#git) below), and the agent's
  message or its directory.
- **Session view:** the live screen of the selected session with its colors, or its history (`h`)
  or messages (`m`). Its title
  shows the window, the [usage limits](Agent-Status-and-Hooks#usage-limits) of the agent's
  account as bars (each block 20 %; orange from 80 %, red from 90 %), agents in other clones that
  changed the same files, the branch, and hints for scrolling.
- **Key line:** the keys that work for the selected session, drawn as a line across the width;
  a status message, such as `back from 41207.billing-api`, appears at its right end.

The overview refreshes every two seconds.

## Git

When the directory of a session is in a git repository, the `GIT` column shows its state, such as
`feature/rounding ↑2 ~3 !1`:

| Mark | Meaning |
|---|---|
| branch | the checked-out branch, or `@` and the commit when HEAD is detached |
| `↑2` `↓1` | commits ahead of and behind the upstream branch |
| `+1` `~3` `=1` `?2` | staged, modified, unmerged and untracked paths |
| `!1` | files that an agent in another clone of the same repository changed too (red) |
| `git?` | git did not answer within two seconds |

- **Which directory:** the one the agent reported through its hooks, or else the one switchboard
  last saw for the session (the same that [[Restoring After a Restart]] uses).
- **Overlapping changes:** changed files are those that differ from the upstream, uncommitted or in
  commits that are not pushed yet. Clones are the same repository when their `origin` URLs match,
  in ssh or https form, on this machine or on other hosts; without an `origin`, only worktrees of
  one repository on one machine are. Agents in the same working tree are not compared. The title
  of the selected session names the other agent and up to two files.
- **Cost:** git runs at most every ten seconds per directory, with a two-second limit, never
  fetches and never takes the index lock. Ahead and behind are as of the last fetch.
- **Narrow terminals** leave the column out. `switchboard list` has a `GIT` column too, and
  `list --json` carries the full state. Guests see branch and counts only, not the files or the
  repository URL.

## Colors

A hardcopy of screen holds only text. To show the screen with its colors, switchboard attaches an
invisible display of exactly the window's size for a moment, records how screen draws the window,
and detaches again; the agent notices nothing, and the session shows as attached for a fraction
of a second. Scrolled back, the view shows the plain scrollback. `[overview] colors = false` in
the [[Configuration]] switches it off.

## Keys

| Key | Action |
|---|---|
| `↑`/`↓`, `k`/`j` | select a session |
| `g`/`G`, `home`/`end` | first or last session |
| `tab`/`shift+tab` | next or previous agent that waits for you, on any host |
| `enter` | attach with `screen -x`; `Ctrl-a d` brings you back |
| `PgUp`/`PgDn` | scroll the session view into the scrollback and back; `esc` returns to the live screen |
| `s` | type a line and send it with Enter; an empty line sends only Enter. While the agent shows a dialog switchboard can read (those of Claude Code), nothing is sent, and the next `s` offers the line again |
| `M` | switch the mouse tracking of the selected session off, or on again; Claude Code keeps switching it on unless it runs with `CLAUDE_CODE_DISABLE_MOUSE=1`, which `hooks install` sets (see [[Troubleshooting]]) |
| `1`–`9` | answer the dialog of a waiting agent, see [[Answering Dialogs]] |
| `h` | switch the session view between screen and history |
| `m` | switch the session view to the messages the session sent and received, see [[Agents That Talk]] |
| `c` | open the chat of the selected session, beside its screen or in its place, see [[Chat]] |
| `C` | open the chat with one person directly; `tab` picks the person |
| `n` | start a new agent on the host of a session moved to on purpose, or locally otherwise: directory, then command |
| `N` | start a new screen session with a login shell and no agent, the same way |
| `R` | start the sessions again that ran before a host restarted, after `y`; `f` forgets them, see [[Restoring After a Restart]] |
| `/` | filter by name, status, directory or message; `esc` clears it |
| `a` | only agents, or all sessions |
| `r` | refresh now (not shown in the key line) |
| `q`, `Ctrl-c` | quit |

Keys typed quickly over a slow connection may arrive together; the overview handles each of them
as a command of its own, and a digit always needs a confirmation of its own.

## Scrolling

`PgUp` pauses the session view and shows older lines from the scrollback; the title says how many
lines up you are. `PgDn` back to the end, or `esc`, makes it follow the session live again.

## History

`h` replaces the screen with the history of the selected agent, the same as
`switchboard history`:

```
14:02:11      working    1m32s  Read, Bash ×2, Edit
14:03:43      waiting      12s  Permission requested: Bash
14:03:55      working    2m10s  Bash, Edit
14:06:05      idle       4m06s+
```

Each line is a stretch of time in one status: when it began, how long it lasted (`+` while it
still lasts), and the tools used or the question asked. It is built from the hook and `notify`
events of the session (the latest 2000), so changes that send no event, such as an interrupt
with Esc, are missing. The event log is removed when the session ends.

## Starting agents

`n` asks for a directory and suggests the directory the overview was started in; on another
host, the parent directory of the selected agent there, or the home directory. `tab` completes
the directory on that host like a shell: only directories, hidden ones only when the name starts
with a dot, and a second `tab` lists the matches when there are several. The agent starts on the
host of a session moved to on purpose with `↑`/`↓`, `k`/`j`, `g`/`G` or `tab`/`shift+tab`; it
starts locally when no session was moved to that way, even if the list happens to have one
selected already, for instance right after a restart when only restored remote sessions are
there yet (see [[Restoring After a Restart]]). To start on a remote host right away, move to one
of its sessions first, even if it is the only row shown.

- the session is named after the directory and what runs in it: the program of the command for
  an agent, `sh` for a shell started with `N` (`~/src/billing.api` → `billing-api-claude` or
  `billing-api-sh`, then `billing-api-claude-2` and so on if taken),
- the command runs through the login shell of that host, so the `PATH` is the one of a terminal,
- `~` is the home directory on that host,
- when the agent ends, for example with `/exit`, the session asks `Close this screen session?
  [y/N]`: `y` closes it, anything else (also `enter` or `Ctrl-C`) keeps it open with a login shell
  in the same directory, and the agent is listed as `exited`; a failed command shows its exit
  status first,
- the new window gets the size of the terminal the overview runs in, not the 80×24 of a detached
  screen session, so its view is not shrunk and attaching needs no redraw,
- the new session is selected as soon as it appears; if "agents only" (`a`) or the filter would
  hide it, the overview switches them off and says so, so a new shell from `N` never runs unseen.

After the directory, `n` asks for the command. It offers `claude` and `claude --resume`; `up` and
`down` switch between them, and the line can be edited before `enter`: add flags, or put
environment variables in front. `esc` goes back to the directory, and the next agent starts with
the last choice. Other commands, and profiles with flags and environment variables of their own,
are set in the [[Configuration]]:

```toml
[start]
command = "claude --resume"
proxy = "http://127.0.0.1:8787"

[[start.profile]]
name = "resume proxied"
command = "claude --resume"
proxied = true
```

A proxied agent is Claude Code with `ANTHROPIC_BASE_URL` set to `proxy` from the configuration: a
gateway such as OmniRoute, a service such as DeepSeek, or a proxy that trims the context. When the
proxy changes, press `ctrl+p` while `n` asks for the command and type the new URL; `enter` puts it
into the command line and saves it as `proxy` for the next agents. In a profile that sets
`ANTHROPIC_BASE_URL` in its own `env`, `ctrl+p` changes it for that one start only. Agents that are
already running keep their address. The variables reach the command through `env`, so they work with
every login shell and on remote hosts.

## Bell

With `bell = true` in `[notify]`, the overview rings the terminal bell when an agent on any shown
host starts to wait or finishes its turn. See [[Notifications]].

## In a guest's overview

Guests see the same overview with fewer keys: only the shared sessions of one machine, no `n` or `N`, and
`s`, `1`–`9` and `enter` only where the share allows them. See [[Guests]].
