# Lens changelog

Lens has no tagged releases yet; the package version on `main` is 0.6.0 (bumped when the K2 knowledge graph shipped, without a git tag) and the site documents `main`. Milestones are tracked as PRDs in the repo's `docs/prd/` directory.

## Unreleased (`main`)

- **Lithos 0.7.0 agent id checks** (December 2026): an operator id must now also *end* with a letter or digit (a trailing dash is refused, as Lithos refuses it), and a write Lithos answers with `agent_not_registered` gets its own message — try again, and Lens registers the identity first. `make contracts-verify` now reads `LITHOS_CONTRACT_URL` rather than `LITHOS_URL` and defaults to `http://localhost:8766`, because the suite registers a test agent id and sends writes.
- **Epic strip cache** (December 2026): the dashboard's epic strip reuses each epic's subtree for `[lithos-lens.tasks] epic_cache_ttl_s` (default 600 s, `0` = off) instead of re-reading it on every board refresh; task events evict an entry at once. A hidden browser tab stops refreshing and catches up when shown.
- **K4, first slice — relevance feedback** (November 2026): 👍 / 👎 buttons per profile on *Recent intake* rows, and 👎 on the note page and the knowledge graph's node panel, written as `influx:accepted:<profile>` / `influx:rejected:<profile>` tags under your operator identity. Influx uses the rejected tag as a negative example and does not re-add the profile.
- **Note source and unarchived bodies** (October 2026): a note ingested from the web links to its original, and a note whose article body Influx could not archive says why.
- **K2 — knowledge graph view** (October 2026): `/knowledge/graph` with a scope picker over the edge table, a Cytoscape canvas coloured by namespace or note type, server-rendered node and edge panels (`?selected=`, `?edge=`), weight and provenance filters, typed-node expansion (*Show its neighbours* / *Collapse*), a full-page canvas, and a "graph changed" refresh pill driven by `GET /knowledge/events`.
- **Knowledge fix-up** after K1: the `/knowledge` landing lists *Your notes* first and *Recent intake* second, one search box across the knowledge pages, back links that return where you came from, the collapsed-search-input bug fixed.
- **Gates on the dashboard**: under a scope filter the board shows the gates in-scope tasks wait on, with *Proceed anyway…* for an operator.
- **T3 — curated write actions**: operator identity (`/operator`, `lens_operator` cookie), New task / epic / gate form with a request id, Cancel… with consequences, Reopen, Add a dependency with *Check relation…*, receipts and refusals.
- **T2 — task relationship graphs**: `/tasks/graph` by project or epic, the text baseline with layers and cycle callouts, the nearby mini-graph on task detail.
- **T1 — graph-native operator view**: needs-attention rules, ready/blocked frontiers, epic and project strips.

Earlier: the Tasks MVP (dashboard, detail, findings timeline, live SSE updates, degraded mode) and the K1 knowledge note view.
