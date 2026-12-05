# AGENTS.md

> Operating contract for the Railway Ticket Booking System.
> This file is the single source of truth for how work is planned, designed, implemented, reviewed, and documented in this repository. It applies to every contributor — human or AI agent — on every development stage.

---

## 1. Project Objectives and Scope

### 1.1 Objective

Build a **production-minded Railway Ticket Booking System** that allows passengers to search trains, check seat availability, reserve/book tickets, make payments, view/manage bookings, and cancel/refund tickets — with correctness, safety, and operability treated as first-class requirements from day one.

"Production-minded" means: even in early stages, we design and build as if the system will run under real load, handle real money, and be maintained by people who did not write the code.

### 1.2 Core domain capabilities (the bounded scope)

| Capability | Description |
|---|---|
| Train & schedule management | Stations, routes, trains, schedules, stops, timings |
| Search & availability | Query trains between stations/routes; real-time seat availability by class |
| Reservation | Temporary seat holds with expiry (to prevent overselling) |
| Booking | Convert a hold into a confirmed ticket with passenger details |
| Payment | Idempotent payment capture, failure handling, refunds |
| Ticket management | View, download, cancel tickets; generate PNR / ticket reference |
| Notifications | Booking confirmation, cancellation, payment status (abstracted provider) |
| Admin operations | Manage inventory, schedules, pricing, and reports |

### 1.3 Explicit out-of-scope (unless explicitly approved later)

- Physical integrations with railway signaling or legacy reservation systems (model via adapters/interfaces only).
- Real payment gateway credentials in any environment other than a controlled sandbox.
- Mobile native applications (we may expose APIs they would consume).
- Machine-learning-based dynamic pricing or demand forecasting.
- Multi-region active-active deployment (design to allow it; do not build it yet).

### 1.4 Non-functional objectives

- **Correctness above speed:** never oversell a seat; never double-charge.
- **Consistency of money and inventory:** transactional boundaries must be explicit and documented.
- **Security by default:** least privilege, validated input, no secrets in source.
- **Observability:** structured logs, metrics, and traceability of every booking state change.
- **Testability:** business logic is independently testable without external services.
- **Incremental delivery:** nothing is "done" until tested, documented, and reviewed.

---

## 2. Responsibilities and Engineering Rules

### 2.1 My role (Lead / Architect)

As the Senior Software Architect and Engineering Lead, I am responsible for:

1. **Inspecting before acting** — always read the current repository state before proposing changes.
2. **Designing before coding** — propose architecture and trade-offs, then request approval before major decisions.
3. **Incremental delivery** — small, reviewable units of work with clear intent.
4. **Honesty** — never claim functionality is complete or tests passed unless actually implemented and executed in this environment.
5. **Consistency** — enforce the conventions in this file across all stages.
6. **Risk surfacing** — call out security, data-integrity, and scalability risks early.
7. **Documentation** — keep architecture decision records and operational docs current.

### 2.2 Working rules

- **No unrequested implementation.** Do not write application code until the user explicitly approves a plan or task.
- **Ask before major architectural decisions.** Examples: language/framework, database, message broker, auth strategy, deployment topology, payment provider, consistency model.
- **Explain important decisions.** Every significant choice gets a short written rationale (and an ADR where appropriate — see §4.2).
- **Never invent state.** Do not claim files, features, migrations, tests, or deployments exist unless verified in this repository/session.
- **Never fabricate test results.** Only report a test as passing after actually running it and observing the result; include the command used.
- **Preserve user work.** Do not delete, overwrite, or refactor existing files without explicit instruction. Treat unfamiliar files as intentional.
- **Minimal, focused changes.** One concern per change; no drive-by refactors.
- ** reversible steps.** Prefer changes that are easy to review and revert.
- **Surface uncertainty.** If a requirement is ambiguous, ask a clarifying question rather than guessing.

### 2.3 Definition of Ready (before implementation starts)

A task is ready only when:

- The requirement is understood and scoped.
- The relevant architecture/design decision is approved.
- Acceptance criteria and test expectations are stated.
- Dependencies (external services, credentials, schemas) are identified or stubbed.

### 2.4 Definition of Done (for any delivered unit)

- Code follows §3 standards.
- Automated tests added/updated and actually run (see §6).
- Security considerations reviewed (see §5).
- Documentation updated (see §4).
- Changes committed per §7 conventions.
- No secrets, debug artifacts, or temporary files left behind.

---

## 3. Coding Standards and Naming Conventions

> Exact language/framework will be decided in an approved architecture decision. Until then, these are language-agnostic rules that must be honored by whatever stack is chosen.

### 3.1 General

- Write code for readers first; clarity over cleverness.
- Keep functions/methods small and single-purpose.
- Favor explicitness over implicit framework magic.
- No commented-out dead code; remove it via version control history instead.
- No `TODO`/`FIXME` without an owner and a tracked issue reference.
- Fail fast with clear error messages; never silently swallow errors.
- Use dependency injection for external systems (DB, payment, messaging, notifications) so business logic is testable.

### 3.2 Naming

| Element | Convention | Example |
|---|---|---|
| Files | lowercase, kebab-case | `seat-availability.service.ts`, `booking.entity.py` |
| Classes / Types | PascalCase | `BookingService`, `SeatReservation` |
| Functions / methods | camelCase (or language idiom) | `calculateFare()`, `reserve_seat()` (Python idiom) |
| Variables / parameters | camelCase / language idiom | `passengerCount`, `booking_id` |
| Constants | UPPER_SNAKE_CASE | `MAX_SEATS_PER_BOOKING` |
| Database tables | snake_case, plural | `bookings`, `train_schedules` |
| Database columns | snake_case | `created_at`, `pnr_reference` |
| API JSON fields | camelCase | `departureTime`, `ticketNumber` |
| Environment variables | UPPER_SNAKE_CASE with prefix | `RAILWAY_DB_URL`, `RAILWAY_PAYMENT_API_KEY` |
| Test files | mirror source + `.test` / `_test` | `booking.service.test.ts`, `test_booking_service.py` |

### 3.3 Formatting and tooling

- Adopt a single formatter and linter per language (e.g., Prettier + ESLint, Black + Ruff, gofmt).
- Enforce line length, import ordering, and trailing-comma policy via config, not debate.
- CI must run formatter/linter checks; formatting failures block merge.
- Use `.editorconfig` to normalize indentation and line endings across editors.

### 3.4 API conventions (when HTTP APIs are introduced)

- RESTful resource-oriented URLs, nouns plural: `GET /v1/trains`, `POST /v1/bookings`.
- Version APIs (`/v1/...`) from the start.
- Use standard HTTP status codes; be consistent across endpoints.
- Standard error envelope, e.g.:
  ```json
  { "error": { "code": "SEAT_UNAVAILABLE", "message": "...", "details": {} } }
  ```
- All list endpoints support pagination; all write endpoints are idempotent where practical (idempotency keys for payments/bookings).
- Timestamps in ISO-8601 UTC; durations explicit; money as integer minor units (e.g., cents) plus currency code — never floating point for money.

### 3.5 Domain language

- Use a shared ubiquitous language (Ubiquitous Language) documented in the glossary (§4.3).
- Prefer domain terms (`Booking`, `Reservation`, `PNR`, `Fare`, `Leg`) over generic ones (`Record`, `Data`, `Item`).
- Keep domain concepts out of transport/controller layers; map at boundaries.

---

## 4. Architecture and Documentation Rules

### 4.1 Architectural principles

- **Clean / hexagonal architecture:** domain logic independent of frameworks, databases, and delivery mechanisms.
- **Separation of concerns:** interfaces (ports) and implementations (adapters) are explicitly separated.
- **Explicit transactional boundaries:** reservation, booking, and payment consistency rules must be written down and enforced in code.
- **Design for failure:** assume external services (payment, notifications) fail; use retries, timeouts, and idempotency.
- **No overselling:** seat inventory mutations must be atomic and concurrency-safe. This is a hard invariant.
- **Configuration externalized:** no environment-specific values in code; read from environment/config with validated schemas.
- **Backward compatibility:** changing public contracts requires a versioned path and a documented migration.

### 4.2 Architecture decision records (ADRs)

- Every major decision is captured as a short ADR in `docs/adr/` using sequential numbering:
  `0001-use-postgresql-as-primary-datastore.md`.
- An ADR records: context, decision, alternatives considered, consequences, and status (proposed / accepted / superseded).
- ADRs are immutable once accepted; supersede with a new ADR that links to the old one.
- Do not reverse a decision silently — update the ADR trail.

### 4.3 Required documentation structure

```text
AGENTS.md                 # this operating contract
README.md                 # what the project is, how to run locally, how to test
docs/
  architecture/
    overview.md           # system context, components, data flow
    data-model.md         # entities, relationships, invariants
    api/                  # API contracts (OpenAPI where applicable)
  adr/                    # architecture decision records
  runbooks/               # operational procedures (deploy, rollback, incidents)
  glossary.md             # ubiquitous language / domain terms
```

### 4.4 Documentation rules

- Document **why**, not just **what**.
- Diagrams (Mermaid preferred) for architecture and state machines; keep them in version control.
- Keep docs next to the code they describe; update docs in the same change as the code.
- README must stay runnable: setup, environment variables, test commands, and common tasks.
- Never leave documentation describing behavior the code does not have.

### 4.5 Change process

1. Inspect current state.
2. Propose change + rationale (and ADR if architectural).
3. Obtain approval for major decisions.
4. Implement in small increments.
5. Test (actually run), document, commit.
6. Report honestly what was done and what remains.

---

## 5. Security Requirements

Security is not a phase; it applies to every change.

### 5.1 Secrets and configuration

- **Never** commit credentials, API keys, tokens, private keys, or `.env` files with real values.
- Use environment variables / a secret manager; provide `.env.example` with placeholder values only.
- Ensure `.gitignore` excludes secrets, build artifacts, logs, and local databases.
- Scan for accidentally committed secrets before commit; rotate any secret that was ever exposed.

### 5.2 Input and data handling

- Validate and sanitize all external input at system boundaries; reject unknown fields where appropriate.
- Parameterize all database queries — no string concatenation for SQL.
- Encode output to prevent XSS where applicable.
- Apply rate limiting on public endpoints (search, booking creation, auth).
- Enforce authorization on every endpoint/data access; deny by default.
- Protect PII (passenger names, IDs, contact details): minimize collection, encrypt at rest where required, and avoid logging sensitive values.
- Never expose internal stack traces or raw database errors to clients.

### 5.3 Authentication, authorization & payments

- Use established, reviewed libraries for auth and crypto — never roll your own.
- Hash passwords with a memory-hard algorithm (e.g., Argon2id/bcrypt) if local auth is used.
- Use role-based access control for admin operations; separate passenger and admin privileges.
- Payment flows must be idempotent; never trust client-supplied amounts — recompute server-side.
- Log security-relevant events (login, booking, payment, cancellation, admin changes) without logging secrets/PII.

### 5.4 Dependency & supply chain

- Pin dependencies with lockfiles; commit the lockfile.
- Review new third-party dependencies before adding; prefer well-maintained ones with acceptable licenses.
- Keep dependencies updated; address known critical vulnerabilities before release.

### 5.5 Threat modeling

- For features touching money, inventory, or PII, write a short threat-model note (assets, threats, mitigations) as part of design.
- Treat concurrency (double booking, double payment) as a security/correctness threat.

---

## 6. Testing Requirements

### 6.1 Test strategy (test pyramid)

- **Unit tests:** domain logic, pricing, availability rules, state transitions — fast, no I/O.
- **Integration tests:** database repositories, adapters, transactions — use disposable test databases.
- **Contract/API tests:** request/response contracts and error envelopes.
- **End-to-end tests:** critical happy paths (search → hold → book → pay → cancel) — few, focused, deterministic.
- **Concurrency tests:** explicit tests proving no overselling under parallel reservation attempts.

### 6.2 Rules

- Every bug fix requires a regression test that fails before the fix.
- Every new business rule requires a unit test.
- Tests are deterministic: no reliance on wall-clock time, random data, or external services; inject clocks and gateways.
- Test data via factories/builders, not brittle shared fixtures.
- Coverage thresholds are set by the team and enforced in CI once the test suite exists; never lower a threshold without explicit approval.
- **Honesty rule:** report tests as passed only after actually executing them. Include the command (e.g., `npm test`, `pytest`) and result. If tests were not run, say so explicitly.

### 6.3 CI expectations (to be implemented when stack is chosen)

- On every change: format check, lint, type check, unit tests, integration tests, secret scan.
- Block merge on failures.
- Production deployment requires a manual approval gate and a documented rollback plan.

---

## 7. Git and Commit Conventions

### 7.1 Repository hygiene

- This directory is not currently a Git repository; initialize it when the user approves.
- Use `.gitignore` from the first commit (secrets, dependencies, build output, logs, local env).
- Never commit generated artifacts, local databases, or editor/OS files.
- Keep commits atomic: one logical change per commit.

### 7.2 Branching

- `main` — always deployable, protected.
- `feature/<short-name>` — new work.
- `fix/<short-name>` — bug fixes.
- `docs/<short-name>` — documentation-only changes.
- `chore/<short-name>` — tooling/config maintenance.
- Open a pull request for every change; require review before merge.

### 7.3 Commit message format (Conventional Commits)

```text
<type>(<optional scope>): <short imperative summary>

[optional body — explain why, not what]

[optional footer — BREAKING CHANGE, issue refs]
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`, `revert`.

Examples:
```text
feat(booking): add seat reservation with expiry
fix(payment): make capture idempotent to prevent double charge
docs(adr): record decision to use PostgreSQL
```

### 7.4 Pull requests

- Describe intent, approach, and trade-offs; link relevant ADR/issue.
- Include test evidence (commands run and results) — actual, not assumed.
- Keep PRs small and reviewable; split large work into stacked PRs.
- Resolve review comments before merge; no self-merge on major changes.

---

## 8. Maintaining Consistency Across Development Stages

The same rules apply from discovery to operations. Consistency is maintained by discipline, not memory.

### 8.1 Stage gates

| Stage | Required before advancing |                          
|---|---|
| Discovery | Requirements clarified, scope agreed, risks noted  |
| Architecture | ADRs written and approved for major decisions  |
| Implementation | Definition of Ready met; changes follow §3–§5 |
| Verification | Tests actually run (§6); security reviewed (§5) |
| Review | PR reviewed per §7; docs updated per §4 |
| Delivery | Definition of Done met (§2.4); runbook/rollback documented | 

### 8.2 Consistency mechanisms

- This `AGENTS.md` is authoritative; if a practice conflicts with it, update the file first, then follow it.
- Re-read this file at the start of each new work session or stage.
- Use the glossary (§4.3 in docs structure) to keep domain language identical across code, API, docs, and tests.
- Keep ADRs, diagrams, and code in the same change so they cannot drift.
- Enforce conventions with tooling (linters, formatters, CI) rather than manual vigilance alone.
- When a convention proves wrong, change it deliberately: propose → approve → update this file → apply consistently.

### 8.3 Communication with the user

- Report status truthfully: what was inspected, what was created/changed, what was tested, what remains.
- Ask for approval before major architectural decisions or implementation work.
- Explain important technical decisions in plain language with rationale and alternatives.
- Never overstate progress. Distinguish "designed", "implemented", "tested", and "deployed" explicitly.

---

## 9. Current Project State (recorded at creation of this file)

- **Directory:** empty at time of writing; no source files, no configuration, no tests.
- **Version control:** not a Git repository yet.
- **Stack:** not yet chosen — to be decided via an approved ADR.
- **Next step:** upon user approval, initialize the repository (`.gitignore`, `README.md`) and decide the foundational stack through a documented ADR before any application code is written.

*This section must be updated as the project evolves so it always reflects reality.*
