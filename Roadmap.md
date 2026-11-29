switchboard is being extended step by step. This page shows what is being built.

**Agents that talk to each other** (being built). Agents in the sessions switchboard manages will
be able to work together instead of side by side: a backend agent tells the frontend agent that
the new API is ready, a coordinating agent hands out tasks and collects the results.

- **Teams** decide which sessions may see each other and which may send each other messages.
  Nothing is shared until you set up a team.
- **Tools for the agents.** `switchboard mcp` is an MCP server that the supported agents can use:
  list the colleagues in the team with their status, look at a colleague's screen, send a message
  with files, read the inbox, and wait for an answer or for a colleague to finish.
- **Waking up.** When a message arrives for an agent that is idle, switchboard wakes it, so that
  it reads and answers without anybody typing. Agents that cannot be woken are reminded at the
  end of their turn.
- **Under control.** Every message is logged, the overview shows the conversation of a session,
  limits stop agents that would talk in circles, and one command pauses all of it.
- **Honest about trust.** Teams guard against mistakes and loops; they do not isolate agents that
  run as the same user. Messages reach an agent as requests from a colleague, never as words of
  the user.

It comes in steps: first between the agents of one machine, then across the hosts switchboard
knows.

