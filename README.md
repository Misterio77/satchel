# Satchel

A read-only collection of agent skills and command-line tools I use across machines.

Add this checkout's `bin/` to `PATH` and point your agent at [skills/](skills/).
If you install just one skill, copy its whole directory so it keeps its scripts and license.

```sh
export PATH="$PWD/bin:$PATH"
jjw --help
web-search --help
```

| Skill | What it uses |
| --- | --- |
| [agent-browser](skills/agent-browser/SKILL.md) | `agent-browser` and Chrome or Chromium for browser automation. |
| [gchat](skills/gchat/SKILL.md) | Python 3 and `agent-browser`. Run `skills/gchat/scripts/gchat login` to sign in manually. The UI parser expects Brazilian Portuguese. |
| [jira](skills/jira/SKILL.md) | [go-jira](https://github.com/go-jira/jira) configured for your Jira instance. |
| [jujutsu](skills/jujutsu/SKILL.md) | `jj`, `jjw` for parallel workspaces and [jj-hunk-tool](https://github.com/mvzink/jj-hunk-tool) for splitting changes. |
| [pi-history](skills/pi-history/SKILL.md) | Python 3 to search local Pi sessions and follow conversation branches. |
| [web-fetch](skills/web-fetch/SKILL.md) | `curl` and `trafilatura` for Markdown, `jq` for JSON, optionally Beautiful Soup for noisy pages. |
| [web-search](skills/web-search/SKILL.md) | `web-search` with a Kagi subscription. |

[`jjw`](bin/jjw) opens temporary Jujutsu workspaces on Linux. It needs Bash, GNU coreutils, `flock` and a recent `jj`. Run `jjw` for an interactive shell or `jjw -C` to leave a new workspace open for an agent.

[`web-search`](bin/web-search) needs Node.js 22+ and the adjacent [lib/](lib/) tree. Set `KAGI_SESSION_TOKEN_FILE` to the path of a private file containing your Kagi session token. Keep that file and browser profiles outside this checkout.

[MIT](LICENSE), with the [Jujutsu skill's own MIT notice](skills/jujutsu/LICENSE) and [Apache-2.0](skills/agent-browser/LICENSE) for the adapted agent-browser skill.
