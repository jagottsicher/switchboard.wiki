switchboard works without any configuration. Settings go into
`$XDG_CONFIG_HOME/switchboard/config.toml`, by default `~/.config/switchboard/config.toml`. The
file is optional; a setting switchboard does not know is an error, so typos do not go unnoticed.
If the file cannot be read, the overview still starts with this machine only and shows the error.

The overview creates the file and its directory the first time it starts, with every setting
commented out as an example; remove the `#` in front of what you need. It never changes a file
that is there. The apt and rpm packages install the same file as
`/usr/share/doc/switchboard-tui/config.example.toml`, and the release archives contain it as
`config.example.toml`. A package cannot create the file itself: it is installed for the whole
machine, not for one user.

## Full example

```toml
# Other machines whose sessions the overview shows. See "Several Hosts".
[[host]]
name = "agents"                       # name in switchboard, as in agents:SESSION
ssh = "agents.example.org"            # host alias for ssh; defaults to name
binary = "~/.local/bin/switchboard"   # switchboard on that machine; defaults to switchboard

[[host]]
name = "gpu"                          # ssh alias "gpu", switchboard in its PATH

# Alerts when an agent waits for you or has finished. See "Notifications".
[notify]
on = ["waiting", "done"]              # which changes alert; this is the default
delay = "10s"                         # alert only if still waiting or done then
bell = true                           # the overview rings the terminal bell
desktop = true                        # desktop notification on the agent's machine
ntfy = "https://ntfy.sh/your-topic"   # push message through ntfy
ntfy_token = "tk_..."                 # access token for a protected topic
command = "my-alert"                  # any command, run with sh -c

# What n in the overview starts. See "Interactive Overview".
[start]
command = "claude --resume"           # run through the login shell; defaults to claude
proxy = "http://127.0.0.1:8787"       # base URL of proxied agents; this is the default

[[start.profile]]                     # commands to choose from after the directory
name = "resume proxied"
command = "claude --resume"
proxied = true                        # sets ANTHROPIC_BASE_URL to proxy
env = { NAME = "value" }              # any other environment variables

# How the overview shows the selected session and sorts the list. See "Interactive Overview".
[overview]
colors = true                         # with its colors; this is the default
group_by_host = false                 # sort by host instead of recency; this is the default

# The SSH server for guests. See "Guests".
[guests]
listen = ":2222"                      # address and port; this is the default

# Agents on different hosts. See "Agents That Talk".
[talk]
name = "laptop"                       # this machine in teams, as laptop:SESSION; defaults to the host name
relay = true                          # the overview relays between hosts; this is the default

# The chat between you and your guests. See "Chat".
[chat]
name = "dev"                          # your name in the chat; defaults to your login name
keep = 1000                           # messages a room keeps; this is the default
keep_days = 30                        # days a room keeps messages; this is the default
```

## Reference

### `[[host]]`

| Key | Default | Meaning |
|---|---|---|
| `name` | required | name in switchboard; no colons, spaces or leading dash; unique |
| `ssh` | `name` | host alias for `ssh`; `~/.ssh/config` applies |
| `binary` | `switchboard` | path of switchboard on the host; `~/` is the home directory there |
| `relay_only` | `false` | reached only by the relay of messages between agents, with a key that may do nothing else; its sessions are not shown. See [Agents That Talk](Agents-That-Talk#a-relay-without-a-shell) |

### `[notify]`

| Key | Default | Meaning |
|---|---|---|
| `on` | both | `"waiting"`, `"done"` or both |
| `delay` | `"10s"` | Go duration such as `"30s"` or `"2m"`; `"0s"` alerts at once |
| `bell` | `false` | the overview rings the bell |
| `desktop` | `false` | `notify-send` (Linux) or the notification center (macOS) |
| `ntfy` | none | http or https URL of an ntfy topic |
| `ntfy_token` | none | token for a protected topic |
| `command` | none | command run with `sh -c`, with `SWITCHBOARD_*` variables |

### `[start]`

| Key | Default | Meaning |
|---|---|---|
| `command` | `claude` | command for new agents, run through the login shell of the host |
| `proxy` | `http://127.0.0.1:8787` | base URL of proxied agents, as seen from the host they run on; `ctrl+p` in the `n` dialog changes it |

Without profiles, `n` offers `command`, and for the default `claude` also `claude --resume`,
and both of them proxied once `proxy` is set. With `[[start.profile]]` entries, it offers those instead, in their order:

| Key | Default | Meaning |
|---|---|---|
| `name` | the command | shown in the overview |
| `command` | required | command with its arguments and flags, run through the login shell |
| `proxied` | `false` | sets `ANTHROPIC_BASE_URL` to `proxy` for the command |
| `env` | none | environment variables for the command; `ANTHROPIC_BASE_URL` here gives the profile an address of its own and cannot be combined with `proxied` |

### `[overview]`

| Key | Default | Meaning |
|---|---|---|
| `colors` | `true` | show the screen of the selected session with its colors |
| `group_by_host` | `false` | sort the list by host, then by session ID, as switchboard sorted before 0.12.1, instead of by how recently a session changed; also used by `switchboard list` |

### `[guests]`

| Key | Default | Meaning |
|---|---|---|
| `listen` | `":2222"` | address of the SSH server for guests, such as `"100.64.0.1:2222"` |

## guests.toml

Guests and shares are kept in a file of their own, `~/.config/switchboard/guests.toml`, which
`switchboard guests` and `switchboard share` maintain:

```toml
[[guest]]
name = "anna"
keys = ["ssh-ed25519 AAAAC3Nza... anna@laptop"]

[[share]]
session = "payments-api"   # screen session name, or a pattern such as "api-*"
guest = "anna"
allow = "send"             # view, send or attach
```

- Guest names: 1 to 32 lower-case letters, digits, dots, dashes or underscores.
- A key belongs to one guest only; keys are given without `authorized_keys` options.
- The file must not be writable by other users (mode 0600 when written by switchboard).
- The server reads it again whenever it changes.

### `[talk]`

| Key | Default | Meaning |
|---|---|---|
| `name` | short host name | name of this machine among the hosts of the relay; no colons or spaces |
| `relay` | `true` | the overview relays messages between hosts while it runs; `false` leaves it to `switchboard talk relay` |

### `[chat]`

| Key | Default | Meaning |
|---|---|---|
| `name` | login name | your name in the [[Chat]]; no guest can be given the same name |
| `keep` | `1000` | how many messages a room keeps, 1 to 100000; `0` is the default |
| `keep_days` | `30` | for how many days a room keeps messages, 1 to 100000; `0` is the default |

`switchboard serve --ssh` reads `[chat]` when it starts; restart it after a change.

## teams.toml

Teams of agents that see each other and talk, maintained by `switchboard team`, in
`~/.config/switchboard/teams.toml`:

```toml
[[team]]
name = "shop"
members = ["api-*", "web-shop", "build:web-*"]   # session names or patterns, HOST:PATTERN for other hosts
allow = "talk"                    # see, or talk
wake = true                       # wake idle members for messages (default)
```

Like `guests.toml`, it must belong to you and must not be writable by other users. See
[[Agents That Talk]].

## Environment variables

| Variable | Effect |
|---|---|
| `XDG_CONFIG_HOME` | where `switchboard/config.toml`, `guests.toml` and the host key live |
| `XDG_STATE_HOME` | where the state directory lives |
| `XDG_RUNTIME_DIR` | where the ssh control sockets for remote hosts live |
| `SCREENDIR` | screen's socket directory, as for screen itself |
| `CLAUDE_CONFIG_DIR`, `CODEX_HOME` | where `hooks install` finds the agent's settings |
| `STY`, `WINDOW` | set by screen; tell `hook` and `notify` which session they run in |
