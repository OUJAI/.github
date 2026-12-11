# Security and Synthetic-Data Policy — OUJAI

## 1. Project data boundary

OUJAI is an academic operational digital twin. All data used in development, testing, evaluation, and demonstrations must be synthetic.

Prohibited:
- Real patient names, national IDs, contact details, medical record numbers, or other identifiers.
- Real admission/discharge records, clinical notes, diagnoses, prescriptions, or hospital exports.
- Real staff credentials or private operational data.
- Production datasets copied into local development or notebooks.

Use clearly synthetic identifiers (for example, PAT-SYN-00042 and EPI-SYN-2026-0001). Forecasts and analytics must state that synthetic evaluation does not establish clinical validity.

## 2. Secrets and credentials

- Never commit .env files, passwords, access tokens, JWT signing keys, private keys, or database dumps.
- Keep safe placeholder values in .env.example only.
- Inject secrets through local environment configuration or approved secret storage.
- If a secret is committed: revoke/rotate it immediately, notify the repository/security owner, assess exposure, and follow the approved history-remediation process. Removing a secret in a later commit does not make it safe.

## 3. Application security expectations

- Authentication and authorization are enforced by the backend.
- Actor identity and role must come from verified server-side authentication context; do not accept client-supplied actor_role or actor identifiers.
- Use least privilege for database and GitHub access.
- Bed state and audit writes must be transactional.
- Audit history must be append-only and protected by database permissions and/or triggers.
- Validate inputs and avoid logging secrets or sensitive payloads.

## 4. Future real-data pilot

A real-data pilot is outside the current scope. It must not begin until institutional approval, legal/data-protection review, a data processing agreement where applicable, and security controls are documented and approved in accordance with the project's ADR-008.

## 5. Reporting

Report security issues privately to the project maintainers through an approved private channel. Do not publish credentials, patient information, exploit details, or sensitive operational data in public issues.
