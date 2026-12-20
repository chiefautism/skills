# Agent Skills

A personal collection of agent skills (`SKILL.md` files).

## Skills

### Core & Research

| Skill | Path | Description |
| :--- | :--- | :--- |
| **Prompt Translator** | [`skills/prompt-translator/SKILL.md`](./skills/prompt-translator/SKILL.md) | Translates raw, spoken, colloquial, or vibe-based descriptions into precise, canonical domain terminology and high-signal AI prompts while teaching you the exact vocabulary. |
| **Socratic Tutor** | [`skills/socratic-tutor/SKILL.md`](./skills/socratic-tutor/SKILL.md) | Structured Socratic (maieutic) tutoring to take you from your current level to mastery on any topic: diagnostic placement, 0–5 skill map, strict evaluation, spaced review, and final assessment. |
| **Lean Formalization Assurance** | [`skills/lean-formalization-assurance/SKILL.md`](./skills/lean-formalization-assurance/SKILL.md) | Audits, verifies, and packages Lean 4 mathematical formalizations to mathematician standards: zero `sorry`, strict `#print axioms`, `lake comparator --paranoid`, vacuity/junk-value checks, blind back-translation, and `formalization.yaml`. |

### Interface & Workflow (via [`jakubkrehel/skills`](https://github.com/jakubkrehel/skills), MIT)

| Skill | Path | Description |
| :--- | :--- | :--- |
| **AFK** | [`skills/afk/SKILL.md`](./skills/afk/SKILL.md) | Works through a project while you're away, finding improvements and new ideas, building the best of them on a local branch and leaving a report for when you're back. |
| **Better Accessibility** | [`skills/better-accessibility/SKILL.md`](./skills/better-accessibility/SKILL.md) | Reviews and fixes keyboard and focus behavior, ARIA, accessible names, forms, screen-reader announcements, motion and zoom against WCAG 2.2. |
| **Better Colors** | [`skills/better-colors/SKILL.md`](./skills/better-colors/SKILL.md) | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. |
| **Better Interface** | [`skills/better-interface/SKILL.md`](./skills/better-interface/SKILL.md) | Reviews a screen, flow or whole interface across accessibility, layout, writing, typography, color, UI polish and motion, and returns one ranked report. |
| **Better Layout** | [`skills/better-layout/SKILL.md`](./skills/better-layout/SKILL.md) | Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mirrored. |
| **Better Motion** | [`skills/better-motion/SKILL.md`](./skills/better-motion/SKILL.md) | Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shared layout animation and drag. |
| **Better Typography** | [`skills/better-typography/SKILL.md`](./skills/better-typography/SKILL.md) | Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and punctuation. |
| **Better UI** | [`skills/better-ui/SKILL.md`](./skills/better-ui/SKILL.md) | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. |
| **Better Writing** | [`skills/better-writing/SKILL.md`](./skills/better-writing/SKILL.md) | Writes and reviews interface copy, from labels and errors to empty states and confirmations, so it matches the product's voice and tells people what to do next. |
| **Break** | [`skills/break/SKILL.md`](./skills/break/SKILL.md) | Renders a component you choose under every scenario that can reach it on a temporary page and stress tests it. |
| **Build Design** | [`skills/build-design/SKILL.md`](./skills/build-design/SKILL.md) | Builds UI from a Figma file or a design image so it matches the design, using the project's existing tokens and components. |
| **Explain Interface** | [`skills/explain-interface/SKILL.md`](./skills/explain-interface/SKILL.md) | Explains how a website, a visual effect or an animation was built, from a live URL or a screenshot. |
| **Interface Review** | [`skills/interface-review/SKILL.md`](./skills/interface-review/SKILL.md) | Reviews a branch, pull request or uncommitted change for the interface problems it introduced or regressed, across accessibility, layout, writing, typography, color, UI and motion. |
| **State Machine** | [`skills/state-machine/SKILL.md`](./skills/state-machine/SKILL.md) | Renders every state of a component you choose on a throwaway page, with mock data and a switcher, so you can work on each state. |
| **Upskill** | [`skills/upskill/SKILL.md`](./skills/upskill/SKILL.md) | Studies a project and your past agent sessions on it, proposes the skills, hooks and automations that would have saved you the most time, then builds the ones you pick. |
| **Variant** | [`skills/variant/SKILL.md`](./skills/variant/SKILL.md) | Builds multiple variants of a component you're working on and helps you iterate and pick one. |
| **Viewport Audit** | [`skills/viewport-audit/SKILL.md`](./skills/viewport-audit/SKILL.md) | Audits your app at every width from phone to desktop, fixes what breaks or looks awkward and saves annotated before and after screenshots to your desktop. |

## Install

Using the [skills CLI](https://skills.sh):

```bash
# Install all skills
npx skills add chiefautism/skills

# Or install a specific skill
npx skills add chiefautism/skills --skill prompt-translator
npx skills add chiefautism/skills --skill socratic-tutor
npx skills add chiefautism/skills --skill lean-formalization-assurance
npx skills add chiefautism/skills --skill better-interface
```

Or copy any skill folder directly into your agent's skills directory (e.g. `~/.agents/skills/<skill-name>/` or `.claude/skills/<skill-name>/`).

## Credits & Licenses

Interface & workflow skills are included from [jakubkrehel/skills](https://github.com/jakubkrehel/skills) under the MIT License — see [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md).
