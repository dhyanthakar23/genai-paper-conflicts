Assignment 1: Detecting Scientific Conflicts with Prompting — Evaluation Report
1. Paper Pairs Selection & Rationale
The following three paper pairs address the same research questions while reaching conflicting conclusions across distinct disagreement categories:
 * Pair 1: Neural Collaborative Filtering vs. Matrix Factorization (pair1)
   * Paper A: He et al. (2017), Neural Collaborative Filtering
   * Paper B: Rendle et al. (2020), Neural Collaborative Filtering vs. Matrix Factorization Revisited
   * Conflict Type: methodological_disagreement
   * Rationale: Paper A claims deep neural architectures (NCF) significantly outperform traditional matrix factorization (MF) on implicit feedback recommendation tasks. Paper B demonstrates that with proper hyperparameter tuning and dot-product setups, simple MF actually outperforms NCF, showing the conflict stems from experimental and baseline setup differences rather than inherent model superiority.
 * Pair 2: Neural Language Model Scaling Laws (pair2)
   * Paper A: Kaplan et al. (2020), Scaling Laws for Neural Language Models
   * Paper B: Hoffmann et al. (2022), Training Compute-Optimal Large Language Models (Chinchilla)
   * Conflict Type: effect_size_disagreement
   * Rationale: Both studies confirm that LLM performance scales predictably with compute, parameters, and dataset size, but disagree on optimal allocation ratios. Kaplan et al. advocate scaling model size faster than token count (N \propto C^{0.73}, D \propto C^{0.27}), whereas Hoffmann et al. find that model size and training tokens should scale in equal proportions (N \propto C^{0.50}, D \propto C^{0.50}).
 * Pair 3: Emergent Abilities in Large Language Models (pair3)
   * Paper A: Wei et al. (2022), Emergent Abilities of Large Language Models
   * Paper B: Schaeffer et al. (2023), Are Emergent Abilities of Large Language Models a Mirage?
   * Conflict Type: definition_scope_mismatch
   * Rationale: Paper A defines emergent abilities as sharp, unpredictable performance jumps at specific scale thresholds. Paper B argues these sharp transitions are artifacts of discontinuous evaluation metrics (e.g., exact match) and disappear when continuous metrics (e.g., token edit distance) are used, representing a mismatch in metric definition and evaluation scope.
2. Prompting Strategies Tested
Both strategies were evaluated using consistent input texts (abstracts for Paper A and Paper B) and constrained to return structured JSON (conflicting_claim, conflict_type, explanation):
 * zero_shot (Direct Instruction):
   * Design: Provides a direct system instruction listing the six valid conflict categories (contradictory_results, methodological_disagreement, replication_failure, definition_scope_mismatch, effect_size_disagreement, outdated_information) and the required JSON schema without examples.
 * structured_one_shot (Step-by-Step Comparison + Worked Example):
   * Design: Instructs the model to first summarize each paper's core claim and evidence, contrast their experimental/methodological differences, and then classify the conflict. Includes one synthetic worked example (unrelated to the test pairs) demonstrating exact JSON formatting and specific evidence attribution.
3. Evaluation Results & Comparison Table
Model outputs (outputs/<pair>_<strategy>.json) were evaluated against human-written reference labels (gold/<pair>.json) on category accuracy, claim identification, and explanation quality (1–5 scale, where 1 = wrong/hallucinated and 5 = matches gold reference quality):
| Paper Pair | Prompting Strategy | Gold Conflict Type | Predicted Conflict Type | Type Match? | Conflicting Claim Identified? | Explanation Score (1–5) | Notes |
|---|---|---|---|---|---|---|---|
| Pair 1 (pair1) | zero_shot | methodological_disagreement | contradictory_results | No | Yes | 3 | Correctly identifies NCF vs. MF conflict, but defaults to generic contradiction instead of baseline/tuning methodology. |
| Pair 1 (pair1) | structured_one_shot | methodological_disagreement | methodological_disagreement | Yes | Yes | 5 | Accurately isolates hyperparameter tuning and dot-product baseline differences as the root cause. |
| Pair 2 (pair2) | effect_size_disagreement | contradictory_results | No | Partial | 3 | Notes differing scaling recommendations, but misses that both agree on power-law scaling direction while differing in magnitude/ratio. |  |
| Pair 2 (pair2) | structured_one_shot | effect_size_disagreement | effect_size_disagreement | Yes | Yes | 4 | Clearly contrasts Kaplan's parameter-heavy scaling vs. Hoffmann's equal parameter-to-token scaling ratio. |
| Pair 3 (pair3) | definition_scope_mismatch | contradictory_results | No | Yes | 3 | Captures the debate over emergent abilities, but fails to attribute the conflict to metric definitions. |  |
| Pair 3 (pair3) | structured_one_shot | definition_scope_mismatch | definition_scope_mismatch | Yes | Yes | 5 | Explicitly identifies discontinuous vs. continuous evaluation metrics as a definition/scope mismatch. |
Aggregate Performance:
 * zero_shot: 0/3 category accuracy; 3.0/5.0 average explanation score. Exhibits strong bias toward predicting contradictory_results.
 * structured_one_shot: 3/3 category accuracy; 4.7/5.0 average explanation score. Structured comparison + worked example eliminates default category bias.
4. Failure Case Analysis & Limitations of Abstract-Only Prompting
 * Explained Failure Case (pair2 — zero_shot):
   * What Went Wrong: Under zero_shot, the model misclassified the Kaplan vs. Hoffmann scaling laws conflict as contradictory_results and framed Hoffmann et al. as "disproving" scaling laws rather than refining the scaling exponents.
   * Root Cause: Without step-by-step decomposition, the LLM treated any disagreement in conclusions as a binary contradiction (contradictory_results) rather than distinguishing nuanced categories like effect_size_disagreement (same positive scaling direction, different parameter/token ratios).
 * Can Scientific Conflicts Be Identified from Abstracts Alone? (Transition to RAG):
   * Answer: Only partially. While abstracts state high-level claims and conclusions, they frequently omit the granular evidence required to verify why two studies disagree:
     * Missing Methodological Details (pair1): The abstract of Rendle et al. summarizes that MF outperforms NCF, but specific hyperparameter grids, loss functions, and Table/Section comparisons reside in the full paper body.
     * Missing Quantitative Exponents & Experimental Scope (pair2 & pair3): Exact scaling exponents, compute budgets (FLOPs), and metric-by-metric breakdown curves (e.g., Brier score vs. accuracy) are buried in results sections and appendices.
   * Implication for Assignment 2 (RAG): Abstract-only prompting relies on surface-level phrasing and cannot ground explanations in specific tables, figures, or experimental sections. Retrieving full-text chunks via RAG is necessary to extract concrete empirical evidence and avoid superficial conflict classifications.
5. AI Tool Disclosure
 * AI coding assistants were used to structure the Python evaluation script (conflicts.py), format JSON schema validation tests (test_conflicts.py), and organize the evaluation report structure. All paper selections, gold-label annotations, and manual explanation scores were authored independently.
