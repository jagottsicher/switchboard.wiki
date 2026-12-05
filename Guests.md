Guests are other people who may see and use the sessions you choose: a colleague who reviews what
an agent does, answers its questions while you are away, or takes over for a while. They connect
with any ssh client to a small SSH server that switchboard runs on its own port, and land directly
in the overview, which shows nothing but the sessions shared with them. They get no shell, and
the system sshd is not involved.

## Set up in three commands

```sh
switchboard guests add anna anna_ed25519.pub        # a public key; or: --github GITHUB-USER
switchboard share payments-api anna --allow send    # what Anna may see and do
switchboard serve --ssh                             # the server, on port 2222
```

Anna connects with `ssh -p 2222 your-machine`. The user name does not matter. On the first
connection, ssh shows the fingerprint of the server's host key; `serve --ssh` and
`switchboard guests` show it too, so tell it to Anna on another channel to compare.

What Anna sees:

```
switchboard · guest anna on build-box · 1 sessions · 1 waiting (tab)
  SESSION             STATUS   AGE   SCREEN    MESSAGE / DIRECTORY
› 52310.payments-api  waiting  6s    detached  Do you want to proceed?
── 52310.payments-api · window 0 · h history ───────────────────────────────────────────────────
⏺ The refund handler now rejects negative amounts. Running the tests.
 …
── 1-3 answer  s send  / filter  a agents  q quit ──────────────────────────────────────────────
```

## Access levels

| Access | The guest can |
|---|---|
| `view` | see the session in the overview, its screen and its history |
| `send` | also send text and answer its dialogs |
| `attach` | also attach with `screen -x` and detach with `Ctrl-a d` |

- A share names sessions by their screen name **without the PID**, or by a pattern such as
  `'api-*'` (quote it for the shell), so it also covers sessions started later under that name.
- Sharing the same name again changes the access. If several shares match, the highest counts.
- `share` prints which running sessions match right now.
- Guests see only sessions of **this machine**, not those of your other hosts, and cannot start
  agents.
- The guest's overview offers only the keys the share allows, and the server checks every request
  again, so a guest cannot do more by other means.

## Managing guests and shares

```sh
switchboard guests                          # server, guests, shares, who is connected
switchboard guests add tom --github tom-codes
switchboard guests add anna laptop2.pub     # more keys for an existing guest
switchboard share 'api-*' anna tom          # view by default
switchboard share payments-api anna --allow attach
switchboard unshare payments-api anna       # from one guest
switchboard unshare 'api-*'                 # from everyone
switchboard guests remove tom               # guest and shares; disconnects tom
switchboard guests log                      # what guests did
```

Guests and shares live in `~/.config/switchboard/guests.toml`, which the commands maintain. You
may edit it by hand. It must belong to you, and neither it nor its directory may be writable by
other users (write access for your own group is fine); otherwise the server refuses it.

## Changes apply at once

- `unshare` hides the session from connected guests at their next refresh.
- A guest who loses the right to attach is detached; the session keeps running.
- `guests remove` disconnects the guest with a message, also a connection without an overview
  (`ssh -N`).
- While `guests.toml` cannot be read (for example because of a typo), nobody gets in and connected
  guests can do nothing; fix the file and it applies again.

## Seeing who is there

- Your overview shows connected guests in its title: `guests: anna (payment-gateway)`, or
  `anna attached to payment-gateway`.
- `switchboard guests` lists their connections with time, address and session.
- `switchboard guests log` shows the audit log.

## Reaching the server

A guest is known by a public key alone. The user name and the address a connection comes from
play no part, so **it does not matter how guests reach the server**:

| Situation | How the guest connects |
|---|---|
| same network or VPN (Tailscale, WireGuard, …) | `ssh -p 2222 your-machine` |
| your machine is behind a router | forward a router port to port 2222 of your machine |
| the guest may use a jump host that reaches your machine | `ssh -J jump.example.org -p 2222 your-machine` |
| your machine cannot be reached at all | you: `ssh -N -R 2222:localhost:2222 server.example.org`; guest: `ssh -J server.example.org -p 2222 localhost` |

A guest can put this into `~/.ssh/config` once:

```
Host jens-agents
    HostName your-machine.example.org
    Port 2222
    # ProxyJump jump.example.org
```

The server listens on all interfaces at port 2222. Another port or only one interface, such as the
Tailscale address:

```toml
[guests]
listen = "100.64.0.1:2222"
```

or `switchboard serve --ssh --listen 100.64.0.1:2222`.

## Running the server permanently

| Installation | Command |
|---|---|
| deb or rpm package | `systemctl --user enable --now switchboard-guests` |
| Homebrew | `brew services start switchboard` |
| anything else | copy `packaging/systemd/switchboard-guests.service` to `~/.config/systemd/user/`, adjust `ExecStart`, then enable it |

- `loginctl enable-linger` keeps a systemd user service running while you are logged out.
- A service does not read your shell profile. If you set `SCREENDIR` or an `XDG_*` directory
  there, set it in the service too (`systemctl --user edit switchboard-guests`, then
  `Environment=…`), or the server sees other sessions and other guests than you do.
- The server must run as the user whose sessions it shares and refuses to run as root.
- Only one server runs per user; a second start says which one is running.
- Its log (connections, refusals) goes to standard error, so `journalctl --user -u
  switchboard-guests` shows it.

## What is logged

`switchboard guests log` (file `guests.jsonl` in the state directory, mode 0600):

| Event | Meaning |
|---|---|
| `connect`, `disconnect` | a guest connected (with address and ssh client) or left (with duration) |
| `rejected` | a connection offered only unknown keys (with their fingerprints) |
| `refused` | a guest asked for something the server does not offer (command, sftp, forwarding, no terminal) |
| `denied` | a guest tried something the share does not allow, also when the overview refused it itself |
| `send` | text a guest typed into a session |
| `answer` | a dialog choice a guest picked, with its text |
| `attach`, `detach` | a guest attached to or left a session |
| `chat` | a message a guest wrote in the [[Chat]], with its room |
| `chat-reset` | the owner cleared a chat room for everyone (with `by NAME`) |
| `revoked` | a guest lost access while connected |
| `server` | the server started or stopped |

When guests come through a jump host or a tunnel, the address is that of the jump host or tunnel.

## What the server refuses

- passwords and keyboard-interactive login: public keys only,
- commands (`ssh host ls`), sftp and scp, other subsystems,
- local and remote port forwarding, agent forwarding, X11,
- environment variables from the client (except the terminal type),
- sessions without a terminal (`ssh -T`),
- more than 64 guest connections at once and more than 4 sessions per connection,
- connections that do not authenticate within 10 seconds. Only 16 may wait at a time; when a new
  one comes, the oldest is dropped, so silent connections cannot keep guests out.

Clients that stop answering are disconnected after a while, so they do not stay listed as
connected.

## Mind what a share means

`send` and `attach` let a guest run commands as you: an agent does what it is told, and `Ctrl-a c`
in an attached session opens a shell. Only `view` is read-only, and it still shows whatever is on
the screen. While a guest is attached, screen may also fit the session's window to the guest's
terminal, as it does for any second display. Share `send` and `attach` only with people you would
let use your account. See [[Security]].
