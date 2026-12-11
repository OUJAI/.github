# Contributing to OUJAI

Welcome to OUJAI — Integrated Hospital Operations Digital Twin. We work across focused repositories with a contract-first, review-based workflow.

## 1. Standard workflow

Issue → Branch → Small Commits → Pull Request → Peer Review → CI → Merge → Integration Check

1. Open an issue with a clear objective and acceptance criteria.
2. Create a focused branch from main.
3. Make small, reviewable commits using Conventional Commits.
4. Open a PR and complete the PR checklist.
5. Obtain at least one approval from an eligible reviewer. Authors must not approve their own PRs.
6. Ensure required CI checks pass and resolve review threads.
7. Merge using the repository's approved merge strategy.
8. Run an integration check when APIs, data schemas, infrastructure, or shared behavior changed.

## 2. Branch naming

- feat/<issue>-<slug>
- fix/<issue>-<slug>
- docs/<issue>-<slug>
- ds/<issue>-<slug>
- infra/<issue>-<slug>
- security/<issue>-<slug>

Use Conventional Commits: feat:, fix:, docs:, test:, refactor:, chore:, ci:, security:.

## 3. Contract-first rule

Before changing a cross-repository API, payload, database interface, KPI formula, or forecast schema:
- Open or update an issue in oujai-docs.
- Propose the contract change in oujai-docs first.
- Link downstream PRs to the approved contract PR.
- Do not merge producer/consumer code that depends on an unapproved contract.

Current planning baseline: 30 beds (ER 10, ICU 8, GW 12); REST polling in MVP-1; WebSockets deferred to GP II; physical IoT/MQTT retired from active scope. A 60-bed/two-floor expansion requires a separate approved decision.

## 4. Security and synthetic data

- Use synthetic data only. Never commit real patient data, PII/PHI, diagnoses, or clinical notes.
- Never commit .env files, passwords, tokens, JWT signing keys, private keys, or database dumps.
- Use .env.example with safe placeholders.
- Derive actor identity and permissions on the server. Never trust client-supplied actor_role or actor identifiers.
- Bed state changes and audit events must be atomic. Audit history must be append-only and database-protected.

## 5. Quality expectations

- Add or update tests for behavior changes.
- Update README and environment examples when setup changes.
- Keep dependencies and CI scoped to the repository's actual stack.
- Include exact local verification commands in the PR.
- Do not claim a test passed unless its output was observed.
