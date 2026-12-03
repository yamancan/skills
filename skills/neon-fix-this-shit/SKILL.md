---
name: neon-fix-this-shit
description: >-
  Audit and surgically harden repositories written by AI coding agents. Finds
  subtle correctness, reliability, security, boundary, test, and doc defects
  hidden behind passing happy-path tests, applies only minimal locally
  verified fixes under a strict restraint filter, and reports structural or
  unverifiable items without breaking working software. Use when invoking
  `/neon-fix-this-shit` or asking to audit and surgically fix an AI-authored repo.
---

# Neon Fix This Shit (`/neon-fix-this-shit`)

Audit an AI-authored repository for real defects hidden behind green tests, fix indisputable local bugs at their root cause, and verify every change with the project's own toolchain.

This skill is stack-agnostic and self-contained: use a single agent with standard file and shell tools only (no external MCPs, multi-model CLIs, or platform-specific dependencies).

**Core rule:** Zero findings is a valid, high-quality outcome. Never invent issues to fill sections.

---

## Step 1 — Preflight, Scope & Baseline

1. **Check git working tree (`git status`):**
   - Never run `git commit`, `git push`, or deploy commands unless explicitly requested.
   - If uncommitted edits exist in tracked files outside the user's explicit target scope, do **not** edit those dirty files (to avoid mixing agent changes with user WIP). Scope edits to clean files or switch to report-only mode and note why.
2. **Resolve scope (`auto` by default):**
   - **Explicit path/module provided:** Inspect that scope plus its direct callers, callees, and trust boundaries.
   - **Feature branch (diff vs base branch):** Inspect changed files plus directly coupled boundaries.
   - **Base branch / small repo:** Inspect the full repository.
   - **Large repo:** Map architecture, entrypoints, and trust boundaries first; audit the highest-risk boundaries and explicitly state what was not inspected rather than pretending full coverage.
3. **Record toolchain baseline BEFORE any edits:**
   - Discover and run the project's existing build, typecheck, linter, and test commands.
   - Record exact baseline results, including any pre-existing failures.
   - If the toolchain is broken or cannot parse/build/check the target code at all, switch to **report-only mode** (zero edits).

---

## Step 2 — Ground Truth Verification (Local-First)

Before judging any code:
- Read actual source files, dependency manifests, lockfiles, build configs, and CI pipelines.
- Verify APIs, signatures, and runtime behavior against **installed dependency versions** (local manifests, lockfiles, installed type definitions/sources) — never rely on outdated mental models.
- Inspect observable runtime, platform, and CI defaults instead of assuming the framework or host handles safety automatically.
- Identify public interfaces, compatibility contracts, and repository gates/invariants that must remain intact.

---

## Step 3 — Audit Along 10 High-Signal Failure Modes

Hunt strictly for concrete defects in these areas (examples are illustrative, not a checklist; skip modes that do not apply to this stack and report each root cause once):

1. **Silent fail-open, opt-in safety & path parity:** Missing required config, secrets, or inputs silently degrading into unsafe or broken fallback behavior instead of failing closed; optional parameters on safety-critical helpers that allow callers to omit protection without a compile/type error; enforcing critical validation on the primary/server path while silently omitting it on an alternate path that reaches the same protected operation (fallback, self-service, or client-direct).
2. **Boundary, namespace & environment leaks:** Non-production settings leaking into production paths; internal-only state or configuration crossing trust boundaries; plaintext config variables sharing a namespace with deployment secrets so deploys collide or overwrite secrets; sensitive operational details (personal emails, local paths, internal endpoints) committed in comments, docs, or configs.
3. **Wrong-layer enforcement & unbounded work:** Relying on optional or untrusted metadata as the sole guard for size, rate, memory, or authorization limits instead of enforcing bounds at the true layer that owns the resource and invariant.
4. **Happy-path-only state, retries & outage recovery:** Destructive actions lacking safeguards; stuck or inconsistent intermediate state after crashes, timeouts, or retries; overwriting an active credential, token, or slot before the authorizing action commits (or without exclusion guards). Also flag turning transport or lookup errors into definitive negatives (e.g., coercing an I/O error into false or clearing an in-flight lock on a local timeout during an outage), concurrency or ordering races (stale work overwriting newer state), partial failures crashing instead of degrading cleanly, and unhandled external I/O errors.
5. **Self-choking limits, quota mismatches & noisy-neighbor exhaustion:** Within the resolved scope, interacting limits (rate limits, quotas, polling intervals, timeouts, budgets/circuit breakers) that mathematically contradict the product's advertised peak flow; unit mismatches (counting batches/requests instead of items); or shared multi-tenant caps with a demonstrated starvation path (report missing external alerting only under Unverified unless the repo owns that config).
6. **Irreversible one-way doors & operational recovery traps:** Irreversible one-way production settings (auth/passkey RP IDs, cookie scopes, canonical OAuth redirect origins, immutable init/schema parameters, permanent domain/key bindings) left at placeholder/dev defaults, mismatched with the documented production domain, or changed without a migration path for existing records; operational recovery traps such as a kill-switch stored inside a datastore targeted by point-in-time restore with no independent traffic gate; or missing expiry/TTL/archival monitoring on repo-owned shared runtime dependencies (otherwise list under Unverified).
7. **Misleading UX guarantees & unverified recovery imports:** End-user-facing UI, email, or legal/privacy copy promising guarantees the system does not actually provide (e.g., claiming a public metadata export can recover lost credentials/access, promising automatic refunds/cleanup when manual action is required, or displaying stale hardcoded fallback costs/limits instead of live status); activating imported recovery or config metadata as a default target without verifying live possession of the underlying credential or authority.
8. **Structural decay & god-modules:** Genuinely overloaded, multi-responsibility files or classes that obscure invariants or prevent safe changes. *(Identify and propose splits only — do **not** auto-split in this pass.)*
9. **Test & CI blind spots:** Tests that pass trivially without exercising the intended branch, over-mocked tests that diverge from real runtime behavior, missing error/boundary assertions, and modules/scripts omitted from typechecking, linting, or CI (or duplicated commands drifting across configs).
10. **Docs & runbook drift:** Setup, build, or operational instructions that skip prerequisite build steps, omit half of a coupled configuration pair, cite wrong commands/outputs, or overstate guarantees the code does not enforce in developer/operator docs.

---

## Step 4 — Mandatory Skeptical Restraint Filter

Before keeping or fixing ANY candidate issue, verify it in actual code and discard ideas that match these tags:

- **`SABOTAGE`**: Rewrites working code for style preference, breaks backwards/wire/schema compatibility, violates repo invariants, swaps working pinned APIs for speculative alternatives, or adds or tightens limits/friction that choke legitimate advertised flows.
- **`THEATER`**: Adds redundant checks already guaranteed by the compiler, type system, or runtime, removes harmless standard behavior/diagnostics, or adds heavy complexity for negligible real risk reduction.
- **`WRONG_LAYER`**: Bolts workarounds onto an outer layer to compensate for missing validation at the core boundary, or introduces buffering/latency/complexity in the wrong layer.
- **`INVALID`**: Misread control flow, nonexistent symbol/API, or contradicted by surrounding code.

---

## Step 5 — Mechanical Action Boundary (Auto-Fix vs Report-Only)

Unless the user explicitly requested report-only mode, divide verified findings strictly into two tiers:

### Tier 1 — Apply Minimal Surgical Fix
Apply automatically **only** when **all four** conditions hold:
1. Directly verified defect in source or runtime output.
2. Zero public interface, compatibility, or schema break.
3. Localized blast radius (no god-module splitting or multi-file architectural reorganization).
4. Locally verifiable with the project's toolchain without regressing baseline (for runtime/infra-dependent behavior that cannot be tested locally, demote to Tier 2).

When fixing:
- Fix root causes at the layer that owns the invariant.
- Add or extend tests that genuinely exercise the fixed branch (respecting any repo test/LOC caps).

### Tier 2 — Report Only (Do Not Edit)
Always leave untouched and move to **Needs Decision / Intentionally Skipped**:
- God-module decompositions and broad refactors.
- Public API, protocol, or schema changes.
- Genuine architectural, product, or policy trade-offs.
- Irreversible one-way production config choices (auth/origin scopes, immutable init parameters, permanent domain bindings) — always surface with explicit trade-offs (and note migration needs if live records may already exist) rather than editing silently.
- Rate-limit, quota, timeout, or budget values/units and end-user-facing legal, privacy, pricing, or refund copy — report the contradiction and both options (adjust code vs adjust promise) instead of loosening limits or rewriting policy copy automatically.
- Changes requiring unavailable external infrastructure, databases, live credentials, or runtime environments to verify (`Unverified / Needs Runtime Check`).

---

## Step 6 — Post-Fix Verification & Final Report

1. Re-run the full verification suite captured in Step 1 (build, typecheck, linter, tests, repo checks). Confirm zero regressions versus baseline and confirm all new/updated tests pass. If a fix cannot be verified cleanly or introduces a regression, revert it and report it under Tier 2.
2. Write all code, comments, docs, and the final report in **English**, using this exact 3-section structure:

```markdown
## 1. Fixed Defects
- `[Category]` `path:line` — Root cause, minimal fix applied, and how it was verified.
*(Or `None` if no Tier 1 defects were found.)*

## 2. Verification Results
- **Baseline:** `<exact commands and pass/fail summary>`
- **Post-fix:** `<exact commands and observed outputs>`

## 3. Needs Decision / Intentionally Skipped
- **Structural / Trade-offs / Unverified:** `path:line` — Proposal or runtime check required and why it was not auto-applied.
- **Filtered Out:** `<suggestion>` — `[SABOTAGE | THEATER | WRONG_LAYER | INVALID]` — One-line factual reason from actual code.
```
