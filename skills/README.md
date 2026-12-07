# Agent skills

Skills that work with any coding agent. Each skill has a `SKILL.md` that the tools below read in the same format.

| Skill | What it does |
| --- | --- |
| [`review`](review/SKILL.md) | Finds and describes problems: scope, project-specific risk zones, standard edge cases, the finding format and capped verification passes. Gives no verdict. |
| [`judge`](judge/SKILL.md) | Triages each finding in fresh context and decides what the work does next: accept, fix, reroute, park, escalate or halt. |

## Install

Run these from the repository root. Install both: a review must be followed by a judge in a fresh context.

**Claude Code**

```bash
mkdir -p ~/.claude/skills
cp -R skills/{review,judge} ~/.claude/skills/
```

**Codex**

```bash
mkdir -p ~/.codex/skills
cp -R skills/{review,judge} ~/.codex/skills/
```

**Gemini CLI and other agents**

Copy the folders into the tool's skills directory, or point the agent at the `SKILL.md` file in its instructions.

These skills were adapted from a working setup and are available under the [MIT licence](../LICENSE).
