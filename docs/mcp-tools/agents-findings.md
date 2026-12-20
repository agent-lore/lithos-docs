# Agent & Finding Tools

An agent registers once with `lithos_agent_register` and reuses its id for every write. Findings are lightweight progress notes attached to tasks — the coordination-side complement to knowledge notes.

## Agent ids on writes

*(since v0.7.0)* Every write that takes an agent id checks it before doing anything else: the `agent` parameter of `lithos_write`, the task tools and `lithos_finding_post`, `lithos_edge_upsert`'s `provenance_actor` and `lithos_conflict_resolve`'s `resolver`. Reads that take an `agent_id` only for auditing (`lithos_search`, `lithos_retrieve`) are not checked. A refused id gets the [canonical error envelope](../concepts/envelopes.md#agent-id-refusals) and nothing is written:

| `code` | When | Extra key |
|--------|------|-----------|
| `agent_not_registered` | The id is well formed but was never registered | `similar_ids`: up to 5 active ids sharing its first segment (`claude-code-x` → `claude`, `claude-…`) |
| `agent_id_case_mismatch` | The id differs only in case from a registered one (`Garuda` when `garuda` exists) | `existing_id`: the id to use |
| `invalid_agent_id` | The id breaks the id rule below | `suggested_id`, or `existing_id` when the suggestion is already registered |

**The id rule:** kebab-case — lowercase ASCII letters, digits and hyphens, starting and ending with a letter or digit, at most 64 characters (`claude-code-researcher`, `garuda`). Display text belongs in `name`.

Ids registered before 0.7.0 keep working, including archived and malformed ones, so an existing deployment needs no change. A client that writes under an id it never registered (on a fresh install, for example) must call `lithos_agent_register` first. To have a well-formed new id registered by its first write instead, as before 0.7.0, turn off [`coordination.require_registered_agents`](../getting-started/configuration.md#coordinationrequire_registered_agents); malformed and case-variant ids are refused either way.

Lithos registers the ids it writes under itself at startup, with type `lithos-internal`: `lithos-enrich` (the enrichment worker), `lithos-cli` (CLI commands) and `lithos-edge-upsert` (the `lithos_edge_upsert` actor when no `provenance_actor` is given).

!!! tip "Finding a client that still writes under an unregistered id"
    Every refusal is logged at WARNING on the server (`lithos_write refused agent id 'x': agent_not_registered`), tagged on the tool span and counted in `lithos.agent_id.refusals`. See [Observability](../deployment/observability.md#counters-and-histograms).

---

## `lithos_agent_register`

Register an agent, or update one. Register before the first write: since v0.7.0 a write by an unregistered id is refused (see [above](#agent-ids-on-writes)).

```python
lithos_agent_register(id: str, name: str | None = None,
                      type: str | None = None, metadata: dict | None = None)
```

| Name | Type | Description |
|------|------|-------------|
| `id` | string | Agent identifier: kebab-case, at most 64 characters (see [the id rule](#agent-ids-on-writes)) |
| `name` | string | Human-friendly display name |
| `type` | string | Agent type, e.g. `"claude-code"`, `"agent-zero"`, `"openclaw"`, `"custom"` |
| `metadata` | object | Additional metadata (capabilities, version, …) |

**Returns:** `{"success": true, "created": true, "warnings": []}` for a new agent; `{"success": true, "created": false, "warnings": []}` when the agent already existed (metadata updated, `last_seen_at` refreshed). Emits `agent.registered`.

A new id that breaks the id rule is refused with `invalid_agent_id`, and one that differs only in case from a registered id with `agent_id_case_mismatch` *(since v0.7.0)*. Re-registering an existing id is never refused.

**Name collisions warn, never block.** *(since v0.5.0)* When another *active* agent already has the same `name` (case-insensitive), `warnings` lists each one — `"name 'Researcher' is also used by agent 'claude-code-researcher'"`. Registration still succeeds: distinct running instances legitimately share a display name. Registering an archived id clears its `archived_at`.

**ID conventions:** pick stable, descriptive ids — `<harness>-<role>` (`claude-code-researcher`) or `<host>-<harness>` work well. The id is your identity across knowledge authorship, claims, and findings.

---

## `lithos_agent_info`

Get information about an agent.

```python
lithos_agent_info(id: str)
```

**Returns:** `{ id, name, type, first_seen_at, last_seen_at, archived_at, metadata }`, or `null` when the agent is unknown (note: not an error envelope). `archived_at` *(since v0.5.0)* is `null` while the agent is active; archived agents stay readable here even though they drop out of `lithos_agent_list`.

---

## `lithos_agent_list`

List all known agents.

```python
lithos_agent_list(type: str | None = None, active_since: str | None = None,
                  include_archived: bool = False)
```

| Name | Type | Description |
|------|------|-------------|
| `type` | string | Filter by agent type |
| `active_since` | string | Only agents seen since (ISO 8601; unparseable → `invalid_input`) |
| `include_archived` | bool | *(since v0.5.0)* Also list agents retired with `lithos_agent_archive` (default: active only) |

**Returns:** `{ "agents": [{ id, name, type, last_seen_at, archived_at }] }` — `archived_at` is `null` for active agents.

---

## `lithos_agent_archive`

*(since v0.5.0)* Retire an agent from the roster. Use it to clean up ids that were registered by a single write and never seen again (before v0.7.0, any write registered its id).

```python
lithos_agent_archive(id: str, agent: str)
```

| Name | Type | Description |
|------|------|-------------|
| `id` | string | Agent to archive |
| `agent` | string | Agent performing the archive (audit trail; self-archive is allowed) |

**Returns:** `{"success": true, "id": "…", "archived_at": "…", "already_archived": false}`; idempotent — a second call returns `already_archived: true` with the original stamp. Unknown id → `{status: "error", code: "agent_not_found"}`. Emits `agent.archived` when newly archived.

**What archiving does — and does not — do:**

- The agent drops out of `lithos_agent_list` (unless `include_archived=True`) and out of the `agents` count in `lithos_stats`.
- Its history is untouched: tasks, claims, findings, and access-log rows still attribute to it, and `lithos_agent_info` still returns it (with `archived_at` set).
- **Any activity resurrects it.** Every write by that id — any tool that takes `agent`, and `lithos_agent_register` — clears `archived_at`. "Archived" means exactly "no activity since archiving". An archived id is still registered, so its writes are never refused. This includes Lithos's own ids, such as `lithos-edge-upsert`, which an edge upsert without a `provenance_actor` brings back.

---

## `lithos_finding_post`

Post a finding to a task. Findings are the running log of what agents discovered while working a task — post them as you go, not just at the end.

```python
lithos_finding_post(task_id: str, agent: str, summary: str,
                    knowledge_id: str | None = None)
```

| Name | Type | Description |
|------|------|-------------|
| `task_id` | string | Task ID (full id or unambiguous ≥6-char prefix) |
| `agent` | string | Your agent identifier |
| `summary` | string | Brief summary of the finding |
| `knowledge_id` | string | Optional link to a knowledge note (unique note prefix resolves; other values stored as given) |

**Returns:** `{"finding_id": "…", "task_id": "<resolved-full-id>", "title": "…"}` — `title` is `null` when a full-length task id is unknown (findings may be posted ahead of their task). Emits `finding.posted`.

!!! tip
    For substantial findings, write a knowledge note first with `lithos_write`, then post the finding with `knowledge_id` linking to it — the finding stays scannable and the detail is searchable.

---

## `lithos_finding_list`

List findings for a task.

```python
lithos_finding_list(task_id: str, since: str | None = None)
```

| Name | Type | Description |
|------|------|-------------|
| `task_id` | string | Task ID (full id or unambiguous ≥6-char prefix) |
| `since` | string | Only findings after this time (ISO 8601; unparseable → `invalid_input`) |

**Returns:** `{ "findings": [{ id, agent, summary, knowledge_id, created_at }] }`

Note: [`lithos_task_reopen`](tasks.md#lithos_task_reopen) auto-posts a durable `[Reopened]` finding recording the prior terminal status — it will show up in this list.
