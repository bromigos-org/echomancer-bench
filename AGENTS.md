# AGENTS.md — the ECHOMANCER bench harness

This repo benchmarks the [ECHOMANCER](https://github.com/bromigos-org/echomancer) long-term
memory service on LongMemEval_S (primary) and LOCOMO. It runs an
ingest → retrieve → answer → grade pipeline against a live ECHOMANCER instance.

---

## Quick orientation

```
stack/compose.yaml          Neo4j + ECHOMANCER Docker stack
data/                       downloaded datasets (gitignored)
echomancer_bench/                   Python benchmark harness (uv)
  src/echomancer_bench/run.py       CLI entry point
  src/echomancer_bench/ingest.py    session ingestion
  src/echomancer_bench/answer.py    retrieval + answer generation
  src/echomancer_bench/grade.py     LME_S and LOCOMO scoring
results/                    run outputs (gitignored)
RESULTS.md                  durable benchmark ledger
docs/frontier-2026.md       competitive analysis
```

---

## Prerequisites

- Docker + Compose (for the Neo4j + ECHOMANCER stack)
- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- `OPENAI_API_KEY` (or `ANTHROPIC_API_KEY`) in the environment
- `ECHOMANCER_CONTEXT` pointing at a ECHOMANCER repo checkout (defaults to `../../echomancer`)

---

## Starting the stack

```bash
cd stack
cp .env.example .env          # edit with API keys and model names
docker compose -p echomancer-bench-lme -f compose.yaml up --build -d
curl -fsS http://localhost:8080/ready   # wait until 200 OK
```

Use `-p echomancer-bench-lme` for state isolation. Each project name gets its own
Neo4j volume. Tear down (and wipe data) with:
```bash
docker compose -p echomancer-bench-lme -f compose.yaml down -v
```

---

## Running benchmarks

All commands from `echomancer_bench/`:

```bash
cd echomancer_bench
uv sync
```

### Download data (run once)

```bash
uv run echomancer-bench download --benchmark longmemeval_s
uv run echomancer-bench download --benchmark locomo
```

### LME_S frozen-100 (primary optimization loop, ~30 min)

```bash
uv run echomancer-bench run \
  --benchmark longmemeval_s \
  --data-file ../data/longmemeval_s_subset100.json \
  --conditions context \
  --inline-dates \
  --out ../results/longmemeval_s/frozen-100
```

Required stack `.env` additions for LME_S:
```dotenv
ECHOMANCER_EMBEDDING=openai/text-embedding-3-large
ECHOMANCER_EMBEDDING_DIMENSIONS=3072
ECHOMANCER_SCOPED_DENSE_RETRIEVAL_ENABLED=true
ECHOMANCER_DENSE_SCOPE_POOL=10000
```

### LOCOMO subset-3 regression gate (~71 J, ~15 min)

```bash
uv run echomancer-bench run \
  --benchmark locomo \
  --subset 3 \
  --data-file ../data/locomo10.json \
  --conditions context \
  --out ../results/locomo/frozen-subset3
```

### Resume an interrupted run

Pass `--stages answer,grade` (or `grade` alone) to skip already-completed stages.
The `ingest_state.json` in `--out` tracks completed conversation IDs, and
`ingest_state_adds.jsonl` records every add that landed so a retried
conversation does not replay them.

```bash
uv run echomancer-bench run \
  --benchmark longmemeval_s \
  --data-file ../data/longmemeval_s_subset100.json \
  --conditions context \
  --inline-dates \
  --stages answer,grade \
  --out ../results/longmemeval_s/frozen-100
```

---

## Inference endpoint

The harness sends every answer and judge call to one OpenAI-compatible endpoint
(`OPENAI_BASE_URL`, key in `OPENAI_API_KEY`): a provider's API directly, or a
proxy such as LiteLLM in front of several providers. ECHOMANCER's own models are
set separately in `stack/.env`; `ECHOMANCER_LLM` and `ECHOMANCER_EMBEDDING` are
required settings with no default.

Example model selections by role. Use the names your endpoint serves; in
`stack/.env` the ECHOMANCER settings take the LiteLLM provider prefix
(`ECHOMANCER_LLM=openai/gpt-4o-mini`).

| Role | Model | Notes |
|---|---|---|
| ECHOMANCER LLM | `gpt-4o-mini` | extraction, routing, CoN |
| ECHOMANCER embed | `text-embedding-3-large` | 3072 dims, matches LME_S frozen config |
| reader (competitive) | `gpt-4o` | the reader of the full-500 LME_S runs since L-25 |
| reader (fast iter) | `gpt-4o-mini` | cheap reader for iteration |
| reader (Claude) | `claude-haiku-4-5` | fast |
| judge | `gpt-4o` | the judge of the full-500 LME_S runs since L-25 |
| judge (alt) | `claude-haiku-4-5` | Claude-native judging |

Quick environment setup for a benchmark run:
```bash
export OPENAI_BASE_URL=https://your-endpoint.example/v1   # your OpenAI-compatible endpoint
export OPENAI_API_KEY=...                                  # your key for that endpoint
export ECHOMANCER_BENCH_ANSWER_MODEL=gpt-4o
export ECHOMANCER_BENCH_JUDGE_MODEL=gpt-4o
```

---

## Model configuration

Set via environment variables (or `stack/.env` for ECHOMANCER internals):

| Variable | Default | Notes |
|---|---|---|
| `ECHOMANCER_BENCH_ANSWER_MODEL` | `gpt-4o-mini` | reader model — what answers from retrieved context |
| `ECHOMANCER_BENCH_JUDGE_MODEL` | `gpt-4o` | judge model — grades whether the answer is correct |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | any OpenAI-compatible endpoint |
| `OPENAI_API_KEY` | — | key for the answer/judge endpoint |
| `ECHOMANCER_BENCH_CONCURRENCY` | `8` | parallel answer+grade workers |
| `ECHOMANCER_BENCH_MAX_ITEMS` | `20` | retrieval depth |

### Use codex-mini as the reader

Fast and cheap for internal iteration; not comparable to gpt-4o-mini published results.

```bash
export OPENAI_BASE_URL=https://api.openai.com/v1
export OPENAI_API_KEY="$OPENAI_API_KEY"
export ECHOMANCER_BENCH_ANSWER_MODEL=codex-mini-latest
export ECHOMANCER_BENCH_JUDGE_MODEL=gpt-4o   # keep judge stable for comparability
```

### Use Claude as the reader (via Anthropic's OpenAI-compatible endpoint)

```bash
export OPENAI_BASE_URL=https://api.anthropic.com/v1
export OPENAI_API_KEY="$ANTHROPIC_API_KEY"
export ECHOMANCER_BENCH_ANSWER_MODEL=claude-haiku-4-5-20251001   # fast + cheap
export ECHOMANCER_BENCH_JUDGE_MODEL=claude-sonnet-5              # or keep gpt-4o with a second key
```

**Note:** LME_S judge scores depend heavily on the judge model. For competitive
comparison use the same judge model (gpt-4o or gpt-5.5) as published leaderboard
entries. Changing the judge model shifts all scores; always log it in RESULTS.md.

### LiteLLM proxy (route both OpenAI and Anthropic through one endpoint)

```bash
export OPENAI_BASE_URL=http://localhost:4000/v1
export OPENAI_API_KEY=sk-litellm
export ECHOMANCER_BENCH_ANSWER_MODEL=claude-haiku-4-5-20251001
export ECHOMANCER_BENCH_JUDGE_MODEL=gpt-4o
```

---

## Checking results

After a run completes, `results/` holds:

```
results/longmemeval_s/frozen-100/
  report.md             # per-type accuracy table
  results.json          # aggregate scores + run config
  graded_context.jsonl  # per-question scores
  answers_context.jsonl # retrieved context + answer text
  ingest_state.json     # completed conversation IDs (for resume)
  ingest_state_adds.jsonl  # adds already written (skipped on retry)
```

Key score: `lme_overall_accuracy` (and per-type: `knowledge_update`, `multi_session`,
`temporal_reasoning`, `single_session_user`, `abstention`).

---

## Common tasks for an agent

**Start a fresh LME_S run:**
1. `cd stack && docker compose -p echomancer-bench-lme up --build -d`
2. `curl -fsS http://localhost:8080/ready` until 200
3. `cd echomancer_bench && uv run echomancer-bench download --benchmark longmemeval_s` (if data missing)
4. Run the LME_S frozen-100 command above
5. `cat ../results/longmemeval_s/frozen-100/report.md`

**Tear down after a run:**
`cd stack && docker compose -p echomancer-bench-lme down -v`

**Run the quick regression gate (subset-3, no data download needed after first run):**
`cd echomancer_bench && uv run echomancer-bench run --benchmark locomo --subset 3 --data-file ../data/locomo10.json --conditions context --out ../results/locomo/frozen-subset3`

**Regrade without re-retrieving:**
`uv run echomancer-bench run --benchmark longmemeval_s --data-file ../data/longmemeval_s_subset100.json --conditions context --inline-dates --stages grade --out ../results/longmemeval_s/frozen-100`

**Run linting / tests:**
```bash
cd echomancer_bench
uv run ruff check src tests
uv run ruff format --check src tests
uv run pytest -q
```

---

## Writing results to RESULTS.md

After each notable run, append a row to the appropriate table in `RESULTS.md` with:
- Run ID (L-N for LME_S, R-N for LOCOMO)
- Date
- Config (ECHOMANCER feature flags)
- Reader model
- Judge model
- Overall accuracy / J score
- Per-type breakdown if noteworthy

Then commit: `git commit -m "results: LME_S L-N <score> (<reader> reader, <judge> judge)"`
