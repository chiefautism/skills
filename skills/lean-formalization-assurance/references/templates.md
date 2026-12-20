# Lean 4 Formalization Assurance Templates

## 1. `comparator.json` (Challenge / Solution Verification)

Place at the root of the verification project alongside `Challenge.lean` (trusted statements with `:= by sorry`) and `Solution.lean` (untrusted proofs):

```json
{
  "challenge_module": "Challenge",
  "solution_module": "Solution",
  "theorem_names": [
    "MyProject.main_theorem"
  ],
  "permitted_axioms": [
    "propext",
    "Quot.sound",
    "Classical.choice"
  ]
}
```

Run with paranoid multi-kernel replay (Lean ≥ 4.35.0):

```bash
lake comparator --paranoid
```

---

## 2. Axiom & Non-Vacuity Audit Snippet (`Audit.lean`)

Create a separate scratch file (outside the untrusted module) to verify axioms and non-vacuity witnesses:

```lean
import MyProject.Main

-- 1. Axiom footprint: MUST print only [propext, Quot.sound, Classical.choice] (or subset)
#print axioms MyProject.main_theorem

-- 2. Non-vacuity witness: prove hypotheses are jointly satisfiable by a non-trivial object
example : ∃ x : MyType, MyHypotheses x ∧ x ≠ trivialWitness := by
  sorry -- replace with concrete witness proof
```

---

## 3. `formalization.yaml` (Mathlib Initiative / Math Commons v0.4)

Place at the repository root and validate with `check-jsonschema`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/mathlib-initiative/formalization.yaml/main/schema/formalization.schema.json
version: "v0.4"

project:
  name: "Project Title"
  description: >-
    Concise summary of the mathematical results formalized and their scope.
  authors:
    - "Author Name"
  responsible_maintainers:
    - "Maintainer Name"
  license: "Apache-2.0"

classification:
  arxiv:
    - "math.FA"
  msc2020:
    - "46B20"

sources:
  - title: "Original Paper Title"
    authors:
      - "Paper Author"
    id: "https://arxiv.org/abs/XXXX.XXXXX"
    type: "article"
    relationship: "adapts"
    author_endorsement: "not-contacted"

status:
  scope: >-
    Explicitly state which theorems/lemmas are formalized, which are omitted,
    and whether any hypotheses were strengthened or domains restricted.
  sorry_count: 0
  axioms:
    - "propext"
    - "Quot.sound"
    - "Classical.choice"
```

Validate:

```bash
check-jsonschema \
  --schemafile https://raw.githubusercontent.com/mathlib-initiative/formalization.yaml/main/schema/formalization.schema.json \
  formalization.yaml
```
