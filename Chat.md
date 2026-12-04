# Chat

The owner of a machine and the guests of its [[SSH server for guests|Guests]] can write to each
other without leaving the overview. Chat is for people only: nothing in it is typed into a session,
and agents do not read it.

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
| `c` | open the room of the selected session with the input focused; `c` again focuses the input |
| `C` | open the direct rooms; `tab`/`shift+tab` pick the person |
| `enter` | send what you typed |
| `esc` | in the input: give the keys back to the list, the chat stays open; in the list: close the chat |
| `PgUp`/`PgDn` | scroll the chat while it is open |

- While the chat is closed, only the title line changes: it shows `chat N` when messages are
  unread, and the row of a session shows `+N` for its room.
- On a terminal at least 120 columns wide, the chat opens beside the screen of the session;
  on a narrower one, in its place.
- While the input has the keys, every key types, also `1`–`9`, `y`, `q` and `enter` for the
  list: typing never answers a dialog, attaches or quits.
- While the input does not have the keys, the room follows the selected session.
- Names have colors that no status uses, given in the order people first wrote in a room. Your
  own name is bold. Guests see the owner marked as `(owner)`.
- Messages are cleaned of control characters and of characters that change the direction of
  text, so that nobody can move the cursor or make one name look like another.

## On the command line

```sh
switchboard chat                       # the rooms, with the number of unread messages
switchboard chat billing               # the latest messages of the room of a session; marks them read
switchboard chat @anna                 # the direct room with the guest anna
switchboard chat post billing "text"   # write; "-" reads the text from standard input
switchboard chat send-file @anna report.pdf   # share a file of up to 25 MB
switchboard chat save ID [DEST]        # save a shared file; never overwrites a file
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
- A room keeps up to 1000 messages of the last 30 days.
- Rooms are files of JSON lines in `chat/` in the state directory, see
  [[Files and Directories]]. Writers append under a file lock, so the overview, the server for
  guests and the command line can write at the same time.
- Every message of a guest is in the guest log (`switchboard guests log`).
- The chat is between the people of one machine; its rooms are not shared with other hosts.
