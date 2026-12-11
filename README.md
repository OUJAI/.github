# OUJAI — Organization Governance

This repository provides organization-wide community health files, the OUJAI profile, issue/PR templates, contribution rules, and security policy.

## Project

OUJAI (Integrated Hospital Operations Digital Twin) is an academic, synthetic-data-only operational digital twin for one hospital branch. The current MVP-1 baseline is 30 beds (ER 10, ICU 8, General Ward 12).

## Current scope guardrails

- MVP-1 uses REST polling; WebSockets are deferred to GP II.
- Physical IoT/MQTT is retired from active scope; the old simulator repository is retained as historical work pending a separate archive decision.
- A 60-bed/two-floor expansion is not canonical until approved.
- The backend derives actor identity and role from verified authentication context.
- No real patient PII/PHI or clinical notes are permitted.

## Repository contents

- profile/README.md — organization landing page.
- CONTRIBUTING.md — issue, branch, PR, review, and CI workflow.
- SECURITY.md — synthetic-data, secret, and application security policy.
- CODE_OF_CONDUCT.md — collaboration expectations.
- ISSUE_TEMPLATE/ — bug, feature, and documentation issue templates.
- PULL_REQUEST_TEMPLATE.md — review and verification checklist.
- CODEOWNERS — ownership placeholder pending verified GitHub handles.

## Source of truth

Architecture, interface contracts, data dictionary, ADRs, and project roadmap live in [oujai-docs](https://github.com/OUJAI/oujai-docs). Contract changes must be approved there before downstream code changes.
