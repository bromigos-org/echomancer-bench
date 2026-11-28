# Agent-Memory Frontier, July–August 2026: Dissection and Next Techniques for ECHOMANCER

> Research notes as of 2026-08-09; superseded where the results ledger (`RESULTS.md`) differs.

*Updated 2026-08-09. The scores and technique claims below are quoted from the
sources cited next to them (arXiv papers, project repositories, vendor pages,
third-party evaluations); none was re-measured here. The appendix lists, claim by
claim, what was read in its source and what was not checked. Self-reported
figures are marked as such.*

**Where ECHOMANCER stands (LME_S, 2026-08-09):**
- **L-25b (best overall at this date; the ledger's best is now L-35 at 75.2%, 2026-08-10, tied by L-37 and L-38):** 73.6% (500 Q, gpt-4o backbone + judge). edu-v2.0 + relation_slots + singleton-only supersession. SSA 98.2%, KU 70.8%, SSU 84.4%, temporal 74.0%, MS 58.7%, SSP 60.0%, abstention 83.3%.
- **L-31 (KU structural fix):** 71.0% overall, **KU 80.6% (+9.8pp confirmed)**. Write-time SUPERSEDES edges + `valid_to IS NULL` Cypher filter for `knowledge_update` route. Regressions: SSA −3.6pp (94.6%), temporal −7.9pp (66.1%), SSU −6.3pp (78.1%), MS −4.2pp (54.5%) — traced to ingest variation, not `knowledge_update` router misclassification (see `RESULTS.md`). Net −2.6pp; L-25b remained best overall at this date.
- KU trajectory: 23.6% → 70.8% → **80.6%** (published figures for other systems: Zep 83.3%, arXiv:2501.13956; Chronos 100%, arXiv:2603.16862; other answer and judge models, not directly comparable)

The prompts and defaults were developed while analysing failures on these same
benchmarks, so these scores are not a held-out measurement.

**LOCOMO (Run 23, 2026-07-04):** Full-LOCOMO, judges gpt-5.5 / gpt-5.4-mini — excl-adv
J 66.9–68.9, in the same range as mem0's published 66.88 (mem0 paper,
arXiv:2504.19413, gpt-4o-mini judge; different judges, not directly comparable).
Highest categories: single-hop (F1 60.9, J 77.0–77.8), temporal J (73.8),
adversarial (83.9). Weakness: open-domain (J 29.2 vs a published 76.60 for Zep,
gpt-4o-mini judge).

---

## 0. Read this first: judge comparability and benchmark integrity

No score in this document is directly comparable to ECHOMANCER's GPT-5.5-judged
results without a judge-sensitivity correction.

**LOCOMO scores are close to the ceiling one audit reports.** An audit by Penfield Labs
([dev.to/penfieldlabs](https://dev.to/penfieldlabs), April 2026) reports that **6.4% of LOCOMO's 1,540 answer keys
are wrong** (99 errors by its count: hallucinated facts, temporal errors, 24
speaker-attribution errors) and that the standard gpt-4o-mini judge **accepts 62.8% of
intentionally wrong-but-topically-relevant answers**. By that count the theoretical maximum is ≈ 93.6.
The 92–94 frontier scores under gpt-4.1-mini are close to that ceiling. MemDelta (arXiv:2606.29914) and "Are We Ready For An
Agent-Native Memory System?" (arXiv:2606.24775) each argue that current
LOCOMO/LongMemEval comparisons carry hidden confounds and no architecture dominates.

**Same-protocol cross-system comparison: Memori Labs** (memorilabs.ai;
gpt-4.1-mini judge, 3-round average), published by the vendor of one of the
systems in the table:

| System | Overall | Single-Hop | Multi-Hop | Open-Domain | Temporal |
|---|---|---|---|---|---|
| Memori | 81.95% | 87.87% | 72.70% | 63.54% | 80.37% |
| Zep | 79.09% | 79.43% | 69.16% | **73.96%** | 83.33% |
| LangMem | 78.05% | 74.47% | 61.06% | 67.71% | 86.92% |
| Full-context | 87.52% | 88.53% | 77.70% | 71.88% | 92.70% |
| Mem0 | 62.47% | 62.41% | 57.32% | 44.79% | 66.47% |

Zep's open-domain 73.96% in that comparison is close to the 76.60 figure cited
in other ECHOMANCER docs, so ECHOMANCER's open-domain gap is unlikely to be a protocol
artifact.

**LongMemEval_S is the primary benchmark here.** 500 questions, stable gpt-4o judge,
public leaderboard, 5 meaningful axes (knowledge-update, multi-session, temporal
reasoning, single-session variants, abstention). This is ECHOMANCER's primary
optimization target.

---

## 1. LongMemEval_S — the leaderboard that matters (as of 2026-07-29)

*Sources: [agentmemorybenchmark.ai](https://agentmemorybenchmark.ai) for the entries it reports reproducing; the cited papers and vendor pages
for the rest. The entries use different answer models, judge models and protocols, so the scores are
not directly comparable across sources or with ECHOMANCER's.*

**Reproduction reported by [agentmemorybenchmark.ai](https://agentmemorybenchmark.ai):**

| System | Score | Notes |
|---|---|---|
| hindsight / Vectorize | **94.6%** (473/500) | Reproduction reported by agentmemorybenchmark.ai; local mode |
| hybrid-search (baseline) | **74.0%** | Reproduction reported by agentmemorybenchmark.ai; baseline |

**Self-reported or paper-reported:**

| System | Score | Source | Notes |
|---|---|---|---|
| Chronos High (PwC, arXiv:2603.16862) | **95.6%** | Self-reported | Claude Opus 4.6 generator |
| Mastra OM (gpt-5-mini) | **94.87%** | Self-reported (mastra.ai/research/observational-memory) | gpt-5-mini generator; Chronos paper cites Mastra at 92.8% (different config) |
| SmartSearch (arXiv:2603.15599) | **88.4%** | Self-reported | GPT-4.1-mini backbone |
| Memora (arXiv:2602.03315) | **87.4%** | Self-reported | GPT-4.1-mini backbone |
| EMem-G (arXiv:2511.17208) | **84.9%** | Self-reported | GPT-4.1-mini backbone |
| Mastra OM (gpt-4o) | **84.8%** | Chronos paper (arXiv:2603.16862) | GPT-4o backbone |
| EverMemOS | **83.0%** | SmartSearch paper (arXiv:2603.15599) | Figure as given in that paper |
| Oracle (full-context, GPT-4o) | **60.2%** | Original LME paper (arXiv:2410.10813) | GPT-4o as both answer model and judge |
| TiMem (arXiv:2601.02845) | **79.0%** | Self-reported | GPT-4o backbone |
| CoM (arXiv:2601.14287) | **76.4%** | Self-reported | Qwen3-32B backbone — not directly comparable to GPT-4o-family |
| HyMem (arXiv:2602.13933) | **75.0%** | Self-reported | Backbone unspecified |
| Nemori (arXiv:2508.03341) | **74.6%** | Self-reported | GPT-4.1-mini backbone |
| LiCoMemory (arXiv:2511.01448) | **73.8%** | Self-reported | GPT-4o-mini backbone |
| MemOS | **73.1%** | TiMem paper (arXiv:2601.02845) | GPT-4o backbone |
| ENGRAM (arXiv:2511.12960) | **71.4%** | Self-reported | |
| Zep (arXiv:2501.13956) | **71.2%** | Self-reported | GPT-4o backbone; KU 83.3%, Multi-session 57.9%, Temporal 62.4% |
| **Mem0** | **67.6%** | TiMem paper (arXiv:2601.02845, 3rd-party) | GPT-4o backbone |
| ECHOMANCER L-23 | **69.8%** | This campaign | Full 500-Q, Claude-Sonnet-4-6 backbone + judge; 2026-07-31 |
| ECHOMANCER L-25 | **72.4%** | This campaign | edu-v2.0 + relation_slots; completed 2026-08-05 |
| **ECHOMANCER L-25b** | **73.6%** | This campaign | + singleton-only supersession; gpt-4o backbone + judge; 2026-08-06; best at this document's date |
| **ECHOMANCER L-35** | **75.2%** | This campaign | Full 500-Q, gpt-4o backbone + judge; 2026-08-10; tied by L-37 and L-38; the ledger's best (added from `RESULTS.md`) |

**Knowledge-update is the clearest performance divide.** Chronos reports 100%
KU (arXiv:2603.16862); its event calendar structure makes temporal supersession
deterministic. ECHOMANCER's smoke test confirmed that KU is its weakest axis: the
superseded value was returned instead of the updated one.

**mem0 figure used here (2026-07-29):** 67.6%, as evaluated with GPT-4o in the
TiMem paper (arXiv:2601.02845).

---

## 2. Mnemis (Microsoft) — dual-route retrieval on hierarchical graphs

*Source: arXiv:2602.15313 (v2 2026-04-10), stated ACL 2026. Neo4j substrate,
partial code release.*

**Architecture:** System-1 (BM25 + embedding, RRF, per-type ranking) runs
**in parallel** with System-2 (LLM top-down traversal of a hierarchical category
graph) — NOT an escalation cascade. Results unioned and reranked by
Qwen3-Reranker-8B (ablation: 0.6B costs ≤0.7 pts).

**Category graph (System-2):** built bottom-up from entities, 3 principles —
minimum concept abstraction, many-to-many parent mapping (explicitly contrasts
GraphRAG's single-parent communities), compression-efficiency constraint. At
query time, LLM walks top-down, selects branches, retrieves all entities + edges
from relevant leaves — no top-k limit. Rebuilt periodically (incremental
maintenance is future work).

**Scores (gpt-4.1-mini judge, adversarial excluded):** 93.3 overall / 91.8
multi-hop / 90.3 temporal / 82.3 open-domain / 96.2 single-hop. GPT-4o-mini
backbone: 89.8. Same-table baselines: Full-context 80.6, EverMemOS 92.3, mem0 66.3.

**Adversarial (from the released raw metrics JSON; not in the paper body and not
verified here):** System-2's adversarial score is **34.3%**. Broad retrieval
trading away abstention is the tradeoff ECHOMANCER has already navigated: Run 16
(directed bridge traversal) showed the same pattern at smaller scale. ECHOMANCER's
adversarial score is higher; Mnemis's open-domain and multi-hop scores are higher
(different judges, so not directly comparable).

**Key ablation:** System-1 RAG 73.8 → +graph 89.1 → +System-2 **93.3**. System-2
alone: 87.7 (weakest on temporal: 78.5 — the graph route alone doesn't help
temporal, which is the dedicated BM25-hybrid route). Net gain from System-2 global
selection: **+4.2 overall**.

**Relevance for ECHOMANCER:** Mnemis and ECHOMANCER share the Neo4j substrate. The
System-2 concept layer maps onto ECHOMANCER's dormant graph-QA path + the new
community graph feature. The key insight: *global/hierarchical structure unioned
with vector retrieval*, not escalation or routing alone.

---

## 3. EverMemOS — MemCells, scenes, and agentic retrieval

*Source: arXiv:2601.02163.*

**MemCell structure:** (Episode, AtomicFacts, Foresight[t_start,t_end], Metadata).
Foresight carries temporal validity intervals — the missing piece in ECHOMANCER's
fact model. Scene grouping via incremental centroid clustering (zero LLM cost).

**Retrieval pipeline:** Hybrid dense + BM25 (RRF k=60) over atomic facts → scene
selection → Qwen3-Reranker-4B → date filter (foresight validity window) →
**agentic sufficiency check** → if insufficient: 2–3 complementary queries using
entity_pivot, temporal_calculation, concept_expansion, or HyDE strategies. Fires
on **31.0% of LoCoMo queries**.

**Scores (gpt-4.1-mini, 3-judge avg):** 93.05 overall / 91.84 multi-hop / 89.72
temporal / 76.04 open-domain. LongMemEval-S: **82.00–83.00**, with knowledge-update
89.74 as standout.

**Critical distinction from Run 4 (LLM recall filter, rejected):** EverMemOS's
sufficiency+rewrite is a *recall play* (adds new queries) not a *precision play*
(discards candidates). Our recall filter discarded 84% of candidates and added
6–7 s latency with no accuracy gain. The query rewrite is orthogonal.

---

## 4. Chronos (PwC) — event calendar and 100% knowledge-update

*Source: arXiv:2603.16862, which reports 100% on LongMemEval_S knowledge-update.*

**Dual-calendar architecture:**
- **Event calendar:** (subject, verb, object, start_datetime, end_datetime,
  lexical_aliases[2–4 paraphrases]) tuples extracted per conversation.
- **Turn calendar:** raw text + session metadata.

**Multi-resolution temporal normalization:** explicit ISO 8601 → preserved;
relative expressions (yesterday, last month) → calculated from session timestamps;
ambiguous → stored as ranges.

**Dynamic retrieval guidance:** before retrieval, the LLM generates tailored
search guidance for the query (which events and entities to pay attention to,
and whether the most recent one matters) rather than using the raw query directly.
The Chronos paper credits this for part of its result (not ablated separately).

**Why 100% knowledge-update:** the event calendar separates state changes into
discrete (subject, verb, object, time) tuples. When a user changes jobs, the
event "resigned from X" appears as a new entry with a later timestamp — Chronos
selects the most recent event for that (subject, verb cluster) deterministically
at read time, not via LLM judgment.

**LongMemEval_S KU figures:** Chronos High 100% (Claude Opus 4.6),
Mastra OM 96.2% (gpt-5-mini), Chronos Low 96.15%,
Mastra OM (gpt-4o) 85.9%, Zep 83.3%. Different answer and judge models; not
directly comparable.

**ECHOMANCER gap:** ECHOMANCER's extracted facts have `event_date` but no temporal
validity interval (`valid_from/valid_to`). When a user changes location, the new
and old facts coexist with no link. Read-time supersession (`ECHOMANCER_READ_SUPERSESSION_ENABLED`)
is approximate; the smoke test confirmed it returns the old value on the LME KU test.
(Since L-31 the ledger records write-time `SUPERSEDES` edges and a `valid_to` filter
on the `knowledge_update` route.)

---

## 5. agentmemory — 96.2% LME_S (self-reported) with six retrieval signals

*Source: the [agentmemory](https://github.com/JordanMcCann/agentmemory) repository.
Self-reported; gpt-4o judge, seed=42.*

**Six parallel weighted retrieval signals:**

| Signal | Weight | Implementation |
|---|---|---|
| Semantic similarity | 0.30 | HNSW, all-mpnet-base-v2 |
| Lexical (BM25) | 0.12 | SQLite FTS5 |
| Graph spreading activation | 0.18 | KG traversal with activation decay |
| Activation (recency + frequency) | 0.18 | Time-decayed access count |
| Node importance | 0.10 | Calibrated confidence score |
| Temporal proximity | 0.12 | Gaussian decay from query's implied time |

Cross-encoder reranker: ms-marco-MiniLM-L-6-v2 (local, fast).

**Finding from the repository's ablation notes (self-reported):** Replacing approximate HNSW with exact KNN
*reduced* score from 96.2% to 95.2%. HNSW explores neighborhoods (approximate
nearest-neighbor traversal explores node-neighborhood beyond strict top-k) that
exact retrieval misses — effectively adding graph-traversal signal to dense search
at no extra cost.

**Knowledge-update:** Prompt engineering that distinguishes intent/hypothesis
("thinking about buying X") from established fact ("I own X"). No structural
validity intervals.

**Spreading activation:** After seeding from top-k similar nodes, activation
propagates to neighbors with decay coefficient — the BFS/spreading-activation
alternative to ECHOMANCER's graph-QA fusion. Lower engineering cost than Mnemis's
hierarchical category graph.

---

## 6. Mastra Observational Memory — periodic reflector for supersession

*Source: mastra.ai/research/observational-memory. gpt-4o judge, gpt-5-mini generator.*

**Architecture:** Every observation carries (observed_time, referenced_time,
relative_time_expression) — a three-timestamp design. A background *Reflector*
periodically consolidates the observation store: merges near-duplicates and marks
superseded observations with explicit links (keeps originals, never deletes).

**96.2% KU result** (self-reported), which Mastra credits to two mechanisms: (1) temporal anchoring (all three
timestamp types preserved per fact), (2) the Reflector that marks obsolete facts
before query time so the retriever never surfaces them.

**ECHOMANCER implications:** This is the "append-only + read-time recency" design
that arXiv:2606.01435 argues for ("Don't Ask the LLM to Track Freshness" reports deterministic
newest-wins at 94.8% on FactConsolidation vs 7.0% for Zep's bi-temporal invalidation), extended with a
background consolidation pass. Both the append-only design and the consolidation
schedule exist in ECHOMANCER — the missing piece was `valid_from/valid_to` timestamps
on facts and explicit `SUPERSEDES` edges in the graph (`valid_to` and `SUPERSEDES`
edges were added in L-31).

---

## 7. New papers, July 5–17, 2026

| Paper | arXiv | Finding | ECHOMANCER relevance |
|---|---|---|---|
| MemCon | 2607.13591 | Tabular contextual bandit for adaptive memory management (when to retrieve, inject, consolidate). Zero extra LLM calls, ~15 pp gains on ALFWorld/GAIA/ScienceWorld. | Research direction: RL-based routing. Not directly applicable to QA benchmarks yet. |
| Learning User-Aware Recall | 2607.00017 | Personalized retrieval for long-term memory; evaluates on LOCOMO and LME_S; ColBERT as baseline (underperforms learned personalized approach). | Personal signal (recency + frequency + user-affinity) improves recall beyond generic similarity. ECHOMANCER's activation signal (per the agentmemory recipe, §5) is the low-cost proxy. |
| A-TMA | 2607.01935 | State-aware memory failure taxonomy. | Diagnostic vocabulary for our open-gap analysis. |
| Memory in the Loop | 2607.05690 | In-process retrieval as extended working memory within the reasoning loop. | Relevant if ECHOMANCER moves to agent-loop integration; not a QA benchmark change. |
| AutoMem | 2607.01224 | Automated learning of memory as a cognitive skill. | Research direction, no benchmark result yet. |
| "Is Grep All You Need?" | 2605.15184 | Reports that inline BM25 (grep) **outperforms** inline vector search for every harness-model pair on LongMemEval. Not a "drop vector" result — it means BM25 is at minimum a co-equal signal. | Read at the time as the strongest evidence that ECHOMANCER's hybrid BM25+dense path should be routed more aggressively, not just for temporal queries. Since measured: L-20 (hybrid on the single_hop route) was neutral and L-39 (2× lexical RRF weight) was rejected. |
| LongMemEval-V2 | 2605.12493 | V2 evaluates **web agent trajectory memory** (static state, dynamic tracking, workflow knowledge) — 5 entirely different categories. NOT a conversational memory benchmark evolution. | Do not conflate with LME_S. Ignore for ECHOMANCER's current target. |

---

## 8. Zep / Graphiti — open-domain via community subgraph

*Source: arXiv:2501.13956.*

**Three-layer architecture:**
1. Episodes (raw text, `valid_at`)
2. Semantic entities (extracted facts + KG relationships, bitemporal)
3. **Community subgraph:** LLM-abstracted clusters of strongly connected entities
   with natural-language summaries

**Community detection** uses label propagation over entity-entity edges (not Leiden
— more suitable for dynamic incremental updates). For each community, an LLM summary
is generated: "User's professional context: software engineer at X, transitioning to
Y tech stack, recently attended Z conference."

**Why communities close open-domain:** When a query matches no specific fact with
high confidence ("What does Alice usually talk about?"), community summaries are
retrieved by embedding similarity. The query has semantic overlap with the community
summary even when it has low overlap with individual facts.

**Zep's open-domain score (73.96% in the Memori Labs comparison, ~76.60 in the
published figure)** vs mem0's 44.79% under the same judge is consistent with this
mechanism: a ~30 pp open-domain gap while other categories are much closer. There
is no direct ablation.

**ECHOMANCER implementation path:** `community_graph.py` (in ECHOMANCER) adds:
- Weakly-connected component detection (BFS in Python, no Neo4j GDS needed)
- LLM summary generation per component
- `:Community` nodes + `:MEMBER_OF` edges written to Neo4j
- Read-path integration: community summaries added to context for
  aggregative/open-domain-classified queries

---

## 9. Ranked next techniques for ECHOMANCER (updated July 2026)

*The ranking below is as written in July 2026. T1–T5 have since been measured;
each item's **Ledger status** line says what `RESULTS.md` records. T6 and T7 have
no run in the ledger.*

### T1. Community subgraph for open-domain retrieval
- **Mechanism:** Detect weakly-connected components among `:Entity` nodes per
  scope (BFS, no GDS required); generate one LLM summary per community; embed
  and store as `:Community` nodes; add community summaries to context for
  aggregative and open-domain-routed queries.
- **Evidence:** Zep/Graphiti architecture; the Memori Labs comparison shows a ~30 pp
  open-domain gap between Zep and mem0 (attributing it to the community layer is an
  inference, not an ablation).
- **Expected gain:** open-domain J 29.2 → 50+ (if the community pattern transfers
  from Zep to ECHOMANCER on LME_S). Multi-session may also improve.
- **Cost:** **medium** — community_graph.py is already written;
  backend integration and operator route (POST /v1/communities/rebuild) remain.
- **Config:** run25.yaml (`echomancer_community_graph_enabled: true`).
- **Ledger status:** measured and rejected. L-2 (100-question subset, community
  graph together with query rewrite): 68.0% vs L-0 76.0%. L-27 (full 500-Q,
  `ECHOMANCER_COMMUNITY_GRAPH_ENABLED=true`): 73.4%, −0.2pp vs L-25b, with
  single-session-assistant and multi-session regressions. LME_S has no
  open-domain category, so the expected open-domain gain was not measured there.

### T2. Temporal validity intervals + explicit supersession edges
- **Mechanism:** Extend the fact schema with `valid_from` / `valid_to` fields
  populated by the edu-v1 extractor when it detects stateful facts (jobs, locations,
  relationships with clear start/end language). Write `(:Fact)-[:SUPERSEDES]->(:Fact)`
  edges when a new fact contradicts an existing one for the same entity+slot.
  At read time, filter/boost by validity window.
- **Evidence:** Chronos 100% KU (arXiv:2603.16862); Mastra 96.2% KU; arXiv:2606.01435
  (deterministic newest-wins: 94.8% FactConsolidation). LME smoke test confirmed
  ECHOMANCER returns superseded values on KU questions.
- **Expected gain:** LME_S knowledge-update from near-0% baseline toward 80–95%.
- **Cost:** **medium** — extractor prompt change (edu-v2), schema migration, Cypher
  filter changes.
- **Ledger status:** shipped. `relation_slots` supersession (L-25, L-25b) and
  write-time `SUPERSEDES` edges with a `valid_to IS NULL` filter on the
  `knowledge_update` route (L-31). KU: 23.6% (L-23) → 70.8% (L-25b) → 80.6% (L-31).

### T3. LLM reranker over the fused candidate pool
- **Mechanism:** After dense+hybrid retrieval and before the item-budget cut,
  run the existing `echomancer_rerank_enabled` listwise reranker over the top-50
  candidates. Already coded.
- **Evidence:** Mnemis (Qwen3-Reranker-8B: RAG 73.8 → +graph+fusion 89.1; ablation
  shows reranker size barely matters — 0.6B costs ≤0.7 pts); EverMemOS
  (Qwen3-Reranker-4B); agentmemory (ms-marco-MiniLM-L-6-v2).
- **Expected gain:** retrieval is the LME_S bottleneck (full-context 0.606 vs oracle
  0.870); reranking improves which candidates make it to the reader. LME_S is the
  right benchmark — LOCOMO is too saturated to measure this.
- **Cost:** **low** — coded, just needs a run. Config: run24.yaml.
- **ECHOMANCER bench:** run LME_S 100-instance frozen subset with and without reranker;
  measure per-type accuracy delta.
- **Ledger status:** measured on the 100-question subset. L-1 (LLM reranker,
  gpt-4o-mini, cap 50): 73.0% vs L-0 76.0%, temporal −15.8pp,
  single-session-user +20pp. L-4d (reranker without supersession, fresh ingest):
  67.0%. The ledger concludes from L-4d that the reranker must be route-aware;
  L-4-v2 and L-5-v2 use route-aware reranking.

### T4. Multi-query rewrite on insufficient retrieval
- **Mechanism:** When sufficiency check fires (context insufficient), emit 2–3
  complementary queries (entity_pivot, temporal_calculation, concept_expansion,
  HyDE) and RRF-fuse with original retrieval. EverMemOS fires on 31% of queries.
  Already coded in `query_rewrite.py`.
- **Evidence:** EverMemOS (arXiv:2601.02163, prompts public). Distinct from
  rejected Run 4 filter (precision play vs this recall play).
- **Expected gain:** multi-hop (entity_pivot = hop-2 bridge lookup) and open-domain
  (concept_expansion); adversarial protected by sufficiency check gating.
- **Cost:** **medium** — query_rewrite.py is written; backend integration needed.
  Config: run25.yaml (`echomancer_sufficiency_check_enabled + echomancer_query_rewrite_enabled`).
- **Ledger status:** measured on the 100-question subset. Global sufficiency check
  (L-6): 74.0%, temporal −10.6pp. Adding query rewrite (L-7): 70.0%, net negative.
  Sufficiency scoped to the `unanswerable_risk` route (L-8): 76.0%. Separately, a
  harness-side multi-query expansion for aggregative multi-session questions was
  kept in L-32 (together with an enumeration-clause fix: multi-session +5.0pp).

### T5. "Is Grep All You Need?" — extend BM25 to non-temporal routes
- **Mechanism:** arXiv:2605.15184 reports that BM25 outperforms vectors on LME for every
  model pair. ECHOMANCER already has `echomancer_hybrid_retrieval_enabled` (BM25+dense, RRF).
  Run 6 shows it helps temporal (+7.8 temporal) but hurts multi-hop (-5.4) when
  global. The routing table already applies hybrid to temporal only. The open question:
  does hybrid on aggregative/single-hop routes help or hurt on LME_S (which is a very
  different document distribution from LOCOMO)?
- **Evidence:** arXiv:2605.15184 (LME_S-specific); EverMemOS RRF k=60 over atomic facts;
  Mnemis (System-1 BM25); agentmemory (FTS5 weight 0.12).
- **Expected gain:** all categories on LME_S (LOCOMO measurement is not transferable);
  temporal already covered by routing.
- **Cost:** **low** — route table change; test as a config variant on LME_S.
- **Ledger status:** measured. L-20 (hybrid extended to the `single_hop` route,
  100-question subset): neutral, no model answer changed; kept in code. L-39
  (`ECHOMANCER_RRF_LEXICAL_WEIGHT=2.0`, full 500-Q): 74.0%, −1.2pp vs L-38, rejected.

### T6. Dynamic retrieval guidance per query (Chronos pattern)
- **Mechanism:** Before retrieval, one cheap LLM call generates tailored search
  guidance (which kinds of events, categories and attributes to pay attention to
  for this query). Use guidance as the retrieval
  query in addition to or instead of the raw query.
- **Evidence:** Chronos credits dynamic prompting for a meaningful fraction of its
  LME_S lead (mechanism, not ablated separately). Similar to HyDE but targeted.
- **Expected gain:** all categories; especially KU (guidance can emphasize recency).
- **Cost:** **low** — one prompt + one LLM call per query; routing can scope it
  to categories where raw queries are underspecified (open-domain, aggregative).

### T7 (watch): Spreading activation over the entity graph
- **Mechanism:** After seeding from top-k similar entities, propagate activation
  to graph neighbors with a decay coefficient (BFS with weights). Return activated
  nodes as additional context candidates. agentmemory weight 0.18.
- **Evidence:** agentmemory 96.2% LME_S, self-reported (spreading activation is one
  of six signals). HNSW approximate neighborhood traversal implicitly does a version
  of this.
- **Expected gain:** multi-hop (bridges through shared entities). Less targeted than
  directed bridge traversal (Run 16, rejected on LOCOMO) but LOCOMO and LME_S have
  different multi-hop distributions.
- **Cost:** **medium** — graph traversal in Python or Cypher; new code path.

**Explicit non-recommendations (unchanged):**
- Chasing LOCOMO ≥92 (close to the benchmark's ceiling, see §0)
- Adopting LongMemEval-V2 as a target (it measures web agent trajectories, not
  conversational memory)
- Mnemis-style full hierarchical-category *periodic rebuild* (our community graph
  uses lazy per-scope updates, not global periodic rebuilds — better fit for a
  live service)
- Memory-R2 RL extractor (arXiv:2605.21768; no released checkpoints, 2 LoCoMo
  conversations of training data)

---

## 10. New papers — post July 15, 2026

Papers that arrived after the initial July 17 sweep and inform L-31+.

### arXiv:2607.26520 — Graph-Native Bitemporal Memory Store (July 29)
- **Core idea:** Neo4j-native bitemporal model. Each memory is an immutable identity
  node with versioned content nodes carrying two time intervals: `valid_time` (when true
  in the world) and `transaction_time` (when recorded). Write-time semantic edges between
  related memories (`SUPERSEDES`, `REFERENCES`) make cross-session linking structural.
- **Relevance:** Direct blueprint for L-31. The `valid_time.end IS NULL` filter at query
  time is exactly `f.valid_to IS NULL` in ECHOMANCER's Cypher. We implement the core pattern
  (write-time SUPERSEDES + valid_to filter) without the full dual-timeline overhead.
- **L-31 use:** This paper describes the structural approach L-31 implements.

### arXiv:2608.04746 — Scrub Jay Episodic Memory (August 4)
- **Core idea:** Per-memory perishability score π_i and utility horizon τ_i in a
  What-Where-When tuple. Retrieval scoring is query-adaptive; stale facts decay below
  fresh ones as a function of time × volatility. Introduces TGT (Temporal Generalization
  Test) benchmark.
- **Relevance:** Complements L-31 — instead of binary `valid_to IS NULL`, per-memory
  temporal decay would provide gradient ranking (facts don't flip from "active" to "dead"
  instantly; they decay toward irrelevance). Addresses cases where relation_slots
  doesn't cover (e.g., preferences that gradually change).
- **Timing:** Watch as a potential L-33 technique if L-31 shows remaining KU failures
  from facts without relation_slots coverage.

### arXiv:2608.00009 — AgentMemBench (August 2026)
- **Core idea:** Controlled comparison of 5 memory strategies under identical conditions
  on LoCoMo and MSC. The paper reports graph-based episodic memory (GEM) + compression-based
  summarization (CBS) as the strongest combination for multi-session tasks.
- **Relevance:** Directly addresses our 57.9% MS gap. GEM = structured graph retrieval
  (what we already have), CBS = periodic background summarization across sessions (we
  don't have this). Multi-session count questions
  would benefit from CBS pre-computing cross-session aggregates.
- **L-32 use:** CBS is the right design for MS improvement; EverMemOS multi-query
  expansion is the lighter-weight implementation-first approach.

### arXiv:2607.21962 — Ground Truth First (July 24)
- **Core idea:** Plants facts with per-fact validity intervals and volatility classes
  (highly-perishable vs. stable), generates questions from them. Inverts the benchmark
  pipeline: ground truth → questions, not conversations → ground truth.
- **Relevance:** The volatility taxonomy (singleton vs. additive) is exactly
  `is_singleton_relation_class()` in ECHOMANCER's supersession logic. Validates our design
  choice for which facts participate in write-time SUPERSEDES.

### arXiv:2607.16848 — Beyond Memory Leaderboards (July 18)
- **Core idea:** Retrieval budget (context tokens per query) varies wildly across systems.
  The paper reports that Graphiti wins one benchmark using 2.6M chars/query and that under
  budget control the gap disappears. Top-leaderboard scores are not directly comparable to
  ECHOMANCER's eval.
- **Relevance:** Contextualizes the 21pp gap to Chronos/SOTA. Some of that gap is
  methodology/budget, not pure architecture. Does NOT mean the gap is illusory — the
  structural techniques (SUPERSEDES, event calendar) are real — but it means reaching
  84-85% may close more of the EFFECTIVE gap than the raw numbers suggest.

---

## 11. Benchmark posture (updated 2026-08-09)

**Primary target: LongMemEval_S** (500 questions, stable gpt-4o judge, 5 axes
that map directly to our gaps). Full 500 is the competitor comparison. At this
document's date L-25b was the best overall (73.6%) and L-31 the best KU (80.6%);
the ledger has since recorded 75.2% overall at L-35 (2026-08-10, tied by L-37 and
L-38) and KU 84.7% at L-38 (2026-08-13).

**Key LME_S axes for ECHOMANCER (L-31 measured 2026-08-09):**
- **Knowledge-update (80.6% L-31, was 70.8% L-25b):** write-time SUPERSEDES structural fix delivered +9.8pp. Gap to Zep's published 83.3%: 2.7pp; Chronos reports 100% (other answer and judge models, not directly comparable). L-31 net was −2.6pp overall due to regressions, which the ledger traces to ingest variation rather than router misclassification.
- **Single-session-assistant (94.6% L-31, was 98.2% L-25b):** regressed in L-31 (−3.6pp); L-25b remains the SSA high-water mark.
- **Multi-session (54.5% L-31, was 58.7% L-25b):** regressed in L-31 (−4.2pp). Multi-query expansion was the next lever (since measured as L-32: multi-session 59.5%, +5.0pp vs L-31); the EverMemOS paper reports its approach firing on 31% of queries.
- **Temporal-reasoning (66.1% L-31, was 74.0% L-25b):** regressed in L-31 (−7.9pp). Largest single regression.
- **SSP (63.3% L-31, was 60.0% L-25b):** improved +3.3pp in L-31.
- **Abstention (83.3%):** stable across L-25b/L-31.

**LOCOMO subset-3:** Keep as the regression gate at Run 18 config (~71 reproducible
level). Never report subset-3 as a competitive claim. Run 23 is the competitive
baseline (66.9–68.9 J excl-adv, in the range of mem0's published 66.88).

**Evidence-recall@k instrumentation:** Every frontier ablation is retrieval-side.
ECHOMANCER currently cannot see whether LME_S misses are retrieval failures or synthesis
failures. This instrumentation is a prerequisite for trusting any new retrieval lever.

**MemoryArena** (arXiv:2602.16313): Quarterly smoke test once the service has an
agent-facing API. Rule-based scoring (no judge) avoids judge variance, but its
costs don't fit an inner optimization loop.

---

## Appendix: source-check ledger

Status key: **AS REPORTED** — the cited source states this; it was read there, not
re-measured here. **SELF-REPORTED** — stated only by the system's own authors or
vendor. **NOT VERIFIED HERE** — not checked beyond what the note says.
**NOT SUPPORTED** — the cited source says otherwise. **INFERENCE** — our reading,
with no direct evidence.

| Claim | Status | Notes |
|---|---|---|
| agentmemory 96.2% LME_S | SELF-REPORTED | GitHub repository (§5), gpt-4o judge, seed=42 |
| Chronos 95.60% LME_S, 100% KU | AS REPORTED | arXiv:2603.16862, full category table |
| Mastra 96.2% KU | SELF-REPORTED | mastra.ai/research/observational-memory, gpt-4o judge |
| Zep 73.96% open-domain (Memori) | AS REPORTED | memorilabs.ai comparison (published by the vendor of Memori), gpt-4.1-mini |
| Mem0 66.88 LOCOMO (mem0 paper, gpt-4o-mini judge) | AS REPORTED | Memori Labs shows 62.47% on gpt-4.1-mini; different judges, not directly comparable |
| LOCOMO ceiling ~93.6% | AS REPORTED | Penfield Labs audit ([dev.to/penfieldlabs](https://dev.to/penfieldlabs)), April 2026; it counts 99 answer-key errors |
| LME-V2 is conversational memory evolution | NOT SUPPORTED | arXiv:2605.12493: V2 measures web agent trajectory memory |
| HippoRAG 3 | NOT FOUND | Only HippoRAG 1 (2024) and 2 (2025) were found |
| EverMemOS sufficiency fires on 31% of queries | AS REPORTED | eval code + paper §3.5 |
| MemCon 2607.13591 published July 15 | AS REPORTED | arXiv |
| Mnemis adversarial 34.3% | NOT VERIFIED HERE | Raw metrics JSON, not in paper body |
| Spreading activation is one of agentmemory's six signals | AS REPORTED | GitHub ablation notes (§5) |
| "Is Grep All You Need?" BM25 > vectors on LME | AS REPORTED | arXiv:2605.15184 |
| Zep community layer explains open-domain gap | INFERENCE | No direct ablation; the ~30 pp gap in the Memori Labs comparison is consistent with the community layer being the difference |
| arXiv:2607.26520 — bitemporal SUPERSEDES pattern for KU | AS REPORTED | Paper published July 29; describes Neo4j bitemporal with write-time semantic edges; `valid_time.end IS NULL` filter is the exact pattern implemented in L-31; measured KU gain +9.8pp (70.8%→80.6%) |
| arXiv:2607.21962 — singleton/additive volatility taxonomy | AS REPORTED | Paper published July 24; "highly-perishable vs. stable" maps directly to ECHOMANCER `is_singleton_relation_class()` |
| arXiv:2608.04746 — Scrub Jay perishability scoring | NOT VERIFIED HERE | Published August 4; TGT benchmark results not reproduced here; per-memory decay mechanism described in detail |
| arXiv:2608.00009 — AgentMemBench GEM+CBS superiority | NOT VERIFIED HERE | Published August 2026; CBS for cross-session aggregation not reproduced here |
| arXiv:2607.16848 — retrieval budget differs widely across leaderboard systems | AS REPORTED | Published July 18; the paper reports Graphiti at 2.6M chars/query vs a controlled 73K, and that the gap disappears under budget control |
