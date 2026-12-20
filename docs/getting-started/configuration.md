# Configuration

Lithos is configured through `pydantic-settings` (`LithosConfig`). Values are resolved in order — later wins:

1. Defaults (hardcoded)
2. YAML config file (`--config` / `LITHOS_CONFIG`)
3. Environment variables with the `LITHOS_` prefix

```bash
lithos --config /etc/lithos/config.yaml serve --transport http
# or
LITHOS_CONFIG=/etc/lithos/config.yaml lithos serve
```

**Environment variable form:** nested fields use a double underscore — `LITHOS_<SECTION>__<FIELD>`, e.g. `LITHOS_TELEMETRY__ENABLED=true`, `LITHOS_LCMA__LLM__BASE_URL=http://localhost:11434/v1`. Blank env vars are treated as unset.

---

## Full Configuration Reference

All settings have sensible defaults — override only what you need.

```yaml
# server — transport and binding
server:
  transport: stdio          # stdio | http (http serves both /mcp and /sse)
  host: 127.0.0.1
  port: 8765
  watch_files: true         # watch the knowledge dir for external edits

# storage — where to keep your knowledge
storage:
  data_dir: ./data              # Base data directory
  knowledge_subdir: knowledge   # Subdirectory for Markdown files
  max_content_size_bytes: 1000000  # lithos_write size limit (→ content_too_large)

# search — tune retrieval behaviour
search:
  embedding_model: all-MiniLM-L6-v2  # sentence-transformers model name
  semantic_threshold: 0.3            # Minimum similarity score (0–1)
  max_results: 50                    # Hard cap on search results
  chunk_size: 500                    # Target chunk size in characters
  chunk_max: 1000                    # Maximum chunk size
  device: auto                       # auto | cpu | cuda | cuda:0 …

# coordination — task claiming and TTLs
coordination:
  claim_default_ttl_minutes: 60
  claim_max_ttl_minutes: 480
  require_registered_agents: true    # refuse writes by unregistered agent ids (since v0.7.0)

# indexing — startup and file-watching behaviour
index:
  rebuild_on_start: false
  watch_debounce_ms: 500

# telemetry — OpenTelemetry OTLP push (disabled by default)
telemetry:
  enabled: false
  endpoint: null               # OTLP/HTTP collector endpoint
  console_fallback: false
  service_name: lithos
  environment: null            # → OTEL deployment.environment (dev/staging/prod)
  export_interval_ms: 30000

# events — internal event bus and SSE delivery
events:
  enabled: true
  event_buffer_size: 500       # Ring buffer (last N events kept for replay)
  subscriber_queue_size: 100
  sse_enabled: true            # Enable GET /events SSE endpoint
  max_sse_clients: 50

# lcma — cognitive memory layer (retrieval, salience, enrichment)
lcma:
  enabled: true
  temperature_default: 0.5
  temperature_edge_threshold: 50
  enrich_drain_interval_minutes: 5
  max_enrich_attempts: 3
  wm_eviction_days: 7              # working-memory eviction
  decay_inactive_days: 7
  sweep_interval_hours: 24
  sweep_startup_delay_minutes: 10
  entity_max_per_doc: 50           # 0 disables entity extraction

  # Scout rerank weights — must sum to ~1.0; unknown keys rejected,
  # missing keys filled from defaults and renormalized
  rerank_weights:
    vector: 0.21
    lexical: 0.22
    exact_alias: 0.10
    tags_recency: 0.07
    freshness: 0.04
    provenance: 0.04
    task_context: 0.04
    graph: 0.13
    coactivation: 0.10
    source_url: 0.05

  # Ranking priors by note_type
  note_type_priors:
    agent_finding: 0.6
    summary: 0.55
    hypothesis: 0.5
    observation: 0.5
    concept: 0.45
    task_record: 0.35

  # Salience dynamics
  salience_floor: 0.3              # decay never drops below this
  salience_decay_per_day: 0.005
  salience_decay_daily_cap: 0.1
  salience_cited_boost: 0.02
  salience_consolidation_boost: 0.01
  salience_misleading_penalty: 0.05
  salience_ignored_penalty: 0.02

  # Rerank composite weights
  rerank_salience_weight: 0.1
  rerank_note_type_weight: 0.1
  rerank_usage_weight: 0.1

  # Usage signal (non-decaying popularity)
  usage_freq_weight: 0.6
  usage_recency_weight: 0.4
  usage_recency_halflife_days: 14.0
  usage_freq_norm_k: 20.0

  # llm — background LLM synthesis (edge inference). Enabled iff base_url
  # is set; leaving it unset (or blank) is the operational kill switch.
  llm:
    base_url: null               # OpenAI-compatible /v1/chat/completions endpoint
    model: ""                    # required when base_url is set
    api_key: null                # never echoed in errors or logs
    timeout_seconds: 120.0
    max_output_tokens: 4096
    daily_token_budget: 250000
    max_calls_per_drain: 10
    confidence_floor: 0.6
    neighbour_k: 5
    min_similarity: 0.35
    max_similarity: 0.92
    note_chars: 1200             # cap on each note's text in the prompt (since v0.7.0; was snippet_chars, 700)
    reasoning_effort: null       # none|minimal|low|medium|high|xhigh|max; unset = provider default (since v0.7.0)
    temperature: 0.1             # omitted while reasoning is on (since v0.7.0)
    extra_body: {}               # provider-specific fields merged into each request (since v0.7.0)
    call_log_retention_days: 30  # replayable call log under .lithos/llm-calls; 0 disables it (since v0.7.0)
    app_url: https://github.com/agent-lore/lithos   # sent as HTTP-Referer (since v0.6.0)
    app_title: lithos                               # sent as X-OpenRouter-Title (since v0.6.0)
```

---

## Key Settings Explained

### `storage.data_dir`

The root of your knowledge base. Structure inside:

```
data/
├── knowledge/          ← your Markdown files (back this up!)
├── .lithos/            ← SQLite stores (back this up!)
│   ├── coordination.db   — tasks, claims, findings, agents
│   ├── edges.db          — agent-asserted typed edges (source of truth)
│   ├── stats.db          — salience, receipts, working memory
│   └── read_audit.jsonl  — read-access audit log
├── .tantivy/           ← full-text index (rebuildable)
├── .chroma/            ← vector embeddings (rebuildable)
└── .graph/             ← wiki-link graph cache (rebuildable)
```

!!! warning "Back up `knowledge/` and `.lithos/`"
    Only these two contain data that cannot be regenerated. The index directories are derived from the Markdown files and can always be rebuilt with `lithos reindex --clear`.

### `search.embedding_model`

The sentence-transformers model used for semantic search. `all-MiniLM-L6-v2` is a good balance of quality and speed (~90 MB, runs on CPU). For higher quality at the cost of more RAM:

- `all-mpnet-base-v2` — better quality, ~420 MB
- `paraphrase-multilingual-MiniLM-L12-v2` — multilingual

!!! warning "Changing the model needs a full reindex"
    Since v0.7.0 the semantic index records the model that built it (`.chroma/.embedding_model`). When `embedding_model` names another one, `lithos serve` and every CLI command that opens the semantic index stop with an error naming both models, so old and new vectors are never mixed. Nothing is re-embedded implicitly: rebuild with `lithos reindex --clear` (Docker: `./run.sh <env> reindex`), or start once with `index.rebuild_on_start`. Names are compared as sentence-transformers resolves them, so `all-MiniLM-L6-v2` and `sentence-transformers/all-MiniLM-L6-v2` are one model.

    An index built before v0.7.0 has no record and is taken to match the configured model. If you change the model in the same step as upgrading to 0.7.0, Lithos cannot tell: it logs a warning and records the new name over the old vectors, so run `lithos reindex --clear` yourself.

The default model is **English-only**: on notes in another language it may add little to hybrid search over full-text alone, so choose a multilingual model there (such as `ibm-granite/granite-embedding-107m-multilingual`). One deployment measured this on a mostly Portuguese vault: see the [case study](https://github.com/agent-lore/lithos/blob/main/docs/case-studies/2026-12-portuguese-vault/README.md). A rebuild embeds every note again, which takes hours on a large knowledge base without a GPU.

### `search.device`

Where embeddings are computed: `auto` (default — uses CUDA when available), `cpu`, or an explicit CUDA device like `cuda:0`.

### `coordination.claim_default_ttl_minutes`

How long a task claim lasts before expiring. Agents should renew claims with `lithos_task_renew` for long-running work. Expired claims are automatically excluded from query results.

### `coordination.require_registered_agents`

*(since v0.7.0, default `true`)* Refuses a write by an agent id that was never registered with `lithos_agent_register`, with `agent_not_registered`. Set it to `false` to have a well-formed new id registered by its first write instead, as before 0.7.0. Malformed and case-variant ids are refused either way. See [Agent ids on writes](../mcp-tools/agents-findings.md#agent-ids-on-writes).

```yaml
coordination:
  require_registered_agents: false
```

or `LITHOS_COORDINATION__REQUIRE_REGISTERED_AGENTS=false`. Set it as nested YAML as shown: a dotted key such as `coordination.require_registered_agents: false` at the top level is not read.

### `lcma.llm` — background synthesis

When `base_url` points at any OpenAI-compatible chat-completions endpoint (Ollama, llama.cpp, vLLM, or a hosted provider), the background enrichment worker uses it to infer typed edges between semantically-close notes, writing qualifying judgements into `edges.db` with `provenance_type: "inferred"`. Spend is bounded by `daily_token_budget` and `max_calls_per_drain`. **Unset `base_url` disables all LLM calls** — Lithos never contacts an LLM unless you configure one.

`app_url` and `app_title` (since v0.6.0) are sent as the `HTTP-Referer` and `X-OpenRouter-Title` headers. OpenRouter uses them to report Lithos spend under its own app instead of "unknown"; other endpoints ignore them. OpenRouter identifies an app by its referer URL, so to see two deployments' spend separately (prod and staging, say), give each its own `app_url`, not just its own title. Both must be printable ASCII, and `app_url` must be an `http(s)://` URL. Set them per deployment with `LITHOS_LCMA__LLM__APP_URL` / `LITHOS_LCMA__LLM__APP_TITLE`.

*(since v0.7.0)* Request knobs for reasoning models:

- `reasoning_effort` is sent as the Chat Completions `reasoning_effort` field (OpenAI and OpenRouter). Unset keeps the provider's default.
- `temperature` (default 0.1) is omitted from the request when unset, and always while reasoning is on, because OpenAI rejects sampling parameters alongside reasoning.
- `extra_body` is a JSON object merged last into every request, for provider-specific fields (Ollama `think`, vLLM `chat_template_kwargs`, OpenRouter `provider` routing). It may not set `model` or `messages`.

Every adjudication call is recorded verbatim (the messages sent and the raw completion) under `.lithos/llm-calls/`, with a row per call in `stats.db`, so a past judgement can be replayed against a new model or prompt with `lithos eval`. Rows older than `call_log_retention_days` are dropped by the daily enrich sweep; `0` disables the log. `note_chars` caps each note's whole text in the prompt; it replaced `snippet_chars` in v0.7.0 (`LITHOS_LCMA__LLM__NOTE_CHARS`).

Since v0.7.0 a note is re-adjudicated only when what the prompt shows of it (title, date, source, summary head) changed since its latest adjudication. The lithos repo's `docs/runbooks/llm-model-migration.md` is the procedure for evaluating and changing the adjudication model.

---

## Environment Variables

Nested form (canonical): `LITHOS_<SECTION>__<FIELD>` — e.g. `LITHOS_SERVER__PORT`, `LITHOS_SEARCH__DEVICE`, `LITHOS_LCMA__LLM__API_KEY`.

Flat shortcuts and other variables read directly:

| Variable | Description |
|----------|-------------|
| `LITHOS_CONFIG` | Path to config YAML |
| `LITHOS_DATA_DIR` | Override `storage.data_dir` |
| `LITHOS_PORT` / `LITHOS_HOST` | Override server port/host |
| `LITHOS_LOG_LEVEL` | Logging level (`debug`, `info`, `warning`, `error`) |
| `LITHOS_LOG_FORMAT` | `text` reverts the default single-line JSON logging to plain text |
| `LITHOS_ENVIRONMENT` | Shortcut for `telemetry.environment` (OTEL `deployment.environment`) |
| `LITHOS_OTEL_ENABLED` | Shortcut for `telemetry.enabled` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP collector endpoint (also `_TRACES_`/`_METRICS_`/`_LOGS_` variants) |

---

## Docker Configuration

When using Docker Compose, environment variables are the cleanest way to configure Lithos:

```yaml
# docker-compose.override.yml
services:
  lithos:
    environment:
      LITHOS_LOG_LEVEL: info
      LITHOS_LCMA__LLM__BASE_URL: http://host.docker.internal:11434/v1
      LITHOS_LCMA__LLM__MODEL: qwen2.5:14b
```

The compose file mounts `${LITHOS_DATA_PATH:-./data}` at `/data` and passes the `LITHOS_LCMA__LLM__*` family through to the container. See [Docker deployment](../deployment/docker.md).

---

## Multiple Instances

You can run multiple Lithos instances with different data directories — for example, one per team or environment:

```bash
lithos --data-dir /data/team-a serve --transport http --port 8765
lithos --data-dir /data/team-b serve --transport http --port 8766
```

Each instance is fully independent. For Docker, `docker/run.sh <env>` runs named prod/staging/fuzz stacks side by side — see [Docker deployment](../deployment/docker.md).
