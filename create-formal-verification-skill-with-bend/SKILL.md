---
name: create-formal-verification-skill-with-bend
description: "Generate a project-local skill that formally verifies critical code using Bend (LAWS.bend and PROOF.bend) where bugs cost the most and tests reach the least. Use for /create-formal-verification-skill-with-bend, \"formally verify this with Bend\", \"prove invariants with Bend\", or when critical business logic, state machines, financial invariants, or protocols require mechanical mathematical proof."
disable-model-invocation: true
---

# Create a Formal Verification Skill with Bend

A test checks only the specific scenarios someone thought to write. Formal verification checks every possible state and input in a stated scope. Bend combines Lean-like mathematical proofs with pure functional semantics and mechanical type checking (`bend` and `bend PROOF.bend`).

This skill identifies the critical part of a codebase where bugs are most costly and unit tests reach the least, creates a formal model in Bend, declares the invariants in `LAWS.bend`, mechanically proves them in `PROOF.bend`, and leaves behind a project-local verification skill (`verify-<target>-with-bend`) that future agents can run to mechanically re-verify changes.

Write that generated skill for an agent who reads it cold, mid-change, and has never seen your work. The user and subsequent agents must be able to trust the result, run it with one command, and understand failures without needing to be theorem proving experts.

---

## 1. Choose the Target from the Code

Answer directly from the codebase. Ask the user only what cannot be observed in the code. If the user named an area, component, or invariant, start there.

Good targets for Bend formalization include:
- **State machines & protocols**: Invalid transition prevention, race condition avoidance, deadlocks, and lifecycle termination.
- **Financial & ledger logic**: Conservation of balances, non-negative amounts, zero-sum transfers, fee rounding invariants.
- **Authorization & security matrices**: Privilege escalation invariants, access control policy guarantees, role exclusivity.
- **Parsers & serializers**: Invertibility / round-trip invariants (`parse(serialize(x)) == x`), memory boundary checks.
- **Data structure & store invariants**: Cache consistency, tree balance, idempotency of deduplication logic.

Choose the strongest and most critical target in the repo, not the one easiest to verify.

---

## 2. Structure the Formalization in Bend

Reference the global Bend skill (`.agents/skills/bend/SKILL.md`) and installed Bend CLI (`~/.bend/bend` or `bend`). All formalization files should be placed in a dedicated verification directory (e.g., `verification/<target>/` or `tests/formal/<target>/`).

The formalization follows a three-tier architecture:

```text
Target Codebase (TS/Python/Rust/Go)
        ↓ domain modeling
1. Model.bend (or <Target>.bend)
        ↓ invariant declaration
2. LAWS.bend
        ↓ mechanical proof
3. PROOF.bend
```

### Tier 1: Model (`Model.bend`)
- Model the core types, algebraic data structures, and pure state transitions of the target code in Bend.
- Adhere strictly to Bend's semantics:
  - Pure functions;
  - Explicit pattern matching with `match`;
  - Structural recursion (guaranteed termination);
  - Standard types from Base (`Bool`, `Nat`, `U32`, `List`, `Maybe`, `Result`).
- Maintain a direct 1:1 conceptual mapping between the original code and the Bend model.

### Tier 2: Specifications (`LAWS.bend`)
- Express the properties that must never break as typed propositions or equality equations.
- Formulate invariants such as:
  - **Preservation**: `step(state, action)` maintains `valid(state) == True`.
  - **Safety**: `is_unauthorized_state(state) == False`.
  - **Idempotency**: `apply(apply(state, action), action) == apply(state, action)`.
  - **Round-trip**: `decode(encode(value)) == Result.ok(value)`.

### Tier 3: Proofs (`PROOF.bend`)
- Formally prove every theorem declared in `LAWS.bend`.
- Use Bend's proof constructs:
  - Definitional equality and reflexivity (`{==}`);
  - Inductive case analysis via pattern matching;
  - Equational rewrites;
  - Interactive hole debugging (`?name`) when developing proofs.
- Verify that `bend PROOF.bend` and `bend PROOF.bend` succeed with zero errors.

---

## 3. What Makes It Good

- **True to the code**: Every state, type, and branch in the Bend model must correspond to tangible lines in the target source code. Use the repository's real domain terms and variable names.
- **Able to fail**: A proof that cannot fail proves nothing. Introduce a mutant variant (e.g., omitting a crucial validation check) and confirm that `bend` or `bend PROOF.bend` fails.
- **Honest about refinement**: Bend proves the mathematical model. Clearly document the refinement bridge between the source implementation (TypeScript, Python, etc.) and the Bend model, including any simplifying assumptions.
- **Findings stay findings**: If the formalization uncovers an actual bug or invariant violation in the current codebase, report it with the counterexample. Do not weaken the property to make it pass.
- **Single-command re-run**: Verification must run via a single quick command:
  ```sh
  bend verification/<target>/PROOF.bend
  ```
- **Kept in step with code**: Record covered files, functions, and the git commit hash at which the verification was synchronized (`sync-commit`).

---

## 4. Generate the Project-Local Verify Skill

Create the project-local skill at `.agents/skills/verify-<target>-with-bend/SKILL.md`.

The generated skill must include:
1. **Frontmatter**:
   ```yaml
   ---
   name: verify-<target>-with-bend
   description: "Verify changes to <target> against formal Bend specifications in LAWS.bend and PROOF.bend. Run when modifying <target-files>."
   ---
   ```
2. **Target and Scope**:
   - Explicit list of source files and functions covered.
   - Sync commit hash (`sync-commit: <hash>`).
3. **Execution Command**:
   - Exact CLI invocation (`bend verification/<target>/PROOF.bend`).
4. **Invariant Description in Plain English**:
   - State the property and the user harm prevented in clear, non-academic language.
5. **How to Interpret Failures**:
   - How to determine whether a failure is a real bug introduced in the code vs. an intended change requiring an update to the model and proof.
6. **Updating the Proof**:
   - Step-by-step guidance on how to advance the `sync-commit` and update `LAWS.bend` / `PROOF.bend` when domain rules intentionally change.

---

## 5. Prove It Before You Hand Off

Before completing the task:
1. **Sanity Check**: Run `bend verification/<target>/PROOF.bend` to ensure the clean model passes.
2. **Mutation Test**: Introduce a scratch bug in the model that simulates a broken code change (e.g., removing a bounds check). Confirm that `bend` catches it and fails.
3. **Revert Mutation**: Revert the scratch change and confirm the check passes cleanly again.
4. If the check does not catch the mutant, the proof or law is vacuous — fix the verification before delivering.

---

## 6. Verification loop
After creating the implementation for step 5, you must:
1. run `bend verification/<target>/PROOF.bend`
2. if the laws and proofs fail or result in an error, you must correct the code
3. repeat steps 1 and 2 until the proof is verified

---
## 7. Hand Off

Present a clear summary to the user:
- **Verified Target**: Which component/invariants were formalized.
- **Properties Proven**: Plain-language explanation of each theorem in `LAWS.bend`.
- **Files Created**:
  - Model and proof files (`Model.bend`, `LAWS.bend`, `PROOF.bend`).
  - Generated project-local skill (`.agents/skills/verify-<target>-with-bend/SKILL.md`).
- **How to Run**: The exact verification command.
- **Assumptions & Scope**: Any boundary conditions or non-modeled side-effects.
- **Counterexamples/Findings**: Any existing edge cases discovered during formalization.
