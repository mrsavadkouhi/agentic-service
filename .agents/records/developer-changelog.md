# Developer Changelog

Append the next unused `DEV-NNN` after every development task, including research,
blocked and documentation work. Keep scope, rationale, evidence/checks, outcome,
related decisions/incidents, deployment status and next actions factual and dated.

## DEV-001: 2026-10-28 Shared Agent Guidance

- Request/scope: adapt the reference diagnostic/developer pattern only into
  agentic-service local documentation. Preserve the original 88 root rules,
  operator authority, observation defaults, writer restrictions and commit policy.
- Sources: reference canonical index, developer playbook, diagnostic first 230
  lines, architecture overview and ADR index; target root instructions/README,
  decision register, Step 4/9 and runtime guides, package/test configuration,
  API/worker/workflow, connector factory and PydanticAI observation code.
- Existing state: initial `git status --short` was clean. `.agents/` and `.codex/`
  were empty; no existing `CLAUDE.md` facts or native records required moving.
  Existing plans, operational docs, evidence and application code stay in place.
- Changes/rationale: add shared index, both roles, empty `AGT-0NN` ledger,
  architecture/facts, decision index and documentation-only ADR-0001; prepend root
  routing without altering original instructions, add a short `CLAUDE.md` router
  and README agent section. No tool-specific competing definitions or ignore
  changes are necessary; `.agents/` remains eligible for tracking.
- Checks: `git diff --check` passed. A local `python3 -c` documentation validator
  compared `AGENTS.md` against `git show HEAD:AGENTS.md`: all original 88 lines
  remain a byte-for-byte suffix. It validated 130 local Markdown links/anchors
  across 11 new/changed documents, new-document whitespace/final newlines, and
  `git check-ignore` confirmed all eight canonical `.agents/` files are eligible
  for tracking. No application tests needed for guidance-only changes.
- Outcome: canonical role guidance and mandatory records prepared; existing
  authoritative decision/operational knowledge linked rather than duplicated.
  No incident invented and no live behavior inferred from synthetic evidence.
- Deployment: uncommitted, not pushed, not deployed. No SSH, runtime calls,
  inference/paid probes, application or production mutations performed.
- Related: ADR-0001; no incident ID because this setup was not an investigation.
- Next actions: none for this setup. Current runtime facts, installed permissions
  and native execution authority remain unverified; this documentation request
  authorizes no follow-up runtime checks or activation.

## DEV-002: 2026-11-03 Detailed Service and Integration Architecture

- Request: fully describe agentic subservices and current/intended Mirza,
  Mattermost and ServiceDesk interactions, with diagrams and agent references.
- Scope: add `.agents/architecture/agentic-services.md`; link it from root
  instructions, README, shared index, architecture overview and both role
  playbooks. Companion Mirza guidance links to this canonical service-owned guide.
- Evidence: local Compose, worker/API/connector/agent/workflow implementation,
  root authority, plan, decision register, service ownership, department mapping
  and Step 4-9 guides. Initial agentic working tree was clean; pre-existing Mirza
  documentation edits were preserved. No secrets or private ticket data inspected.
- Outcome: nine Mermaid diagrams explain system context, runtime topology,
  normalized intake, AI observation, group correction, Mirza scopes, approvals,
  target fulfillment and synthetic lifecycle. Tables describe all eight jobs,
  connectors, endpoints, credentials, privacy, reminders, recovery and remaining
  native activation gates. Current reads/previews/simulation are distinct from
  future writes and unverified deployment; no scope/authority decisions changed.
- Checks: 194 local Markdown targets/anchors and code fences checked across 13
  affected documents in both repositories; diagram types/delimiters checked.
  Independent source-accuracy review reported no findings.
  `git diff --check` passes in both repositories. Diagrams reviewed as source;
  no Mermaid renderer installed. Application tests unnecessary for docs-only work.
- Related: existing ADR-0001 and Step 1-9 decisions; no new ADR or incident status
  because this records existing contracts rather than changing system behavior.
- Deployment: local documentation only; no runtime/model calls, SSH, credential
  changes, native effects, commits, pushes or deployment.
- Next actions: maintain guide/diagrams with implementation changes; native
  authority, concurrency, writer, delivery and rollout gates remain open.

## DEV-003: 2026-11-03 Render Detailed Agentic Architecture PNG

- Request/scope: produce a service/subservice PNG and editable Graphviz source
  for the ecosystem architecture task; preserve the existing DEV-002 and guide
  edits. This entry records only this worker's diagram work.
- Changes: added `docs/diagrams/agentic-architecture.dot` and its PNG; linked
  both from the existing service guide with the repository-root rebuild command.
  Navy title, blue runtime, teal logical/external modules and amber synthetic/
  future paths distinguish source implementation from native execution targets.
- Evidence: HEAD `e6cb16d` plus existing working-tree documentation; root/shared
  guidance, developer playbook, architecture/facts/decisions, plan, Compose,
  worker registration and connector factory. No deployed state was inspected.
- Outcome: map includes API, Temporal, two queues/workers, migrations, app and
  Temporal databases on shared PostgreSQL, PydanticAI, policy review, synthetic
  lifecycle and external reads. Mirza-only local inference/default-off gates,
  API-only Mattermost reads, absent native writers and missing authority are
  explicit. No new architecture decision or incident was introduced.
- Checks: Graphviz rendered without warnings; Pillow identified PNG signature,
  verified chunks and confirmed 4301 x 4293 dimensions; rendered image visually
  reviewed. `git diff --check` passed. No application tests needed for image/docs
  only; no runtime, model calls, credentials or native effects accessed.
- Rebuild: `dot -Tpng docs/diagrams/agentic-architecture.dot -o docs/diagrams/agentic-architecture.png`.
  System `dot` was absent; used the parent's isolated `/tmp/kilo/graphviz` binary
  with `LD_LIBRARY_PATH` pointing to its `usr/lib/x86_64-linux-gnu` and `GVBINDIR`
  to that directory's `graphviz` plugins. No system installation was performed.
- Deployment: local uncommitted edits; no commit, push or deployment by this
  worker. Parent owns review and the user-requested commit/push.
- Next actions: parent integrates exact nodes/edges into the ecosystem map;
  keep source and PNG synchronized. Native authority and rollout gates remain.

## DEV-004: 2026-11-24 Map Marketplace Departments to Marketplace-Tool

- Request/scope: operator asked to update the department-to-Tool-team map after
  creating `Marketplace-Tool` (`446ccf73-9c10-4d97-89f3-c49248400412`) in Mirza
  and moving the Marketplace keys there (jam-ai-service DEV-172).
- Changes: `Tech - Marketplace` now targets Marketplace-Tool instead of
  Tech-Tool; added the live `Tech & Product - Marketplace` department
  (`bb291389-d9af-4b3b-bce4-4c1c1aafe415`) with the same target. Policy version
  `reviewed-2026-11-24-1`, 31 approved entries; Markdown summary updated.
- Not changed: the 11 Growth entries still name the deleted Growth-Tool and
  resolve to clarification; `Tapsi Box - Marketplace` is not catalogued. Both
  need an operator decision. Map remains inactive and not production-authorized.
- Checks: `DepartmentMap` loads 31 approved entries and resolves both
  Marketplace departments to the new team; unit suite 563 passed;
  `git diff --check` clean. Local uncommitted edits; no deployment.
- Follow-up 2026-11-24 12:39 UTC: operator mapped `Tapsi Box - Marketplace`
  (`ad6cc8a2-1eb8-4113-9b1d-d798681eb77c`) to TapsiBox-Tool; IDs verified live
  on ha1. Version `reviewed-2026-11-24-2`, 32 approved entries. Operator chose
  to leave the Growth entries and every unmapped department to per-ticket
  clarification; they were not edited.

## DEV-005: 2026-12-01 Recheck Agentic Ecosystem Architecture

- Request/scope: review only agentic-service for the ecosystem documentation
  refresh, emphasizing the Maryam middleware and shared Redis retirement.
  Compare the existing guide and Graphviz diagram with current repository source;
  change only substantive drift and preserve the existing working tree.
- Evidence: repository HEAD `4bd62a4f1a909a758f75ee40b8f21b98c65fc8ef` and
  initially clean working tree; root/shared/developer guidance, architecture
  overview, integration guide, cross-file facts and decisions; Compose,
  `.env.example`, connector factory, `app/connectors/mirza.py` and PydanticAI
  inference construction. Diagram and application/runtime history show no
  post-2026-11-03 behavior change; the later `4bd62a4` commit changes only the
  department map and its records. Companion jam-ai-service ADR-0018 and Maryam
  source confirm middleware ownership, while agentic's current Mirza connector
  still directly uses LiteLLM inventory GET paths and a separate
  OpenAI-compatible inference URL. Agentic has no Redis configuration/path.
- Outcome: no DOT, PNG, architecture-guide, application or Compose change was
  warranted. Maryam must not replace the still-current direct LiteLLM inventory
  and inference edges, and shared Redis retirement does not add an agentic node
  or edge. Existing synthetic-only and future-native-write boundaries remain
  accurate; no new decision or incident was created.
- Checks: `git diff --check` and `docker compose config --quiet` passed before
  this record. Git path history confirmed the diagram unchanged since `30673fe`.
  The previously documented `/tmp/kilo/graphviz` renderer path was initially
  absent and was restored by the coordinator during this task; no PNG
  regeneration was needed because its editable source did not change. The shell
  has no `apply_patch` executable, so the attempted patch was applied through an
  exact-context Python fallback after no file changed. No application tests or
  runtime/model probes were run for research-only docs work.
- Deployment: local uncommitted changelog record only; no commit, push,
  deployment, SSH, credential access or native effect. No pre-existing dirty
  files were present or overwritten.
- Next actions: update the diagram only if agentic's direct inventory/inference
  contracts or runtime topology actually change. Full-ecosystem integration may
  show Maryam and retired shared Redis in their owning Mirza repository without
  attributing those components to agentic-service.
