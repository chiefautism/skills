---
name: lean-formalization-assurance
description: >-
  Audits, verifies, and packages Lean 4 mathematical formalizations to mathematician
  standards—eliminating "leanslop", vacuous theorems, encoding loopholes, and
  compiler/kernel trust gaps. Use when verifying or reviewing a Lean 4 proof
  (especially AI-generated or untrusted proofs), checking whether a formalization
  faithfully matches an informal theorem or paper, running `lake comparator --paranoid`
  / `#print axioms`, auditing for `sorry` / `native_decide` / junk values, or
  setting up `formalization.yaml` and Challenge/Solution verification harnesses.
---

# Lean 4 Formalization Assurance

A green `lake build` only proves that Lean's default kernel accepted *some* term for *some* statement. It does **not** guarantee that:
1. The statement faithfully captures the intended informal mathematics (no vacuous hypotheses, junk-value traps, missing side conditions, or rigged definitions).
2. The proof didn't exploit metaprogramming, compiler hooks, `native_decide`, custom axioms, or a kernel bug.

Follow this 4-layer protocol whenever **auditing** an existing Lean 4 formalization or **packaging** a new one so mathematicians can trust it.

---

## Layer 1: Mechanical & Adversarial Verification

Run these checks first. Any failure here is an immediate **FAIL** on mechanical soundness.

### 1.1 Zero `sorry` & Zero Unsafe Escapes
Scan the entire project (and all imported local modules, not just the target file) for:
- `sorry`, `admit`, `sorryAx`
- `axiom ` (custom axioms)
- `native_decide` (introduces `Lean.ofReduceBool` / `Lean.trustCompiler`)
- `implemented_by`, `@[extern`, `unsafe `, `partial `
- `set_option debug.skipKernelTC true` or `set_option ...` weakening kernel/linter checks
- Suspicious metaprogramming (`elab`, `macro`, `Environment.addDecl`) in proof files

```bash
rg -n '\b(sorry|admit|native_decide|implemented_by|skipKernelTC)\b|^axiom\b|@\[extern' --glob '*.lean'
```

### 1.2 Axiom Audit (`#print axioms`)
For every main theorem, verify its transitive axiom footprint via `#print axioms <TheoremName>`.

- **Allowed standard axioms ONLY:** `propext`, `Quot.sound`, `Classical.choice`.
- **Forbidden (automatic red flag):** `sorryAx`, `Lean.ofReduceBool`, `Lean.trustCompiler`, or any user-declared axiom.

### 1.3 Challenge / Solution Separation + `lake comparator --paranoid`
Never trust a proof compiled in the same untrusted environment that defined the statement. Use the **Comparator Protocol** (Lean ≥ 4.35.0):

1. Put the trusted theorem statements (with `:= by sorry`) and trusted definitions in `Challenge.lean`, importing only vetted libraries (e.g. `Mathlib`).
2. Put the untrusted/AI-generated proofs in `Solution.lean`.
3. Configure `comparator.json` with `challenge_module`, `solution_module`, `theorem_names`, and `permitted_axioms: ["propext", "Quot.sound", "Classical.choice"]` (see [templates.md](./references/templates.md)).
4. Run paranoid multi-kernel replay:
   ```bash
   lake comparator --paranoid
   ```
   This exports `.ndjson` proof objects, verifies exact statement + transitive definition equality, enforces the axiom whitelist, and replays proofs across independent kernels (`leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`).

*(If on an older Lean toolchain without `lake comparator`, fall back to `lean4checker` / `SafeVerify` on freshly built `.olean` files and note the reduced kernel diversity in the report.)*

---

## Layer 2: Statement Faithfulness & Anti-Loophole Audit

This is where most "leanslop" hides (see *Faults in Our Formal Benchmarking*, arXiv:2606.29493, and [fault-taxonomy.md](./references/fault-taxonomy.md)). Inspect **every** main theorem and **every** custom definition it transitively depends on.

### 2.1 Audit All Custom Definitions
- List every project-local `def`, `structure`, `class`, `inductive`, `abbrev`, and `notation` appearing in the theorem statement (directly or transitively).
- **Prefer Mathlib definitions.** If the project re-defines standard concepts (e.g., `Prime`, `Continuous`, `Measure`, `Group`), flag it and verify equivalence to Mathlib's version.
- Watch for *definition smuggling*: weakening a predicate, baking the conclusion into a `structure`, or adding contradictory fields.

### 2.2 Vacuity & Non-Triviality Checks (Witnesses)
A theorem `∀ x, P x → Q x` is **vacuously true** if `P x` is impossible or only holds for trivial cases (e.g., `x = 0`, empty sets, `IsEmpty` types).
- For every custom structure/hypothesis bundle, verify (or write a quick sanity lemma) that a **non-trivial witness exists** (`example : ∃ x, P x ∧ ...`).
- Check that quantifiers are not over empty domains (`Fin 0`, `∅`, contradictory typeclass instances).

### 2.3 Lean-Specific Encoding Hazards & Junk Values
Check every expression in the statement against [fault-taxonomy.md](./references/fault-taxonomy.md):
- **`Nat` arithmetic traps:** truncated subtraction (`a - b = 0` when `a < b`), floor division (`1 / 2 = 0`).
- **Totalized junk values:** `x / 0 = 0`, `Real.log 0 = 0`, `Real.sqrt (-1) = 0`, `sInf ∅ = 0`, `Finset.sum ∅ = 0`. Ensure hypotheses explicitly guard domains (`hx : x ≠ 0`, `0 < x`, `Set.Nonempty`, etc.).
- **Type/domain drift:** `ℕ` instead of `ℤ` or `ℝ`, `Fin n` off-by-one, coercions (`↑`) placed inside vs. outside operations.
- **Missing or weakened parts:** Dropped clauses of multi-part theorems, `∃` weakened to trivial witness, or extra unstated hypotheses added to make the proof easier.

### 2.4 Blind Back-Translation (De-formalization)
1. Read **only** the Lean theorem statement and its custom definitions.
2. Translate them back into plain informal mathematics—explicitly spelling out every type, quantifier, and side condition.
3. Diff your back-translation against the original paper/problem statement. Every discrepancy—even a subtle domain difference—must be reported.

---

## Layer 3: Provenance & Metadata (`formalization.yaml` + Blueprint)

When packaging a formalization for publication or community review (following `math-commons/formalization-assurance`):
1. Add `formalization.yaml` (v0.4 schema) at the repo root documenting `project`, `sources`, `status.scope` (honestly noting any omitted lemmas or stronger hypotheses), `sorry_count`, and `axioms`. See [templates.md](./references/templates.md).
2. Validate it:
   ```bash
   check-jsonschema --schemafile https://raw.githubusercontent.com/mathlib-initiative/formalization.yaml/main/schema/formalization.schema.json formalization.yaml
   ```
3. Maintain a concise **Paper-to-Lean correspondence table** (or Lean Blueprint) mapping each informal Definition / Lemma / Theorem to its exact Lean declaration name and noting any deviations.

---

## Layer 4: Assurance Report

Always end an audit with a structured report containing:

1. **Verdict:**
   - `PASS (Paranoid + Faithful)` — All 3 layers clean.
   - `MECHANICALLY VALID — SEMANTIC/FAITHFULNESS ISSUES` — Compiles/checks, but spec has vacuity, junk-value, or translation defects.
   - `FAIL (Unsound / Incomplete)` — `sorry`, forbidden axioms, comparator failure, or compiler/macro escape.
2. **Mechanical Check Table:** `lake build`, `rg` static scan, `#print axioms` output per target theorem, and `lake comparator --paranoid` (or fallback checker) result.
3. **Faithfulness Audit:**
   - Custom definitions inspected (and whether Mathlib equivalents exist)
   - Vacuity / witness check results
   - Encoding hazards / junk-value check results
   - Blind back-translation vs. original claim diff
4. **Remaining Trust Surface:** Explicitly state what is mechanically certified vs. what still requires human mathematical review (e.g., whether the informal paper's definitions match community conventions, or whether unverified custom defs need a domain expert's eyes). Never claim 100% substantive truth from kernel verification alone.
