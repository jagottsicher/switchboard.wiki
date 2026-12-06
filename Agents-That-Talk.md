> New in v0.4.0.

The agents in your sessions can work together instead of side by side. A backend agent tells the
frontend agent that the new endpoint is ready and sends the API description along; a coordinating
agent hands out tasks, waits for the others and collects their results; an agent stuck on a
question asks the one that wrote the code. switchboard connects them, wakes the one a message is
for, and keeps all of it under your control.

```sh
switchboard team add shop api-gateway web-shop     # these two may see each other and talk
switchboard hooks install                          # agents report, and idle ones can be woken
switchboard mcp install                            # agents get the tools to talk
```

Then tell one of them, for example: "When the orders endpoint works, tell the agent in web-shop
how to call it." It uses the tools of switchboard to find its colleague and send the message. The
agent in web-shop is idle, so switchboard wakes it; it reads the message, does the work and
answers, and the first agent is woken in turn. `m` in the overview shows the conversation of the
selected session.

```
── 52310.web-shop · messages (m: screen) ───────────────────────────────────────
14:02:11  api-gateway → web-shop: POST /orders works on :8080, spec attached (1 file)
14:02:12  web-shop was woken (1 unread)
14:02:13  web-shop read 1 message
14:05:40  web-shop → api-gateway: The checkout page calls it now; please add CORS for :3000.
```

## Teams

Nothing is shared until you set up a team. Members are session names without the PID, or
patterns such as `'api-*'`, so a team also covers sessions you start later under those names.

| Team setting | Members can |
|---|---|
| `--allow see` | see each other with their status, read each other's screen and history |
| `--allow talk` (default) | also send each other messages and files |
| `--no-wake` | messages wait until the receiver looks, instead of waking it |

```sh
switchboard team                                   # list the teams
switchboard team add watchers 'api-*' monitor --allow see
switchboard team remove shop web-shop              # one member
switchboard team remove shop                       # the whole team
```

Teams are kept in `~/.config/switchboard/teams.toml`, which must belong to you and must not be
writable by other users.

## What the agents can do

`switchboard mcp` is an MCP server that the agent starts. It knows the agent's session from the
environment of screen and offers these tools:

| Tool | What it does |
|---|---|
| `list_agents` | the colleagues in the agent's teams, with status, current message or question, and directory |
| `read_screen`, `read_history` | what a colleague shows and did |
| `send_message` | a message, optionally with files and as an answer to a message |
| `read_inbox` | the messages that arrived |
| `wait_for_message` | wait for an answer |
| `wait_for_agent` | wait until a colleague is no longer working |

Messages reach the agent as coming from a colleague, never as words of the user, and the server
asks agents to keep messages short and to end conversations. Files are copied into the
receiver's mailbox, so the receiver gets them even if the sender changes them later.

## Waking up

When a message arrives for an idle agent, switchboard wakes it with a short note naming the
sender; the agent then reads the message with its tools. With Claude Code this works while the
agent waits at its prompt, through a hook that `hooks install` sets up and that waits in the
background after each turn. Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI cannot be woken that way; they are told about new
mail at the end of their next turn. Waking never types into the session, so it cannot answer a
dialog by accident.

So that a woken agent can read and answer on its own, `mcp install` offers to allow the tools of
switchboard without a permission prompt each time. Without that, the woken agent stops at the
prompt, which you can answer from the overview as any other dialog.

## Under control

- Every message, refusal, wake and pause goes to `talk.jsonl` in the state directory;
  `switchboard talk log` shows it.
- Limits stop agents that would talk in circles: 20 answers within one conversation, 30 messages
  per sender in ten minutes, 20 wakes per agent in an hour, 16 KB per message, 8 files and 25 MB
  per message.
- `switchboard talk pause` stops all messages and all waking at once, and the overview shows
  "talk paused" until `switchboard talk resume`.
- `switchboard talk send SESSION "text"`, `talk inbox` and `talk log` do the same as the tools,
  from a shell; messages from a shell outside any session are marked as such.

## Setting up an agent

| Agent | `switchboard mcp install --agent …` | Waking |
|---|---|---|
| Claude Code | `claude` (default): `claude mcp add --scope user`, and on request an allow rule | while idle |
| Codex | `codex`: a `[mcp_servers.switchboard]` section in `~/.codex/config.toml` that passes `STY` and `WINDOW` | at the end of a turn |
| Gemini CLI | `gemini`: an entry in `mcpServers` of `~/.gemini/settings.json` | at the end of a turn |
| Qwen Code | `qwen`: an entry in `mcpServers` of `~/.qwen/settings.json` | at the end of a turn |
| GitHub Copilot CLI | `copilot`: an entry in `mcpServers` of `~/.copilot/mcp-config.json` that passes `STY` and `WINDOW` | at the end of a turn |

`switchboard mcp uninstall` removes it again. The agent must run inside a screen session, and a
running agent picks up a new MCP server only after a restart.

## Agents on different hosts

> New in v0.5.0.

Teams can span the hosts switchboard knows (see [[Several Hosts]]). Name a session of another
host as `HOST:SESSION`, with the host name from the configuration:

```sh
switchboard team add release api-gateway build:'web-*' --allow talk
```

Messages between hosts go through a **relay** on the machine that reaches all hosts, usually the
one where you run the overview. The overview relays while it is open; `switchboard talk relay`
keeps it going without the overview, and the packages bring it as a systemd user service:

```sh
systemctl --user enable --now switchboard-relay
```

Every few seconds, the relay fetches the messages waiting on each host, checks them against the
teams of its own machine, puts each into the receiver's mailbox on its host and only then removes
it from the sender's host. It also tells every host which agents of the other hosts its agents may
see, so `list_agents` shows them as `build:52310.web-shop`. A message to another host is queued
at once and arrives a few seconds later; the receiver is woken as for a local message, and an
answer with `reply_to` finds the way back on its own.

| Topic | How it works |
|---|---|
| Who decides | the teams of the relay's machine, for talking and for waking; teams on the hosts only decide between their own sessions |
| Name of the relay's machine | `[talk] name` in its configuration, or its host name; see [[Configuration]] |
| Sender's host | stamped by the relay from the host it fetched the message from; an agent cannot claim another host |
| Shell on another host | a message from a shell outside any session reaches only the sessions that one of its host's sessions may talk to, and wakes only where one of them would; a shell on the relay's machine may write to any session |
| Host offline | messages wait and are tried again; after 24 hours they come back to the sender with a note |
| Session ended, or no team allows it | the message comes back to the sender at once, with the reason |
| Host with an older switchboard | messages come back with a note; the relay says once that the host needs an update |
| Connection lost after delivery | the relay may deliver again; the receiver drops what it already has |
| `see` across hosts | status, current message and directory; screen and history stay on their host |
| Files | 8 MB together per message to another host |
| Stop | `switchboard talk pause` on the relay's machine stops all messages between hosts |

Every host needs a switchboard of the same version, with `hooks install` and `mcp install` done
there. Use one relay for a group of hosts: if two machines list each other and both relay, set
`relay = false` in `[talk]` on all but one.

## A relay without a shell

The relay reaches other hosts with ssh, so by default it needs a full login there. For someone
else's machine, a key that may only serve the relay is enough. On the machine that grants access:

```sh
switchboard talk relay-key anna-relay.pub                         # print the authorized_keys line
switchboard talk relay-key anna-relay.pub --sessions 'api,web-*' --add   # add it after asking
```

The line is `restrict,command="… serve --stdio --relay-only …" ssh-ed25519 …`: whatever the other
side asks for, sshd runs the relay server, with no terminal and no forwarding. It answers only
`list` (agents only: name, status, message, directory), `talk_outbox`, `talk_ack`,
`talk_deliver` and `talk_directory`; everything else gets the error code `relay_only`.

| `--sessions` | Effect |
|---|---|
| not given | all agents of the machine take part |
| `api,web-*` | only agents in sessions with matching names: others are not listed, messages to them come back to the sender, and their own messages stay in the outbox |

On the relay's machine, give the key its own ssh alias with `IdentityFile` and
`IdentitiesOnly yes`, and set `relay_only = true` for the host:

```toml
[[host]]
name = "bob"
ssh = "bob-relay"
relay_only = true
```

- The host is not shown in the overview or in `list --all`; `list --host bob`, `peek bob:…`,
  `send`, `attach` and `hosts install` refuse it with a clear message.
- `hosts check` shows `ok, relay only, N agents for the relay`.
- Its ssh connection uses its own control socket, so it never shares a connection with a full
  login to the same account.
- If a host without `relay_only` turns out to be served relay-only, the overview warns:
  set `relay_only = true`.
- Use a key made only for this: sshd uses the first line of a key in `authorized_keys`.

## What teams protect

Teams, limits and the log guard against mistakes, loops and careless instructions. They do not
isolate agents from each other: all agents run as the same user, and a process that wants to can
set `$STY` and pretend to be another session. A message is a request from a colleague, and a
good agent treats it as one, but put only agents into one team whose work you trust together. See [[Security]].


## Commands

```sh
switchboard team [add|remove|list]              # teams
switchboard talk send SESSION TEXT [--file F]   # a message from a shell
switchboard talk inbox [--all] [--keep]         # the messages of this session (inside screen)
switchboard talk log [-n 50] [--session ID]     # messages, refusals, wakes, pauses
switchboard talk pause | resume                 # stop or allow all of it
switchboard talk relay [--interval 3s] [--once] # carry messages between hosts
switchboard mcp install | uninstall [--agent A] # set up the tools for an agent
switchboard mcp                                 # the MCP server itself; the agent starts it
```
