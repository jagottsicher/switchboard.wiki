The overview can show and control the sessions of other machines that you reach with ssh. They
appear in the same list, with the host name in front (`agents:8812.inventory-svc`), and every key
and command works the same for them.

## Configuration

`~/.config/switchboard/config.toml` (or `$XDG_CONFIG_HOME/switchboard/config.toml`):

```toml
[[host]]
name = "agents"                     # name in switchboard, as in agents:SESSION
ssh = "agents.example.org"          # host alias for ssh; defaults to name
binary = "~/.local/bin/switchboard" # switchboard on that machine; defaults to switchboard
```

## Setting up a host in one step

```sh
switchboard hosts install agents
```

1. It reads the platform of the host with `uname -sm` over ssh.
2. Same platform as yours: it copies your switchboard. Otherwise it downloads the release of the
   same version for that platform and checks it against the release checksums. A build that is
   not a release can only be copied to a host with the same platform.
3. The binary goes to the `binary` path of the host if that is a path, otherwise to
   `~/.local/bin/switchboard`. It first arrives next to it as `switchboard.new` and replaces the old
   one only once its size is right and it starts there, so a broken upload or a binary the host
   cannot run leaves the working switchboard in place.
4. It runs `switchboard hooks install` there, which asks first (`--yes` skips the question,
   `--no-hooks` skips the hooks).

The host can also be any ssh alias that is not configured yet; switchboard then shows the lines
to add.

## Setting up a host by hand

1. Install the **same version** of switchboard as on your machine; both ends check that they speak
   the same protocol. A [package](Installation) is the easiest way.
2. Set `binary`, unless `switchboard` is in the `PATH` of a **non-interactive** shell there. A
   command run over ssh does not read your interactive shell setup, so `~/.local/bin` and
   `~/go/bin` are often missing. The packages install into `/usr/bin`, which is always there.
3. Run `switchboard hooks install` there.

Then check: `switchboard hosts check`.

## Using several hosts

- The overview shows all hosts together; `tab` jumps to waiting agents on any of them.
- `list --all` shows all hosts on the command line, `list --host NAME` one host. Hosts that
  cannot be reached are named in warnings; when none of the hosts can be listed, `list` fails.
- Address remote sessions as `HOST:SESSION` in `peek`, `send`, `answer`, `attach` and `history`.
- `n` starts a new agent and `N` a plain shell on the host of a session moved to on purpose;
  `tab` completes directories on that host. Without moving to one, both start locally, even if a
  remote session happens to be the one selected -- the case right after a local restart, where
  the local sessions are gone and only restored remote ones are left in the list (see
  [[Restoring After a Restart]]).
- If switchboard runs as another user on a host than on your machine, the overview shows its
  sessions as `user@host:SESSION`, for example `deploy@ci:4711.api-claude`. That is only how they
  are shown; address them as `ci:4711.api-claude` as before.

## How it works

- switchboard runs the system `ssh` with only the host alias, so your `~/.ssh/config` applies with
  its user, port, keys and jump hosts.
- One ssh connection per host stays open while the overview runs. switchboard starts
  `switchboard serve --stdio` there and exchanges JSON lines over it. Nothing listens on a network
  port.
- Attaching runs `ssh -t HOST screen -x SESSION` and shares that connection, which ssh keeps open
  for ten minutes after the last use (ControlMaster).
- A host that cannot be reached is marked `offline` in the title and tried again after 30
  seconds; the other hosts are not held up.
- A request that gets no answer within 20 seconds fails with "no answer in time". It may still
  have been carried out on the host, so look before you repeat it.
- ssh must work without a password prompt, for example with a key in your ssh agent.

## Hosts and agents that talk

Agents on different hosts can talk to each other through a relay on the machine that reaches all
hosts; see [[Agents That Talk]]. For a machine of someone else, a key that only serves the relay
is enough: mark the host with `relay_only = true`, and it takes part in the relay without showing
in the overview. See [Agents That Talk](Agents-That-Talk#a-relay-without-a-shell).

## Hosts and guests

Guests of one machine see only that machine's sessions. To share sessions of another host, run
the [SSH server for guests](Guests) there too.
