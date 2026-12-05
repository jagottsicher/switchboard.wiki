<p><img src="https://raw.githubusercontent.com/wiki/jagottsicher/switchboard/images/switchboard-logo-640.png" alt="switchboard" width="160"></p>

**switchboard** is a control room for coding agents running in GNU screen sessions. It lists your
sessions with the status of their agents, shows their screens without attaching, types input into
them, answers their dialogs, alerts you when an agent needs you, and attaches with `screen -x`
when you need full interaction. Sessions on other machines show up in the same overview, and
guests can reach the sessions you share with them and chat with you right beside a session.

This wiki is the quick reference. The [README](https://github.com/jagottsicher/switchboard#readme)
has the same facts in one long page.

```
switchboard · 8 sessions · 2 waiting (tab) · guests: anna (payment-gateway)
  SESSION                    STATUS   AGE   SCREEN    MESSAGE / DIRECTORY
› 41207.billing-api          waiting  4s    detached  Do you want to proceed?
  agents:8812.inventory-svc  waiting  52s   detached  Do you want to create ReorderPolicy.java?
  52310.payment-gateway      working  12s   detached  ~/src/payment-gateway
  52977.k8s-operator         working  31s   detached  ~/src/k8s-operator
  agents:9120.legacy-erp     working  8s    detached  ~/work/legacy-erp
  49876.spring-batch         idle     17m   attached  ~/src/spring-batch
  53001.grpc-gateway         idle     3m    detached  ~/src/grpc-gateway
  40011.notes                -        -     detached
── 41207.billing-api · window 0 · 5h ████▏ 84% · 7d ███   61% · pgup scroll · h history ────────────────────
```

## Start here

| If you want to … | Read |
|---|---|
| install it | [[Installation]] |
| be up and running in two minutes | [[Quick Start]] |
| know how switchboard expects you to use screen | [[Working with screen]] |
| learn the keys of the overview | [[Interactive Overview]] |
| answer an agent's question without attaching | [[Answering Dialogs]] |
| look up a command or flag | [[Command Reference]] |
| see why an agent shows `waiting`, `working` or `idle` | [[Agent Status and Hooks]] |
| use Codex, Gemini CLI, Qwen Code, GitHub Copilot CLI, aider, DeepSeek or your own scripts | [[Other Agents]] |
| get a push message when an agent waits | [[Notifications]] |
| start your sessions again after a restart | [[Restoring After a Restart]] |
| watch the agents of several machines | [[Several Hosts]] |
| let agents work together and talk to each other | [[Agents That Talk]] |
| let a colleague see or use some of your sessions | [[Guests]] |
| chat with your guests beside the screen of a session | [[Chat]] |
| change a setting | [[Configuration]] |
| find a file switchboard writes | [[Files and Directories]] |
| understand what access to a session means | [[Security]] |
| fix something that does not work | [[Troubleshooting]] |
| read short answers to common questions | [[FAQ]] |
| compare switchboard with herdr | [[switchboard and herdr]] |
| know what does not work yet | [[Known Limitations]] |
| see what is being built | [[Roadmap]] |

## In one minute

- **One agent per screen session**, named after its project. switchboard works with the sessions
  you already have; nothing in screen needs to be configured.
- `switchboard` (or `swb`) opens the overview. `tab` jumps to the next agent that waits for you,
  `1`–`9` answers its dialog, `s` sends a line, `enter` attaches, `Ctrl-a d` brings you back.
- `switchboard hooks install` makes agents report their status. Without hooks, switchboard still
  recognizes the screens of Claude Code.
- Other machines go into `~/.config/switchboard/config.toml`; `switchboard hosts install HOST`
  sets one up.
- `switchboard serve --ssh` lets guests in, with `switchboard guests add` and
  `switchboard share`.

switchboard is free software under the
[GNU Affero General Public License v3.0](https://github.com/jagottsicher/switchboard/blob/main/LICENSE).
