# Greplica Reading List

A guide to the concepts behind Greplica — a hybrid-retrieval, knowledge-graph memory
system for coding agents. Start with the Essentials to get the whole picture; drop into
the Deep Dives when you want depth on a specific layer.

---

## Part 1 — Start Here (The Essentials)

Read these seven in order. Together they explain everything the tool does, end to end,
without drowning you. Each maps to one layer of the architecture.

1. **[Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)** — What an agent harness *is*: the augmented LLM, the agentic loop, tools. The mental model for everything else.
2. **[AGENTS.md — the open standard](https://agents.md/)** — Greplica's starting premise: a short always-read instruction file. Greplica is "the searchable rest of it."
3. **[Claude Code Hooks reference](https://code.claude.com/docs/en/hooks)** — How tools and hooks plug into a harness, the event lifecycle, and the stdin/exit-code contract Greplica's hooks implement.
4. **[MemGPT / Letta — LLMs as operating systems](https://arxiv.org/abs/2310.08560)** — The tiered-memory idea (in-context vs. external store) that justifies Greplica's whole design.
5. **[What is a knowledge graph? (Neo4j)](https://neo4j.com/blog/what-is-knowledge-graph/)** — Nodes, edges, and typed relationships — Greplica stores memory as Components / Flows / Claims / Edges.
6. **[Hybrid search: BM25 + dense retrieval, fusion explained](https://mbrenndoerfer.com/writing/hybrid-search-bm25-dense-retrieval-fusion)** — How Greplica ranks: combining keyword (BM25), semantic (embeddings), and exact-match signals.
7. **[Cohere — What are embeddings?](https://cohere.com/llmu/what-are-embeddings)** — The vectors that power semantic search, the bottom layer of retrieval.

> After these seven you'll understand the full data flow:
> **harness → hook → graph memory → hybrid retrieval → embeddings.**

---

## Part 2 — Deep Dives

Grouped by layer. Dip in wherever you want more depth.

### Agent harnesses & the `AGENTS.md` model
*(Greplica installs into Codex, Claude Code, OpenCode, OpenHands)*

- [AGENTS.md: a research-backed guide](https://asdlc.io/practices/agents-md-spec/) — why short-file + queryable-memory is the right split.
- [AGENTS.md complete deep dive](https://prpm.dev/blog/agents-md-deep-dive)
- [OpenHands (formerly OpenDevin) paper](https://arxiv.org/abs/2407.16741) — the event-stream/runtime model Greplica's OpenHands runner plugs into.
- [Cognition — Don't build multi-agent systems / context engineering](https://cognition.ai/blog/dont-build-multi-agents) — why persistent shared context across turns matters.

### Tools & hooks: lifecycle and execution
*(Greplica registers `UserPromptSubmit` + `Stop`, parses JSON over stdin, spawns a detached lease-locked worker)*

- [Claude Code Hooks: all lifecycle events](https://claudefa.st/blog/tools/hooks/hooks-guide) — per-session / per-turn / per-tool-call cadences.
- [Deterministic enforcement across the tool lifecycle](https://hidekazu-konishi.com/entry/claude_code_hooks_complete_guide.html) — *why* hooks exist vs. asking the model nicely.
- [claude-code-hooks-mastery (GitHub)](https://github.com/disler/claude-code-hooks-mastery) — runnable examples of every event.
- [Anthropic — Tool use / function calling](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview) and the [Model Context Protocol (MCP) spec](https://modelcontextprotocol.io/) — how harnesses expose tools.
- [Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — the lease/lock pattern behind Greplica's `WorkerLease`.

### Knowledge graphs & versioned memory
*(Components/Flows/Claims/Edges/Sources, with git-like commits, scopes, and proposals)*

- [Knowledge Graphs — Hogan et al., 2021 (open-access survey)](https://arxiv.org/abs/2003.02320) — the definitive reference.
- [RDF 1.1 Primer](https://www.w3.org/TR/rdf11-primer/) — the (subject, edge, object) property-graph model.
- [Datomic — the database as a value (immutable facts)](https://www.infoq.com/articles/Datomic-Information-Model/) — append-only, time-versioned facts, mirroring `MemoryCommit`.
- [Git internals — the commit/DAG object model](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) — the parent-pointer commit chain + branches/scopes Greplica copies.
- [Event sourcing (Martin Fowler)](https://martinfowler.com/eaaDev/EventSourcing.html) — the proposal → validate → commit pattern.

### Agent memory systems
*(Always-read file + retrievable long-term store + working-memory writeback on `Stop`)*

- [Generative Agents (Stanford/Google)](https://arxiv.org/abs/2304.03442) — memory stream + retrieval + reflection.
- [A Survey on the Memory Mechanism of LLM Agents](https://arxiv.org/abs/2404.13501) — taxonomy of the whole design space.
- [Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/abs/2309.02427) — working vs. episodic vs. semantic memory ≈ Greplica's scopes.
- [claude-mem hooks architecture](https://docs.claude-mem.ai/hooks-architecture) — a comparable hook-driven memory implementation to contrast.

### Hybrid retrieval / search (the ranking core)
*(Weighted fusion of semantic + BM25 + exact, plus a graph-propagation boost)*

- [Robertson & Zaragoza — The Probabilistic Relevance Framework: BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf) — the BM25 reference; Greplica implements this formula directly.
- [Cormack et al. — Reciprocal Rank Fusion (SIGIR 2009)](https://plg.uwaterloo.ca/~gvcormack/cormacksigir09-rrf.pdf) — the standard alternative to score-weighted fusion.
- [Hybrid search for RAG (2026 guide)](https://denser.ai/blog/hybrid-search-for-rag/) — practical sparse+dense+fusion pipeline.
- [Pinecone — Sparse-dense / hybrid search intro](https://www.pinecone.io/learn/hybrid-search-intro/) — clean visual intro.
- [Spreading activation in semantic networks](https://en.wikipedia.org/wiki/Spreading_activation) and [Personalized PageRank](https://nlp.stanford.edu/IR-book/html/htmledition/topic-specific-pagerank-1.html) — the theory behind the graph boost (relevance flowing along edges).

### Embeddings (local + hosted)
*(MiniLM / mpnet via Transformers.js, q8 quantization, mean pooling, cosine sim; OpenAI as alternative)*

- [Reimers & Gurevych — Sentence-BERT](https://arxiv.org/abs/1908.10084) — why these models give comparable sentence vectors; mean pooling.
- [SentenceTransformers pretrained models](https://www.sbert.net/docs/pretrained_models.html) — MiniLM vs. mpnet tradeoffs.
- [Transformers.js docs](https://huggingface.co/docs/transformers.js/index) — the exact library/API Greplica uses to run ONNX in Node.
- [ONNX Runtime quantization](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html) — what `q8` buys you.
- [OpenAI embeddings guide](https://platform.openai.com/docs/guides/embeddings) — the hosted path.
- [RAG — Lewis et al., 2020](https://arxiv.org/abs/2005.11401) — the retrieval-augmented-generation framing the `graph context` command serves.

### Storage & evaluation (supporting layers)
*(Local SQLite + migrations; IR metrics in the eval suite)*

- [SQLite — appropriate uses](https://www.sqlite.org/whentouse.html) — why an embedded DB fits per-machine agent memory.
- [sqlite-vec](https://github.com/asg017/sqlite-vec) — storing/querying vectors in SQLite.
- [Stanford IR Book — Evaluation in information retrieval](https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-in-information-retrieval-1.html) — Precision / Recall / MRR.
- [nDCG explained (with the math)](https://en.wikipedia.org/wiki/Discounted_cumulative_gain) — the ranking-quality metric in the search eval.

---

## How this maps to the code

| Concept | Where it lives in the repo |
| --- | --- |
| Harness integration / install | `libs/install/platforms/*`, `libs/install/install.ts` |
| Hooks & lifecycle | `libs/install/hook-config.ts`, `libs/hooks/hook-input.ts`, `libs/hooks/worker.ts` |
| Lease / locking | `libs/hooks/worker-lock.ts` |
| Knowledge graph schema | `libs/knowledge-graph/schema.ts`, `edge.ts`, `claim.ts` |
| Versioned memory (commits/scopes) | `libs/knowledge-graph/commit.ts`, `scope.ts`, `proposal.ts` |
| Hybrid ranking | `libs/knowledge-graph/graph-context/rank.ts`, `bm25.ts`, `exact.ts` |
| Graph boost | `libs/knowledge-graph/graph-context/context-builder.ts` (`applyGraphBoost`) |
| Embeddings | `libs/knowledge-graph/graph-context/local-embedder.ts`, `openai-embedder.ts`, `vector.ts` |
| Storage | `libs/storage/sqlite/*` |
| Evals / IR metrics | `evals/` |

---

## Appendix — Annotated walk-through: `rank.ts` & `applyGraphBoost`

This ties the theory above to Greplica's actual ranking code. Read it alongside the
[BM25 paper](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
and the [Reciprocal Rank Fusion paper](https://plg.uwaterloo.ca/~gvcormack/cormacksigir09-rrf.pdf).
The config values quoted below come from `libs/knowledge-graph/graph-context/config.ts`
(`graph-context-v3-graph-boost`).

### The pipeline at a glance

For each query, `GraphContextBuilder.rankDocuments` (`context-builder.ts`) scores every
document three ways, fuses them, then a graph pass boosts neighbours:

```
query ─┬─► semantic (cosine on embeddings)  ─┐
       ├─► BM25 (lexical)                    ─┼─► weighted fusion ─► normalize ─► graph boost ─► select
       └─► exact (substring/identifier)      ─┘     (rank.ts)        (rank.ts)   (context-builder)
```

Each scorer returns results already **min-max normalized to [0, 1]** and rank-stamped, so
the three scales are made comparable *before* fusion — see `scoreSemantic`, `scoreBm25`,
`scoreExact`.

### Step 1 — Three signals, each normalized

- **Semantic** (`scoreSemantic`, `context-builder.ts:144`): cosine similarity between the
  query embedding and each stored document vector, then divided by the top score. This is
  the dense-retrieval half of hybrid search (read: *Sentence-BERT*).
- **BM25** (`bm25.ts`): the classic probabilistic lexical score with `k1 = 1.5`, `b = 0.75`.
  `tf` is term frequency in the doc, `idf` rewards rare query terms, and the `b` term
  penalizes long docs via `docLength / avgDocLength`. The implementation matches the
  textbook formula in the BM25 paper line-for-line. It also does light stemming
  (`tokenVariants`) so `building`/`build` collide.
- **Exact** (`exact.ts`): literal identifier/substring matching — the highest-precision,
  lowest-recall signal.

### Step 2 — Weighted fusion (`rankContextDocuments`, `rank.ts:14`)

Greplica uses **weighted linear fusion**, not RRF:

```ts
weighted = semantic * 1      // weights.semantic
         + bm25     * 0.075  // weights.bm25
         + exact    * 0      // weights.exact  (currently off)
score    = weighted / (1 + 0.075 + 0)   // normalize by sum of weights
```

Two design choices worth noting against the literature:

1. **Semantic dominates; BM25 is a tie-breaker.** With weights `1` vs `0.075`, lexical
   overlap only nudges ordering among semantically-similar docs. Contrast this with RRF,
   which deliberately ignores raw scores and fuses on *rank position* to avoid one signal's
   scale swamping the other — Greplica instead controls that risk by normalizing each
   signal to [0,1] first and then choosing small weights.
2. **A semantic floor gates everything.** Line 32: any doc with `semantic < 0.1`
   (`semanticThreshold`) is dropped *before* fusion — so a pure keyword match with no
   semantic relevance can never surface. This is a recall/precision tradeoff RRF would not
   make on its own.

After fusion the list is sorted (with a stable `localeCompare` tie-break) and
**re-normalized** so the top result is `1.0` (`rank.ts:61-65`). That makes the downstream
`selectionThreshold = 0.72` a relative cutoff ("within 72% of the best hit").

### Step 3 — Graph boost (`applyGraphBoost`, `context-builder.ts:283`)

This is the piece that makes it a *graph* retriever rather than plain hybrid search, and
the practical cousin of **spreading activation / Personalized PageRank** from the deep-dive
list.

- `buildGraphBoostAdjacency` turns graph edges into weighted neighbour links. With the
  current config only `contains` edges carry weight (`0.85` both directions); `about` and
  `touches` are set to `0`, i.e. disabled in v3.
- For each document, `boostRankedDocuments` (`rank.ts`-style logic at `context-builder.ts:300`)
  looks at its neighbours' *already-computed* scores and proposes
  `graphScore = neighbor.score * edge.weight`, keeping the top `maxSources = 3`.
- The doc's final score is `Math.max(ownScore, graphScore)` (line 325). So a component that
  *contains* a highly-relevant component inherits up to 85% of its relevance — a parent gets
  pulled in because its child matched, even if the parent's own text didn't.

Key contrast with PageRank-style propagation: this is a **single-hop, max (not sum)**
boost. It deliberately does not iterate to convergence or accumulate mass from many weak
neighbours — it just lets one strong neighbour rescue a doc. Cheaper, more predictable, and
it can't snowball.

### Step 4 — Selection (`selectRankedDocuments`, `rank.ts:68`)

Final cut: keep anything at or above `selectionThreshold = 0.72`, but always return at
least `minimumSelectedClaims = 3` claims even if they fall below the bar (so the agent is
never handed an empty result for a thin-but-real match).

### Things to notice (good study prompts)

- **Why normalize twice?** (per-signal, then post-fusion) — relate it to the scale-mismatch
  problem RRF was invented to dodge.
- **What breaks if you raise `bm25` weight toward `1`?** Try it against the eval suite
  (`npm run eval:search-current`, scored with P@10 / Recall@10 / MRR@10 / nDCG@10).
- **Why `max` instead of `sum` in the graph boost?** Think about what a `sum` would do to a
  hub node that contains 20 children.
- **The disabled edge kinds** (`about`, `touches` = 0) are a config knob, not a code
  limitation — a natural experiment to run.
