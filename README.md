# Exposure to Detection

**Integrated Cloud Attack Path Analysis and Security Control Validation Platform**

## Project overview

Exposure to Detection is a planned final-year cybersecurity project focused on
cloud attack-path analysis and security-control validation. The current direction
uses a simulated cloud environment and a data-focused approach, with zero-cost
implementation as a core constraint. This repository is a planning scaffold; it
does not currently implement a working platform.

## Objectives

- Define a data model for representing the project’s simulated environment.
- Plan how attack-path analysis and security-control validation fit together.
- Keep implementation choices compatible with the zero-cost constraint.
- Document requirements, architecture, and project decisions as they are made.

These are project objectives, not claims that the capabilities are implemented.

## Architecture

The directory layout reserves separate areas for core logic, data ingestion,
analysis, attack-path work, validation, reporting, and database artifacts. The
architecture and data flows remain to be designed and documented in
[`docs/architecture/`](docs/architecture/) and [`docs/database/`](docs/database/).
No cloud provider, framework, or database has been selected in this scaffold.

## Technology stack

Not yet selected. Any future technology choices must preserve the project’s
simulated-environment and zero-cost constraints.

## Current status

| Area | Status |
|---|---|
| Repository structure and project overview | Scaffolded |
| Functional platform components | Not implemented |
| Database schema and migrations | Not implemented |
| Sample datasets, reports, and screenshots | None included |

## Setup and usage

There is no executable application or dependency setup at this stage. The
directories under `src/`, `database/`, and `scripts/` are organizational
placeholders, not runnable components. Add setup and usage instructions here
when an implementation exists.

## Repository layout

- [`docs/`](docs/) — architecture, database, requirements, and project documents.
- [`src/`](src/) — planned application components.
- [`database/`](database/) — planned schema and migration artifacts.
- [`tests/`](tests/) — reserved for project tests.
- [`scripts/`](scripts/) — reserved for project scripts.
- [`sample-data/`](sample-data/) — sanitized, non-sensitive data only.
- [`reports/`](reports/) and [`screenshots/`](screenshots/) — real project outputs
  only; do not add fabricated results or images.

## Limitations and security

- The project is not yet a working analysis or validation platform.
- Cloud behavior is simulated; this repository does not provision cloud
  infrastructure.
- Do not commit credentials, private keys, personal information, raw sensitive
  logs, or unredacted environment data. Use sanitized samples and placeholders.

## Future work

Document requirements and architecture, select a zero-cost-compatible
implementation approach, then implement and test components incrementally.
Update the status table whenever work is completed; distinguish verified
functionality from plans.
