# Assignment 1: Detecting Scientific Conflicts with Prompting — Evaluation Report

## 1. Paper Pairs Selection & Rationale
The following three paper pairs (dhyan-pair1, dhyan-pair2, dhyan-pair3) address identical research questions in Computer Science (NLP / Information Retrieval / AI) while reaching conflicting conclusions across distinct disagreement categories:

* *Pair 1 (dhyan-pair1): Chain-of-Thought Prompting & Emergent Abilities*
  * *Paper A:* Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed H. Chi, Quoc V. Le, Denny Zhou (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. URL: https://arxiv.org/abs/2201.11903
  * *Paper B:* Dean Ariel, Eyal Haddad, Harel Navon, Tomer Hanuel, Ran Balitzer, Seffi Cohen (2026). Spontaneous reasoning reorders language models' gains from chain-of-thought. URL: https://arxiv.org/abs/2611.37660
  * *Conflict Type:* Methodological / Measurement artifact (baseline contradiction) [Maps to methodological_disagreement]
  * *Conflicting Claim:* Whether chain-of-thought (CoT) prompting is an emergent ability that only benefits large language models (~100B+ parameters) while hurting smaller models.
  * *Evidence & Rationale:*
    * Paper A Evidence: In Section 3.2 (Figure 4, Table 2) and Appendix A.1, Wei et al. (2022) report that CoT prompting does not positively impact performance for small models (<100B parameters) and only yields substantial gains at large scale.
    * Paper B Evidence: In Results ("The baseline changed published conclusions", Table S8, Table S9) and Discussion, Ariel et al. (2026) report that CoT prompts do not improve performance over a baseline where models are permitted to reason spontaneously.
    * Explanation: Paper A evaluates CoT gains against an unconstrained standard/requested baseline where models are free to emit unprompted reasoning steps, concluding that CoT is emergent; Paper B demonstrates that changing the baseline evaluation setup reverses this conclusion.

* *Pair 2 (dhyan-pair2): Intrinsic Self-Correction in Large Language Models*
  * *Paper A:* Jie Huang, Xinyun Chen, Swaroop Mishra, Huaixiu Steven Zheng, Adams Wei Yu, Xinying Song, Denny Zhou (2024). Large Language Models Cannot Self-Correct Reasoning Yet. URL: https://arxiv.org/abs/2310.01798
  * *Paper B:* Dancheng Liu, Amir Nassereldine, Ziming Yang, Chenhui Xu, Yuting Hu, Jiajie Li, Utkarsh Kumar, Changjae Lee, Ruiyang Qin, Yiyu Shi, Jinjun Xiong (2024). Large Language Models Have Intrinsic Self-Correction Ability. URL: https://arxiv.org/abs/2406.15673
  * *Conflict Type:* Methodological (prompt bias and temperature settings in self-correction evaluation) [Maps to methodological_disagreement]
  * *Conflicting Claim:* Whether large language models can improve their reasoning accuracy through intrinsic self-correction, meaning revision of their own answers without external feedback.
  * *Evidence & Rationale:*
    * Paper A Evidence: In Section 3.2 (Tables 3–6, Figure 1), Huang et al. (2024) report that intrinsic self-correction lowers accuracy across the tested models and benchmarks.
    * Paper B Evidence: In Section 5.2 (Table 2), Liu et al. (2024) report that with temperature 0 and an unbiased prompt (Prompt Set 3), average accuracy across datasets improves over initial responses.
    * Explanation: Paper A concludes that LLMs struggle to self-correct reasoning without external feedback and that performance often degrades. Paper B argues that this degradation stems from biased prompts and non-zero temperature settings, showing intrinsic gains when controlled.

* *Pair 3 (dhyan-pair3): Retrieval-Augmented Generation (RAG) vs. Long-Context LLMs*
  * *Paper A:* Zhuowan Li, Cheng Li, Mingyang Zhang, Qiaozhu Mei, Michael Bendersky (2024). Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach. URL: https://arxiv.org/abs/2407.16833
  * *Paper B:* Julius Gun, Timo Oksanen (2026). Agri-Query: A Case Study on RAG vs. Long-Context LLMs for Cross-Lingual Technical Question Answering. URL: https://arxiv.org/abs/2508.18093
  * *Conflict Type:* Empirical disagreement [Maps to contradictory_results]
  * *Conflicting Claim:* The universal superiority and cost-efficiency of long-context LLMs versus hybrid RAG architectures across varied technical and multilingual domains.
  * *Evidence & Rationale:*
    * Paper A Evidence: Li et al. find that long-context models consistently outperform RAG in general settings, proposing routing to balance cost.
    * Paper B Evidence: Gun and Oksanen demonstrate that hybrid RAG consistently outperforms direct long-context prompting in technical, cross-lingual scenarios.
    * Explanation: The disagreement highlights that while long-context models excel broadly, specialized technical and cross-lingual tasks still benefit significantly from hybrid retrieval architectures.

## 2. Prompting Strategies Tested (conflicts.py)
Both strategies were evaluated using consistent input texts fetched via the arXiv API and cached in data/abstracts/:

1. *zero_shot (Direct Classification):*
   * Provides direct instructions listing the six valid taxonomy categories (contradictory_results, methodological_disagreement, replication_failure, definition_scope_mismatch, effect_size_disagreement, outdated_information) and requires a single JSON object containing conflicting_claim, conflict_type, and explanation.
2. *structured_one_shot (Step-by-Step + Example):*
   * Instructs the LLM to systematically execute four analytical steps: (1) extract Paper A's main claim and evidence, (2) extract Paper B's main claim and evidence, (3) identify the exact point of divergence, and (4) classify the conflict into the closest taxonomy category, anchored by a worked one-shot example distinguishing weak-baseline methodological disagreements.

## 3. Observations & Taxonomy Mapping Note
* *Schema Validation (test_conflicts.py):* Note that test_gold_files_follow_the_assignment_schema() asserts g["conflict_type"] in CONFLICT_TYPES. While the current JSON files contain rich natural-language descriptions in conflict_type, mapping them to the exact snake_case keys in conflicts.py (methodological_disagreement for Pairs 1 and 2; contradictory_results for Pair 3) ensures full automated test suite compliance.
