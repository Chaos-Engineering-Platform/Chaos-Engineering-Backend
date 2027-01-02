# Knowledge Graph Relationship Catalogue

**Project:** Sofyengine  
**Schema:** `graph`  
**Related issue:** SOM-530 – Design Knowledge Graph ER Model  
**Status:** Design specification

## 1. Purpose

This document defines the node categories and relationship types used by the Sofyengine knowledge graph. It describes the intended meaning, direction, and permitted endpoint categories for each relationship.

This catalogue is an application-level design contract. The DBML defines the tables and foreign keys, but allowed node-type and relationship-type combinations must also be validated by the application or PostgreSQL constraints/triggers.

## 2. Node catalogue

A node represents a canonical logical entity. Its UUID is shared across environments; environment-specific state is recorded separately in `graph.graph_node_observations`.

| Node type | Meaning | Example |
|---|---|---|
| `PROJECT` | A software project or product | Sofyengine |
| `COMPONENT` | A logical subsystem or module | Knowledge Layer |
| `SERVICE` | An infrastructure or application service | PostgreSQL |
| `EXPERIMENT` | A defined experiment or evaluation | Database performance experiment |
| `EXECUTION` | A particular run of an experiment or task | Experiment run 42 |
| `ARTIFACT` | A file or output produced or referenced by work | Evaluation report |
| `DATASET` | A dataset used by an experiment or component | Training dataset |
| `ENVIRONMENT` | A logical execution/deployment environment | Development |

These are proposed initial categories. Add a category only when a Sofyengine use case requires it, and update validation and this catalogue together.

### Node identity and resolution

- `graph.graph_nodes.id` is the canonical identity.
- `node_type` identifies the category; `name` is the human-readable label.
- `properties` stores additional structured attributes as JSONB.
- `is_resolved = false` represents an entity whose identity or classification is not yet confirmed.
- `graph.graph_node_identifiers` maps source-system identifiers to canonical nodes.
- `(source_system, source_identifier)` is unique so one external identifier cannot map to multiple canonical nodes.

An unresolved node should retain its source identifier and provenance. When it is resolved, map the appropriate identifiers to the canonical node without discarding the original source information.

## 3. Relationship catalogue

Relationships are directed: `source_node_id` is the subject/source and `target_node_id` is the object/target.

| Relationship type | Allowed source | Allowed target | Meaning |
|---|---|---|---|
| `CONTAINS` | `PROJECT` | `COMPONENT` | The project includes or owns the component. |
| `DEPENDS_ON` | `COMPONENT` | `COMPONENT`, `SERVICE` | The source component requires the target component or service. |
| `PRODUCES` | `EXPERIMENT`, `EXECUTION` | `ARTIFACT` | The experiment or execution produces the artifact. |
| `EXECUTES_IN` | `EXECUTION` | `ENVIRONMENT` | The execution took place in the specified environment. |
| `USES` | `EXPERIMENT` | `DATASET`, `SERVICE` | The experiment uses the dataset or service. |
| `REFERENCES` | Any supported node type | Any supported node type | The source refers to the target without asserting dependency or ownership. |
| `IMPACTS` | `COMPONENT` | `COMPONENT`, `SERVICE` | A change or condition in the source may affect the target. |

`REFERENCES` is intentionally broad. Use a more specific relationship when one is available. Add new relationship types explicitly rather than overloading an existing type.

## 4. Relationship rules

1. Direction must be preserved. `A DEPENDS_ON B` means A depends on B.
2. Both endpoint IDs must reference existing canonical nodes.
3. Endpoint `node_type` values must be valid for the relationship type.
4. Self-relationships are disallowed by default for `CONTAINS`, `DEPENDS_ON`, `PRODUCES`, `EXECUTES_IN`, `USES`, and `IMPACTS`, unless a documented domain requirement justifies one.
5. Do not infer inverse relationships automatically.
6. Avoid duplicate active relationships. Define duplicate identity using source node, target node, relationship type, and any domain-specific scope.
7. Preserve historical records when relationships are deleted.
8. Environment observations must not change canonical identity.

## 5. Table mapping

| Table | Role |
|---|---|
| `graph.graph_nodes` | Canonical nodes and current attributes |
| `graph.graph_node_identifiers` | External identifier aliases |
| `graph.graph_relationships` | Canonical directed relationships and current attributes |
| `graph.graph_revisions` | Environment-scoped revision metadata |
| `graph.graph_revision_changes` | Index of entities changed in a revision |
| `graph.graph_node_versions` | Historical node state for a revision |
| `graph.graph_relationship_versions` | Historical relationship state for a revision |
| `graph.graph_node_observations` | Environment-specific node observations |
| `graph.graph_relationship_observations` | Environment-specific relationship observations |
| `graph.graph_provenance` | Source/evidence metadata |
| `graph.graph_node_provenance` | Evidence links for nodes and revisions |
| `graph.graph_relationship_provenance` | Evidence links for relationships and revisions |

## 6. Examples

### Component dependency

```text
Knowledge Layer --DEPENDS_ON--> PostgreSQL
```

Source type: `COMPONENT`; target type: `SERVICE`.

### Experiment output

```text
Database Performance Experiment --PRODUCES--> Benchmark Report
```

Source type: `EXPERIMENT`; target type: `ARTIFACT`.

### Execution environment

```text
Experiment Run 42 --EXECUTES_IN--> Development
```

Source type: `EXECUTION`; target type: `ENVIRONMENT`.

## 7. Validation and implementation notes

The DBML foreign keys ensure that relationship endpoints refer to existing node rows. They do not, by themselves, enforce the allowed combinations of `node_type` and `relationship_type` in this catalogue.

Before production use, implement and test endpoint-type validation in the Go service or PostgreSQL triggers/constraints. Also validate that a revision, its version records, and provenance links are environment-consistent. `graph.graph_revision_changes.entity_id` is polymorphic and requires application-level validation or a more strongly typed alternative.

Review this catalogue whenever node types or relationship semantics change.
