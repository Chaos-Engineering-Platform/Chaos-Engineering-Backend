# SOM-531 — Experiment and Execution Data Model

**Project:** Sofyengine — P10 Knowledge and Storage Layer  
**Milestone:** M1 — Database Architecture & Design  
**Status:** Design deliverable for review  
**Architecture:** Existing Sofyengine seven-schema database, with the experiment and execution model integrated into the `experiments` schema and linked to graph, platform and telemetry data.

## 1. Purpose and ownership boundary

This design defines how P10 durably stores experiment identity, immutable experiment revisions, approval decisions, execution runs and execution events. It follows the platform responsibility model:

- **P03** creates experiment definitions.
- **P04** prioritises experiment candidates.
- **P12** owns policy, safety approval and authorisation decisions.
- **P05** validates readiness and orchestrates execution, termination and cleanup coordination.
- **P09** provides fault-injection and cleanup mechanisms.
- **P06** collects baseline, impact and recovery observations.
- **P07** interprets execution and monitoring evidence and produces the resilience assessment.
- **P10** validates, persists, versions and retrieves records and evidence.
- **P11** presents the workflow, timeline and results to users.

P10 is not the synchronous message broker and does not author experiments, grant safety permission, orchestrate execution, implement fault primitives or interpret resilience outcomes. Direct engine-to-engine handoffs remain appropriate; P10 retains durable records of those handoffs.

## 2. Entity model

| Entity | Purpose | Key relationships |
|---|---|---|
| `experiments.experiments` | Stable logical experiment identity, project ownership and lifecycle | One experiment has many revisions |
| `experiments.experiment_revisions` | Immutable, hashed experiment definition bound to an environment and graph revision | Belongs to one experiment; may reference a parent revision; has targets, approvals and runs |
| `experiments.experiment_targets` | Target nodes and target-specific configuration frozen against a graph revision | Belongs to one revision; references canonical graph nodes |
| `experiments.approvals` | Append-only approval decisions for a specific revision and approval request | Multiple decisions can refer to one revision; a run references the approval record used |
| `experiments.runs` | One execution attempt of an immutable revision | Belongs to one revision and environment; references an approval; has many events |
| `experiments.run_events` | Append-only execution timeline | Belongs to one run; ordered by a unique per-run sequence number |
| `telemetry.observation_windows` | Time ranges for baseline, impact and recovery observations | Belongs to a run; one row per run and window type in the current model |
| `telemetry.evidence_references` | Pointers to stored or externally hosted telemetry evidence | Correlates evidence with a run, environment and optionally a graph revision and node |

The experiment and execution tables are part of the existing Sofyengine architecture. SOM-531 extends this model; it does not introduce a second set of experiment tables.

## 3. Experiment identity and lifecycle

`experiments.experiments.id` is the stable logical identity. `project_id` scopes it to a project. `owner_id` identifies the accountable owner and `created_by` records who created the record. `lifecycle_status` is the experiment's administrative lifecycle, not an execution state. Suggested values are `DRAFT`, `ACTIVE`, `PAUSED` and `ARCHIVED`. `archived_at` records archival time. Archiving must not delete revisions, approvals, runs or evidence.

The composite unique key `(id, project_id)` supports project-consistent references where required. The project and user foreign keys connect experiment ownership to the platform schema.

## 4. Immutable revision model

`experiments.experiment_revisions` stores the complete experiment definition in `definition` (`jsonb`) and a deterministic `definition_hash`. Each revision has a revision number unique within its experiment, a project, an environment and a `graph_revision_id`. `parent_revision_id` records lineage when a revision is derived from an earlier revision.

Once inserted, the revision definition, hash, environment binding, graph revision binding and associated target set must not be edited in place. A change creates a new revision with a new revision number and hash. Enforce immutability through database permissions and/or triggers in the PostgreSQL implementation; DBML alone cannot enforce update prevention.

Each revision is bound to one environment and one graph revision. `experiment_targets` records the selected canonical graph node, target role and optional target configuration. Its composite foreign key ensures that the target's `graph_revision_id` and `environment_id` match the parent revision. This prevents later graph updates from silently changing the meaning of an approved experiment.

A run must execute the exact revision it references; it must not resolve a “latest revision” at execution time. The approval's `approved_definition_hash` must match the revision's `definition_hash`. Validate this before a run is authorised and created.

## 5. Approval history and authorisation

`experiments.approvals` stores append-only decisions. Multiple approvers and decisions can be retained for one revision, grouped by `approval_request_id`. The record includes `approved_by`, optional `approver_role`, `decision`, `reason`, `approved_definition_hash`, `policy_version`, `decided_at` and `created_at`.

Suggested decision values include `PENDING`, `APPROVED`, `REJECTED`, `REVOKED` and `EXPIRED`. These are domain-level suggested values; the exact vocabulary and policy semantics must be agreed with P12.

P12 remains the authority for policy and authorisation. P10 stores the decision and validates referential and hash consistency; it does not calculate whether an experiment is safe. A run references the specific approval record used to authorise that run, rather than merely checking that some approval exists for the revision.

**Run-creation rule:** only an approval with an allowed decision, a matching immutable definition hash and valid policy status may authorise execution. The composite foreign key `(approval_id, experiment_revision_id)` ensures that the referenced approval belongs to the same revision. A foreign key cannot enforce that `decision = 'APPROVED'`, that an approval has not expired or been revoked, or that the policy permits the current execution. Enforce those conditions through P12's authorisation contract and a transactional validation at run creation. Revalidate any runtime revocation/stop instruction according to P12's contract.

## 6. Execution runs and concurrency

Each row in `experiments.runs` represents one execution attempt. Multiple rows may reference the same experiment revision, including overlapping runs. This supports independent executions and comparisons without mutating the revision. P05 owns the run state machine; P10 stores the current run record and append-only event history.

The run records:

- The exact `experiment_revision_id`, `approval_id` and `environment_id`.
- `requested_by`, the requesting platform user.
- `correlation_id` for cross-engine and telemetry correlation.
- Optional `idempotency_key` to protect run creation from duplicate client retries.
- Optional `execution_engine_run_id` for the external P05 execution identifier.
- `status`, `recovery_status`, start/end/deadline timestamps, termination reason and error details.
- Baseline, fault and recovery timing fields.

Suggested execution states are `RECEIVED`, `PREREQUISITES_CHECKED`, `SAFETY_APPROVED`, `READY`, `RUNNING`, `COMPLETED`, `FAILED`, `ABORTED`, `TIMED_OUT` and `UNKNOWN`. The platform presentation shows the progression from received through prerequisite checks and safety approval to ready, running and completed/failed/aborted. `UNKNOWN` is recommended for reconciliation cases where the controller cannot establish the actual action state; it is not presented as a named state in the source workflow.

Suggested recovery states are `NOT_STARTED`, `IN_PROGRESS`, `CLEANUP_REQUESTED`, `CLEANUP_REPORTED`, `VERIFIED`, `FAILED` and `UNKNOWN`. Keep a cleanup response separate from verified recovery: a P09 cleanup acknowledgement is not proof that the target system has recovered. P07 owns the final resilience interpretation.

The `correlation_id` connects P05/P06/P07 records and telemetry traces/logs. `idempotency_key` should be unique when supplied; PostgreSQL's treatment of multiple `NULL` values in a unique index permits runs without an idempotency key. `execution_engine_run_id` stores an external identifier where it differs from the P10 UUID.

## 7. Run events and ordering

`experiments.run_events` is append-only. Events can represent state transitions, prerequisite results, authorisation references, P09 fault request/acceptance/cleanup responses, P06 monitoring-window notifications, retries, errors, aborts and reconciliation outcomes.

`sequence_number` provides deterministic per-run ordering and the unique index `(run_id, sequence_number)` prevents duplicate sequence positions. `event_time` is the originating event time; `created_at` is the P10 persistence time. `source_engine` identifies the originating engine, and `correlation_id` connects the event to related engine and telemetry records. `payload` contains the event-specific JSON data; event payload schemas and schema-versioning remain an interface contract to define.

Do not overwrite earlier events to reflect a later understanding. Append a reconciliation event when a previously uncertain action is resolved. This supports the platform requirement to preserve uncertainty when P05 loses contact after a fault is accepted.

## 8. Environment, graph and telemetry consistency

A revision, its targets and its run must remain in the same environment scope. The revision's `graph_revision_id` must match the graph revision recorded on its targets. A run must reference an approval for the same revision. The DBML expresses these rules with composite foreign keys:

- Target `(experiment_revision_id, graph_revision_id, environment_id)` → revision `(id, graph_revision_id, environment_id)`.
- Run `(approval_id, experiment_revision_id)` → approval `(id, experiment_revision_id)`.
- Run `(experiment_revision_id, environment_id)` → revision `(id, environment_id)`.

The current `telemetry.observation_windows` model stores `run_id`, `window_type`, `start_time`, `end_time` and `created_at`, with uniqueness on `(run_id, window_type)`. It represents baseline, impact and recovery windows. The current table does not contain a dedicated completeness or gap-status column. Until that is added through an agreed schema change, P06's completeness/gap details must be retained in the relevant event or telemetry evidence metadata and made explicit to P07.

`telemetry.evidence_references` links evidence to a run and environment, with optional graph revision and node references. It can store an external reference, evidence type, storage backend, trace/span identifiers and observation/time-range metadata. Evidence references are pointers; they do not imply that the underlying telemetry payload is stored directly in this table.

Incomplete telemetry must remain explicitly incomplete. Missing data is not evidence of normal system behaviour.

## 9. Failure handling and durability

If P10 is unavailable, in-flight execution evidence must not be silently lost. The architecture presentation leaves the buffering/retry mechanism open. The implementation must choose and document a durable retry/outbox or local-buffer strategy, with idempotent ingestion and replay. Preserve source engine, original event time, run ID, graph revision and correlation ID during replay.

If P05 loses control after P09 accepts a fault, retain an uncertain state until independently reconciled. Never infer that the fault was removed. If P06 has a telemetry gap, persist the gap and mark the affected observation window incomplete through the agreed event/metadata representation. Preserve conflicting observations with provenance rather than silently overwriting one source.

## 10. Lifecycle example

1. P02 supplies a validated failure hypothesis. P03 creates a bounded experiment definition and P04 prioritises it.
2. P10 stores the logical experiment and immutable revision, including the target set, environment and graph revision.
3. P12 evaluates policy and records one or more approval decisions. P10 stores each decision with the approved definition hash and policy version.
4. P05 requests or creates a run referencing the exact revision and the approval record used. Run creation validates revision/approval consistency and the current P12 authorisation result.
5. P05 checks prerequisites, coordinates P09 fault actions and P06 monitoring windows, and manages execution. P10 stores run state and ordered events.
6. P09 reports fault action and cleanup status. P06 records baseline, impact and recovery windows and reports telemetry gaps. P10 persists the events, observations and evidence references.
7. P07 interprets execution and monitoring evidence, distinguishing fault-injection failure, application response, resilience outcome and recovery. P10 persists the result/evidence records; P11 presents the timeline and report.
8. A later experiment change creates a new revision. Existing approvals and runs remain attached to the old revision.

## 11. Design decisions

| Decision | Selected approach | Rationale |
|---|---|---|
| Approval cardinality | Multiple append-only decisions per revision | Preserves approver history, rationale and policy context |
| Run concurrency | Parallel runs permitted per revision | Independent executions do not mutate the immutable definition |
| Revision strategy | Immutable, history-based revisions | Every run and approval remains reproducible against an exact definition |
| Graph binding | Revision pins a graph revision and environment | Target meaning does not drift when discovery updates the graph |
| Event model | Append-only ordered run events | Preserves execution timeline, retries, uncertainty and reconciliation |
| Result ownership | P07 interprets; P10 persists | Keeps engine responsibility boundaries clear |
| Evidence correlation | Run, environment, graph/node and trace references | Enables retrieval across execution and telemetry history |

## 12. Constraints and implementation contracts

The DBML is a logical data model, not a complete migration or P12/P05 API contract. Before implementation, confirm the following:

1. **Approval eligibility:** P12 must define allowed decisions, expiry, revocation and runtime-stop semantics. Run creation must reject an approval that is not currently eligible.
2. **Revision immutability:** enforce no in-place mutation of revision definition/hash and frozen target membership after creation, using database permissions, triggers or a controlled write service.
3. **Run state transitions:** P05 must define valid transitions, guards, retries, timeout and abort behaviour. P10 validates record shape and persists transitions but does not own orchestration.
4. **Event payloads:** define event-type-specific JSON schemas and schema-versioning. Keep `(run_id, sequence_number)` unique and assign sequence numbers safely under concurrent event ingestion.
5. **Telemetry completeness:** decide whether to add explicit completeness/gap fields to `observation_windows` or retain structured gap events/metadata. The current DBML has no dedicated completeness field.
6. **Durable outage handling:** select the buffer/outbox, retry, replay and idempotency strategy for P10 outages.
7. **Retention and access:** define retention, access control, redaction and audit policies for approvals, runs and evidence.
8. **Identity model:** confirm whether approvals can be made by service identities; the current `approved_by` field references `platform.users`.

## 13. Acceptance checklist

- [x] Experiment identity, revisions, targets, approvals, runs and events represented.
- [x] Required fields, primary keys, indexes and relationships represented in DBML.
- [x] Immutable revision and approval hash consistency documented.
- [x] Multiple approval decisions and parallel runs explicitly supported.
- [x] Environment and graph revision scope documented with composite references.
- [x] Run correlation, event ordering and evidence links documented.
- [x] Lifecycle example follows the platform handoffs.
- [x] DBML imported into dbdiagram.io and the ER diagram exported for review.
- [ ] Review approval eligibility, immutability enforcement and state-transition constraints for PostgreSQL implementation.
- [ ] Commit DBML, exported PDF and design notes to the repository and attach the commit/PR to SOM-531.

## Source alignment

Based on *Chaos Engineering Platform Detailed Team Presentation*: P05 execution lifecycle and event outputs (page 50); P06 monitoring and evidence gaps (page 51); P07 outcome/evidence interpretation (page 52); P09 fault and cleanup semantics (page 54); P10 persistence, provenance and outage expectations (page 55); the database dependency end-to-end example (page 59); platform failure handling (page 60); and decision ownership (page 61). The exported *Experiment Execution Model* ER diagram (pages 1–2) was used to align entity and relationship descriptions with the rendered DBML model.
