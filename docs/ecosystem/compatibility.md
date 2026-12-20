# Compatibility

The four projects version independently. This page records what each one needs from Lithos, and which versions these pages were written against, so that a mismatch is something you can look up rather than discover.

## Versions these pages describe

| Project | Documented from | Version on that branch | Release state |
|---------|-----------------|------------------------|---------------|
| Lithos | `main`, with "since vX.Y.Z, unreleased" admonitions where `main` is ahead of the latest tag | 0.7.0 | Tagged releases on GitHub, PyPI (`lithos-mcp`) and Docker Hub |
| Influx | `main` | 0.1.0 | No tagged release yet; stable in daily use |
| Loom | `main` | 0.1.0 | No tagged release yet (only `eval/*` tags); under active development |
| Lens | `main` | 0.6.0 | No tagged release yet; under active development |

The sibling sections are refreshed whenever their repos move: the Lens manual, the Loom per-command CLI pages and the Influx runbook and model-eval guide are pulled straight from those repos at build time, and a weekly drift check fails when any imported file disappears upstream.

## What each project needs from Lithos

| Project | Needs from Lithos | Minimum Lithos |
|---------|-------------------|----------------|
| **Influx** | `lithos_write` with the canonical envelope (`status="version_conflict"` on CAS failure); `lithos_cache_lookup` reporting `match` for dedup; `lithos_retrieve` and `lithos_edge_upsert` for graph edges; `lithos_read`, `lithos_list`, `lithos_delete`; `lithos_task_create`/`lithos_task_complete` for a task per run; `lithos_task_list`/`claim`/`update`/`release` with task `metadata` for the inbox; `lithos_agent_register`; MCP over the legacy `/sse` endpoint. Runs are skipped (`lcma_tools_unavailable`) when `lithos_retrieve`, `lithos_edge_upsert`, `lithos_cache_lookup`, `lithos_task_create` or `lithos_task_complete` is missing | **0.7.0** — the first release whose `lithos_cache_lookup` reports `match`. Influx trusts a hit only when `match` is `source_url`, so against an older server (back to 0.4.0, the canonical write envelope) it still writes but treats every lookup as a miss: nothing is deduplicated before download |
| **Loom** | `GET /events` with `task.*` and `note.*` events; `lithos_task_create(metadata=...)` in one call; task `metadata`; `lithos_task_blocked`/`lithos_task_ready` and blocking edges; gates (`pr`, `human`); `lithos_write(id=..., expected_version=...)`; MCP over the legacy `/sse` endpoint | **0.4.0** is what the boot gate enforces: the task graph it probes. **0.5.0** with brief review on, which guards its task updates with `expected_updated_at`. Loom is developed against the current Lithos release; older servers are not tested |
| **Lens** | The task graph tools (`lithos_task_ready`, `lithos_task_blocked`, `lithos_task_children`, `lithos_task_status`), `lithos_edge_list` for the knowledge graph, `lithos_finding_list`, `lithos_agent_list`, `lithos_agent_info` and `lithos_agent_register` for the operator identity, the task writes (`lithos_task_create`/`cancel`/`complete`/`reopen`, `lithos_task_edge_upsert`), `lithos_note_update` for relevance feedback, `/events`, MCP over `/sse`. Lens pins the exact tool surface it was built against in `tests/contracts/_tools_snapshot.json` and verifies it against a live server with `make contracts-verify` | **0.4.0** for the views (the task graph; Lens does not probe for it and treats its absence as an outage). **0.5.0** for *Add a dependency* by short id, which relies on Lithos's id prefixes. The per-tool contract files name the Lithos version each was transcribed from |

!!! tip "Upgrading Lithos"
    Upgrade Lithos first and keep the others on their current versions: every sibling tolerates a newer Lithos, none tolerates an older one than the row above. After a Lithos release, the [changelog](../changelog.md) lists breaking changes at the top of each section; check it against this table before upgrading a host that runs Loom.

!!! note "Lithos 0.7.0 refuses writes by unregistered agent ids"
    Influx, Loom and Lens register their agent ids with `lithos_agent_register` on `main`, so they work against 0.7.0 on a fresh install. An older build that never registered keeps working on a server whose registry already holds its ids (every id written before 0.7.0 is registered), and would be refused on a fresh one. See [Agent ids on writes](../mcp-tools/agents-findings.md#agent-ids-on-writes).

## What they need from each other

- **Loom ↔ Lens**: nothing at the API level. Lens reads Loom's work through Lithos (findings prefixed `[DevelopResult]`, `[GateResolved]` and so on, task metadata such as `develop_pr_url`, `pr` gates), so a Loom that changes those prefixes or keys changes what Lens shows.
- **Influx ↔ Lens**: Lens's knowledge pages read whatever Influx writes; the `ingested-by:influx` tag and the `influx` namespace are what you filter by. One contract runs the other way: Lens's 👍 / 👎 buttons write `influx:accepted:<profile>` / `influx:rejected:<profile>` tags on a note, keyed by the note's `profile:<name>` tags. Influx reads the rejected tag (negative examples for that profile's filter, and the profile is not re-added to the note); it does not read the accepted one yet.
- **Influx ↔ Loom**: none. Submitting to the Influx inbox is an ordinary Lithos task with `influx:inbox` metadata, which any agent or Loom route can create.
