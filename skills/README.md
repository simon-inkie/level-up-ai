# Agent skills

Skills that work with any coding agent. Each skill has a `SKILL.md` that the tools below read in the same format.

| Skill | What it does |
| --- | --- |
| [`review`](review/SKILL.md) | Independent review with project-specific risk zones, a separate judge and capped verification passes. |

## Install

Run these from the repository root. Copy only the skills you want.

**Claude Code**

```bash
mkdir -p ~/.claude/skills
cp -R skills/review ~/.claude/skills/
```

**Codex**

```bash
mkdir -p ~/.codex/skills
cp -R skills/review ~/.codex/skills/
```

**Gemini CLI and other agents**

Copy the folders into the tool's skills directory, or point the agent at the `SKILL.md` file in its instructions.

These skills were adapted from a working setup and are available under the [MIT licence](../LICENSE).
