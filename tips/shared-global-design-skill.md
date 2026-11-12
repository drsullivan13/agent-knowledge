## Share a design skill between Codex and Factory Droid
**Date:** 2026-11-12
**Context:** Harbor global frontend design tooling on macOS
**Tags:** codex, droid, design, taste, skills

### Problem / Observation

The tools discover personal skills from different directories. The upstream Taste repository places the skill in skills/taste-skill and declares design-taste-frontend as its name.

### Resolution / Insight

Install one copy into the shared agents directory, then link the Codex and Factory directories to it. Verify their SKILL.md files resolve to the same document. In an existing chat, read the installed instructions directly.

### Commands / Code

```sh
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --repo Leonxlnx/taste-skill --path skills/taste-skill --dest ~/.agents/skills --name design-taste-frontend --method git
ln -s ~/.agents/skills/design-taste-frontend ~/.codex/skills/design-taste-frontend
ln -s ~/.agents/skills/design-taste-frontend ~/.factory/skills/design-taste-frontend
cmp ~/.codex/skills/design-taste-frontend/SKILL.md ~/.factory/skills/design-taste-frontend/SKILL.md
```
