Great question. Here’s a pragmatic, scalable way to think about intent extraction when your topic list keeps growing, and you also need “continue vs. switch vs. out-of-scope” decisions.

# 1) Treat “intent” as retrieval + ranking, not single-shot classification

* **Candidate generation (recall-first):** Use **hybrid retrieval** (BM25 keywords + dense embeddings) over your *topics catalog* (each topic has: name, short description, FAQs, examples, synonyms, anti-examples). Return top 20–50 candidates.
* **Relevance scoring (precision):** Re-rank candidates with a **cross-encoder** (or LLM NLI: “Does topic T entail user U?”), outputing calibrated scores.
* **Abstain:** If the best score < threshold, emit **“None/Out-of-scope.”** Keep thresholds per topic cluster (see §4).

Why this scales: adding topics mostly increases index size; HNSW/FAISS keeps retrieval fast, and cross-encoder handles tie-breaks.

# 2) Make “continue vs. new topic” an explicit decision

Keep a **dialogue state** with the last accepted topic `t_prev` and its score.

* **Continuation heuristic:** If similarity(U_t, t_prev) ≥ τ_continue OR the re-ranker score for `t_prev` remains within ε of the top candidate, treat as **continuation** (hysteresis avoids thrashing).
* **Switch:** If a new topic beats `t_prev` by margin δ and passes threshold, **switch**.
* **Unknown:** If no candidate clears threshold, **out-of-scope**.
  Optionally combine with a **topic transition prior** (Markov matrix learned from logs): P(t_now | t_prev). Multiply prior × likelihood from re-ranker.

# 3) Represent topics as *bundles*, not single strings

For each topic store:

* **Canonical fields:** `id`, `name`, `short_desc`, `parent_id`, `tags`
* **Lexical:** synonyms, keyphrases, must/should/must-not keywords
* **Semantic:** a **prototype embedding** (centroid of example utterances) + **hard negatives** (near-miss examples)
* **Artifacts:** 3–10 **positive examples** and 3–10 **negative examples**, and 1–3 **diagnostic questions** (used for disambiguation if confidence is mid)

This enables robust retrieval, ranking, and future learning.

# 4) Open-set / out-of-scope detection (critical with growth)

Mix complementary signals:

* **Distance-to-prototype:** If user embedding is far from every topic centroid (e.g., beyond 95th percentile of in-domain distances), abstain.
* **Energy / maximum softmax probability:** Treat low max probability as OOD.
* **NLI gating:** “The user’s request is about topic T” [yes/no]; if all no or all weak → OOD.
* **Calibrated thresholds per cluster:** Use **temperature scaling** or **Platt scaling** on validation logs to set per-cluster cutoffs.

# 5) Multi-intent & span-level tagging (optional but useful)

Users often ask two things at once. Provide:

* **Multi-label option** when two top topics are both confident and not mutually exclusive.
* **Span tagging:** Ask an LLM to mark spans for each detected topic only when the top-k are close and both pass thresholds. Otherwise stay single-label for simplicity.

# 6) Hierarchy helps: go coarse → fine

As your list grows, introduce a **2–3 level taxonomy**:

* Stage A: classify to **coarse cluster** (10–30 nodes) using cheap retrieval.
* Stage B: within the cluster, run **fine re-ranking** across its members.
* Stage C: if finest level is ambiguous, either keep parent intent or ask a **one-line disambiguator** drawn from the topic’s stored questions.

This reduces confusion, improves latency, and stabilizes thresholds.

# 7) Active learning loop (keep it healthy as it grows)

* **Telemetry:** Log `(user_text, top_k, chosen_topic, score, continue/switch/ood flag, user correction if any)`.
* **Human-in-the-loop:** Periodically review low-confidence and high-disagreement cases; add **positives/negatives** to topic bundles.
* **Prototype refresh:** Recompute centroids and hard negatives after each curation cycle.
* **Drift watch:** Track per-topic precision/recall, rejection rates, and confusion pairs to decide **merge/split** or add synonyms.

# 8) Lightweight conversational priors (cheap gains)

* **Recency bias:** Give a bonus to the last topic for the next 1–2 turns unless contradicted.
* **Turn-type detection:** Quick intent of “clarify/confirm/agree” reduces false switches.
* **Entity carryover:** If entities persist (e.g., “invoice 123”), prefer continuation unless the user introduces a new domain keyword.

# 9) Hybrid scoring recipe (works well in practice)

For each candidate topic `t`:

* **Lexical score:** BM25/keyword matches with boosts for must-have terms; penalties for excluded terms.
* **Semantic score:** Cosine sim with topic prototype; plus cross-encoder/NLI score.
* **Conversation prior:** P(t | t_prev) + recency bonus.
* **Final:** Weighted sum with calibration; return (topic, score, rationale).
  Expose a **confidence band**: `high` (auto-assign), `mid` (ask 1-line clarification), `low` (out-of-scope).

# 10) Governance of the topic catalog

* **Schema:** versioned topics with audit trail; status (active/deprecated), owner, last-curated date.
* **Consistency checks:** duplicates, synonym collisions, and coverage gaps; report top confusing pairs monthly.
* **Authoring guardrails:** Require both positives and negatives before promoting a topic from “draft” to “active.”

# 11) Multilingual & domain quirks

* **Multilingual:** Detect language; use aligned embeddings or translate to pivot language for retrieval, but keep **original text** for ranking/NLI to avoid meaning loss.
* **Code/URLs/logs:** Pre-filter noise; also keep a “Tech/Code” cluster with tailored examples to avoid misclassifying stack traces as business intents.
* **Negation & hedging:** Add negative examples (“I don’t want billing”) per topic; add NLI checks to catch negations.

# 12) Evaluation you can trust

* **Datasets:** Balanced by topic frequency; include hard negatives and near-misses.
* **Metrics:** Macro-F1 (fair to rare topics), OOD AUROC, **switch accuracy** (did you continue/switch correctly), and **user-turn latency**.
* **Shadow deploy:** Before promoting changes, A/B against current system on live but passive traffic.

# 13) When to use an LLM router vs. small models

* **LLM router** (zero/few-shot) shines when topics are poorly specified or change rapidly; keep it **constrained to top-k** candidates to avoid hallucinations.
* **Small models** (bi-encoders + cross-encoders) give **stable, fast, cheap** behavior once you have examples and a catalog. Many mature stacks use: bi-encoder for recall → cross-encoder for precision → OOD gate.

# 14) Minimal runtime contract (what your agent needs each turn)

* Input: `user_text`, `t_prev`, last 2–3 messages
* Output: `{decision: continue|switch|none, topic_id_if_any, confidence, rationale, disambiguation_question_if_any}`
* Side effects: update state; log for learning.

---

If you want, I can turn this into a one-pager checklist and a topic-catalog schema you can hand to your team.
