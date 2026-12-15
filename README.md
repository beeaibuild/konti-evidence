# Konti — AI-assisted operations system for container rental and transport

> **About this repository.** This is a public companion to Konti, whose source code is in a private repository.
> It contains an English translation of the project README, a curated English evidence summary
> ([EVIDENCE.md](EVIDENCE.md)) and copies of the referenced technical documents in their original Hungarian (`docs/`).
> Links to `github.com/beeaibuild/kontener-app` (PRs, CI runs) point to the private repository and do not open publicly.
> They are identifiers, not publicly, independently verifiable evidence.
> In the public copies, the production domain, the operator's name, development seed credentials, relocation fees
> and internal deploy and test record identifiers have been removed. The historical [reports](reports/README.md) keep their run identifiers.

Konti is a web-based mini ERP for the daily operation of a container service and a small transport fleet.
It connects orders, dispatch planning, driver tasks, communication, digital documents
and AI recommendations that are approved by a human.

## Current state — 15 December 2026

According to Render, the production web service, the shared staging service and the overdue cron job all run
`a8e1e20` (#262). Production has been LIVE since 19:33:48 on 15 December (Budapest).
The private CI and P63 gates of #260–262 are recorded as green; #261 and #262 contain database migrations.
The deploy record confirms the deployment; no new health, smoke or database check was run for this update.

"In production" below means the code is deployed. It does not mean that the feature was tried on a physical tablet
or that its business benefit has been shown. Detailed history: [development log](docs/DEVELOPMENT-LOG.md) (Hungarian).
English summary of the evaluation work: [EVIDENCE.md](EVIDENCE.md).

### Versions and what they show

| Version | Repository | What it is |
| --- | --- | --- |
| `a8e1e20` | private `kontener-app` | Application version in production on 15 December 2026, according to the Render deploy record. |
| `a9cd45a` | private `kontener-app` | Documentation HEAD of `main` on 15 December, after a documentation-only change (#263). It is the source of this update and is not the deployed version. |
| [`52a94e9`](https://github.com/beeaibuild/konti-evidence/tree/52a94e9) | public `konti-evidence` | State of this public repository before the residency application was submitted, last changed on 20 November 2026. |

The wording on PR #57, #58 and #247 and two headings in the [development log](docs/DEVELOPMENT-LOG.md) and its October archive also follow the private documentation PR #264,
which was open when this update was prepared. The first two versions cannot be checked from outside.

| Change since 20 November | In production |
| --- | --- |
| Voice and text order entry | #222–226, #229: handling of interrupted recordings; an ambiguous dictation can be continued in chat and prefills the order or internal transport form. Saving remains a separate step. |
| Manual orders and partners | #234–235, #262: partner search in the name field, Budapest district and postcode completion, editable partner data, optional separate company billing address. |
| Overruns and failed tasks | #236–237: audited fee decisions; failed tasks can be rescheduled, reassigned, withdrawn or marked as handled. "Handled" does not count as completed. |
| AI telemetry | #238–239: decision, application, override, retention until start and completion are measured separately; read-only weekly follow-up beside the frozen reports. |
| Swap or additional container | #245: a logged-in customer chooses between a swap on the existing order and a separate new order. |
| Container actually taken | #251, #257: the operator or the assigned driver can change it until the trip starts; ordered size and price stay the same. |
| First AI assignment | #258: verified history for the same partner and exact address can be taken into account, within the limits described in [EVIDENCE.md](EVIDENCE.md#6-update-21-november--15-december-2026). |
| Return-trip comparison | #255: deterministic, read-only, off by default. The state of the production switch was not checked. |
| Relocation | #261: two-address relocation of a placed container with a separate fee and continuous rental. |

### Open checks

- **GPS:** the server fix #214 and the driver app candidate #244 are open and not in production; staging no longer runs the GPS candidate.
  Recovery of the local GPS queue of old, closed shifts is not guaranteed. #209 was merged on 23 November.
- **Physical tests:** Samsung tablet and printed delivery note checks (#251/#257), password autofill in the signed apps,
  and acceptance of the two-address relocation (#261).
- **Customer flows:** the first real swap and the first real additional order (#143).
- **AI:** the business effect of the recommendations, including partner history and return trips, is not shown.

### AI and measurement limits

The model recommends, the server checks permissions and business rules,
and the operator decides on execution. The developer tests and historical benchmarks
of Viber message interpretation are not general accuracy measurements. In the repository evidence examined on 15 December we found no new interpretation measurement after 8 November 2026.
The latest documented 18-case held-out set gave automatic results of 6/18, 5/18 and 5/18 over three runs;
4 cases stable, 2 fluctuating, 12 failed. The cases seen have become development data.

Details: [order capture](docs/order-capture-v1.md),
[Viber address context](docs/viber-order-address-context-v1.md),
[measurement protocol](docs/viber-eval-run-protocol.md),
[two-task exchange](docs/two-task-exchange.md),
[cascade analysis](docs/cascade-impact.md), [cascade monitor](docs/cascade-monitor.md).
The current switch state of the cascade and proactive features must be checked in the target environment.

## Features

| Area | Capabilities implemented in the repository |
| --- | --- |
| **Customer and order** | Public container ordering, price estimate, registration and customer account, tracking own orders, cancellation and lifecycle notifications, "container full" signal, swap request or separate additional container. |
| **Admin and dispatcher** | Order and task management, manual orders, containers, drivers and vehicles, editable partners with separate delivery and billing addresses, internal transport tasks, two-address container relocations, overruns and failed tasks, daily plans and sequence, weekly capacity, dispatch map. |
| **Driver** | Own daily jobs and status reports, mobile and landscape tablet view, shared operational chat, choosing the container actually taken until the trip starts, opening and closing the digital delivery note. |
| **Communication** | Role-protected shared daily chat, replies and private image attachments, administrable write permissions, notification/email flows. |
| **AI decision support** | Limited, read-only AI context and chat; recommendations for reassigning overdue tasks and for assigning **same-day** planned tasks; partner history at first assignment; manual return-trip comparison behind a switch; confirmed execution; decision feedback and 7/30/90-day measurement. |
| **GPS and route** | Native Android GPS with offline buffer and device pairing; the unified driver app also opens the web driver interface. The daily recommendation can take into account the work sequence of the same vehicle, sufficiently fresh GPS data and a configured road route estimate. |
| **Documents and finance** | PDF delivery note closed with customer signature, audited email recovery; payment statuses and mock payment; invoicing data preparation and admin interface. |

**Important limits:** the payment API currently contains a mock path; the existence of the invoicing panel does not prove automatic, live invoice issuing via Számlázz.hu. The GPS companion and route-based AI depend on pilot/environment settings: green CI alone does not prove physical Android reliability or real logistics savings. The Google route estimate in same-day AI recommendations is a snapshot that takes current traffic into account, with departure at request time on every leg. It is not a planned arrival time or a guaranteed travel time; loading/unloading time and traffic at later departures are not modelled. The distance call used for pricing remains traffic-free.

## Operating principles

1. **Human at the decision point:** the model recommends only from properly generated candidates; acceptance, preview, a separate execution confirmation and a logged result are required. Wrong or stale context cannot turn into a silent assignment.
2. **Business integrity:** order, task, container and dispatcher operations run with server-side validation, transactions, audits and a defined lock order.
3. **Permissions and data minimisation:** active OPERATOR / DRIVER / CUSTOMER / MASTER_ADMIN modes, revocable sessions, own driver and customer scope; the AI does not automatically receive raw personal or GPS coordinate data.
4. **Measured, not assumed, state:** we separate features that are in the code, confirmed by tests, tried on staging and proven in production.

Details: [operational recommendations](docs/operational-recommendations.md), [same-day GPS/route-based recommendation](docs/same-day-assignment-recommendation.md), [transaction lock protocol](docs/transaction-lock-protocol.md), [GPS pilot](docs/android-gps-pilot.md).

## Architecture

**Core stack:** Next.js 15.5.20 (App Router), React 18, TypeScript, Prisma 5.22, PostgreSQL 16, Zod, Tailwind CSS. Testing uses Vitest + Playwright; deployment is Docker-based, with Render staging/production services.

**Additional components:** configurable Google Routes/Maps integration; server-side email gateway; R2 for private image attachments; PDF generation with `pdf-lib`; `mobile/gps-companion` Capacitor Android app with native background location and a local SQLite buffer; the unified driver app also opens the web work interface inside it.

| Directory | Role |
| --- | --- |
| `src/app/` | Next.js pages and API routes |
| `src/services/` | Business services, AI, GPS, recommendations, documents |
| `src/lib/` | Shared permission, validation, date and transaction helpers |
| `prisma/` | Schema and versioned database migrations |
| `mobile/gps-companion/` | Android GPS and unified Driver V1 app |
| `tests/`, `e2e/` | Unit, integration and end-to-end tests |
| `docs/` | Technical decisions, pilots, release and operations documentation |

## Operations and current evidence

- Staging and production are **separate environments**. Before a release, a backup of the target system, a migration check and a smoke test of the service's matching commit are required.
- The source gate of the [#110 release](https://github.com/beeaibuild/kontener-app/pull/110) records **3034 Vitest, 173 UI and 5 delivery note E2E** results; this is a **historical** number for that specific release, not a permanent test count.
- For health monitoring the application includes an `/api/health` endpoint, machine-readable server logs and a business audit.
- **CI success must not be confused with production deploy success.** The basic GitHub Actions CI checks unit tests, type checking and the production build; native GPS, delivery note and other targeted tests appear in separate gates.

Related documents: [production bootstrap](docs/production-bootstrap-p39.md), [backup/restore proof](docs/backup-restore-proof-p36.md), [digital delivery note](docs/digital-delivery-note-v1.md), [GPS pilot](docs/android-gps-pilot.md).

## Documentation and history

- [**Evaluation and verification evidence**](EVIDENCE.md) — curated English summary.
- [**Development log**](docs/DEVELOPMENT-LOG.md) — current month (Hungarian); archives: [November](docs/archive/DEVELOPMENT-LOG-2026-11.md), [October](docs/archive/DEVELOPMENT-LOG-2026-10.md), [July–September](docs/archive/DEVELOPMENT-LOG-2026-07-09.md).
- [AI recommendations and execution](docs/operational-recommendations.md) · [AI generation](docs/operational-recommendation-generation.md) · [feedback/telemetry](docs/operational-recommendation-metrics.md).
- [Operations / migration](docs/migration-workflow.md) · [security logging](docs/logging-health-p33.md) · [tablet and GPS](docs/android-gps-pilot.md).

**Among the documents, this README is the product's entry point and the development log is the history of changes; the PR and the target environment's test/deploy evidence are the source of the current state.**
