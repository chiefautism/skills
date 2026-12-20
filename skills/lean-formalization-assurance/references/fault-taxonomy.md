# Lean 4 Formalization Fault Taxonomy & Anti-Loophole Checklist

Synthesized from *Faults in Our Formal Benchmarking* (arXiv:2606.29493), Functional Analysis Madrid's *Autoformalize your Math*, `math-commons/formalization-assurance`, and Lean/Mathlib community audits.

---

## 1. Fidelity & Specification Defects ("Proving the Wrong Theorem")

### 1.1 Vacuous Truths
- **Unsatisfiable hypotheses:** `∀ x, P x → Q x` where `¬ ∃ x, P x` (e.g., `h1 : n > 5`, `h2 : n < 3`, or contradictory fields in a custom `structure`).
- **Empty carrier types:** Quantifying over `α` without `[Nonempty α]` when the conclusion requires a witness, or proving a statement that only holds because a subtype `{x // P x}` is empty.
- **Degenerate edge cases:** `∃ f, ...` satisfied by the constant-zero function, empty `Finset`, or trivial group when the informal theorem meant a *non-trivial* object.
- **Fix:** Always exhibit a concrete, non-trivial witness (`example : ∃ x, P x ∧ x ≠ 0 := ...`).

### 1.2 Junk Values (Totalized Partial Functions)
In dependent type theory, partial operations are totalized with arbitrary defaults:
| Lean Expression | Junk Value | Hazard |
| :--- | :--- | :--- |
| `(a : ℕ) - b` when `a < b` | `0` | `a - b + b = a` fails; inequalities like `a - b ≥ 0` become tautologies |
| `(a : ℕ) / b` | Floor division | `1 / 2 = 0` in `ℕ` |
| `x / 0` (in `ℝ`, `ℚ`, `ℤ`, `ℕ`) | `0` | Missing `h : y ≠ 0` lets `x / y = 0` slip through silently |
| `Real.log x` for `x ≤ 0` | `0` (at 0) / `log \|x\|` | Missing `0 < x` alters identity semantics |
| `Real.sqrt x` for `x < 0` | `0` | Missing `0 ≤ x` |
| `sInf ∅`, `sSup ∅` (in `ℝ`) | `0` | Missing `S.Nonempty` / `BddBelow S` / `BddAbove S` |
| `Finset.sum ∅ f` / `Finset.prod ∅ f` | `0` / `1` | Empty index sets collapse sums/products trivially |
| `tsum` of non-summable series | `0` | Missing `Summable f` turns divergent series into `0` |
| `MeasureTheory.integral` of non-integrable fn | `0` | Missing `Integrable f μ` makes `∫ f = 0` |
| `deriv f x` where `f` is not differentiable | `0` | Missing `DifferentiableAt ℝ f x` |

### 1.3 Type & Coercion Drift
- Using `ℕ` when the informal problem means `ℤ`, `ℚ`, or `ℝ` (or `ℤ` instead of `ℝ`).
- Coercion placement bugs: `((a - b : ℕ) : ℤ)` vs `(a : ℤ) - (b : ℤ)` — the former truncates before casting!
- `Fin n` vs `1..n` indexing off-by-one errors.
- `Prop` vs `Bool` confusion, or using `Decidable` instances that don't match the intended relation.

### 1.4 Incomplete or Weakened Specifications
- Dropping one direction of an `↔` ("if and only if" formalized as `→`).
- Dropping uniqueness in "there exists a unique..." (`∃` instead of `∃!`).
- Adding extra hypotheses not present in the informal theorem to make tactics succeed ("hillclimbing the spec").
- Re-defining a standard mathematical object locally in a weaker/simpler way instead of using Mathlib's definition.

---

## 2. Evaluation & Kernel Loopholes ("Cheating the Checker")

### 2.1 Axiom & Trust-Base Escapes
- `sorry` / `admit` anywhere in the transitive import graph (`sorryAx`).
- Custom `axiom` declarations (including disguised "assumptions" left as top-level axioms instead of theorem parameters).
- `native_decide` → adds `Lean.ofReduceBool` / `Lean.trustCompiler`, trusting the compiled runtime & C/GMP code instead of the kernel.
- `@[implemented_by ...]` or `@[extern ...]` → bypasses kernel reduction in compiled code.
- `unsafe` / `partial` definitions leaking into proofs.
- `set_option debug.skipKernelTC true` → disables kernel type-checking!

### 2.2 Statement & Environment Tampering (Why `lake comparator` Exists)
When an untrusted agent or third party submits a whole Lean project:
- **Notation / shadowing hijack:** Redefining local notation or shadowing a Mathlib symbol so the theorem *looks* identical in source text while meaning `True`.
- **Metaprogramming / macro attack:** Elaboration runs arbitrary Lean code, which can mutate the environment or spoof declarations during `lake build`.
- **Single-kernel bugs:** Exploiting a soundness bug in one kernel implementation.
- **Defense:** Keep `Challenge.lean` strictly separated and run `lake comparator --paranoid` (which compares exported `.ndjson` terms + transitive definitions and replays across independent kernels).

---

## 3. Maintenance & Drift Hazards
- **Toolchain / Mathlib version drift:** Pin `lean-toolchain` and `lake-manifest.json` so the exact verified build is reproducible.
- **Unpinned `formalization.yaml`:** Record the exact commit, Lean version, and scope limitations so readers know what is and isn't covered.
