switchboard builds on GNU screen. It is not a terminal multiplexer of its own and needs nothing
special in screen: sessions you start by hand appear just like the ones started with
`switchboard new`.

## The way of working

1. **One agent per screen session**, usually one per project or Git clone. Name the session
   after the project, because you address sessions by name:

   ```sh
   cd ~/src/api
   screen -S api            # then start the agent in it
   ```

   or in one step, marked as an agent from the start:

   ```sh
   switchboard new api -C ~/src/api -- your-agent --resume
   ```

2. **Detach, never quit.** Leave a session with `Ctrl-a d`. The agent keeps running, also when
   your ssh connection drops.
3. **Work from the machine that runs the agents.** `ssh -t host` and start `switchboard` there.
4. **Attach only for real work.** Use the overview to see who needs you, answer dialogs and send
   short replies; attach with `enter` for longer conversations.

## Addressing sessions

Commands take `SESSION` as

- the full screen ID, `12345.api`,
- the PID, `12345`,
- or a unique session name, `api`.

For a session on a configured host, put the host in front: `agents:api`. switchboard always
talks to screen with the full ID, because screen itself resolves short names loosely.

## Why screen and not tmux

- screen is preinstalled or one package away on almost every Unix system, including old and
  minimal servers.
- It works with your existing sessions, without plugins or configuration.
- It can be controlled from outside: `screen -X stuff` types into a session and
  `screen -X hardcopy` reads its screen. switchboard needs nothing else.
- `screen -x` shares a session instead of taking it over. switchboard always attaches this way,
  so a session attached on your laptop stays attached there.

## Tips

- **Windows.** A session can have several windows. Agents that report through hooks also report
  their window, and switchboard uses it. Without hooks it uses window 0; start the agent in the
  first window or pass `-w` to `peek`, `send` and `answer`.
- **Nested screen.** If switchboard runs inside screen, its own session is marked `(here)` and
  cannot be attached. From a session attached out of it, come back with `Ctrl-a a d`.
- **Scrollback.** `PgUp` in the overview and `peek -n 0` show the scrollback. screen keeps only
  100 lines by default; put `defscrollback 10000` into `~/.screenrc` for more (applies to windows
  opened afterwards).
- **Several viewers.** Several terminals can attach to the same session at once. Everybody types
  into the same agent.
- **Dead sessions.** A session marked `dead` belongs to a screen process that is gone;
  `screen -wipe` removes it.
