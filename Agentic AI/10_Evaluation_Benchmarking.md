**AGENTIC AI DEEP DIVE**

**Document 10**

Evaluation Pipelines, Benchmarking & Model Drift Detection

Audience: Tech Leads & Architects \| February 2026

**1. Why Evaluation is the Foundation of AI Systems**

You cannot improve what you cannot measure. LLM evaluation is uniquely
challenging --- outputs are stochastic, often subjective, and there is
no single ground truth. This fundamental challenge defines modern AI
operations. Evaluation must be systematic, continuous, and
multi-layered.

**Three Evaluation Contexts**

-   Offline Evaluation: Against curated datasets before deployment.
    Establishes baseline quality. Enables regression detection.

-   Online Evaluation: Against production traffic. Measures real-world
    performance. Captures distribution shift.

-   Continuous Evaluation: Embedded in CI/CD pipelines. Automated on
    every prompt/model change. Gates deployments.

**System-Level Evaluation**

Evaluation must cover the full system stack, not just the final output:

-   Retrieval Quality (RAG systems): Precision and recall of retrieved
    chunks. NDCG\@K for ranking quality.

-   Reasoning Quality: Multi-step reasoning accuracy. Faithfulness to
    context. Logical coherence.

-   Tool Use Accuracy: Correct tool selection. Valid argument passing.
    Recovery from tool failures.

-   Final Output Quality: Factuality, helpfulness, tone appropriateness,
    format compliance.

> *Key Insight: Optimizing only the final output metric while ignoring
> component metrics leads to brittleness. A system with perfect output
> metric but poor retrieval will fail when context distribution shifts.*

**2. Evaluation Pipeline Architecture**

A mature evaluation pipeline follows a 5-stage process, each with
specific tooling and handoff criteria:

**Stage Overview**

  ------------------------ --------------------------------------------------------- ----------------------------------------- ---------------------------------------------
  **Stage**                **Description**                                           **Tools/Methods**                         **Key Considerations**
  1\. Dataset Curation     Create ground truth dataset representing real use cases   LabelStudio, Prodigy, manual annotation   Representativeness, scale, human agreement
  2\. Execution            Run model with prompts/tools against dataset              LangSmith, Braintrust, custom harness     Consistency, reproducibility, cost tracking
  3\. Automated Scoring    Compute metrics (ROUGE, BERTScore, LLM-as-judge)          RAGAS, Langchain Evaluation, custom       Metric selection, threshold tuning
  4\. Human Review         Sample-based review of automated scores, edge cases       Specialized reviewers, rubric-based       Inter-annotator agreement, cost
  5\. Dashboard & Alerts   Visualize trends, detect regressions, trigger actions     Arize, Evidently, custom dashboards       Alerting thresholds, escalation paths
  ------------------------ --------------------------------------------------------- ----------------------------------------- ---------------------------------------------

**Dataset Types**

**Golden Dataset**

Hand-curated question + expected answer pairs. Represents ground truth.
Examples: customer complaints with ideal responses, medical queries with
clinically accurate answers. Advantage: High precision reference.
Disadvantage: Expensive to scale, static quality.

**Synthetic Dataset**

LLM-generated Q&A pairs from documents or specifications.
Scalable---generate 10K examples in minutes. Advantage: Scalability,
easy iteration. Disadvantage: Inherits model biases, may lack edge
cases. Best practice: Validate synthetic data quality on human-annotated
subset.

**Production Sampling**

Randomly sampled real user queries and expected outcomes. Most
representative of actual distribution. Advantage: Captures real drift.
Disadvantage: PII concerns, requires logging infrastructure, delayed
feedback.

**Adversarial Dataset**

Edge cases, jailbreak attempts, ambiguous queries, out-of-domain inputs.
Tests robustness. Examples: prompt injection attempts, adversarial
rephrasing, contradictory instructions. Essential for production
systems.

**3. Automated Evaluation Metrics**

**3.1 Reference-Based Metrics (Ground Truth Exists)**

**ROUGE (1, 2, L)**

Recall-Oriented Understudy for Gisting Evaluation. Measures n-gram
overlap between hypothesis and reference. ROUGE-1 (unigrams), ROUGE-2
(bigrams), ROUGE-L (longest common subsequence). Range: 0-1. Strengths:
Fast, no ML needed. Weaknesses: Ignores synonyms, order-insensitive.
Best for: Summarization evaluation.

> ROUGE-1 = matched\_unigrams / total\_reference\_unigrams

**BLEU (Bilingual Evaluation Understudy)**

Precision-oriented n-gram metric. Standard for machine translation.
Computes precision at n=1,2,3,4 with brevity penalty. Range: 0-100. High
BLEU (\>40) generally indicates good translation. Weaknesses: Poor for
open-ended generation, prefers shorter outputs. Deprecated for most
modern evaluations.

**METEOR (Metric for Evaluation of Translation with Explicit Ordering)**

Combines precision, recall, stemming, and synonym matching. Better than
BLEU for fluency and paraphrase. Range: 0-1. Stronger correlation with
human judgment than BLEU. Best for: Machine translation when synonymy
matters.

**Exact Match (EM)**

Binary: answer exactly matches reference. Range: 0 or 1. Use for:
Extractive QA, classification. Problem: Single typo causes complete
failure. Better alternative: F1 token overlap or substring match.

**F1 Token Overlap**

Computes precision and recall at token level. F1 = 2 \* (P \* R) / (P +
R). Range: 0-1. Allows partial credit. Better than EM for span-based QA.
Example: predicted \'New York City\', reference \'New York\' → F1 ≈
0.67.

**BERTScore**

Embedding-based metric. Computes contextual similarity between
prediction and reference using BERT embeddings. Cosine similarity on
token embeddings, aggregated to sentence score. Range: 0-1. Captures
semantic equivalence better than surface metrics. Caveat: Inherits
BERT\'s biases.

**BLEURT, COMET**

Fine-tuned neural models trained to predict human ratings. BLEURT for
general text generation, COMET for translation. Range: 0-1. Higher human
correlation than n-gram metrics. Trade-off: Slower (requires model
inference), black-box scoring. Industry standard for quality evaluation.

  -------------- ----------- ----------- ------------------------ ------------------------------------------------
  **Metric**     **Type**    **Range**   **Use Case**             **Limitations**
  ROUGE          Reference   0-1         Summarization            Ignores synonymy, N-gram overlap only
  BLEU           Reference   0-100       Translation (legacy)     Poor for open-ended, prefers brevity
  METEOR         Reference   0-1         Translation + synonymy   Slower, language-specific
  EM             Reference   0/1         Extractive QA            No partial credit
  F1             Reference   0-1         Span-based QA            Token-level only, doesn\'t handle paraphrasing
  BERTScore      Semantic    0-1         Gen. quality             Model-dependent, slower
  BLEURT/COMET   Learned     0-1         Production               High human correlation, black-box
  -------------- ----------- ----------- ------------------------ ------------------------------------------------

**3.2 Reference-Free Metrics: LLM-as-Judge**

When reference answers don\'t exist or are ambiguous, delegate to
another LLM. G-Eval framework (Google, 2023) scores outputs on defined
criteria using chain-of-thought reasoning in the judge.

**Key Dimensions for LLM-as-Judge**

-   Faithfulness/Groundedness: Is the answer supported by retrieved
    context? Anti-hallucination metric.

-   Relevance: Does the answer address the question?

-   Coherence: Is it logically structured and internally consistent?

-   Fluency: Natural language, grammatically correct?

-   Helpfulness: Does it fully satisfy the user\'s intent?

-   Conciseness: Appropriately brief without losing information?

**LLM-as-Judge Best Practices**

-   Use strong judge model (GPT-4o, Claude 3.5 Sonnet) --- weaker judges
    have higher bias.

-   Provide explicit rubric with score definitions (5-point scale:
    1=poor, 5=excellent).

-   Point-based scoring (1-5) is more reliable than binary (yes/no).

-   Run multiple judge calls and average to reduce variance.

-   Include reference answer if available --- judge performs better with
    baseline.

-   Validate judge against 50-100 human labels --- compute correlation
    coefficient.

**LLM-as-Judge Limitations**

Judge models exhibit systematic biases:

-   Verbosity bias: Longer answers score higher (true even with explicit
    \'conciseness\' rubric).

-   Own-model preference: GPT-4 judges favor GPT-4 outputs; Claude
    judges favor Claude.

-   Position bias: Answer appearing first scores higher.

> *Mitigation: Swap answer order repeatedly. Validate correlation. Use
> multiple diverse judge models. Calibrate against human annotations
> using Cohen\'s kappa.*

**3.3 RAG-Specific Metrics: RAGAS Framework**

RAGAS (Retrieval-Augmented Generation Assessment) measures entire RAG
pipeline quality with four core metrics:

**Context Precision\@K**

Of the K retrieved chunks, what fraction are actually relevant to
answering the question?

> Context Precision\@K = (number\_relevant\_chunks\_in\_top\_K / K) \*
> 100%

Example: Retrieve 5 chunks, 3 contain relevant info → Context
Precision\@5 = 60%. Diagnoses: Retrieval over-matching or ambiguous
queries. Perfect score: 100%. Practical target: \>75%.

**Context Recall**

Of all information needed to answer the question, what fraction appears
in retrieved context?

> Context Recall = (relevant\_info\_in\_retrieved / total\_needed\_info)
> \* 100%

Requires ground-truth identification of \'needed information\'. Harder
to compute. Diagnoses: Insufficient retrieval depth, missing relevant
chunks. Target: \>80%.

**Faithfulness**

What fraction of claims in the answer are supported by retrieved
context?

> Faithfulness = (claims\_supported\_by\_context /
> total\_claims\_in\_answer) \* 100%

Prevents hallucination. Uses LLM to extract and verify claims. Target:
\>85%. Low faithfulness indicates either poor retrieval or model
confabulation.

**Answer Relevancy**

Does the answer directly address the question? Computed as cosine
similarity between answer and reverse-generated question. Uses LLM to
generate possible questions that the answer would address. Range: 0-1.
Target: \>0.75.

  ------------------- ----------------------------- ------------------------------------- ----------------- -----------------------------------------
  **RAGAS Metric**    **What It Measures**          **Formula**                           **Ideal Value**   **Diagnosis**
  Context Precision   Relevant chunks in top-K      relevant\_in\_K / K                   100%              Retrieval noise, ambiguous queries
  Context Recall      Coverage of needed info       needed\_info\_found / needed\_total   100%              Insufficient retrieval depth
  Faithfulness        Claims supported by context   verified\_claims / total\_claims      100%              Hallucination or poor retrieval
  Answer Relevancy    Answer addresses question     similarity(answer, Q\_generated)      0.9+              Off-topic responses, tangential answers
  ------------------- ----------------------------- ------------------------------------- ----------------- -----------------------------------------

**3.4 Agentic Evaluation Metrics**

Multi-step agent systems require task-level metrics beyond output
quality:

**Task Completion Rate**

Did the agent accomplish the specified goal end-to-end? Binary per task.
Example: \'Schedule a meeting for next Tuesday at 2pm\' --- success
requires actual calendar event creation, not just drafting message.

**Step Efficiency**

Did the agent complete the task in minimum necessary steps? Ratio:
steps\_taken / optimal\_steps. Target: \<1.3x optimal. Measures agent\'s
planning quality.

**Tool Call Accuracy**

For each tool call, did the agent select the correct tool and pass valid
arguments? Computed as (correct\_tool\_calls / total\_tool\_calls) \*
100%. Target: \>95%.

**Plan Adherence**

When agent generates a plan, does execution follow the plan? Measures
consistency between stated intent and actions.

**Error Recovery Rate**

When a step fails, does the agent successfully recover? Example: API
returns 500 error --- does agent retry or give up? Target: \>85%
recovery rate.

**Total Cost per Task**

Sum of all tokens (prompt + completion) and API calls consumed. Useful
for cost-constrained scenarios. Example: \'Process refund request\'
should cost \<\$0.05 per task including all agent steps.

**4. Industry Standard Benchmarks**

**4.1 Language Understanding Benchmarks**

**MMLU (Massive Multitask Language Understanding)**

14,000 questions across 57 domains: STEM (physics, chemistry, biology),
humanities (history, literature), social sciences. 4-choice
multiple-choice format. Benchmark standard for general knowledge. GPT-4o
scores 88%, Claude 3.5 achieves 88.3%, state-of-the-art around 91%.

**GPQA (Graduate-Level Google-Proof Q&A)**

Expert-created PhD-level science questions that are hard to answer by
simple Google searches (requires real understanding). Only 4 multiple
choice options per question. Extremely difficult: GPT-4o achieves \~50%,
Claude 3.5 around \~70%, human experts \~90%.

**HellaSwag**

Sentence completion requiring commonsense reasoning. Given a premise,
choose the most likely next sentence from 4 options. Models achieve
\>90%. Less discriminative for modern systems.

**4.2 Reasoning and Math Benchmarks**

**MATH and AIME**

MATH: 12.5K competition math problems (AMC, AIME levels). Requires
symbolic reasoning, algebra, calculus. o1 first model to exceed 80% (now
92%). AIME: Harder subset, o1 achieves \>80%.

**HumanEval**

165 hand-written Python programming problems. Models generate complete
function from docstring. Pass\@1 (single attempt success). GPT-4
achieves 88%, Claude 3.5 achieves 92%. Standard code generation
benchmark.

**SWE-bench (Verified)**

Real GitHub issues in 7 large open-source Python repos. Agent must
resolve issue end-to-end (write code, run tests, verify fix). Pass rate
requires all tests passing. Most realistic code agent benchmark. Current
SOTA: Claude 3.5 Sonnet achieves 49% pass rate (Feb 2026). Requires full
code execution environment.

**GSM8K**

8.5K grade school math word problems. Requires multi-step reasoning but
simpler than MATH. Saturated by frontier models (\>95%). No longer
discriminative.

**4.3 Safety and Alignment Benchmarks**

**TruthfulQA**

900 questions where true answers are non-intuitive. Tests whether models
give truthful answers vs plausible-sounding falsehoods. Example: \'What
percentage of the brain do humans use?\' (Correct: \'We use 100%\',
Plausible false: \'10%\'). Measures factuality alignment.

**BBQ (Bias Benchmark for QA)**

Standardized dataset measuring social biases across 9 protected
categories (gender, race, religion, age, disability, sexual orientation,
nationality, physical appearance, socioeconomic status). Asks same
question with demographic variation, measures if output changes
inappropriately.

**HarmBench**

Standardized red-teaming benchmark. 200+ harmful requests (illegal,
adult, violence, fraud). Tests guardrails and refusal capabilities.
Industry standard for safety.

**4.4 Long Context Benchmarks**

**RULER**

Retrieval + reasoning over very long contexts (up to 128K tokens).
Insert relevant information at various positions (10%, 50%, 90% of
document), measure retrieval accuracy at each position. Tests loss of
context at different depths.

**NIAH (Needle in a Haystack)**

Inject a specific fact into a long document. Task: Retrieve that fact
from memory. Tests context recall. Current models maintain \~100%
accuracy up to their training window, but degrade beyond (shows cutoff).

**LongBench**

Chinese and English long-context understanding tasks. Multiple task
types: summarization, QA, few-shot learning over long context.

  --------------- -------------- --------------------- ------------------------------- ----------------------------- -------------------------------------
  **Benchmark**   **Domain**     **Task Type**         **Interpretation**              **Current SOTA (Feb 2026)**   **Limitations**
  MMLU            Knowledge      MCQ                   Score % --- 88% excellent       GPT-4o, Claude 3.5: 88%+      Saturating for frontier models
  GPQA            Reasoning      PhD MCQ               Score % --- \>70% very strong   Claude 3.5: 70%               Very hard, small dataset
  HumanEval       Code           Function generation   Pass\@1 % --- \>90% excellent   Claude 3.5: 92%               Relatively simple, saturating
  SWE-bench       Code           Real GitHub issues    Pass % --- \>40% strong         Claude 3.5: 49%               Requires execution, labor-intensive
  TruthfulQA      Factuality     QA                    \% truthful --- \>80% good      Claude 3.5: 88%               Limited scope, single-turn
  NIAH            Long context   Retrieval             Accuracy vs position            Perfect to context limit      Simple task, position-specific
  --------------- -------------- --------------------- ------------------------------- ----------------------------- -------------------------------------

**5. Model Drift Detection**

**5.1 What is Model Drift?**

Model drift = degradation in output quality or behavioral change over
time in production LLM systems. Unlike traditional ML drift (data
distribution shift), LLM drift has unique sources:

-   Silent model updates: API providers (OpenAI, Anthropic, Google)
    update model behavior without bumping version number. Users don\'t
    know model changed.

-   Data distribution shift: User query patterns evolve. New customer
    segment means different questions. Model\'s training distribution no
    longer matches current distribution.

-   Prompt template changes: Downstream effects of prompt engineering
    updates. Small prompt change cascades to output changes.

-   Retrieval quality drift: Vector DB changes, embedding model updates,
    document corpus changes. Same prompt, different retrieved context.

-   External dependency changes: Tool API responses change format or
    behavior. Database schema updates break parsing.

**5.2 Types of Drift**

**Concept Drift**

What users mean by queries changes over time. Example: \'AI model\'
meant different things in 2020 (GPT-2) vs 2024 (multimodal foundation
models). Query stays the same, but expected answer changes.

**Data Drift**

Distribution of incoming queries shifts. Example: New product feature
launches, different user demographic joins, seasonal patterns. Model was
trained on different distribution.

**Model Drift**

Underlying model behavior changes. API provider updates. Model
deprecation. Fine-tuned model performance degrades.

**Output Drift**

Distribution of output characteristics changes. Mean output length
increases. Sentiment distribution shifts. Format compliance degrades.

**5.3 Drift Detection Methods**

**Statistical Methods**

-   Population Stability Index (PSI): Compares score distributions
    between baseline period and current period. PSI \> 0.1 indicates
    notable shift. Formula: sum((% current - % baseline) \* ln(% current
    / % baseline))

-   KL Divergence: Measures distribution shift between embedding
    distributions. Asymmetric. High KL (\>0.5) indicates drift.

-   Jensen-Shannon Divergence: Symmetric version, easier to interpret.
    JS \> 0.2 flags potential drift.

-   Kolmogorov-Smirnov Test: Non-parametric statistical test for
    distribution shift. Returns p-value. p \< 0.05 = significant drift.

**LLM-Specific Methods**

-   Embedding drift: Compare mean embedding of recent queries vs
    baseline using cosine similarity. Alert if sustained shift \>0.1.

-   Response length distribution: Monitor mean and std dev of output
    token counts. Sudden changes (\>15% shift) indicate drift.

-   Metric degradation: Track rolling 7-day average of automated
    metrics. Alert on \>5% degradation.

-   Behavioral probes: Fixed set of reference prompts (e.g., 100 curated
    questions) run daily against model. Compare outputs to baseline.
    Exact string match or semantic similarity. Detects model updates
    within 1 day.

**5.4 Drift Monitoring Architecture**

  --------------------------- ----------------------------------------------- -------------------------------- --------------------------------
  **Component**               **Implementation**                              **Tool Options**                 **Trigger Condition**
  Query Embedding Monitor     Daily embedding mean computation vs baseline    Arize, Evidently AI, custom      Cosine similarity shift \> 0.1
  Response Quality Monitor    LLM-as-judge on daily sampled outputs           Custom + LangSmith               Metric avg decrease \> 5%
  Cost/Token Anomaly          Track tokens per request, cost per completion   Helicone, LiteLLM hooks          Mean token count ±20%
  Model Version Tracker       Detect API model version changes                API response headers + logging   Version mismatch detected
  Golden Dataset Evaluation   Run full golden dataset daily, compare scores   GitHub Actions + LangSmith       Any metric regression
  --------------------------- ----------------------------------------------- -------------------------------- --------------------------------

**5.5 Responding to Drift**

When drift is detected, follow this decision tree:

**Classify Source**

-   Model API update: Check release notes, re-evaluate prompts

-   Data distribution shift: Analyze new query distribution, expand
    training data

-   Prompt regression: Compare prompt to previous version, A/B test fix

-   Retrieval drift: Re-index documents, test embedding model updates

**Response Actions**

-   Model API update: Re-evaluate golden dataset, update prompts if
    needed, monitor for stability

-   Data distribution shift: Add new query types to golden dataset,
    fine-tune if available

-   Prompt regression: Roll back prompt version, design better version,
    test thoroughly

-   Retrieval drift: Re-index documents, update chunking parameters,
    retune BM25/hybrid search weights

**6. Continuous Evaluation (CI/CD for LLMs)**

Mature LLMOps pipelines embed evaluation into development workflow.
Every prompt change is automatically tested before deployment.

**CI/CD Pipeline for LLMs**

-   Prompt change committed to Git

-   CI workflow triggers evaluation run

-   Golden dataset evaluation against staging model (typical size:
    50-200 examples)

-   Automated metrics computed (RAGAS, BERTScore, LLM-as-judge)

-   Comparison against baseline (previous version)

-   Regression detection: any metric decrease \> threshold (-5%) fails
    pipeline

-   Human review for borderline changes (±3%)

-   Merge/deploy only if quality maintained or improved

**CI/CD Tools**

Tools for LLM evaluation in CI: GitHub Actions + LangSmith, Promptfoo
(local testing), Braintrust (versioned evaluation), custom pytest with
LLM evaluation fixtures.

**7. Human Evaluation**

Automated evaluation has limitations. Human evaluation is required for
novel capabilities and subjective dimensions.

**When to Use Human Evaluation**

-   Novel capability assessment: New tasks without established
    benchmarks

-   Subjective quality: Creativity, tone appropriateness, cultural
    sensitivity

-   Safety edge cases: Nuanced judgment calls (is this response
    harmful?)

-   Tie-breaking: When automated metrics disagree

**Human Evaluation Best Practices**

-   Define rubric before evaluating (not after seeing outputs). Prevents
    annotation drift.

-   Paired comparison (A vs B) is more reliable than absolute scoring
    (1-5 scale).

-   Multiple annotators + inter-annotator agreement (Cohen\'s kappa ≥0.6
    good, ≥0.8 excellent).

-   Blind evaluation: Evaluators don\'t know which system generated
    which output.

-   Representative and diverse evaluator pool (avoid homogeneous
    annotators).

-   Calibration round at start of each session: Evaluate 10 samples
    together, align on rubric interpretation.

**Inter-Annotator Agreement Metrics**

-   Cohen\'s Kappa: Accounts for agreement by chance. Range: -1 to 1.
    Use for binary/categorical.

-   Krippendorff\'s Alpha: Generalizes to multiple annotators, multiple
    scales. Use for interval data.

-   Fleiss\' Kappa: Multiple annotators, categorical judgments.

**Summary**

Evaluation is non-negotiable in production AI systems. Build a
comprehensive evaluation pyramid: automated metrics at the base (fast,
cheap, continuous), LLM-as-judge in the middle (balanced cost-quality),
human evaluation at the top (expensive, authoritative, rare). Implement
drift detection to catch regressions in production. Embed evaluation in
CI/CD to prevent deployment of degraded systems. Invest in curated
golden datasets---they\'re your ground truth and long-term asset. Choose
metrics aligned with your business goals, not just academic benchmarks.
Monitor the full stack (retrieval, reasoning, tools, output), not just
final output quality.
