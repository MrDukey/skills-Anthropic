# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains Anthropic's official example skills for Claude. Skills are folders of instructions and resources that Claude loads dynamically to improve performance on specialized tasks. There is no build system — the artifacts are SKILL.md files consumed directly by Claude.

## Skill Structure

Every skill lives in `skills/<skill-name>/` and requires a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: my-skill-name          # lowercase, hyphens only
description: When and why Claude should use this skill
---

# Skill Title
[Instructions Claude will follow when this skill is active]
```

Only `name` and `description` are required in the frontmatter. Use `template/SKILL.md` as the starting point for new skills.

## Plugin Configuration

`/.claude-plugin/marketplace.json` registers skills into three installable plugin sets:
- **document-skills** — `docx`, `pdf`, `pptx`, `xlsx`
- **example-skills** — the 12 general-purpose example skills
- **claude-api** — API and SDK documentation skill

When adding a new skill intended for marketplace distribution, add it to the appropriate plugin set in this file.

## License Model

- Most skills: Apache 2.0
- Document skills (`docx`, `pdf`, `pptx`, `xlsx`): source-available (not open source) — do not relicense or redistribute these

## Spec & Standards

`spec/agent-skills-spec.md` defines the canonical Agent Skills specification. When writing or reviewing skill instructions, refer to this spec to ensure compliance with expected behavior patterns.
