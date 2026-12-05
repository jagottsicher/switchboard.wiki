# Chat

The owner of a machine and the guests of its [[SSH server for guests|Guests]] can write to each
other without leaving the overview. Chat is for people only: nothing in it is typed into a session,
and agents do not read it.

![The owner and two guests chat beside the screen of an agent at work in a feature branch](https://raw.githubusercontent.com/jagottsicher/switchboard/develop/docs/images/chat-demo.svg)

The same animation is also available as a GIF,
[`docs/images/chat-demo.gif`](https://raw.githubusercontent.com/jagottsicher/switchboard/develop/docs/images/chat-demo.gif),
for places that change SVG files on upload. A still picture:

![The chat of billing-api beside the screen of the session](https://raw.githubusercontent.com/jagottsicher/switchboard/develop/docs/images/chat.svg)

## Rooms

- **The room of a session** is for everyone who may see the session: the owner, and every guest
  it is shared with, whether to view, send or attach.
- **Direct rooms** are for two people: the owner and one guest.

Only the sessions of this machine have rooms here. Sessions of [[other hosts|Several Hosts]] in
the overview have none: their guests read the chat of their own machine.

A guest sees the rooms of the sessions shared with them and their direct room with the owner, and
no others. When a share is taken back, its room is closed at once, also for a guest who is
connected: every read and every message checks the shares again.

## In the overview

| Key | Action |
|---|---|
| `c` | open the room of the selected session with the input focused |
| `C` | open the direct rooms; `tab`/`shift+tab` pick the person |
| `enter` | send what you typed |
| `↑`/`↓` | select another session; the chat follows it |
| `esc` | close the chat; what you typed stays for the next time |
| `PgUp`/`PgDn` | scroll the chat while it is open |

- While the chat is closed, only the title line changes: it shows `chat N` when messages are
  unread, and the row of a session shows `+N` for its room.
- On a terminal at least 120 columns wide, the chat opens beside the screen of the session;
  on a narrower one, in its place.
- While the chat is open, every key types, also `1`–`9`, `y` and `q`: typing never answers a
  dialog, attaches or quits.
- Names are bold and have colors that no status uses, given in the order people first wrote in a
  room, so that the people of a room get different colors as far as there are colors. Terminals
  with true color get muted, light colors (the set breakthrough gives the authors of commits),
  terminals with 256 colors the nearest of those and terminals with 16 the light basic colors.
  With `NO_COLOR` set, the overview has no colors or bold text at all. Guests see the owner marked as `(owner)`.
- Messages are cleaned of control characters and of characters that change the direction of
  text, so that nobody can move the cursor or make one name look like another.

## Commands in the chat

A line that starts with `/` is a command: it is run, not sent. `tab` completes the name of a
command, and `//` sends a line that starts with `/` (`//etc/hosts` sends `/etc/hosts`). An
unknown command is never sent; the input keeps it, so that a typo can be fixed.

| Command | Who | What it does |
|---|---|---|
| `/help` | everyone | lists the commands you can use |
| `/clear` | everyone | hides the messages the room holds now from you; the others still see them |
| `/exit` | everyone | closes the chat, as `esc` does |
| `/who` | everyone | lists who may read the room: the owner, the guests it is shared with, who of them is online |
| `/reset` | owner | clears the room and the files shared in it for everyone; asks first, a second `/reset` does it, anything else keeps the room. A note "jens cleared the chat" is left, and the guest log records it |
| `/file PATH` | owner | shares a file; `~` is your home directory, a relative path is taken from the directory of the overview |
| `/save [NAME]` | owner | saves a shared file into the directory of the overview and shows where; without `NAME` the newest file of the room. A file message shows `/save NAME` for it. An existing file is never overwritten |

`/reset`, `/file` and `/save` are for the owner only, because the overview of a guest runs as the
owner's user on the owner's machine: a guest must not read or write files there, nor remove what
others wrote.

## On the command line

```sh
switchboard chat                       # the rooms, with the number of unread messages
switchboard chat billing               # the latest messages of the room of a session; marks them read
switchboard chat @anna                 # the direct room with the guest anna
switchboard chat post billing "text"   # write; "-" reads the text from standard input
switchboard chat send-file @anna report.pdf   # share a file of up to 25 MB
switchboard chat save ID [DEST]        # save a shared file; never overwrites a file
switchboard chat clear billing         # hide the messages of a room from yourself
switchboard chat reset billing         # clear a room for everyone; asks first unless --yes
switchboard chat who billing           # who may read a room
```

`ROOM` is a session of this machine, `@NAME` for a direct room, or the name of a room as `chat`
lists it. Readers see a shared file with its name and size. Only regular files are shared; links
are not followed. Guests cannot download files yet.

## Names

The owner's name is `[chat] name` in the [[Configuration]], or the login name. A guest has the
name from `guests.toml`. `switchboard guests add` refuses a guest with the owner's name, and the
server gives such a guest no chat, so that no guest can write under the owner's name. Every
message stores whether its writer is the owner or a guest. After changing `[chat] name`, restart
`switchboard serve --ssh`: it reads the name when it starts.

## Limits and storage

- A message has at most 4 KB.
- Each person can write 30 messages a minute to a room.
- A room keeps up to 1000 messages of the last 30 days; `keep` and `keep_days` under `[chat]` in
  the [[Configuration]] change that. Restart `switchboard serve --ssh` after changing them, as it
  reads them when it starts. Older messages are no longer shown, and they are removed from the
  file when someone next writes in the room.
- Rooms are files of JSON lines in `chat/` in the state directory, see
  [[Files and Directories]]. Writers append under a file lock, so the overview, the server for
  guests and the command line can write at the same time.
- Every message of a guest and every reset is in the guest log (`switchboard guests log`, event
  `chat` and `chat-reset`).
- The chat is between the people of one machine; its rooms are not shared with other hosts.
