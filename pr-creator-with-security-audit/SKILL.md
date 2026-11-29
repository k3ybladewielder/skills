---
name: pr-creator-with-security-audit
description: Create a Pull Request only after running a full-audit-mode security audit on the delta of changes, fixing every vulnerability found, re-auditing until zero vulnerabilities remain, and then formatting and submitting the PR.
keywords: ["pr", "create", "security", "audit", "pull request"]
---

# PR Creator with Security Audit

This skill orchestrates a mandatory security gate before creating any Pull Request. Do not duplicate or redefine the underlying workflows—always load and follow the two referenced skills directly:

- Security audit workflow: `.agents/skills/security-audit/SKILL.md`
- Pull Request creation workflow: `.agents/skills/pr-creator/SKILL.md`

## Workflow

### Phase 1: Security Audit Gate (Loop until clean)

1. **Identify the delta**: Determine the exact set of changes (diff / modified files) relative to the base branch (e.g., `main` or the target base ref) and current repository state.
2. **Run the skill `/security-audit` ALWAYS in `Full audit mode`**:
   - Explicitly invoke **Full audit mode** (never Guidance mode) as a **scoped run** targeting the delta of changes against the current base code.
   - Follow all full audit setup, write isolation, and six-phase requirements defined in `/security-audit`.
3. **Fix ALL vulnerabilities**:
   - If any confirmed vulnerability (or actionable security issue in the delta) is found, fix **all** of them before proceeding.
   - Do not skip, defer, or waive vulnerabilities discovered in the delta.
4. **Re-run until zero vulnerabilities remain**:
   - After applying fixes, re-run `/security-audit` in **Full audit mode** on the updated delta.
   - Repeat steps 2–4 until a full audit run completes with **no remaining vulnerabilities** (`0` confirmed findings in the delta).
   - If a finding cannot be validated locally due to missing sandbox/deployment controls (`needs_validation`), resolve or document the blocker per `.agents/skills/security-audit/SKILL.md` and do not proceed to PR submission while any unfixed vulnerability remains.

### Phase 2: Format and Submit PR

Once the delta passes Phase 1 with zero vulnerabilities:

1. **Load and follow `/pr-creator`**:
   - Ensure branch, atomic/micro-commit granularity, and human-review-only rules (never merge the PR).
   - Format the PR description strictly according to `/pr-creator` (`What was done`, `Why`, `Results`, `Tests`, matching the user's/conversation's language, with no emojis).
   - Include the security audit verification outcome (e.g., full audit mode run on the delta, vulnerabilities fixed if any, and final clean re-audit) under **Tests** / **Results**.
2. **Submit the PR** only after all requirements from both `/security-audit` and `/pr-creator` are satisfied.
