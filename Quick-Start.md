On the machine that runs your agents:

```sh
switchboard hooks install                                # agents report their status
switchboard new api -C ~/src/api -- your-agent --resume  # or keep using your existing sessions
switchboard                                              # open the overview
```

`hooks install` shows what it is going to change and asks first. Hooks exist for Claude Code,
Codex, Gemini CLI, Qwen Code and GitHub Copilot CLI; aider and any script report in other ways, see [[Other Agents]].
For Claude Code it also sets `CLAUDE_CODE_DISABLE_MOUSE=1`, so that the mouse does not turn into
text such as `35;28;55M` in agents you start yourself; restart running agents to pick it up.

## Your first minutes in the overview

| Do this | Press |
|---|---|
| move through the sessions | `↑`/`↓` or `j`/`k` |
| jump to the next agent that waits for you | `tab` |
| answer its dialog, for example with "No" | its digit, then `y` (`t` to add a text) |
| send a line of text | `s`, type, `enter` |
| attach for real work | `enter`; back with `Ctrl-a d` |
| see what the agent did meanwhile | `h` |
| start another agent | `n`, type the directory (`tab` completes), `enter` |
| open a plain shell in a new screen | `N`, type the directory, `enter` |
| quit | `q` |

## Working from your laptop

Log in to the agent machine with a terminal and start the overview there:

```sh
ssh -t agents-box switchboard
```

Or keep the overview itself running across disconnects by starting it in a screen session of its
own (`screen -S overview switchboard`). From a session you attached out of that one, you come back
with `Ctrl-a a d`.

## Get alerted

Add this to `~/.config/switchboard/config.toml` on the agent machine and run
`switchboard notifications test`:

```toml
[notify]
ntfy = "https://ntfy.sh/a-topic-nobody-can-guess"
bell = true
```

More in [[Notifications]].

## Add another machine

```sh
switchboard hosts install agents      # copies or downloads switchboard there, sets up the hooks
```

More in [[Several Hosts]].

## Let a colleague in

```sh
switchboard guests add anna anna.pub
switchboard share api anna --allow view
switchboard serve --ssh
```

More in [[Guests]].
