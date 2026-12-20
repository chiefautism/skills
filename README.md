# skills

personal collection of agent skills (`SKILL.md`).

```bash
npx skills add chiefautism/skills
```

install a single skill:

```bash
npx skills add chiefautism/skills --skill <name>
```

---

### core

- [`prompt-translator`](./skills/prompt-translator/SKILL.md) — raw speech to canonical domain terms & high-signal prompts
- [`socratic-tutor`](./skills/socratic-tutor/SKILL.md) — diagnostic placement, 0–5 skill map, strict evaluation & spaced review
- [`lean-formalization-assurance`](./skills/lean-formalization-assurance/SKILL.md) — anti-leanslop audit (`sorry`, `#print axioms`, `lake comparator --paranoid`, vacuity, junk values, `formalization.yaml`)

### interface

- [`better-interface`](./skills/better-interface/SKILL.md) — full interface review across a11y, layout, copy, type, color, ui & motion
- [`better-accessibility`](./skills/better-accessibility/SKILL.md) — keyboard, focus, aria, forms, screen readers, motion & zoom (wcag 2.2)
- [`better-colors`](./skills/better-colors/SKILL.md) — palettes, semantic tokens, color formats & contrast
- [`better-layout`](./skills/better-layout/SKILL.md) — grouping, alignment, reading order, responsiveness & l10n
- [`better-motion`](./skills/better-motion/SKILL.md) — duration, easing, transitions, layout animation & drag
- [`better-typography`](./skills/better-typography/SKILL.md) — type scale, spacing, opentype, wrapping & punctuation
- [`better-ui`](./skills/better-ui/SKILL.md) — border radius, optical alignment, shadows & icon states
- [`better-writing`](./skills/better-writing/SKILL.md) — labels, errors, empty states & confirmations
- [`build-design`](./skills/build-design/SKILL.md) — figma or design image to code using existing tokens & components
- [`explain-interface`](./skills/explain-interface/SKILL.md) — reverse-engineer how a site, effect or animation is built
- [`interface-review`](./skills/interface-review/SKILL.md) — diff-scoped ui regression review for branches & prs
- [`viewport-audit`](./skills/viewport-audit/SKILL.md) — audit & fix across viewports from phone to desktop

### workflow

- [`afk`](./skills/afk/SKILL.md) — autonomous improvement pass on a local branch while you're away
- [`break`](./skills/break/SKILL.md) — stress-test a component under every reachable edge case
- [`state-machine`](./skills/state-machine/SKILL.md) — render every state of a component on a throwaway switcher page
- [`variant`](./skills/variant/SKILL.md) — generate & iterate on multiple component variants
- [`upskill`](./skills/upskill/SKILL.md) — mine past agent sessions to propose & build new skills/hooks

---

### manual install

copy any folder from `skills/` into `~/.agents/skills/` or `.claude/skills/`.

### credits

interface & workflow skills from [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (mit — see [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md)).
