## Configuration (`$XDG_CONFIG_HOME/switchboard`, default `~/.config/switchboard`)

| File | Content |
|---|---|
| `config.toml` | your settings, see [[Configuration]] |
| `guests.toml` | guests and shares, maintained by `guests` and `share` (mode 0600) |
| `teams.toml` | teams of agents that talk, maintained by `team` (mode 0600) |
| `ssh_host_ed25519_key` | host key of the SSH server for guests, created on first start (mode 0600) |

## State (`$XDG_STATE_HOME/switchboard`, default `~/.local/state/switchboard`, mode 0700)

| Path | Content |
|---|---|
| `sessions/` | one record per screen session: status, message, window, directory, usage limits |
| `activity/` | one file per screen session with a hash of its last-seen content and when it last changed; the fallback the list sorts a session by when it has no record, or no `status_since` (see [[Interactive Overview]]) |
| `accounts/` | the latest usage limits of each agent account, shared by all its sessions |
| `events/` | the hook and `notify` events of each session (JSON lines, rotated at 1 MB), the source of the history |
| `hook.log` | problems of the hooks and of alerts |
| `restore-HOSTNAME.json` | the sessions that run now and those that ran before the last restart, for [[Restoring After a Restart]]; the `.lock` and `.run.lock` files next to it guard it and a running restore |
| `guests.jsonl` | the audit log of the guests, including their chat messages (rotated at 4 MB to `guests.jsonl.1`) |
| `chat/` | one file of JSON lines per [[Chat]] room, `read/` with what each person has read, `clear/` with up to where each person cleared a room for themselves, `files/` with shared files |
| `talk/` | one mailbox per session: `new/` and `cur/` messages, `files/` copies of attachments |
| `talk/outbox/` | messages to agents of other hosts, until the relay has delivered them |
| `talk/directory.json` | the agents of other hosts this machine's agents may see, from the relay |
| `talk/relay.lock` | held by the relay of this machine, so that only one runs |
| `talk.jsonl` | the log of messages, refusals, wakes and pauses (rotated at 4 MB) |
| `guests/` | which guests are connected and whether the server runs; files of a server that died are removed |

Records and event logs of sessions that no longer exist are cleaned up when sessions are listed.

## Runtime

| Path | Content |
|---|---|
| `$XDG_RUNTIME_DIR/switchboard/` (or `/tmp/switchboard-UID/`) | ssh control sockets for remote hosts (mode 0700) |
| a private directory under `$XDG_RUNTIME_DIR` (or the system temp directory) | a screen hardcopy while it is read; removed right after (mode 0700) |

## Files switchboard changes outside its own directories

Only after asking, and with a backup next to the file:

| File | Changed by |
|---|---|
| `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`) | `hooks install` / `hooks uninstall` |
| `~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`) | `hooks install --agent codex` |
| `~/.gemini/settings.json` | `hooks install --agent gemini` |
| the binary path on a remote host | `hosts install` |

## Installed by the packages

| Path | Content |
|---|---|
| `/usr/bin/switchboard`, `/usr/bin/swb` | the program and its short name |
| `/usr/share/doc/switchboard-tui/` | README and SECURITY.md (the directory follows the package name, which is `switchboard-tui`) |
| `/usr/lib/systemd/user/switchboard-guests.service` | the SSH server for guests as a user service, not enabled |
| `/usr/lib/systemd/user/switchboard-relay.service` | the relay between hosts as a user service, not enabled |
