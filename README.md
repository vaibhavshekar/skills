# skills

Personal collection of [agent skills](https://agentskills.io/specification).

## Skills

| Skill | Use it when |
|-------|-------------|
| [`plainspeak`](./plainspeak) | Text sounds machine-generated and you want it to read like a human wrote it - "de-slop this", "remove the AI tells", "make it sound less like ChatGPT", "humanize this". Also usable while drafting to avoid the tells up front. |

## Using these skills

### Claude Code

Copy a skill folder into your skills directory:

```bash
git clone https://github.com/vaibhavshekar/skills.git
cp -r skills/plainspeak ~/.claude/skills/
```

Then invoke it with `/plainspeak` or just mention it in a prompt ("use plainspeak on this README").

### Claude.ai (web)

Upload the skill folder under **Settings → Capabilities → Skills** (create a skill and add `SKILL.md` plus `ai-tells.md`). Once uploaded, ask Claude to "humanize this" or "apply plainspeak" and it follows the skill.

Plainspeak needs no tools - only reading and rewriting - so it works identically in Claude Code, the desktop app, and the web app.

## Credit

The tell catalogue draws on [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and the voice/rhythm taxonomy from [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop).
