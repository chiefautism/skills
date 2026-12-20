# Agent Skills

A collection of agent skills (`SKILL.md` files).

## Skills

| Skill | Path | Description |
| :--- | :--- | :--- |
| **Prompt Translator** | [`skills/prompt-translator/SKILL.md`](./skills/prompt-translator/SKILL.md) | Translates raw, spoken, colloquial, or vibe-based descriptions into precise, canonical domain terminology and high-signal AI prompts while teaching you the exact vocabulary. |
| **Socratic Tutor** | [`skills/socratic-tutor/SKILL.md`](./skills/socratic-tutor/SKILL.md) | Structured Socratic (maieutic) tutoring to take you from your current level to mastery on any topic: diagnostic placement, 0–5 skill map, strict evaluation, spaced review, and final assessment. |
| **Lean Formalization Assurance** | [`skills/lean-formalization-assurance/SKILL.md`](./skills/lean-formalization-assurance/SKILL.md) | Audits, verifies, and packages Lean 4 mathematical formalizations to mathematician standards: zero `sorry`, strict `#print axioms`, `lake comparator --paranoid`, vacuity/junk-value checks, blind back-translation, and `formalization.yaml`. |

## Install

Using the [skills CLI](https://skills.sh):

```bash
# Install all skills
npx skills add chiefautism/prompt-translator

# Or install a specific skill
npx skills add chiefautism/prompt-translator --skill prompt-translator
npx skills add chiefautism/prompt-translator --skill socratic-tutor
npx skills add chiefautism/prompt-translator --skill lean-formalization-assurance
```

Or copy either `SKILL.md` directly into your agent's skills directory (e.g. `~/.agents/skills/<skill-name>/SKILL.md` or `.claude/skills/<skill-name>/SKILL.md`).
