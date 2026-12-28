# Lead Intake & Routing · implementation map

P1 gets one hour, P2 four hours and P3 a day. Only new P1 leads trigger an immediate local alert.

Based on `c852b18bf4bc03dac50423f4d8ce12bcbe840ea3`. These diagrams summarize selected source paths. They do not certify a deployed environment.

| Diagram | PNG | Editable SVG |
| --- | --- | --- |
| Workflow Light | [Open](workflow-light.png) | [Edit](workflow-light.svg) |
| Workflow Dark | [Open](workflow-dark.png) | [Edit](workflow-dark.svg) |
| Architecture | [Open](architecture.png) | [Edit](architecture.svg) |
| Linkedin | [Open](linkedin.png) | [Edit](linkedin.svg) |

[Shared diagram data](diagram.json) defines the labels, order, branches and source keys for both themes. The SVGs retain text. The PNGs preserve the intended typography.

## Reading the arrows

The rows below pair each transition with its implementation references. Numbers refer to the source table. Dashed connectors show conditional paths or related outcomes.

| View | From | To | Condition or operation | Sources |
| --- | --- | --- | --- | --- |
| Workflow | Intake | Lead checks | Validate fields | 1 |
| Workflow | Lead checks | Score + upsert | Budget and size | 1, 2 |
| Workflow | Score + upsert | Priority check | New P1 logs alert | 1, 2, 3 |
| Branch | Intake | Reject request | Unauthorized · HTTP 401 | 1 |
| Branch | Lead checks | Quarantine | Bad fields · Queue then 422 | 1, 2 |
| Branch | Score + upsert | Reuse lead | Duplicate · HTTP 200 | 1, 2 |
| Branch | Priority check | Standard reply | Other new leads · P2 or P3 | 1, 2, 3 |
| Lead intake | n8n workflow | Mock CRM API | Look up request key | 1, 2, 3 |
| Lead intake | Mock CRM API | SQLite | Lead and audit data | 1, 2, 3 |
| Independent SLA check | Hourly or manual | Query mock CRM | Find overdue leads | 2, 3, 4 |
| Independent SLA check | Query mock CRM | Internal alerts | One per breach key | 2, 3, 4 |
| Overview | Screen incoming leads | Set a response target | Use company size and budget. | 1, 2, 3 |
| Overview | Set a response target | Flag priority leads | New P1 records trigger a local alert. | 1, 2, 3 |

## Source references

| Key | Responsibility | Files at the reviewed revision |
| --- | --- | --- |
| 1 | Intake and branches | [workflow.json L1–536](../../workflow.json#L1-L536) |
| 2 | Mock API | [mock-crm/server.js L181–281](../../mock-crm/server.js#L181-L281) |
| 3 | Local storage | [mock-crm/database.js L90–138](../../mock-crm/database.js#L90-L138) · [mock-crm/database.js L169–238](../../mock-crm/database.js#L169-L238) |
| 4 | SLA monitor | [sla-monitor-workflow.json L1–190](../../sla-monitor-workflow.json#L1-L190) |

## Boundaries

- **Lead intake** — Only new P1 records enter the executive alert branch. Invalid leads have a separate queue.
- **Independent SLA check** — No overdue leads ends the run. The database checks for an existing breach alert per lead.
