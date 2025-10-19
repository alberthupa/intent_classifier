5) Hierarchical Coarse-to-Fine Router
- Tech/Assets:
  - Topic taxonomy (coarse categories → fine topics)
  - Models or indexes per level (lightweight classifier or centroid/nearest-neighbor per node)
- Init preprocessing:
  - Define the hierarchy and assign topics to nodes
  - Compute per-node embeddings or train a small classifier for the top level
- First agent node application:
  - Classify to a coarse category (single cheap pass)
  - Subsequent steps operate only within that branch (first node = top-level route)

6) Two-Stage Router (Meta Decision: continuation | new | off-topic)
- Tech/Assets:
  - Light meta-classifier or heuristics (SVM/LogReg/small transformer) using features like similarity to prev_topic, discourse markers, pronouns, ellipsis
  - Thresholds and hysteresis parameters
- Init preprocessing:
  - Label historical turns with continuation/new/off-topic; train the meta-classifier or codify rules
  - Tune thresholds/margins to reduce thrashing
- First agent node application:
  - Run the meta decision:
    - continuation → emit continuation for prev_topic
    - off-topic → emit none
    - new → forward to topic identification module

7) Conversation State Machine Heuristics
- Tech/Assets:
  - Session store: current_topic, topic_history, entities
  - Rule set for continuation cues (pronouns, ellipsis, “also”, confirmations, entity carryover)
- Init preprocessing:
  - Define heuristics and priority order; decide when to bypass full classification
  - Configure recency bias window and entity carryover rules
- First agent node application:
  - Evaluate heuristics using last 1–2 turns and entities
  - If strong continuation signals → continuation; else proceed to topic matching

8) Sequence Modeling with Transition Priors (HMM/Markov + Classifier)
- Tech/Assets:
  - Transition matrix P(t_now | t_prev) from conversation logs (HMM/Markov)
  - Base per-turn intent likelihoods from classifier/LLM/embedding scores
  - Viterbi/argmax inference
- Init preprocessing:
  - Train/estimate transition probabilities on labeled sequences; calibrate emission probabilities
  - Align topic ids across catalogs and handle rare transitions with smoothing
- First agent node application:
  - Combine current intent likelihoods with transition prior from prev_topic
  - Pick MAP intent; if all weak → none; if prev_topic dominates with strong prior → continuation

9) Intentless / End-to-End LLM (No explicit schema)
- Tech/Assets:
  - LLM with robust instruction following
  - Lightweight post-processor to extract implicit intent or continuation status if needed
- Init preprocessing:
  - Author instruction to respond directly while tagging continuation/new/none when asked
  - Optional examples for style/guardrails; define extraction pattern for implicit tags
- First agent node application:
  - Ask LLM to respond and simultaneously output continuation/new/none (+ optional topic if applicable) based on the catalog text supplied or implicit knowledge

10) Hybrid Orchestrator: Core Classifier + Semantic Engine Fallback
- Tech/Assets:
  - Fine-tuned compact classifier for 20–50 core topics
  - Vector DB for the long tail; orchestration logic and thresholds
- Init preprocessing:
  - Train and calibrate the core classifier; index all topics for vector search
  - Define confidence thresholds and fallback routes
- First agent node application:
  - Run core classifier; if high confidence → assign
  - Else run semantic search (Technique 2) and assign/suppress via thresholds

11) Open-Set / Out-of-Scope (OOD) Detection Gate
- Tech/Assets:
  - Topic prototypes/centroids; distance thresholds
  - Confidence measures (max-softmax/energy) and/or NLI yes/no gate
  - Per-cluster calibration (temperature/Platt scaling)
- Init preprocessing:
  - Compute centroids and distance distributions; set per-cluster thresholds on validation data
  - Optionally add synthetic OOD “catch-all” negatives
- First agent node application:
  - Compute OOD signals for the user message
  - If OOD → none; else allow downstream topic selection and continuation logic

Notes
- Topic catalog quality (descriptions, examples, synonyms, negatives) directly impacts Techniques 2–5 and 10.
- Continuation decisions benefit from combining state (Techniques 6–8) with any topic-matching technique above.
- Multilingual: either use aligned embeddings or translate for retrieval; keep original text for re-ranking/NLI if possible.
