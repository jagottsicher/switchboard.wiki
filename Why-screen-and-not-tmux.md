switchboard supports GNU screen and only GNU screen. This was decided on purpose, not out of habit.
Here are the reasons, and, so that you can judge them, also what tmux does better.

## 1. One process per session: one agent crashing never takes the others along

Every screen session is a process of its own. `screen -S api` and `screen -S web` are two
independent servers with two sockets; one can hang, crash, be killed by the out-of-memory killer
or be ended with `screen -X quit`, and the other one does not notice.

tmux keeps all sessions of a user in a single server process. Its own manual says what
`kill-server` does: it destroys all sessions. A crash, a hang or a killed tmux server ends every
session at once.

For a control room of agents this is the decisive point. Agents run for hours, often unattended,
each in the middle of its own work. A single process that holds all of them is a single point of
failure for all of them. With screen, the worst case is one lost session, not ten.

## 2. Nothing is shared between sessions that you did not share

Because every screen session is its own process, it has its own environment, its own options and
its own copy buffer. What one session does stays in that session.

In tmux, sessions on one server share state by design: the global environment
(`set-environment -g`) that new windows of every session inherit, the global options, and the
paste buffers, which belong to the server and not to a session. Text copied in one agent's
session can be pasted into another one's.

When several agents work in parallel, possibly for different projects, separation is what you
want by default. switchboard's own sharing between agents ([[Agents That Talk]]) is explicit,
limited and logged; it does not need a multiplexer that shares by default.

To be fair: none of this isolates agents from each other. They run as the same user, and real
isolation needs separate users or containers, see [[Security]]. But screen does not add shared
state on top.

## 3. It is already there, on old and on minimal systems

screen has been part of Unix systems for decades. It is preinstalled or one package away on
practically every distribution, on the BSDs and on macOS through Homebrew, including the old
servers and minimal images where agents often end up. switchboard's packages install it as a
dependency. (Red Hat removed it from the base of RHEL 8 and later; there it comes from EPEL.)

## 4. Everything switchboard needs, without a client and without configuration

switchboard needs exactly four things from the multiplexer, and screen has all of them built in,
for any session, from any process, with no client attached and without a line of configuration:

| switchboard needs | screen |
|---|---|
| list the sessions | `screen -ls` |
| read what a session shows | `screen -X hardcopy` |
| type into a session | `screen -X stuff` |
| share a session with the person at the keyboard | `screen -x` |

Sessions you started by hand appear just like the ones switchboard started. There is no plugin,
no special session type, no `.screenrc` change.

## 5. Attaching shares, it does not take over

switchboard always attaches with `screen -x`. A session that is attached on your laptop stays
attached there, and both screens show the same agent. Guests attach the same way, each with their
own `screen -x` process, which switchboard can end on its own when a share is taken back.

## 6. One multiplexer done right instead of two done halfway

switchboard reads agents' dialogs from the screen and answers them by label, and it decides
from the screen whether an agent waits, works or is idle. Doing that safely means knowing exactly
what the multiplexer delivers: screen 4.09 stores only the low byte of each character in a
hardcopy, screen 5 stores UTF-8, stuff drops arguments longer than about 760 bytes, a window that
does not exist swallows typed text without an error. Each of these is known, tested and handled
for screen, on both versions, in CI on Linux and macOS.

Supporting tmux as well would double every one of these surfaces: a second parser, a second
capture format, a second way of typing, a second set of edge cases for answering dialogs, where a
mistake means a wrong choice sent to an agent. switchboard would rather be exact for one
multiplexer than approximate for two.

## What tmux does better, and why it does not change the decision

- **`capture-pane` is a better hardcopy.** It can include colors and join wrapped lines.
  switchboard does not need colors, and handles wrapped lines itself.
- **Panes, a status bar and scripting** are richer in tmux. switchboard *is* the overview and the
  status display, so it does not need the multiplexer's.
- **Many people prefer tmux for their daily terminal.** That is fine: switchboard does not care
  what you use for your own shell. It only needs the agents in screen sessions, one per session.

None of these outweighs one process per session, nothing shared by default, and an
implementation that is exact rather than broad.
