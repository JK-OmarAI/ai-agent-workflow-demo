# Lead intake and CRM routing

![Three examples for a small company. A $50,000 lead gets one hour, $10,000 gets four hours and $5,000 gets 24 hours.](docs/assets/architecture-diagram.png)

The n8n webhook receives a synthetic enquiry. The workflow normalizes the fields, checks for invalid input and calculates a response deadline. The local Node.js CRM stores a fingerprint in SQLite to detect repeated submissions.

[Routing rules](lib/lead-processor.js) · [Sample leads](sample-input.json) · [Architecture](docs/ARCHITECTURE.md) · [Walkthrough](docs/DEMO-GUIDE.md)

<!-- BW-VA1 -->
## Workflow map

P1 gets one hour, P2 four hours and P3 a day. Only new P1 leads trigger an immediate local alert.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/visual-architecture/workflow-dark.png">
  <img src="docs/visual-architecture/workflow-light.png" alt="Lead Intake &amp; Routing · Intake → Lead checks → Score + upsert → Priority check" width="100%">
</picture>

[Light SVG](docs/visual-architecture/workflow-light.svg) · [Dark SVG](docs/visual-architecture/workflow-dark.svg) · [Source references](docs/visual-architecture/SOURCES.md) · [Editable data](docs/visual-architecture/diagram.json)

<details>
<summary>System architecture</summary>

![Lead Intake & Routing components and boundaries](docs/visual-architecture/architecture.png)

[Open architecture SVG](docs/visual-architecture/architecture.svg)

</details>

<!-- /BW-VA1 -->

## How a lead gets its deadline

The diagram varies the budget for a company with ten employees. The workflow also checks the company size. The first matching rule wins.

| Priority | Condition | Target | Destination |
| --- | --- | --- | --- |
| P1 | Budget of $50,000 or more, or size group `250-500` or `500+` | 1 hour | Enterprise queue and a local alert |
| P2 | Budget of $10,000 or more, or size group `50-250` | 4 hours | Mid-market queue |
| P3 | Other valid leads | 24 hours | Marketing nurture queue |

Transient failures have a bounded retry budget. Inspect the dead-letter queue and the local audit records to diagnose a lead that could not be delivered.

## Recorded test results

![The recorded nine-suite run covers schema, logic, storage, failure recovery and live local n8n delivery.](docs/assets/qa-test-results.png)

The [test log](docs/TEST_EVIDENCE.md) records nine passing suites on November 22, 2026. It separates the mock and simulated checks from the local Docker run. Check the runner output for skipped suites on your own machine.

## Quick start

### Option 1: Run the test harness
```bash
# Clone and enter directory
git clone https://github.com/JK-OmarAI/ai-agent-workflow-demo.git
cd ai-agent-workflow-demo

# Run the suite and check the reported Docker status
node run-all-tests.js
```

### Option 2: Run Full Docker Compose Stack
```bash
docker compose up -d
```
- **n8n Webhook Interface**: `http://localhost:5678`
- **Mock CRM REST API**: `http://localhost:3001`

Detailed testing and payload guides are available in [docs/DEMO-GUIDE.md](docs/DEMO-GUIDE.md).

---

## Security and privacy

- **CRM Integration**: Implemented via a dedicated Mock CRM REST API running on **Node.js 22 LTS (`node:22-alpine`)** with persistent SQLite (`node:sqlite`). Requires `Authorization: Bearer <token>` for all endpoints (except `/api/v1/health`).
- **Webhook Authentication**: Webhook requires `X-Webhook-Secret` header to prevent unauthenticated injection.
- **Alert Dispatch**: Alerts are recorded in the local CRM alert registry and audit log table (`alerts` table) for notification review. No external Slack API delivery is claimed or performed.
- **n8n Task Runner**: Configured with `NODE_FUNCTION_ALLOW_BUILTIN=crypto` to permit secure cryptographic hashing within Code nodes.
- **Data**: All lead records, names, companies, and emails are 100% synthetic test fixtures.

---

## License

MIT License. Free for evaluation, portfolio review, and educational implementation.

## Repository structure

```text
github-workflow-demo/
├── .env.example                     # Environment configuration reference
├── .gitignore                       # Git exclusions (credentials, databases, logs)
├── docker-compose.yml               # Multi-container stack (n8n + Mock CRM)
├── workflow.json                    # Primary n8n Lead Ingestion & Qualification workflow
├── sla-monitor-workflow.json        # Companion n8n SLA Monitoring & Escalation workflow
├── run-all-tests.js                 # Master QA test runner (Unit, Integration, E2E, Security)
├── validate-workflow.js             # n8n structural & connection graph validator
├── lib/
│   └── lead-processor.js            # Pure validation, fingerprinting, and scoring engine
├── mock-crm/
│   ├── package.json                 # Microservice manifest
│   ├── database.js                  # Persistent SQLite engine (node:sqlite)
│   └── server.js                    # REST API server (Leads, Alerts, DLQ, Chaos simulator)
├── tests/
│   ├── fixtures/                    # Synthetic test payloads (Enterprise, Mid-Market, SMB, Invalid, Duplicate)
│   ├── unit/                        # Unit tests (Validation regex, Priority scoring, SLA math)
│   ├── integration/                 # Integration tests (CRM endpoints, Idempotency, Chaos/Retries)
│   ├── e2e/                         # End-to-end tests (Full pipeline & persistence across restarts)
│   └── security/                    # Security audit (Zero secrets & sensitive key scanning)
└── docs/
    ├── ARCHITECTURE.md              # In-depth architectural specifications & sequence diagrams
    ├── CASE-STUDY.md                # Technical case study, problem statement & trade-offs
    └── DEMO-GUIDE.md                # Step-by-step local execution & reproduction instructions
```
