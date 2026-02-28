**AGENTIC AI**

**Deep Dive**

**LLM Advanced Topics**

Fine-Tuning, Reasoning Models, Embeddings & Tool Use

*Prepared for Tech Leads & Architects*

February 2026

**Table of Contents**

1. Fine-Tuning LLMs
-------------------

1.1 LoRA (Low-Rank Adaptation)
------------------------------

1.2 QLoRA
---------

1.3 RLHF (Reinforcement Learning from Human Feedback)
-----------------------------------------------------

1.4 DPO (Direct Preference Optimization)
----------------------------------------

1.5 When to Fine-Tune vs Prompt vs RAG
--------------------------------------

2. Reasoning Models
-------------------

2.1 Chain-of-Thought (CoT)
--------------------------

2.2 o1 / o3 (OpenAI)
--------------------

2.3 DeepSeek-R1
---------------

2.4 Claude Extended Thinking (3.7 Sonnet)
-----------------------------------------

2.5 When to Use Reasoning Models
--------------------------------

3. Embedding Models
-------------------

3.1 Embedding Model Architecture
--------------------------------

3.2 Key Embedding Models (2024-2026)
------------------------------------

3.3 Matryoshka Representation Learning (MRL)
--------------------------------------------

3.4 Practical Embedding Considerations
--------------------------------------

4. Tool Use / Function Calling
------------------------------

4.1 Mechanism
-------------

4.2 Structured Output
---------------------

4.3 Parallel Tool Calls
-----------------------

4.4 Key Considerations for Tool Use in Production
-------------------------------------------------

1. Fine-Tuning LLMs
===================

Fine-tuning is the process of updating a pre-trained LLM\'s weights on
domain-specific or task-specific data. The primary goals are domain
adaptation (teaching the model specialized vocabulary and concepts),
style alignment (matching organizational tone and format), and
capability injection (adding entirely new abilities). Fine-tuning trades
off between leveraging pre-training and overfitting to limited data.

There are two primary categories of fine-tuning:

-   Full fine-tuning (SFT): All model weights are updated during
    training. Requires high compute resources (GPUs with sufficient
    VRAM) and risks catastrophic forgetting---the model may lose
    knowledge from pre-training as it specializes. Most effective for
    substantial domain shifts.

-   Parameter-Efficient Fine-Tuning (PEFT): Only a small fraction of
    parameters are trainable. The base model remains frozen. PEFT
    methods dramatically reduce compute cost and memory requirements,
    making fine-tuning accessible on consumer hardware. Risk of
    catastrophic forgetting is minimized.

1.1 LoRA (Low-Rank Adaptation)
------------------------------

LoRA is the dominant PEFT technique for LLM fine-tuning as of 2025.
Instead of updating the full weight matrix W (dimensions d × k), LoRA
introduces two trainable low-rank matrices A and B such that the weight
update is approximated as:

> W\' = W + B @ A
>
> where A is in R\^(r×k), B is in R\^(d×r), and r \<\< d, k

The intuition is that the update lies in a low-rank subspace. By
decomposing the update into two small matrices, the number of trainable
parameters drops from d×k to r×(d+k). For a 70B parameter model with
rank r=16, this reduces trainable params from billions to roughly
100M---a 10,000x reduction.

> *Key insight: LoRA freezes the pre-trained weights entirely, training
> only the adapter matrices. At inference, adapters are merged into the
> base model with negligible latency overhead.*

  **Hyperparameter**   **Typical Range**                    **Impact**
  -------------------- ------------------------------------ ---------------------------------------------------------------------
  Rank (r)             4, 8, 16, 32, 64                     Higher rank = more expressiveness, more params; 16 is good baseline
  Alpha                16, 32, 64                           Learning rate scaling; typically alpha = 2\*r
  Dropout              0.01 - 0.1                           Regularization; prevents overfitting
  Target Modules       q\_proj, v\_proj, k\_proj, o\_proj   Which weight matrices to adapt
  Bias                 none, all, lora\_only                Whether to update bias terms alongside LoRA

LoRA is particularly effective for instruction-tuning. A LoRA adapter
trained on 10k examples of your domain-specific instructions can be
merged with the base model or swapped at runtime (useful for
multi-adapter serving).

1.2 QLoRA
---------

QLoRA (Quantized LoRA) combines 4-bit quantization of the base model
with LoRA fine-tuning. The base LLM is quantized to NF4 (Normal Float
4), an optimal data type for weights. The LoRA adapters are kept at
higher precision (bfloat16 or float32). At forward pass, NF4 weights are
de-quantized on-the-fly to higher precision for computation.

This technique enabled fine-tuning of 70B-parameter models on a single
48GB GPU---previously impossible. QLoRA introduces double quantization:
quantization constants themselves are quantized. This reduces memory
overhead of the quantization statistic storage.

> *Trade-off: QLoRA adds 1-2% training time overhead due to
> quantization/de-quantization overhead, but saves \~4x in GPU memory,
> enabling fine-tuning at massive scales on modest hardware.*

1.3 RLHF (Reinforcement Learning from Human Feedback)
-----------------------------------------------------

RLHF is a three-phase pipeline used to align LLMs with human
preferences:

-   Phase 1 -- Supervised Fine-Tuning (SFT): The model is fine-tuned on
    a dataset of high-quality human-written demonstrations. Example
    input-output pairs guide the model toward desired behavior.

-   Phase 2 -- Reward Model Training: A separate reward model is trained
    on preference pairs. Humans rank two completions from the SFT model:
    \"Completion A is better than Completion B.\" The reward model
    learns to assign higher scores to preferred outputs.

-   Phase 3 -- RL Policy Optimization: PPO (Proximal Policy
    Optimization) fine-tunes the SFT model to maximize expected reward
    from the reward model, subject to a KL divergence penalty from the
    SFT baseline to prevent mode collapse.

RLHF was the technique behind GPT-3.5\'s superior alignment compared to
GPT-3. However, RLHF is complex: training three separate models, careful
hyperparameter tuning for PPO, and substantial computational cost.
Recent open-source models (LLaMA 2, Mistral) shifted toward simpler
alternatives.

1.4 DPO (Direct Preference Optimization)
----------------------------------------

DPO (2023, Rafailov et al.) eliminates the separate reward model and RL
phase entirely. It reframes preference learning as maximum likelihood
estimation on preference pairs. Given a pair of responses (y\_w
preferred over y\_l), DPO optimizes:

> Loss = -log sigmoid( beta \* log(pi(y\_w\|x) / pi\_ref(y\_w\|x)) -
> beta \* log(pi(y\_l\|x) / pi\_ref(y\_l\|x)) )

The policy π and reference model π\_ref are used to compute log
probability ratios. By optimizing this objective directly, DPO achieves
alignment without training a separate reward model or running PPO. The
training is stable, interpretable, and requires only preference
pairs---not explicit reward labels.

> *Impact: DPO is now the preferred method for open-model alignment
> (LLaMA 3, Mistral 7B, Qwen). It is simpler, faster to train, and
> produces comparable or better results than RLHF. DPO-tuned models
> often outperform RLHF-tuned baselines on human preference
> evaluations.*

1.5 When to Fine-Tune vs Prompt vs RAG
--------------------------------------

The choice of approach depends on the problem:

  **Scenario**                                  **Recommended Approach**               **Cost & Latency**                **When to Use**
  --------------------------------------------- -------------------------------------- --------------------------------- ----------------------------------------------------
  Few examples needed (1-5)                     Few-shot prompting                     Low cost, low latency             Quick prototyping, domain-general tasks
  Domain vocabulary, style, tone critical       SFT fine-tuning or LoRA                Moderate cost, low latency        Specialized industries, brand voice, custom format
  Private/proprietary knowledge                 RAG (retrieval-augmented generation)   Low compute, variable latency     Contracts, internal docs, real-time data
  Behavioral alignment, instruction-following   DPO fine-tuning                        Moderate cost, low latency        Aligning model with safety policies
  Latency-critical structured output            Fine-tuned small model                 Moderate cost, very low latency   Production APIs, edge deployment

Hybrid approaches are common: use RAG for knowledge, fine-tune for
style, and prompt-engineer for task specification. The best approach
often combines multiple techniques.

2. Reasoning Models
===================

Reasoning models represent a paradigm shift in LLM behavior. Traditional
LLMs generate answers token-by-token, committing to a path immediately.
Reasoning models generate extended chains-of-thought internally,
exploring multiple solution paths before answering. This
trade-off---spending more tokens to think, then answering---dramatically
improves accuracy on difficult problems.

2.1 Chain-of-Thought (CoT)
--------------------------

Chain-of-Thought prompting is the foundational technique. Appending
\"Let\'s think step by step\" or providing examples of reasoning traces
causes models to produce intermediate reasoning before answering.
Few-shot CoT (demonstrating reasoning in examples) is more effective
than zero-shot CoT.

Wei et al. (2022) showed that CoT improves performance on math, common
sense reasoning, and symbolic manipulation tasks. For a GSM8K arithmetic
benchmark, GPT-3 zero-shot achieved 17.7% accuracy; with CoT, it jumped
to 40.7%. The key insight: emergent reasoning capability appears at
scale---smaller models don\'t benefit from CoT as much.

2.2 o1 / o3 (OpenAI)
--------------------

OpenAI\'s o1 model (2024) and upcoming o3 (announced 2025) are trained
via reinforcement learning to search for correct reasoning chains before
answering. The training process rewards models for finding correct
solutions, causing them to discover reasoning patterns without explicit
supervision.

Key distinguishing features:

-   Thinking tokens: Generated internally, not shown to user. Contains
    the model\'s extended reasoning.

-   Extended reasoning: o1 uses 10x-100x more tokens internally than
    traditional LLMs for a single query.

-   Superior accuracy on benchmarks: o1 achieves 94% on AIME (American
    Invitational Mathematics Examination), outperforming GPT-4o. On GPQA
    (Graduate-level Google-Proof Q&A), o1 reaches 87.7%.

-   Latency trade-off: Takes 5-30 seconds per query due to internal
    reasoning. Not suitable for real-time interactive applications.

> *Use case: o1 excels at verification, complex math, scientific
> problem-solving, coding competitions. Not recommended for
> general-purpose chat or summarization where latency matters.*

2.3 DeepSeek-R1
---------------

DeepSeek-R1 is an open-weight reasoning model trained purely via
reinforcement learning (GRPO: Group Relative Policy Optimization)
without any supervised chain-of-thought data. The model discovers
reasoning patterns through RL rewards alone.

Remarkable finding: DeepSeek-R1 spontaneously developed self-reflection
behavior. The model learned to doubt answers, reconsider approaches, and
correct mistakes---all without explicit training. Available as:

-   R1-Zero: Pure RL, 671B parameters. No supervised data. Slower
    training but novel reasoning patterns.

-   R1: RL + distillation from o1-style data. More stable and slightly
    better calibrated.

DeepSeek-R1 achieves competitive performance with o1 on math/coding
benchmarks. Critical advantage: open-weight and can be self-hosted or
fine-tuned. Disadvantage: Requires custom infrastructure due to size;
inference cost is high.

2.4 Claude Extended Thinking (3.7 Sonnet)
-----------------------------------------

Anthropic\'s Claude Sonnet 3.7 (2025) supports an optional extended
thinking mode. Unlike o1\'s hidden thinking, Claude\'s extended thinking
is visible as a scratchpad in the response. Users can see the model\'s
reasoning process.

Budget tokens allow tuning depth: low budget = quick thinking, high
budget = deep reasoning. The feature is transparent: users see both
thinking and final answer, enabling inspection and debugging of the
reasoning process.

2.5 When to Use Reasoning Models
--------------------------------

  **Task Type**                           **Standard LLM**   **Reasoning Model**   **Latency Notes**
  --------------------------------------- ------------------ --------------------- ----------------------------------------
  General Q&A, summarization              Yes                No                    Reasoning adds 10-30s overhead
  Mathematical proofs, competition math   No (error-prone)   Yes                   O1/R1 excel; 20-30s latency acceptable
  Debugging complex code                  Sometimes          Yes                   Deep reasoning needed; user waits
  Scientific paper comprehension          Maybe              Yes                   R1/O1 reach PhD-level understanding
  Structured entity extraction            Yes                No                    No reasoning needed; latency critical
  Recursive/multi-step logic puzzles      Weak               Yes                   Reasoning prevents dead ends

3. Embedding Models
===================

Embeddings are dense vector representations of text in high-dimensional
space (typically 384 to 3072 dimensions). Semantic similarity is
computed as cosine similarity of embedding vectors. Embeddings are the
foundation of RAG, semantic search, and vector databases.

3.1 Embedding Model Architecture
--------------------------------

Most embedding models are encoder-only Transformers with either
mean-pooling or \[CLS\] token extraction. Training uses contrastive
learning: positive pairs (semantically similar texts) are pulled close
in vector space, negative pairs are pushed apart.

Standard architecture:

-   Input: Tokenized text, up to 512-8192 tokens

-   Backbone: 6-24 Transformer layers

-   Pooling: Mean pooling across tokens or \[CLS\] token extraction

-   Output: Fixed-dimension dense vector (e.g., 1536d for OpenAI, 3072d
    for text-embedding-3-large)

Evaluation uses MTEB (Massive Text Embedding Benchmark), which tests 56
datasets across 8 task categories (retrieval, clustering, semantic
similarity, etc.). MTEB scores range 0-100; leaderboard publishes model
rankings.

3.2 Key Embedding Models (2024-2026)
------------------------------------

  **Model**                         **Dimensions**   **Context**   **License**   **MTEB Score**   **Best Use Case**
  --------------------------------- ---------------- ------------- ------------- ---------------- -----------------------------------
  text-embedding-3-large (OpenAI)   3072             8k tokens     Proprietary   64.9             Production SOTA; Matryoshka
  text-embedding-3-small (OpenAI)   1536             8k tokens     Proprietary   62.3             Fast retrieval, cost-efficient
  E5-large-v2                       1024             512 tokens    CC-BY-NC      56.0             Open-source; good for fine-tuning
  BGE-M3 (BAAI)                     1024             8k tokens     MIT           59.2             Multilingual; multi-vector
  Cohere Embed V3                   1024             512 tokens    Proprietary   64.1             Enterprise; built-in reranking
  Voyage-3 (Anthropic)              1024             16k tokens    Proprietary   63.5             Long context; Claude optimization
  NV-Embed-v2 (NVIDIA)              4096             32k tokens    Proprietary   66.2             SOTA MTEB 2024; compute-heavy

For production RAG, text-embedding-3-large remains the gold standard
(highest MTEB, Matryoshka support, 8k context). For cost-conscious
deployments, text-embedding-3-small or BGE-M3 offer excellent balance.
For enterprise, Cohere Embed V3 offers better integration.

3.3 Matryoshka Representation Learning (MRL)
--------------------------------------------

OpenAI\'s text-embedding-3 models use Matryoshka Representation
Learning---a training technique that produces embeddings where truncated
subsets remain meaningful. A 3072-dimensional vector from
text-embedding-3-large can be truncated to 256, 512, or 1024 dimensions
with minimal information loss.

Practical implication: Truncating to 256 dimensions reduces vector
storage by 12x, shrinking vector DB memory from 3.2TB (for 1M docs) to
256GB. Query latency decreases proportionally. Most vector DBs support
storing truncated dimensions.

> *Strategic advantage: Matryoshka embeddings provide a
> performance-vs-cost knob. Start with truncated embeddings for speed;
> use full embeddings for highest recall if needed.*

3.4 Practical Embedding Considerations
--------------------------------------

Chunking strategy affects embedding quality. Large chunks (1000+ tokens)
may conflate multiple topics; small chunks (64 tokens) may be too
fragmented. Typical sweet spot: 128-512 tokens per chunk. Semantic
chunking (splitting at semantic boundaries) outperforms fixed-size
chunking.

Late-interaction models (ColBERT) store per-token embeddings rather than
a single vector per document chunk. This enables more granular relevance
matching but requires 100x more storage. Cross-encoder re-rankers are
separate models (distinct from bi-encoder embeddings) that score
query-document pairs jointly, improving retrieval precision
significantly.

4. Tool Use / Function Calling
==============================

Tool use (also called function calling or function use) extends LLMs
with the ability to invoke external functions or APIs. The LLM decides
when tools are needed, generates structured tool calls, and the host
executes them. This is the foundation of agentic AI systems.

4.1 Mechanism
-------------

The mechanism is straightforward:

-   1\. System prompt includes JSON schemas describing available tools
    (name, description, required/optional parameters).

-   2\. User sends a natural language query.

-   3\. LLM evaluates whether tool invocation is needed. If yes,
    generates structured JSON specifying tool\_name and arguments.

-   4\. Host intercepts the tool call, validates it, executes the
    referenced function, and returns the result.

-   5\. LLM continues with the tool result injected into context,
    generates final answer.

> Tool call format (OpenAI-style):
>
> {
>
> \"type\": \"function\",
>
> \"function\": {
>
> \"name\": \"search\_docs\",
>
> \"arguments\": \"{\\\"query\\\": \\\"LLM fine-tuning\\\"}\"
>
> }
>
> }

4.2 Structured Output
---------------------

JSON mode and structured output (grammar-constrained decoding) guarantee
the model outputs valid JSON conforming to a user-specified schema.
Implemented via logit masking or constrained beam search: only tokens
leading to valid JSON are allowed at each step.

Critical for production: Structured output ensures the host can parse
tool calls reliably without fallback parsing logic. Most modern LLMs
support structured output (OpenAI GPT-4, Claude 3.5+, Gemini 1.5, Llama
3.1+).

4.3 Parallel Tool Calls
-----------------------

Modern LLMs (GPT-4o, Claude 3.5 Sonnet, Gemini 1.5) can emit multiple
tool calls in a single response for parallel execution. Example: If a
query asks \"Summarize the latest earnings report and compare it to
competitors,\" the model can emit two search tool calls simultaneously.
The host executes both in parallel, then the model synthesizes results.

Parallel tool calls reduce multi-step latency from sequential execution,
critical for real-time agent applications.

4.4 Key Considerations for Tool Use in Production
-------------------------------------------------

  **Consideration**    **Challenge**                                       **Solution**
  -------------------- --------------------------------------------------- --------------------------------------------------------------------
  Tool schema design   Poorly described parameters lead to hallucination   Clear descriptions, examples, validation hints in schema
  Error handling       Tool fails or returns unexpected format             Graceful error catching, retry logic, timeout management
  Hallucination        Model invokes non-existent tools or wrong params    Constrain tool calls with structured output; validate before exec
  Security             Malicious/rogue tool invocations                    Allowlist tools, validate arguments, least-privilege execution
  Cost control         Tool calls consume tokens                           Log tool calls, measure cost, set invocation budgets
  Latency              Tool execution blocking agent                       Parallel tool calls, async execution, response streaming
  Observability        Debugging agent failures                            Log all tool calls/results, trace execution path, user attribution

> *Best practice: Tool calls should be treated as first-class citizens.
> Log every invocation, result, and latency. This is essential for
> debugging, cost attribution, and improving the system over time.*

**End of Document**
