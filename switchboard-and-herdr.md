[herdr](https://herdr.dev) is another open-source tool for running many coding agents in the
terminal. People who know one often ask about the other. This page compares them as fairly as we
can.

> The facts about herdr come from its own documentation at herdr.dev, read in November 2026
> (version 0.9.5 of its terminal app). They may have changed since. If something here is wrong or
> out of date, please open an issue.

## The same goal

Both answer the question that comes up as soon as several agents run at once: who is working, who
is done, and who waits for me? Both show that at a glance, both let you look at an agent without
switching to it, and both reach agents on other machines over ssh.

## Different foundations

**herdr is a terminal multiplexer of its own, rebuilt around agents.** In its own words, it is
"the runtime your coding agents live on": one Rust binary that runs in the terminal you already
use and brings its own panes, tabs and workspaces, with tmux-style prefix keys as well as mouse
support. A background server keeps the panes running when you close the client; you reattach by
starting `herdr` again. After a full restart of that server, herdr restores the workspaces, tabs,
panes, directories and layout, but not the processes that ran in them.

**switchboard is a control room on top of GNU screen.** It is not a multiplexer and does not want
to be one. Your agents run in ordinary screen sessions, also the ones you started by hand before
switchboard was installed. switchboard runs no daemon: it reads the sessions when you look, and
the sessions run on whether switchboard runs or not. For real work you attach with `screen -x` and
come back with `Ctrl-a d`. Why screen and not tmux is explained in [[Why screen and not tmux]].

Everything else follows from this difference.

## Side by side

| | herdr (terminal app) | switchboard |
|---|---|---|
| Agents run in | panes of herdr's own server | GNU screen sessions, also existing ones |
| When the tool is gone | the herdr server keeps them; after a full restart of the server, the layout comes back, the processes do not | screen keeps them; switchboard has no server to lose |
| Several agents at once | tiled panes, live side by side | a list with status, and the live screen of the selected agent, with its colors |
| Status | the agent's process and the bottom of its screen, by detection rules for more than 20 agents; some agents report their state themselves | hooks of Claude Code, Codex and Gemini CLI, the notification command of aider, and `switchboard notify` for anything else; reading the screen as a fallback for Claude Code |
| States | idle, working, blocked, done (idle but not seen yet), unknown | working, waiting, idle, exited, unknown, plus the agent's last message and its history |
| Dialogs | type into the pane, or send keys through the socket API | read from the screen and answered by the label of a choice, from the overview or the command line, checked against what the dialog showed |
| Other machines | `herdr machine add`, over SSH, with a herdr server on each machine; all machines appear in one sidebar | `[[host]]` in the configuration, over your system ssh with `~/.ssh/config`; all hosts appear in one list; nothing runs on the host between uses |
| Agents working together | a socket API through which agents open panes, read other panes, type into them and wait for each other | messages and files through MCP tools, under teams, limits, a pause and a log, also across hosts |
| Other people | several clients can attach to one server | guests through switchboard's own SSH server, with rights per session and an audit log |
| Notifications | inside herdr, in the terminal or as system notifications, with sounds | terminal bell, desktop, ntfy push, or any command |
| Platforms | Linux, macOS, Windows | Linux, macOS and the BSDs, wherever GNU screen runs |
| Apps | a separate native and mobile app, built on herdr-core, which does not share agents with the terminal app | the terminal only |
| License | Apache-2.0 | AGPL-3.0 |

## In detail

### Recognising what an agent does

herdr finds the agent's process in each pane and reads the live bottom of the pane, following
detection rules that it keeps per agent and updates from herdr.dev; you can override them locally.
Its documentation lists more than 20 agents. Some agents report their state to herdr through an
integration or an escape sequence, and herdr then uses that instead of reading the screen. herdr
marks an agent as blocked only when the bottom of the screen matches a known approval, question or
permission prompt.

switchboard takes the status primarily from the agents themselves: the hooks of Claude Code,
Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI report when the agent works, asks and is done, and aider reports through its
notification command. Any other agent or script can report with `switchboard notify`. Reading
the screen is the fallback, for Claude Code, for example when a turn was cancelled with Esc and no
hook fired. herdr recognises more agents out of the box; switchboard knows fewer agents, but those
it knows report their state directly. See [[Agent Status and Hooks]] and [[Other Agents]].

### Answering an agent

In herdr you answer in the pane itself, or an agent or script sends keys through its socket API.
Its documentation warns that an idle status is no permission to approve an action.

switchboard reads the dialog from the screen, shows its choices and answers by the label, not the
number, because the same number means different things in different dialogs. Before it types, it
checks that the dialog still looks as it did, so an answer never lands in a dialog that has
changed in between. You can do this from the overview, from the command line and as a guest with
the right to send. See [[Answering Dialogs]].

### Agents that work together

herdr gives agents a socket API: they can open panes and workspaces, start agents, read the output
of other panes, type into them and wait until an agent is done or blocked. This is powerful for
orchestration. Its documentation describes no access control between agents: input to a pane
goes to whatever runs in it.

switchboard lets agents send each other messages and files through MCP tools instead of typing
into each other's terminals. Nothing is shared until you put agents into a team, and the team
decides whether they may only see each other or also talk. Idle agents are woken for a message,
limits stop conversations that go in circles, `switchboard talk pause` stops everything, and every
message is logged. Since v0.5.0 this also works across hosts, through a relay. See
[[Agents That Talk]].

### Several machines

Both reach other machines over SSH and show them in one view. herdr runs its own server on each
machine and streams the screens of the machine you select; the others report their workspaces,
agent states and notifications. switchboard starts `switchboard serve --stdio` on each host
through your system ssh for as long as the overview runs, so your `~/.ssh/config` applies with
users, keys and jump hosts, and nothing runs on the host in between. See [[Several Hosts]].

### Other people

herdr lets several clients attach to one server. Its documentation does not describe access for
other people with limited rights.

switchboard can let other people in: guests connect with any ssh client to a small SSH server of
switchboard and see only the sessions you share with them, with the right to view, send or attach
per session, and every action goes to an audit log. See [[Guests]].

## Which one?

- **herdr** suits you if you want a new terminal workspace built around agents: panes side by side,
  workspaces and tabs, detection for many agents out of the box, Windows support, and an app for
  desktop and phone.
- **switchboard** suits you if your agents live in screen sessions, on your machine or on servers,
  and should stay there, and if you want to answer their dialogs without attaching, let other
  people in with limited rights, or let agents work together across hosts under rules you set.

switchboard is a terminal program like any other, so nothing stops you from running its overview
in a herdr pane; the agents it shows stay in their screen sessions.

## Sources

- [herdr.dev](https://herdr.dev) and the documentation of its terminal app at
  [herdr.dev/tui/docs](https://herdr.dev/tui/docs/install/): agents, agent automation, socket
  API, integrations, persistence and remote, session state, connecting machines
- [herdr on GitHub](https://github.com/herdrdev/herdr)
- [herdr-core](https://herdr.dev/core/)
