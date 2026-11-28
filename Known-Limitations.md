- `peek` and the overview rely on `screen -X hardcopy`. screen 4.09 stores only the low byte of
  each character in a hardcopy, so umlauts and other Latin-1 characters come out right, but
  box-drawing characters and other symbols outside Latin-1 are garbled.
- `send` escapes the characters screen interprets (`\`, `^`, `$`) and splits long text into
  chunks, because screen silently drops `stuff` arguments longer than about 760 bytes.
- Usage limits are only available from Claude Code with a subscription account. Other agents do
  not make theirs available to other programs.
- The status from the screen and answering dialogs only cover Claude Code so far. Codex and Gemini
  CLI report through their hooks, aider through its notification command, and any other agent or
  script through `switchboard notify`.
- Without hooks, switchboard does not know which window of a session runs the agent and reads
  window 0.
- The choices of a dialog depend on the dialog: "No" is option 3 when creating a file but option 4
  for a shell command. This is why `answer` and the overview go by the label.
- The trust dialog has no numbers and preselects "No, exit", so a bare Enter quits the agent. It
  cannot be answered from switchboard; attach to answer it. The same applies when a very narrow
  window wraps the choices of a dialog so that they cannot be read, and to choices beyond 9.
- In a narrow window, a wrapped question whose continuation starts with a capital letter, such as a
  file name, is shown only from that line on. The choices are not affected.
- The age of a status is computed with the clock of the machine that shows it, so clocks that
  differ between hosts shift the ages of remote sessions.
- Guests see the sessions of the machine whose SSH server they connect to; sessions of your other
  hosts can only be shared by running the server there as well.
- When guests come through a jump host or a tunnel, the guest log shows the address of the jump
  host or the tunnel, not that of the guest.
- The integration with Codex, Gemini CLI and aider follows their documentation and has not yet
  been tried with each of them running.
