switchboard controls terminals in which coding agents run. That makes a few things worth knowing.
The authoritative text is
[SECURITY.md](https://github.com/jagottsicher/switchboard/blob/main/SECURITY.md), which also says
how to report a vulnerability: privately, through the Security tab of the repository, never in a
public issue.

## Access to a session is access to its user

Whoever can type into an agent's session, attach to it or answer its dialogs can run any command
as the user the agent runs as. switchboard adds no isolation on top of that.

## Remote hosts

- switchboard runs the system `ssh` with the host alias from its configuration, so your
  `~/.ssh/config`, keys and known hosts decide whom you connect to.
- On the remote side, `switchboard serve --stdio` talks only over the standard input and output of
  that ssh session. It does not listen on a network port.
- `hosts install` copies your own binary or downloads the release of the same version and checks
  it against the checksums of the release before it installs anything.

## Answering dialogs

switchboard picks a choice by its label and sends it only if the screen still shows the dialog
the choice was made for. Approving a permission request from the overview still approves what the
agent asked for, so read the request first.

## Hooks

`switchboard hook` stores status information in the state directory (mode 0700), never prints to
the agent and always exits with status 0. It stores tool names and messages, not tool input or
output, which may contain secrets.

## Guests

`switchboard serve --ssh` is the one part of switchboard that listens on a network port.

- **A share is trust, not isolation.** `send` lets a guest tell an agent what to do and approve
  its requests; `attach` gives the terminal itself, where `Ctrl-a c` opens a shell. Both amount to
  running commands as you. Only `view` is read-only, and it still shows whatever is on the screen,
  including secrets.
- **Keys only.** Public key authentication with the keys in `guests.toml`. The file must belong
  to you and must not be writable by other users, nor its directory; nobody gets in while it
  cannot be read. The identity is read from the
  key that was proven during the handshake, not from a key that was merely offered.
- **Nothing but the overview.** Commands, subsystems, forwarding, client environment variables and
  sessions without a terminal are refused. Every request is checked against the current shares.
- **Everything is recorded** in `guests.jsonl` (mode 0600), refusals included. If the log cannot
  be written, the server reports it in its own log.
- **Silent connections cannot keep guests out.** Connections that have not authenticated have 10
  seconds and a small pool of their own.
- **The host key is yours to vouch for.** Tell guests its fingerprint on another channel.
- **Run it as yourself, never as root**, and expose its port only as far as needed, for example
  only on a VPN address.

Real isolation between people needs separate users or containers. See [[Guests]].

## Agents that talk to each other

- **Teams are guardrails, not walls.** They protect against mistakes, loops and careless
  instructions, not against an agent that sets `$STY` to pretend to be another session. Put only
  agents into one team whose work you trust together.
- **Messages are requests from colleagues**, never words of the user. A message can still
  contain instructions, so an agent can be misled by it like by any other text it reads.
- **Allowing the tools** lets woken agents act on their own; what they do after reading a
  message is subject to their normal permissions.
- **Limits and a stop:** answers per conversation, messages per sender, wakes per agent, message
  and file sizes, and `switchboard talk pause`. Everything is logged in `talk.jsonl`.
- **Across hosts**, the relay decides with the teams of its own machine and stamps the host of
  each sender itself, so an agent cannot claim another host. Anything running as the user on a
  host can still queue messages in the name of that host's sessions, so a compromised host can
  reach every agent its sessions may talk to, and no other: a message from a shell outside any
  session on another host is held to the same rule. Only a shell on the relay's own machine may
  write to any session.
- **Relay-only keys** (`switchboard talk relay-key`) are restricted with `restrict` and the forced
  command `serve --stdio --relay-only`: no shell, no terminal, no forwarding. The server answers
  only the relay's operations from an allowlist, and lists only the agents' names, status, message
  and directory; `--sessions` narrows that to some agents. The relay's owner can still write to
  those agents, and they act on what they read. A second, unrestricted line for the same key in
  `authorized_keys` would void the restriction; `relay-key --add` refuses such a key.

## Supply chain

- Release archives come with `checksums.txt`; the apt and rpm repositories are signed with the
  key published at `https://pkg.switchboard.jens-schendel.com/signing-key.asc`.
- The GitHub Actions in the workflows are pinned to commit hashes.
