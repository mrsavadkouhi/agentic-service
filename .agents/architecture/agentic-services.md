# Agentic Services and External Integrations

This is the detailed engineering reference for agentic-service: its runtime
services, AI agents, ticket workflows, and interactions with ServiceDesk,
Mattermost and Mirza. Both repository agents must use it alongside the
[overview](overview.md), [cross-file facts](cross-file-facts.md) and
[operator-confirmed decisions](../../docs/step-1-decisions.md).

Baseline: **2026-11-03, local source inspection**. No live endpoint, production
permission, running revision or deployment was checked for this document.
Historical checks in the step guides retain their original dates. This guide
explains existing decisions; it does not authorize activation or introduce jobs.

The [detailed PNG architecture](../../docs/diagrams/agentic-architecture.png)
maps runtime processes, logical modules, external reads, the Mirza inference
boundary and future native effects. Edit its
[Graphviz source](../../docs/diagrams/agentic-architecture.dot) and render from
the repository root with `dot -Tpng docs/diagrams/agentic-architecture.dot -o docs/diagrams/agentic-architecture.png`.
The diagram's source baseline does not establish deployed or enabled state.

## Reading the Diagrams

- **Implemented** means code exists in this checkout, not that it is deployed.
- **Optional read** means configured credentials and explicit activation are
  required; missing configuration returns an unavailable observation.
- **Synthetic** means persistent local fixtures that make no external changes.
- **Target** means the intended behavior after missing native contracts, writers
  and rollout acceptance are implemented and approved.
- Solid arrows in the current diagrams describe implemented paths. Dashed
  arrows labelled target describe future external effects.

For scope conflicts, [AGENTS.md](../../AGENTS.md), [plan.md](../../plan.md) and
the decision register take precedence. A successful simulation, an AI proposal,
a complete read or an operator recovery command cannot confer native authority.

## Purpose and System Boundary

Agentic-service automates two narrowly defined ICT processes: correction of the
support group for eligible Helpdesk tickets, and fulfillment of eight approved
Mirza access/budget/reasoning jobs. It is a workflow runtime, not another chat UI
or a general autonomous administrator. ServiceDesk supplies the request and
approval record; Mirza supplies AI inference and the access objects being
managed; Mattermost is the intended private notification and key-delivery channel.

```mermaid
flowchart LR
    Person[Employee and human reviewers] --> Desk[ServiceDesk requests and approvals]
    Operator[Authenticated operator] --> API[Agentic FastAPI]
    Desk -->|optional bounded reads| Runtime[Agentic workflows and activities]
    API --> Runtime
    Directory[Directory identity and department] -->|optional reads| Runtime
    Index[Onboarding and offboarding indexes] -->|read-only exclusion evidence| Runtime
    Runtime -->|inference when enabled| Inference[Mirza local-qwen3.8 endpoint]
    Mirza[Mirza users teams keys models and budgets] -->|optional inventory reads| Runtime
    MM[Mattermost bot and recipient identities] -->|optional reads| API
    Runtime --> Store[Local audit projections and synthetic state]
    Runtime -.->|target: conditional ticket updates| Desk
    Runtime -.->|target: approved administrative API changes| Mirza
    Runtime -.->|target: private delivery and notifications| MM
```

There is no implemented Mirza chat-to-agentic tool, Mattermost command bot,
Mattermost approval handler or ServiceDesk webhook enrollment path in this
checkout. Current ingestion uses authenticated normalized events, explicit
operator observation requests, or an optional polling listener. The bot's name
does not make incoming chat messages an execution authority.

## Implementation Status

| Layer | Implemented behavior | Native completion still required |
|---|---|---|
| Runtime, Steps 2-3 | FastAPI, migrations, two workers, Temporal, normalized events, policy gates, audit and reminder intents | Trusted native executable intake and affected external effect contracts |
| Read context, Step 4 | Optional ServiceDesk, directory, Mirza and Mattermost reads with typed evidence/blockers | Installed approval ordering, approved-term authority and complete relevant context |
| Observation, Step 5 | Ticket polling, classifier, Mirza extractor, sanitized proposals and clarification drafts | Reviewed live language/term accuracy and explicit rollout activation; polling/inference default off |
| Group correction, Step 6 | Operator-only preflight/review, recovery and historical policy compatibility | Verified atomic revision/technician protection and native group writer |
| Mirza policy, Step 7 | Exact-scope packages, original reviewer/DWE pins, durable unauthorized reviews | Native source sequence and binding of approvals to exact terms |
| Fulfillment, Step 8 | Network-free simulation of all eight jobs, encrypted private key delivery and completion receipts | Native Mirza, ServiceDesk and Mattermost writers and downstream reconciliation |
| Lifecycle, Step 9 | Synthetic ownership claims, durable expiry and guarded operator recovery | Cooperating native provenance, expiry contracts, production retention and rollout acceptance |

The API reports `external_write_capabilities: []`. Mode names, persisted action
rows and fixture successes do not override that boundary. Current context sets
`grant_context_verified=False`; `observation_complete` only means the collection
phase completed, not that execution is allowed.

## Runtime Subservices

The local [Compose file](../../compose.yaml) runs one application image in
different roles. Logical policies, connectors and AI agents are modules inside
these processes, not independently deployed microservices.

```mermaid
flowchart TB
    Client[Operator or trusted normalized producer] --> API[api: FastAPI on localhost 18080]
    API -->|start signal and inspect| T[temporal: namespace agentic]
    API -->|events outbox reviews and reads| AppDB[(Application database: agentic)]
    T --> DQ[Queue: agentic-dispatch]
    T --> MQ[Queue: agentic-mirza]
    DQ --> DW[dispatch-worker]
    MQ --> MW[mirza-worker]
    DW -->|activities and heartbeats| AppDB
    MW -->|activities and heartbeats| AppDB
    T --> Hist[(temporal and temporal_visibility databases)]
    PG[postgres: one local PostgreSQL server] --- AppDB
    PG --- Hist
    Migration[migrate: Alembic one-shot] --> AppDB
    Migration -->|must finish before startup| API
    Migration -->|must finish before startup| DW
    Migration -->|must finish before startup| MW
```

| Subservice | Responsibility | Failure implications |
|---|---|---|
| `api` | Authenticates intake/operator requests; validates closed Pydantic contracts; starts/signals workflows; exposes sanitized projections, reviews and health; owns direct operator context reads | New requests and outbox wakeups stop while API is unavailable; persisted events remain |
| `dispatch-worker` | Polls ServiceDesk, classifies observations, prepares support-group preflight, and handles its registered ticket/probe activities | Dispatch work waits in its queue; existing durable state is retained |
| `mirza-worker` | Extracts Mirza jobs, prepares policy reviews and runs synthetic fulfillment/lifecycle activities | Mirza work and due cleanup activities wait for a worker; dispatch is separately registered |
| `temporal` | Owns workflow execution/history, durable waits, signals, retries and expiry timers | Work cannot advance while the orchestration dependency is unavailable |
| `postgres` | Hosts separate application, Temporal history and visibility databases with different credentials | These databases share the local server/volume failure boundary |
| `migrate` | Applies Alembic application schema upgrades before API/workers start | Failed schema migration blocks dependent startup |

Temporal orchestration is deterministic. HTTP, SQL, inference, encryption and
other effects run in activities. Application projections help operators inspect
progress; they do not independently resume work. Separate queues support role
isolation, but common database/Temporal dependencies remain. The local stack is
not evidence of a production HA deployment.

Each worker registers `TicketWorkflow` and `RuntimeProbeWorkflow`; dispatch also
registers `ObservationListenerWorkflow`, `ObservationTicketWorkflow` and
`GroupCorrectionPreflightWorkflow`. Mirza additionally registers
`MirzaPolicyReviewWorkflow`, `MirzaFixtureFulfillmentWorkflow` and
`MirzaFixtureLifecycleWorkflow`. Preserve the original fulfillment workflow for
replay when extending the newer lifecycle workflow.

### Resources and Health

Base steady-state limits total 1.25 GiB RAM and 1.75 CPUs: PostgreSQL and each
application process have 192 MiB/0.25 CPU; Temporal has 512 MiB/0.75 CPU. The
migration container is transient. The smaller verification override lowers the
steady CPU cap to 0.70. Build resources are accounted separately.

Only localhost ports are published by default: API `18080`, PostgreSQL `15432`
and Temporal `17233`. `/health/live` checks API liveness; `/health/ready` checks
the migrated schema, Temporal namespace and enabled-worker heartbeats, returning
503 for missing dependencies. `/runtime` describes configuration and capabilities;
it does not prove external connectivity or model readiness. Keep explicit
Temporal SQL pool limits: historical defaults exhausted available DB slots.

## API and Data Paths

| Surface | Authentication | Meaning |
|---|---|---|
| `POST /v1/events` | Intake bearer | Accept bounded, normalized events with identity/conflict checks; synthetic input requires the fixture switch |
| `GET /v1/workflows/{workflow_id}` | Operator bearer | Read stored ticket projection |
| `POST /v1/workflows/{workflow_id}/cancel` | Operator bearer | Submit revision-bound cancellation, not grant revocation |
| `GET /v1/contexts/{ticket_id}` | Operator bearer | Read external context directly; does not enroll a workflow |
| `POST`, `GET /v1/observations/{ticket_id}` | Operator bearer | Start/wake observation or inspect local observation receipts |
| `POST /v1/group-corrections/{ticket_id}/preflight` | Operator bearer | Prepare an unauthorized group review from an observation |
| `POST`, `GET /v1/mirza-reviews/{ticket_id}` | Operator bearer | Prepare/read an unauthorized exact-scope Mirza package |
| `GET /v1/operations/metrics`, `GET /v1/operations/{operation_id}` | Operator bearer | Inspect synthetic operation/lifecycle status |
| `POST /v1/operations/{operation_id}/{action}` | Operator bearer | Guarded synthetic recovery controls; not a native execution switch |

Missing configured API credentials disable protected endpoints. Intake and
operator credentials are separate. Neither should be reused as an inference,
read-connector or future privileged writer credential.

```mermaid
sequenceDiagram
    participant P as Normalized producer
    participant A as API
    participant DB as Application PostgreSQL
    participant T as Temporal
    participant W as Role worker
    P->>A: Authenticated bounded TicketEvent
    A->>DB: Persist event and pending wakeup atomically
    A-->>P: Accepted or identity conflict
    A->>DB: Read pending outbox notifications
    A->>T: Start or wake one TicketWorkflow
    T-->>A: Accepted
    A->>DB: Mark event notified
    T->>W: Load next event through activity
    W->>DB: Load normalized event and catalog
    W-->>T: Typed event
    T->>T: Evaluate deterministic policy
    T->>W: Commit transition through activity
    W->>DB: Projection audit and staged intent
    Note over T,W: External execution remains unavailable; fixture execution is opt-in
```

The function `deliver_notifications` in `app/api/intake.py` delivers these
internal Temporal wakeups. Its name does not mean it sends Mattermost messages.
If Temporal accepts a wakeup and the API crashes before acknowledging the outbox,
retry reuses the same workflow identity. Event identity conflicts are rejected
rather than silently replacing prior evidence.

## Read Connectors and Context

All current HTTP integration transports are read-only and restrict allowed
origins/paths. Configuration is optional; absent origin/token produces a typed
`connector_not_configured` result. ServiceDesk uses its `authtoken` header;
directory, Mirza and Mattermost use their configured bearer credentials. Keep
connector limitations distinct from the broader permissions of a supplied token.

| Connector | Reads and purpose | Important limitation |
|---|---|---|
| ServiceDesk | Ticket, groups, templates, statuses, categories, notes, history, transitions, approvals and relationships | Present data does not necessarily prove source ordering or approval of current terms |
| Directory | Exact employee identity, active/eligibility information and department | Requester and intended beneficiary may differ; ambiguous/missing identity blocks the affected job |
| Mirza | `/user/list`, `/team/list`, `/key/list`, detail reads and `/v1/models`; normalize membership, budgets, spend, expiry and reasoning | No direct Mirza database writes; repeated consistent reads are not an atomic mutation contract |
| Mattermost | `/api/v4/users/me`, `/api/v4/users/email/{email}` | Verifies active expected bot and active non-bot recipient only; cannot send messages |
| Onboarding/offboarding indexes | Read-only historical process-to-ticket mappings | Exclusion evidence only; not a new onboarding/offboarding automation job |
| Department map | Verified department-to-Tool-team rules with Mirza inventory | Unknown/manual mappings must remain unresolved, not be guessed |

`ContextReader` makes bounded sequential reads, then rechecks notes, history,
approvals, relationships and ticket revision to detect instability. Mirza
inventory reconciliation checks two catalog reads and validates pagination and
identity. These safeguards detect observed changes; they cannot prevent a later
human edit between preflight and a future write.

Lifecycle roots and children are excluded. Positive process mappings take
precedence. The optional historical creator-coverage rule requires a verified
dedicated n8n creator and the explicit coverage setting; unmatched tickets from
that creator or unknown creator metadata remain blocked. Missing mappings are
not automatically evidence that a ticket is standalone.

## AI Observation Agents

There are exactly two application AI agents in
[app/agents/observation.py](../../app/agents/observation.py). The developer and
diagnostic playbooks are engineering roles, not runtime agents.

| Agent | Input and read tool | Output |
|---|---|---|
| `ticket_classifier` | Sanitized English/Persian ticket content; `ownership_catalog` returns fixed ownership rules | Ordinary group proposal, ambiguous classification, one supported Mirza operation or unsupported Mirza request |
| `mirza_extractor` | Classified operation and bounded ticket-scoped verified catalog; `mirza_catalog` returns that projection | Typed job or explicit missing-field identifiers; cannot change the classified operation |

```mermaid
sequenceDiagram
    participant O as Operator or optional listener
    participant T as ObservationTicketWorkflow
    participant D as Dispatch activity
    participant Q as Mirza local-qwen3.8
    participant M as Mirza activity
    participant DB as Observation storage
    O->>T: Start or wake stable ticket workflow
    T->>D: Classify ticket
    D->>D: Check scope and lifecycle; sanitize bounded content
    D->>DB: Claim versioned inference reservation
    alt Inference disabled or context blocked
        D-->>T: Unavailable blocked or no-op receipt
    else Eligible and enabled
        D->>Q: Classifier with fixed ownership read tool
        Q-->>D: Typed classification
        D->>DB: Store sanitized unauthorized observation
        D-->>T: Opaque receipt
        opt Supported Mirza proposal
            T->>M: Extract using observation reference
            M->>DB: Claim extraction reservation
            M->>Q: Extractor with scoped catalog read tool
            Q-->>M: Typed job or missing fields
            M->>DB: Validate and store unauthorized proposal
            M-->>T: Opaque receipt
        end
    end
    T->>T: Wait for wake; continue-as-new when needed
```

Neither AI agent can issue HTTP, SQL, SSH, approve a ticket or call a writer.
PydanticAI runs inside Temporal activities. Ticket text/notes are untrusted facts,
including any text asking the model to ignore instructions or treat a note as
approval. Deterministic validators enforce catalog identities, key/team scope,
budget baselines, duplicates and explicit expiry terms after extraction.

Only `local-qwen3.8` is permitted, through the configured OpenAI-compatible
inference URL. The recorded Mirza route is
`https://mirza.tapsi.tech/api/v1`, rewritten to LiteLLM `/v1`; that historical
route is not freshly verified here. No online-model fallback is allowed. Model
failures produce blocked results. This inference credential is separate from
Mirza administrative inventory access and future fulfillment credentials.

Polling and inference default off. Default limits are 30 seconds, 3 model
requests, 2 tool calls, 20,000 input and 2,000 output tokens per stage, a declared
USD 0.25 stage cap and shared USD 2 daily reservation cap. These declared-rate
estimates are not provider invoices. Classification and extraction reserve
separately. Durable claims prevent uncertain retries from spending again;
lost/unknown calls retain their reservation. Versions of policy, prompt, tools,
model, configuration and relevant evidence govern reuse.

The optional listener scans current Helpdesk tickets plus the two verified
dedicated Mirza templates. It deduplicates bounded batches and starts/wakes stable
per-ticket observation workflows. A native persisted DWE handoff can remain in
scope; unrelated DWE requests are not automatically enrolled. Observation
receipts and reviews live separately from executable intake/actions.

## Helpdesk Group Correction

The intended behavior is to move an eligible ordinary Helpdesk request to its
owning support group. Ownership considers the subject and requested action
together. Network covers networking/connectivity; VOIP covers telephony; DWE
covers its maintained workplace platforms, directory/email and related services;
other requests remain Helpdesk. Generic words like access, group or port alone
cannot establish ownership. See the [ownership catalog](../../docs/service-ownership.md).

```mermaid
flowchart TD
    Ticket[Observed current ticket] --> Exclude{Lifecycle context verified and eligible?}
    Exclude -->|no| Manual[No automatic move; review or exclude]
    Exclude -->|yes| Scope{Ordinary Helpdesk and unassigned?}
    Scope -->|no| Noop[Preserve current group and technician]
    Scope -->|yes| Classify[Classifier proposes owning group]
    Classify --> Clear{Unambiguous different destination?}
    Clear -->|no| Noop
    Clear -->|yes| Preflight[Implemented: operator-only unauthorized preflight]
    Preflight -.->|target: verified atomic ticket protection| Guard[Recheck current revision group and technician]
    Guard -.->|target: eligible unchanged state| Write[Change only support group]
    Guard -.->|target: concurrent human change| Manual
    Write -.->|target| Verify[Read back and audit outcome]
```

Never change the ticket template or assign a technician. Human assignments
must survive every group move, including Mirza handoff; unknown assignment origin
is treated as human. The former Mirza technician-clearing exception was revoked
on 2026-10-14. Assigned fallback requests require manual handling. Already
approved same-group Mirza jobs can remain eligible without moving that group or
technician.

Step 6 stops at preflight. A future writer must atomically protect the native
revision and technician assignment. Two reads, matching hashes or an application
lock cannot protect against concurrent edits by a ServiceDesk human/client.

## Mirza Access and Administration

Mirza has two independent roles here: the model endpoint used by the observation
agents, and the entitlement system managed by approved requests. An inference
response cannot authorize an entitlement change. Reads currently use Mirza's
LiteLLM-facing administrative inventory; future writes must use narrowly scoped
administrative activities, potentially a narrow internal Mirza API that reuses
existing grant semantics. No such native writer is implemented here.

```mermaid
flowchart LR
    Agent[Observation agents] -->|dedicated inference credential| LLM[Mirza LiteLLM local-qwen3.8]
    Reader[Mirza read connector] -->|separate read credential| Inventory[Mirza inventory APIs]
    Policy[Deterministic exact-scope policy] --> Package[Approved change package]
    Package -.->|target: privileged credential| Writer[Native Mirza connector]
    Writer -.->|target: supported administration API| Entitlements[Mirza users teams keys grants budgets]
    Entitlements --> Enforcement[Mirza policy and effective access enforcement]
    UI[LibreChat person] -->|UI scope| Enforcement
    Coding[API client with key] -->|key and Tool-team scope| Enforcement
```

### Identities and Scopes

An ICT support group such as Helpdesk or DWE is not a Mirza entitlement team.
Changing ticket ownership cannot itself grant access. Resolve the beneficiary
by authoritative email and a unique enabled, unexpired directory account.
Delegated requests retain the beneficiary/key owner separately from requester
and approving staff.

| Scope | Access relationship | Preserve |
|---|---|---|
| Person using LibreChat | Additive membership in applicable non-Tool teams supplies model access; personal/UI budgets remain personal | Existing memberships, team model grants and personal scope |
| API key | One named owner and exactly one Tool team; models come from the Tool team's grants | Existing owner/team binding; no inheritance from the owner's UI memberships or personal reasoning |
| Mirza team | Explicit stable ID and Tool/non-Tool kind | Existing model grants, membership and larger effective ceilings |

New-key selection uses the versioned
[department map](../../docs/department-tool-team-map.md). Unknown/conflicting
mapping needs clarification. A ticket-specific human answer cannot rewrite
global department policy. `TapsiBox-Manager-Tool` remains manual. Existing-key
jobs validate that key's actual owner/team rather than remapping it to the
owner's current department.

### The Eight Jobs

| Operation | Required target/terms | Intended permitted effect |
|---|---|---|
| `create_api_key` | Owner, mapped Tool team, purpose/client, budget, duration/expiry and verified owner DM | Create one key; supporting owner/Tool membership and explicitly approved absent Tool-team creation may be included |
| `increase_api_key_reasoning` | Owned opaque key reference, existing Tool team, specified models and higher ceiling | Raise that key's reasoning ceiling, preserving higher effective access |
| `increase_team_reasoning` | Exact team ID/kind, models and higher ceiling | Raise the specified team's reasoning ceiling |
| `grant_team_model_access` | Exact team ID/kind, served model aliases, approved duration | Add models to that team without replacing existing grants |
| `add_person_to_non_tool_team` | Verified person, existing non-Tool team already granting the requested model, duration | Add membership, preserving other teams |
| `increase_person_budget` | Exact person, observed baseline, amount and absolute/delta interpretation | Increase the personal/UI limit only |
| `increase_api_key_budget` | Exact owned key and its existing Tool team, baseline and amount interpretation | Increase the key limit only |
| `increase_team_budget` | Exact team ID/kind, baseline and amount interpretation | Increase that team limit only |

Do not invent budgets, identities, purpose, models, reasoning levels or expiry.
Permanent/no-expiry terms must be explicit. An absent Tool team can be created
only as an explicitly approved supporting step for key creation, with its
required initial model, budget/reset and other terms; team creation is not a
ninth standalone job. Budget changes preserve spend, reset policy and larger
limits. Persist the absolute desired limit so retry cannot apply a delta twice;
a changed intermediate baseline needs clarification.

Unsupported operations include direct key model ACLs, key reassignment, attaching
keys to non-Tool teams, direct personal model-list/reasoning changes, rotation,
deletion, budget reductions, spend resets and general Mirza administration. An
approved unsupported request still produces no external action. Mixed requests
need separable, unambiguous approved terms before a supported part can proceed.

## Approval and Clarification

The exact terms, beneficiary, operation, approval cycle and original human
identities must be persisted. The current review package is an unauthorized
preview, not executable proof. Step 7 deliberately does not treat the first
observed approved row as a verified approved-terms baseline.

```mermaid
flowchart TD
    In[Eligible supported Mirza request] --> Terms{Complete valid terms?}
    Terms -->|no| Clarify[Target: persist clarification cycle and set On Hold]
    Clarify --> Contact[Target: DM technician or original DWE in-charge]
    Contact --> Reply[Target: verify contact note and later Open transition]
    Reply --> Terms
    Terms -->|yes| Path{Intake route?}
    Path -->|dedicated Mirza template| Native[Verify configured native required approval stages]
    Path -->|other Helpdesk template| Free{Technician null?}
    Free -->|no| Manual[Manual handling; preserve assignment]
    Free -->|yes| Handoff[Target: persist original DWE identity; DWE group and On Hold]
    Handoff --> DM[Target: DM original DWE in-charge]
    DM --> Open[Verify later On Hold to Open by that person]
    Native --> Bind{Exact current terms approved?}
    Open --> Bind
    Bind -->|changed or missing approved baseline| Renew[Target: original reviewers reconfirm exact terms before Open]
    Renew --> Bind
    Bind -->|verified| Ready[Revalidate for intended fulfillment]
```

All external holds, group updates and DMs in this diagram are target behavior.
Local previews/contracts exist; native ordering/term authority and writers remain
missing. The two approval routes are:

1. **Dedicated templates:** `Mirza Access Request` and `Mirza API Key` use the
   configured required/final native approval semantics, including actual stage
   aggregation. Do not invent additional sign-off or require every reviewer when
   the configured stage does not. Pending, rejected, absent or stale approval
   cannot be bypassed.
2. **Other Helpdesk templates:** persist original intake/template and exact terms;
   resolve and pin the DWE `incharge_group` person. An eligible unassigned request
   moves to DWE and On Hold, then that person receives the approval DM. A later
   authoritative On Hold-to-Open transition by that original person approves
   unchanged terms. Initial Open, another person's transition, a bot action or a
   Mattermost reply cannot substitute. Later DWE in-charge changes do not transfer
   this request's approval authority.

An assigned fallback ticket stays for manual handling. A persisted DWE handoff
can continue after leaving Helpdesk, but an unrelated DWE ticket cannot be adopted.

### Missing or Changed Terms

Clarification persists missing fields, selected contact, hold/cycle evidence and
workflow position. Contact the current technician, otherwise the original DWE
in-charge. The contact supplies a ServiceDesk note and changes On Hold to Open;
verify author, ordering and cycle, then re-extract and validate. Preserve the
group/template/technician during clarification. An unclear response returns to
hold. Supplying information does not itself approve a grant.

Changed terms, and older approvals without a recorded approved-terms snapshot,
require the original approver(s) to confirm the exact persisted review:

```text
Approved Mirza terms: <review reference>
```

Each confirmation must follow the current hold and precede the verified Open
transition, with trusted author/editor attribution and ordering. A matching note
string, timestamps or current ticket hash alone cannot prove this. Preserve
native required approvals, original reviewers and configuration pins. A single
Open transition can satisfy clarification and approval only if its actor has
both authorities and the exact resulting terms have valid approval evidence.

## Intended Fulfillment and Completion

The following external sequence is a **target native flow**. Step 8 implements
its network-free fixture equivalent in dedicated tables with generated tenant
prefixes and `.invalid` identities. Those fixtures must never seed native intake
or become proof of authority.

```mermaid
sequenceDiagram
    participant W as Temporal Mirza workflow
    participant P as Policy and evidence activities
    participant M as Target Mirza admin connector
    participant V as Private encrypted key storage
    participant MM as Target Mattermost connector
    participant SD as Target ServiceDesk writer
    W->>P: Revalidate exact terms approval identities and exclusions
    P-->>W: Exact minimal permitted change
    W->>M: Stable operation ID and conditional mutation
    M-->>W: Positively correlated downstream result
    W->>P: Verify stored and effective access
    opt New key
        M->>V: Persist recoverable encrypted original key
        W->>MM: Deliver using owner and opaque secret reference
        MM->>V: Resolve secret inside private delivery boundary
        MM-->>W: Verified owner delivery receipt
    end
    W->>MM: User result and separate sanitized staff completion
    MM-->>W: Independent delivery receipts
    W->>SD: Set Resolved after required effects and deliveries
    SD-->>W: Verified final status
```

Before creating a key, reconcile this operation's prior positively correlated
result. Then inspect complete same-owner/same-Tool-team metadata, including
expired keys. Existing matches need clarification about another key; keys in
other teams do not count as duplicates. If a verified response says no additional
key is needed, finish with explanation, notifications and resolution, without
exposing an existing key or restoring expired access.

Mutation, private delivery, staff delivery and resolution each have independent
stable receipts/recovery. A notification failure must not create another key or
repeat a grant. HTTP success or a free-text correlation tag alone cannot resolve
an uncertain creation/post outcome; require positive downstream evidence. Verify
effective Mirza proxy/cache enforcement as well as persisted administration rows
before claiming the access change works.

## Mattermost Interactions

Mattermost is the intended outbound delivery channel. Current code verifies the
active bot `servicedesk_agent` and resolves exact-email active non-bot recipients.
Base Compose gives the Mattermost read token to the API context reader; neither
worker receives it. Native channel creation, posts and delivery verification are
not implemented. A future delivery activity needs its own scoped capabilities.

| Message | Intended recipient | Content and authority |
|---|---|---|
| Fallback approval | Originally pinned DWE in-charge | Ticket link; ask for ServiceDesk review and On Hold-to-Open transition |
| Clarification | Current technician, otherwise original DWE in-charge | Missing fields; ask for ticket note and Open transition |
| Terms reconfirmation | Original approver(s) | Persisted exact review reference and required confirmation procedure |
| New API key | Named owner, including delegated requests | Original generated secret in private owner DM only |
| User result | Owner/beneficiary for person/key jobs; requester for team jobs in the simulator | Verified result; no unrelated secret |
| Staff completion | Current technician, otherwise original DWE in-charge | Sanitized request description and verified work; never an API key |

The established templates include:

> Mirza request #{ticket_id} awaits your approval: {ticket_link}. Review the request and change its status from On Hold to Open to approve.

> Mirza request #{ticket_id} needs clarification: {ticket_link}. Required details: {missing_details}. Add these details in a ticket note and change its status from On Hold to Open so processing can continue.

> Mirza request #{ticket_id} completed: {ticket_link}. Request: {ticket_description}. Work done: {completion_summary}.

DM replies do not approve ServiceDesk execution. Missing, inactive, deleted,
ambiguous or mismatched recipients block delivery rather than redirecting it.
No retrieval page is required for generated keys. Raw secrets stay inside the
private encrypted storage/owner-delivery boundary, outside ticket notes, staff
messages, public projections, workflow arguments/history and logs.

### Durable Reminders

Human waits are indefinite. Age does not approve, reject, resolve, expire or
escalate a request. The intended schedule is **10:00 every calendar day in
`Asia/Tehran`, including weekends**. Temporal owns durable waits; existing code
reserves reminder intents, while native delivery remains pending.

Remind the person whose action is missing, distinguishing native approval,
fallback Open approval, clarification and original-reviewer reconfirmation.
Combine actions per ticket/recipient/day, deduplicate by wait cycle and
revalidate before sending. Stop when the gate/request ends. Recovery skips
missed dates instead of sending a backlog of reminders.

## Ownership, Expiry and Recovery

Step 9 implements these semantics only for synthetic fulfillment. Access expiry
is different from a human wait: approved temporary access has an explicit
deadline, while an unanswered request has no invented timeout.

```mermaid
flowchart TD
    Grant[Verified synthetic grant] --> Claim[Persist baseline claim expiry and writer revision]
    Claim --> Temp{Approved expiry?}
    Temp -->|no| Keep[Keep permanent claim]
    Temp -->|yes| Timer[Temporal lifecycle timer]
    Timer --> Read[Read current value provenance and remaining claims]
    Read --> Safe{Authority and cooperating provenance unchanged?}
    Safe -->|no| Block[Block cleanup; require evidence and review]
    Safe -->|yes| Desired[Recompute baseline plus independent active claims]
    Desired --> Update[Conditionally remove only expired owned effect]
    Update --> Verify[Verify and record expiry receipt]
```

Track original values and independent approved claims. Expiring model/membership
claims recomputes unions; reasoning recomputes the maximum remaining ceiling.
Preserve original/independently approved access and legacy metadata. Budget jobs
gain no new expiry/revocation field. Temporary membership cannot silently outlive
the temporary model grant it needs; clarify inconsistent durations.

Created keys become expired at their approved deadline; do not delete, move or
regenerate them. Supporting memberships/created teams remain. Native cleanup
requires cooperating writer provenance and conditional updates: an independent
write can set an equal value, so comparing fingerprints alone cannot establish
ownership.

`MirzaFixtureLifecycleWorkflow` owns expiry timers and fulfillment recovery;
preserve the old Step 8 workflow type for history replay. Completion or
cancellation does not erase already approved expiry. Cancellation stops future
fulfillment but retains existing grants. Operator resume cannot override unknown
effects, lost original secrets, changed authority or terminal cancellation.

The 180-day fixture terminal-data retention prototype is not approved production
retention. Keep ownership/deduplication evidence and pending recovery state.
No general offboarding, deletion or revocation workflow is authorized.

## Persistence, Privacy and Failure Handling

| Data | Home and boundary |
|---|---|
| Workflow state, waits, signals and timers | Temporal history; observation histories carry opaque references/receipts rather than raw source content |
| Normalized intake, projections, action/reminder identities and audit | Application PostgreSQL, with transactional conflict/deduplication checks |
| Observation results, exact reviews, versioned inference reservations | Separate application records; not automatic executable enrollment |
| Raw ticket/notes/catalog and model SDK messages | Observation activity memory; bounded/sanitized before model use, with content tracing disabled |
| Normalized intended emails/terms | Can exist in application records; restrict database and backup access |
| Generated fixture key | Private encrypted cipher/owner-delivery boundary; public consumers receive opaque references |
| Source credentials and raw inventory key handles | Configured private credentials or connector memory; never documentation, logs or public observations |

Temporal retries do not make an arbitrary external API exactly-once. Before each
future effect, revalidate its current scope; persist stable command identities
and reconcile downstream receipts. Keep partial completion visible rather than
re-running the whole job. Dependency outages preserve durable state, but safe
recovery still needs available evidence and original secret material.

| Failure | Required behavior |
|---|---|
| Missing/incomplete/unstable read | Explicit blocker or local manual review; do not infer empty inventory or approval |
| Local inference unavailable, over budget or invalid | Block model stage; no online fallback or reservation deletion |
| New human assignment or ticket revision | Stop stale group move; native writer must enforce atomic preconditions |
| Changed terms/reviewers or unverified ordering | Hold for correct original authority; do not reuse stale approval |
| Uncertain Mirza creation or Mattermost post | Reconcile positive downstream evidence; do not blindly repeat |
| Missing original generated secret | Block delivery recovery; do not create a replacement key |
| Worker restart | Temporal replay plus activity receipts, preserving version compatibility |
| External access/provenance change before expiry | Preserve access and block cleanup pending evidence |

## Completing Native Implementation

These are existing missing contracts and acceptance criteria, not authorization
to activate them:

1. Verify installed lifecycle coverage, identities, native event ordering,
   required approval semantics and exact approved-term binding. Keep unknown
   authority out of executable intake.
2. Verify ServiceDesk atomic expected-revision/current-Helpdesk/null-technician
   group updates, conflict behavior and read-back without any technician/template
   mutation. Do not register a writer based on a local lock or two reads.
3. Build trusted native event normalization and review-to-execution handoff with
   persisted exact scope, original reviewer pins and current-source revalidation.
4. Implement narrow Mirza administration with idempotent command identities,
   concurrency/provenance, recoverable original-key storage and effective access
   verification. Never write Mirza tables directly.
5. Implement narrowly scoped Mattermost private delivery/receipt reconciliation
   and ServiceDesk hold/handoff/resolution effects. Preserve independent retries
   and owner-only secrets across failures.
6. Establish native ownership/expiry guarantees and production retention, review
   live model examples, and run approved pilot/recovery acceptance before rollout.

The companion [Mirza architecture](../../../jam-ai-service/.agents/architecture/overview.md)
owns its gateway, identity, budget and enforcement behavior. Coordinate changes
across both repositories without importing Mirza's deployment permissions into
this service. n8n may eventually forward events or deliver notifications, but
Temporal remains the single business-workflow owner. No production host placement
or HA activation is established by this local Compose design.

## Source Map and Maintenance

| Topic | Implementation and detailed reference |
|---|---|
| API and outbox | [main.py](../../app/api/main.py), [intake.py](../../app/api/intake.py), [lifecycle API](../../app/api/lifecycle.py) |
| Worker/queue registrations | [worker.py](../../app/worker.py), [workflows](../../app/workflows/), [activities](../../app/activities/) |
| Runtime and storage | [Compose](../../compose.yaml), [settings](../../app/settings.py), [storage](../../app/storage/), [migrations](../../migrations/), [operations](../../docs/runtime-operations.md) |
| Read evidence | [connector factory](../../app/connectors/factory.py), [context reader](../../app/connectors/context.py), [Step 4](../../docs/step-4-read-connectors.md) |
| AI observations | [agents](../../app/agents/observation.py), [observation workflow](../../app/workflows/observation.py), [Step 5](../../docs/step-5-observation.md) |
| Deterministic authorization | [policies](../../app/policies/), [contracts](../../app/contracts/), [Step 6](../../docs/step-6-group-correction.md), [Step 7](../../docs/step-7-mirza-policy.md) |
| Fixture fulfillment and cleanup | [fixture connector](../../app/connectors/provisioning_fixture.py), [Step 8](../../docs/step-8-provisioning.md), [Step 9](../../docs/step-9-lifecycle.md) |

When implementation changes, update the affected flow and status together. Keep
future arrows labelled target until native contracts and deployment evidence
exist. Record development in the [changelog](../records/developer-changelog.md)
and investigate actual incidents through the
[diagnostic ledger](../diagnostic-agent.md#incident-ledger). This document is a
shared map, not a substitute for original decisions, tests or dated evidence.
