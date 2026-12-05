- Ahead and behind in the `GIT` column compare with the upstream branch as it was last fetched;
  switchboard never fetches. Files that another clone changed are only noticed while its agent
  runs, and at most 200 changed files per working tree are compared.
- `peek`, the status from the screen and the scrollback of the overview rely on
  `screen -X hardcopy`. screen 4.09 stores only the low byte of each character in a hardcopy, so
  box-drawing characters and other symbols outside Latin-1 are garbled there. The live screen in
  the overview is read with its colors in another way and shows them correctly.
- `send` escapes the characters screen interprets (`\`, `^`, `$`) and splits long text into
  chunks, because screen silently drops `stuff` arguments longer than about 760 bytes.
- Usage limits come from Claude Code with a subscription account, from Codex through its session
  log, and from any other agent that reports them with `notify --limit`. Gemini CLI, Qwen Code, GitHub Copilot CLI and aider do
  not make theirs available to other programs. The values are as recent as the last request of
  any session of the account.
- The status from the screen and answering dialogs only cover Claude Code so far. Codex, Gemini
  CLI, Qwen Code and GitHub Copilot CLI report through their hooks, aider through its notification command, and any other agent or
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
- `hosts install` maps `uname -sm` to a platform. NetBSD on 64-bit ARM reports `evbarm` and
  FreeBSD on ARMv7 reports `arm`; for them it says it does not know the architecture. Install from
  the release archive there.
- A hardcopy is read as UTF-8 only if all of it is valid UTF-8. A single other byte on the screen
  makes switchboard read the whole screen as Latin-1; the agent is then not recognized and its
  dialog cannot be answered until that line is gone.
- With screen 4.09, a text outside Latin-1 cannot be answered into a "Type something." field,
  because the hardcopy does not show it as typed; switchboard stops before submitting it.
- When you rename a session a guest is attached to, the attach goes on until the guest detaches,
  even if the new name is not shared.
- Agents talk to each other within one machine so far. Only one of the supported agents is woken
  while idle; Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI hear of new mail at the end of their next turn.
- An agent waits for mail for 23 hours after its last turn; after that, a message waits until the
  agent's next turn.
- The integration with Codex, Gemini CLI, Qwen Code, GitHub Copilot CLI and aider
  follows their documentation and has not yet
  been tried with each of them running.
- Restoring after a restart starts only the main window of a session again. A session is only
  known once switchboard has listed its host after the session started, and environment variables
  in front of a command that switchboard did not start are lost. See [[Restoring After a Restart]].
