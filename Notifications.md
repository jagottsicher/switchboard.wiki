switchboard alerts you when an agent starts to wait for you or has finished its turn. Nothing
alerts until you set it up in the `[notify]` section of `~/.config/switchboard/config.toml`:

```toml
[notify]
on = ["waiting", "done"]              # which changes alert; this is the default
delay = "10s"                         # the default; see below
ntfy = "https://ntfy.sh/your-topic"   # push message to your phone or browser
ntfy_token = "tk_..."                 # only for a protected topic
desktop = true                        # notify-send on Linux, the notification center on macOS
command = "my-alert"                  # any command, run with sh -c
bell = true                           # the overview rings the terminal bell
```

Then check it:

```sh
switchboard notifications test
```

## Channels

| Channel | Sent by | Notes |
|---|---|---|
| `ntfy` | the hooks on the agent's machine | the way to be reached anywhere; works without the overview |
| `desktop` | the hooks on the agent's machine | `notify-send` on Linux, `osascript` on macOS; not under WSL |
| `command` | the hooks on the agent's machine | gets the alert in environment variables |
| `bell` | the overview | rings for agents on all hosts the overview shows |

Set up ntfy, `desktop` and `command` on the machine where the agents run.

### ntfy

Pick a topic name nobody can guess, subscribe to it in the ntfy app or web page, and put its URL
into `ntfy`. A server of your own works the same; `ntfy_token` is for protected topics. Waiting
alerts are sent with high priority.

### command

The command runs with `sh -c` and gets:

| Variable | Content |
|---|---|
| `SWITCHBOARD_KIND` | `waiting` or `done` |
| `SWITCHBOARD_TITLE` | a short title |
| `SWITCHBOARD_MESSAGE` | the agent's message |
| `SWITCHBOARD_SESSION` | the screen session |
| `SWITCHBOARD_HOST` | the machine |
| `SWITCHBOARD_DIR` | the agent's directory |

Example: `command = 'printf "%s\n" "$SWITCHBOARD_TITLE" >> ~/alerts.log'`.

## When an alert is sent

- **waiting** means the agent started to wait for input or a permission decision.
- **done** means the agent reported the end of its turn, through its hooks or with
  `switchboard notify --status idle`. `notify --status waiting` alerts too.
- **The delay.** An alert goes out only if the agent is still waiting or done after the delay
  (default 10 seconds). A dialog you answer right away does not alert, and neither does a turn
  after which you type the next prompt at once. Before sending, switchboard also reads the screen,
  because pressing Esc in a dialog sends no hook event.
- The bell rings at once, without the delay.

## Troubleshooting

- `switchboard notifications test` reports for every channel what failed.
- Problems with real alerts go to `hook.log` in the state directory.
- Under WSL there is no notification service, so `desktop` fails; use ntfy.
- An older switchboard refuses a configuration with settings it does not know, so update
  switchboard on a machine before adding `[notify]` there.
