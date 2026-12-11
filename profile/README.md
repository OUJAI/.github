# OUJAI — Integrated Hospital Operations Digital Twin

**OUJAI** is an academic project building an **Integrated Hospital Operations Digital Twin (IHODT)** for one hospital branch. It provides an operational view of bed readiness, synthetic patient flow, alerts, analytics, and demand forecasting.

> **Academic and data boundary:** OUJAI uses synthetic operational data only. It is not a clinical decision-support system. No real patient records, PII/PHI, diagnoses, or clinical notes are permitted in repositories, databases, demos, or logs.

## Current MVP-1 scope

- **30-bed baseline:** Emergency Department (ER: 10), Intensive Care Unit (ICU: 8), General Ward (GW: 12).
- **Bed operations:** Available, Reserved, Occupied, Cleaning, and Maintenance states controlled through authorized staff workflows.
- **Digital twin:** Web-based spatial view with 3D visualization and a 2D fallback.
- **Patient flow:** Synthetic admission, transfer, and discharge journeys.
- **Operational alerts and analytics:** Configurable operational signals, BOR, ALOS, turnaround and flow metrics.
- **Forecasting:** GP-I 24-hour hourly department-level synthetic forecasts; GP-II extension to 24–72 hours after validation.
- **Clients:** React web dashboard and Flutter operational assistant.
- **Backend:** FastAPI modular monolith, PostgreSQL 16, REST APIs, Docker Compose.

## Scope decisions

- MVP-1 uses REST polling. WebSockets are deferred to GP II.
- Physical IoT sensors, MQTT, Mosquitto, and the MQTT simulator are retired from the active scope. The existing simulator repository is retained as historical work pending a separate archive/retention decision.
- A 60-bed / two-floor expansion is not canonical until approved through a documented decision.
- Actor identity and role are derived by the backend from verified authentication context. Clients must not submit privileged actor fields.
- Bed-state changes and audit records must be atomic; audit history must be append-only and protected at database level.

## Repositories

| Repository | Purpose |
|---|---|
| [oujai-docs](https://github.com/OUJAI/oujai-docs) | Requirements, architecture, ADRs, contracts, data dictionary, roadmap |
| [oujai-backend](https://github.com/OUJAI/oujai-backend) | FastAPI, PostgreSQL persistence, bed workflows, RBAC, alerts, APIs |
| [oujai-web](https://github.com/OUJAI/oujai-web) | React dashboard, bed board, map, flow, analytics |
| [oujai-mobile](https://github.com/OUJAI/oujai-mobile) | Flutter operational assistant |
| [oujai-data-science](https://github.com/OUJAI/oujai-data-science) | Synthetic data, KPI validation, forecasting |
| [oujai-infrastructure](https://github.com/OUJAI/oujai-infrastructure) | Docker Compose, local environment, integration tooling |
| [oujai-iot-simulator](https://github.com/OUJAI/oujai-iot-simulator) | Historical / deprecated MQTT simulator; not an active runtime dependency |

## Collaboration

All changes follow **Issue → Branch → Pull Request → Review → CI → Merge**. Contract changes must be approved in oujai-docs before downstream implementation. Do not push directly to main, self-approve a PR, commit secrets, or use real patient data.

Start with the [central documentation](https://github.com/OUJAI/oujai-docs) and the [contribution guide](https://github.com/OUJAI/.github/blob/main/CONTRIBUTING.md).
