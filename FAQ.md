### Does switchboard replace screen or tmux?

No. It builds on GNU screen and works with the sessions you already have. It does not support
tmux, see [Why screen and not tmux](Working-with-screen#why-screen-and-not-tmux).

### How does switchboard compare with herdr?

Both show which of many coding agents works, is done or waits for you. herdr is a terminal
multiplexer of its own, rebuilt around agents; switchboard is a control room on top of GNU screen
that leaves your sessions where they are. See [[switchboard and herdr]].

### Does it run a daemon?

No. The overview reads the state on demand, and remote hosts are reached through ssh only while
the overview runs. The one exception is the optional SSH server for [[Guests]], which runs only if
you start it.

### Does it change my screen sessions or my screen configuration?

No. It reads screens with `hardcopy`, types with `stuff` and attaches with `screen -x`, as you
could by hand. It never quits a session.

### Why does the mouse of Claude Code keep coming back as text like `35;28;55M`?

Claude Code switches on mouse tracking and keeps switching it on, and screen 4 hands the mouse
reports on as text. `M` switches it off only for a moment. Agents that switchboard starts get
`CLAUDE_CODE_DISABLE_MOUSE=1`; for those you start yourself, `switchboard hooks install` sets it in
`~/.claude/settings.json`. Restart running agents. See [[Troubleshooting]].

### Which agents does it support?

Claude Code fully (hooks, screen recognition, answering dialogs, usage limits). Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI through their hooks, aider through its notification command, and anything else through
`switchboard notify`. See [[Other Agents]].

### Does it work on macOS, the BSDs, Windows?

macOS and Linux are tested in CI; FreeBSD, OpenBSD and NetBSD builds are provided. Windows only
inside WSL.

### Is it POSIX-compatible?

It relies only on POSIX facilities (pseudo terminals, sessions and process groups, signals) and on
GNU screen, and the shell commands it runs on other hosts are plain POSIX sh. Starting agents with
`n` runs the command through your login shell with `-lc`, which works with sh, bash, zsh, dash,
ksh and fish; csh and tcsh, which take `-l` only on its own, get `-c`.

### Can two people use the same session at once?

Yes. Several terminals can attach with `screen -x`, and everybody types into the same agent. For
other people, [[Guests]] are the controlled way.

### Do guests need an account on my machine?

No. They need an ssh client and a key pair; you add their public key with `switchboard guests
add`. They get no shell.

### Can guests see the sessions of my other hosts?

No. Guests see only shared sessions of the machine whose server they connect to.

### Is the guest connection encrypted?

Yes, it is SSH. The server uses an ed25519 host key and the key exchange and ciphers of
`golang.org/x/crypto/ssh`.

### Can my agents talk to each other?

Yes, within a team, on one machine: they see each other, exchange messages and files, wait for
each other, and an idle agent is woken for a message. See [[Agents That Talk]].

### Can agents in a team run up costs by talking in circles?

The limits stop that: 20 answers within one conversation, 30 messages per sender in ten minutes
and 20 wakes per agent in an hour. `switchboard talk pause` stops everything at once.

### What is `swb`?

The short name of switchboard, the same program. See [Installation](Installation#the-short-name-swb).

### Where does switchboard keep its data?

See [[Files and Directories]].

### Why can't I answer with a number on the command line?

Because the numbers of the choices differ between dialogs, and a digit acts at once. `answer` goes
by the label, see [[Answering Dialogs]].

### How do I remove switchboard?

`switchboard hooks uninstall` (and `--agent codex|gemini` if used), stop and disable the guest
service if you enabled it, then remove the package or binary. Remove `~/.config/switchboard` and
`~/.local/state/switchboard` if you want to delete its settings and state too.
