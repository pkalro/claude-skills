# Claude skills

Reusable skills for Claude (claude.ai, Claude Code and the Claude Agent SDK).

| Skill | What it does |
| --- | --- |
| [`film-crew`](film-crew/SKILL.md) | Runs an AI film crew (director, researcher, script writer, script/technical/lay reviewers, narration coach, fresh reader (link checker), designer, animator, editor, digital marketer, plus packaging roles) to plan, write, fact-check, animate and package a first-principles whiteboard explainer or system-design video in [Sketchreel](https://github.com/pkalro/sketchreel). |

## Install

**Claude Code:** copy a skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` in a project:

```bash
git clone https://github.com/pkalro/claude-skills
cp -r claude-skills/film-crew ~/.claude/skills/
```

**claude.ai:** zip the skill folder (`film-crew/` with `SKILL.md` at its top) and upload it under Settings → Capabilities → Skills, if your plan and organization allow custom skills.

Then ask, for example: *"Spawn the film crew and make a video on how HTTPS works. Structure: 1. … 2. … 3. …"*

## Using `film-crew`

The skill expects Sketchreel to be available locally for building and validating videos:

```bash
git clone https://github.com/pkalro/sketchreel
pip install playwright pillow && playwright install chromium
```

It works best where Claude can start subagents (Claude Code, or claude.ai sessions with agent tools), since each crew role runs as its own subagent so the work is reviewed by fresh eyes.

## License

MIT. See [LICENSE](LICENSE).
