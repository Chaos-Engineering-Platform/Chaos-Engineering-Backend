# Knowledge Graph Design Decisions

**Project:** Sofyengine  
**Schema:** `graph`  
**Related issue:** SOM-530 – Design Knowledge Graph ER Model  
**Status:** Architecture decision record

## 1. Purpose

This document records the design decisions for the Sofyengine knowledge graph relational model. The model uses PostgreSQL tables in the `graph` schema.

The primary decisions are:
1. Use history-based revision tracking for graph changes.
2. Use shared canonical node identity across environments, with environment-specific observations.

## 2. Decision: shared canonical node identity

### Decision

A logical entity has one canonical record in `graph.graph_nodes`, independent of the environment in which it is observed.

The canonical node UUID is reused across development, staging, production, and other configured environments. Environment-specific status and observed properties are stored in `graph.graph_node_observations`.

### Rationale

- Prevents the same logical service or component from being duplicated solely because it appears in multiple environments.
- Allows dependencies and evidence to refer to a stable entity identity.
- Separates entity identity from changing runtime or deployment state.
- Makes cross-environment comparison possible.

### External identifiers

`graph.graph_node_identifiers` maps identifiers from external systems to canonical nodes. The pair `(source_system, source_identifier)` is unique. Multiple identifiers from different systems may map to the same canonical node.

### Example

| Canonical node | Environment | Observed status |
|---|---|---|
| PostgreSQL (one UUID) | Development | Healthy |
| PostgreSQL (same UUID) | Staging | Healthy |
| PostgreSQL (same UUID) | Production | Degraded |

These are observations of one logical node, not three canonical nodes.

### Consequences

- `graph.graph_nodes` must not use `environment_id` as part of canonical identity.
- Environment-specific observations must include an environment reference.
- External identifier resolution must detect collisions and ambiguous mappings.
- Environment-specific facts must not overwrite canonical identity or attributes without an explicit reconciliation rule.

## 3. Decision: history-based graph revision strategy

### Decision

Use revision history to preserve changes to graph nodes and relationships. A revision is associated with an environment and has a revision number unique within that environment.

The current graph tables represent the latest state. Version tables preserve node and relationship state associated with each revision.

### Relevant tables

| Table | Responsibility |
|---|---|
| `graph.graph_revisions` | Revision metadata, environment, revision number and description |
| `graph.graph_revision_changes` | Records which entities changed and the operation |
| `graph.graph_node_versions` | Preserves node state for a revision |
| `graph.graph_relationship_versions` | Preserves relationship state for a revision |
| `graph.graph_nodes` | Current canonical node records |
| `graph.graph_relationships` | Current canonical relationship records |

### Revision operations

- `INSERT` — entity added.
- `UPDATE` — entity changed.
- `DELETE` — entity removed from the current graph state.

Use soft deletion or an equivalent historical representation where necessary so earlier revisions remain reconstructable.

### Transactional mutation procedure

A graph mutation should be committed as one database transaction:

1. Identify the target environment and allocate the next revision number safely.
2. Create the `graph_revisions` record.
3. Read the current node or relationship state.
4. Record the change in `graph_revision_changes`.
5. Store the complete relevant state in the appropriate version table.
6. Apply the current-state mutation.
7. Commit the transaction.

If any step fails, roll back the entire transaction. Use a sequence, locked revision counter, or another concurrency-safe mechanism for revision numbering; do not allocate it using an unprotected `MAX(revision_number) + 1`.

### Historical reconstruction

To reconstruct an environment's graph at a particular revision, select the latest applicable version of each node and relationship at or before that revision, applying `DELETE` operations as removals. Define deterministic ordering for changes within a revision.

### Consequences

- Version records must retain enough data to reconstruct prior node or relationship state.
- Revision records are environment-scoped.
- Revision numbers are unique within an environment.
- Current-state updates and history inserts must be atomic.
- Retention policies must not remove history needed for reconstruction or audit.

## 4. Decision: environment-specific observations

### Decision

Store runtime or collected observations separately from canonical graph identity and revision history.

- `graph.graph_node_observations` records node observations by environment.
- `graph.graph_relationship_observations` records relationship observations by environment.

Each observation records the entity, environment, observed status, optional JSONB properties, and observation timestamp.

### Rationale

The same logical entity or relationship can have different states in different environments. Separating observations prevents one environment's telemetry from overwriting another environment's state.

### Consequences

- Observation records must reference an existing canonical node or relationship and an existing platform environment.
- Queries should filter observations by environment and observation time.
- Define retention, deduplication, and latest-observation selection rules before implementation.
- Observation history is distinct from graph topology revision history.

## 5. Decision: provenance and evidence

### Decision

Keep source information in `graph.graph_provenance` and associate it with nodes or relationships through mapping tables.

- `graph.graph_node_provenance` associates evidence with a node and revision.
- `graph.graph_relationship_provenance` associates evidence with a relationship and revision.

### Rationale

Graph facts should be traceable to the collector, experiment, source record, or other evidence that supports them. Revision association helps explain why a node or relationship appeared or changed.

### Consequences

- Preserve source references and useful source metadata.
- Validate that provenance links refer to the correct entity and revision.
- Apply environment-consistency checks when evidence is environment-scoped.
- Avoid deleting provenance required to explain historical graph states.

## 6. Decision: unresolved entities

### Decision

Represent discovered but not yet identified entities as graph nodes with `is_resolved = false`.

Preserve their source identifiers and provenance. When identity is established, map the relevant identifiers to the canonical node and update resolution state through the normal revision process.

### Rationale

Unknown entities should not be discarded merely because they cannot yet be matched to a known component or service. Retaining them supports later reconciliation and investigation.

### Consequences

- Unresolved entities must remain distinguishable from resolved entities.
- Resolution and merge operations must preserve source identifiers and provenance.
- Duplicate resolution attempts must be handled safely.
- Define how two previously separate unresolved nodes are merged into one canonical identity.

## 7. Integrity and validation requirements

Enforce the following rules in the Go service, PostgreSQL constraints/triggers, or both:

1. Both endpoints of a relationship must exist.
2. Relationship types must use the approved relationship catalogue.
3. Source and target node types must be valid for the selected relationship type.
4. External source identifiers must be unique per source system.
5. Revision numbers must be unique within an environment.
6. A node or relationship must not have duplicate version records for the same revision.
7. Version and provenance records must be consistent with their revision and environment.
8. Revision operations must use approved operation values.
9. Revision allocation and graph mutations must be concurrency-safe and transactional.
10. Observation records must reference valid environments and graph entities.

The DBML model expresses the core tables and ordinary foreign keys. Some cross-table and polymorphic rules require additional implementation work. In particular, `graph.graph_revision_changes.entity_id` is polymorphic and cannot be fully protected by a single ordinary foreign key.

## 8. Alternatives considered

### Environment-specific canonical nodes

**Not selected.** Creating a separate canonical node for each environment would duplicate logical entities and make cross-environment comparison more difficult.

### Snapshot-only revision storage

**Not selected.** Storing only periodic full snapshots duplicates graph data and does not match the chosen change-history model.

### Shared identity with environment-specific observations

**Selected.** This preserves stable identity while allowing environment-specific state.

### History-based revisions

**Selected.** This preserves changes to graph topology and entity state and supports reconstruction of earlier graph states.

## 9. Implementation boundary

This document describes the design for SOM-530. It does not claim that database migrations, triggers, Go validation, revision reconstruction queries, or runtime observation ingestion have already been implemented.

Those mechanisms should be implemented and tested in the relevant implementation issues after the design is reviewed and approved.
