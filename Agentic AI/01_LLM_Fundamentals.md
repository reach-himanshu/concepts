**AGENTIC AI DEEP DIVE**

**Document 01**

Large Language Models --- Fundamentals, History & Architecture

Audience: Tech Leads & Architects \| February 2026

[1. What is a Large Language Model? 4](#what-is-a-large-language-model)

[1.1 Key Terminology 4](#key-terminology)

[2. History of LLMs --- A Timeline 5](#history-of-llms-a-timeline)

[2.1 Pre-Transformer Era (2013--2017) 5](#pre-transformer-era-20132017)

[Word2Vec (2013) --- Google 5](#word2vec-2013-google)

[GloVe (2014) --- Stanford 5](#glove-2014-stanford)

[ELMo (2018) --- AllenNLP 5](#elmo-2018-allennlp)

[2.2 Transformer Revolution (2017--2019)
5](#transformer-revolution-20172019)

[Transformer (2017) --- Google Brain / DeepMind
5](#transformer-2017-google-brain-deepmind)

[GPT-1 (2018) --- OpenAI 5](#gpt-1-2018-openai)

[BERT (2018) --- Google 6](#bert-2018-google)

[GPT-2 (2019) --- OpenAI 6](#gpt-2-2019-openai)

[2.3 Scale and RLHF Era (2020--2022) 6](#scale-and-rlhf-era-20202022)

[GPT-3 (2020) --- OpenAI 6](#gpt-3-2020-openai)

[T5 (2020) --- Google 6](#t5-2020-google)

[InstructGPT / ChatGPT (2022) --- OpenAI
6](#instructgpt-chatgpt-2022-openai)

[2.4 Modern Foundation Model Era (2023--2026)
7](#modern-foundation-model-era-20232026)

[GPT-4 (2023) --- OpenAI 7](#gpt-4-2023-openai)

[LLaMA / LLaMA-2 / LLaMA-3 (2023--2024) --- Meta
7](#llama-llama-2-llama-3-20232024-meta)

[Claude Series (2023--2025) --- Anthropic
7](#claude-series-20232025-anthropic)

[Gemini 1.5 Pro (2024) --- Google 7](#gemini-1.5-pro-2024-google)

[DeepSeek-R1 (2025) --- DeepSeek AI 7](#deepseek-r1-2025-deepseek-ai)

[3. LLM Types and Architectures 9](#llm-types-and-architectures)

[3.1 Encoder-Only Models 9](#encoder-only-models)

[Architecture 9](#architecture)

[When to Use Encoder-Only Models 9](#when-to-use-encoder-only-models)

[3.2 Decoder-Only Models (Autoregressive)
9](#decoder-only-models-autoregressive)

[Architecture 9](#architecture-1)

[When to Use Decoder-Only Models 10](#when-to-use-decoder-only-models)

[3.3 Encoder-Decoder (Seq2Seq) Models
10](#encoder-decoder-seq2seq-models)

[Architecture 10](#architecture-2)

[When to Use Encoder-Decoder Models
10](#when-to-use-encoder-decoder-models)

[4. Core Architecture: The Transformer
12](#core-architecture-the-transformer)

[4.1 The Attention Mechanism 12](#the-attention-mechanism)

[Scaled Dot-Product Attention 12](#scaled-dot-product-attention)

[Intuitive Understanding 12](#intuitive-understanding)

[4.2 Multi-Head Attention 12](#multi-head-attention)

[Why Multiple Heads? 12](#why-multiple-heads)

[4.3 Grouped Query Attention (GQA) 13](#grouped-query-attention-gqa)

[4.4 Positional Encoding --- From Sinusoidal to RoPE
13](#positional-encoding-from-sinusoidal-to-rope)

[Absolute Sinusoidal Encoding (Original Transformer)
13](#absolute-sinusoidal-encoding-original-transformer)

[Learned Absolute Positions (GPT-2, BERT)
13](#learned-absolute-positions-gpt-2-bert)

[Rotary Position Embeddings (RoPE) 13](#rotary-position-embeddings-rope)

[ALiBi (Attention with Linear Biases)
14](#alibi-attention-with-linear-biases)

[4.5 Feed-Forward Networks (FFN) 14](#feed-forward-networks-ffn)

[4.6 Layer Normalization 14](#layer-normalization)

[5. T5: Text-to-Text Transfer Transformer
15](#t5-text-to-text-transfer-transformer)

[5.1 The Text-to-Text Framework 15](#the-text-to-text-framework)

[5.2 Architecture Specifics 15](#architecture-specifics)

[6. Mixture of Experts (MoE) 16](#mixture-of-experts-moe)

[6.1 Core Concept 16](#core-concept)

[6.2 Routing Mechanisms 16](#routing-mechanisms)

[Token-Choice Routing (Switch Transformer, 2021)
16](#token-choice-routing-switch-transformer-2021)

[Expert-Choice Routing 16](#expert-choice-routing)

[Shared Experts (DeepSeek-MoE) 16](#shared-experts-deepseek-moe)

[6.3 Practical Considerations for MoE in Production
16](#practical-considerations-for-moe-in-production)

[6.4 Key MoE Models (2024--2026) 17](#key-moe-models-20242026)

[7. LLM Selection Framework for Architects
18](#llm-selection-framework-for-architects)

[7.1 Key Selection Dimensions 18](#key-selection-dimensions)

[7.2 Model Selection by Use Case 18](#model-selection-by-use-case)

[7.3 Cost Considerations (API Pricing as of Feb 2026)
19](#cost-considerations-api-pricing-as-of-feb-2026)

[8. Summary and Key Takeaways 20](#summary-and-key-takeaways)

1. What is a Large Language Model?
==================================

A Large Language Model (LLM) is a deep neural network trained on massive
text corpora to model the probability distribution of token sequences.
Given a sequence of tokens, an LLM predicts the next token, enabling it
to generate coherent, contextually relevant text. What distinguishes
LLMs from earlier NLP models is their emergent capabilities ---
reasoning, code synthesis, multilingual translation, and instruction
following --- that appear as model scale increases, without being
explicitly trained for.

LLMs are built on the Transformer architecture introduced by Vaswani et
al. in 2017 (\"Attention Is All You Need\"). The core insight is that
attention mechanisms, rather than recurrence, are sufficient to model
long-range dependencies in sequences. Modern LLMs scale this mechanism
across billions or even trillions of parameters.

1.1 Key Terminology
-------------------

  **Term**         **Definition**
  ---------------- -------------------------------------------------------------------------------------------------------------------------------------
  Token            The fundamental unit processed by an LLM. Usually \~3/4 of a word. GPT-4 uses \~100K-token vocabulary via byte-pair encoding (BPE).
  Context Window   Maximum number of tokens the model can process in a single forward pass. Ranges from 4K (older models) to 1M+ (Gemini 1.5 Pro).
  Parameter        A learnable weight in the neural network. GPT-4 is estimated at \~1.8T parameters; LLaMA-3-8B has 8B.
  Inference        Running a trained model to generate output from an input prompt.
  Pre-training     The initial training phase on raw text using next-token prediction (self-supervised learning).
  RLHF             Reinforcement Learning from Human Feedback --- used to align model behavior with human preferences post pre-training.
  Temperature      Sampling parameter (0--2) controlling randomness. 0 = greedy deterministic, 1 = balanced, \>1 = more creative.
  Top-p / Top-k    Sampling strategies to limit token candidates. Top-p (nucleus) samples from the smallest set summing to p probability.

2. History of LLMs --- A Timeline
=================================

Understanding the evolution of LLMs is essential for architects
evaluating which model generation is appropriate for a given use case.
Each era introduced architectural or training innovations that enabled
qualitatively new capabilities.

2.1 Pre-Transformer Era (2013--2017)
------------------------------------

### Word2Vec (2013) --- Google

The first widely-adopted dense vector representation for words. Uses a
shallow two-layer neural network to learn word embeddings from
co-occurrence statistics. Introduced concepts like vector arithmetic
(king - man + woman ≈ queen) that underpin modern semantic search.

-   Architecture: CBOW (Continuous Bag of Words) or Skip-gram

-   Limitation: Static embeddings --- same vector regardless of context
    (\"bank\" = river bank or financial bank)

### GloVe (2014) --- Stanford

Global Vectors for Word Representation. Combines global co-occurrence
matrix factorization with local context window methods. Produced richer
embeddings than Word2Vec for some tasks.

### ELMo (2018) --- AllenNLP

Embeddings from Language Models. The first contextual embeddings ---
word representations change based on surrounding context using a
bidirectional LSTM. This was a precursor to the transformer-based
contextual models. Key insight: deep contextualized representations
outperform static embeddings.

2.2 Transformer Revolution (2017--2019)
---------------------------------------

### Transformer (2017) --- Google Brain / DeepMind

The seminal paper \'Attention Is All You Need\' by Vaswani et al.
introduced the Transformer architecture. Replaced sequential RNN/LSTM
processing with parallelizable self-attention. Enabled much larger
models and shorter training times. All modern LLMs trace their
architecture to this paper.

> *Key innovation: Self-attention allows every token to directly attend
> to every other token in the sequence, capturing long-range
> dependencies that RNNs struggled with.*

### GPT-1 (2018) --- OpenAI

The first Generative Pre-trained Transformer. Used a decoder-only
Transformer pretrained on BooksCorpus (800M words) with next-token
prediction, then fine-tuned on downstream tasks. Demonstrated that
language model pretraining + task-specific fine-tuning outperforms
task-specific training from scratch.

-   Parameters: 117M

-   Context: 512 tokens

-   Training: Causal language modeling (unidirectional)

### BERT (2018) --- Google

Bidirectional Encoder Representations from Transformers. Introduced
masked language modeling (MLM) pretraining --- randomly mask tokens and
predict them using context from both directions. This bidirectional
context is critical for understanding tasks.

-   Architecture: Encoder-only Transformer

-   Parameters: 110M (base), 340M (large)

-   Key tasks: Classification, NER, Q&A (not generation)

### GPT-2 (2019) --- OpenAI

Scaled GPT-1 to 1.5B parameters. Demonstrated zero-shot task transfer
--- the model could perform summarization, translation, and QA without
any task-specific training. OpenAI controversially staged the release
due to concerns about misuse, drawing widespread attention to LLM
capabilities.

2.3 Scale and RLHF Era (2020--2022)
-----------------------------------

### GPT-3 (2020) --- OpenAI

175B parameters trained on 300B tokens from Common Crawl, WebText2,
Books, and Wikipedia. Introduced few-shot in-context learning at scale
--- providing 3-5 examples in the prompt dramatically improved
performance without weight updates. This was a fundamental capability
shift.

> *GPT-3 demonstrated that scale alone (without architectural changes)
> unlocks qualitatively new emergent capabilities --- a finding that
> drove the subsequent compute arms race.*

### T5 (2020) --- Google

Text-to-Text Transfer Transformer. Unified all NLP tasks into a text-in,
text-out format using an encoder-decoder architecture. Pretrained using
a span corruption objective. Highly influential for multitask learning
and still widely used for fine-tuning on classification, summarization,
and translation tasks.

### InstructGPT / ChatGPT (2022) --- OpenAI

Applied Reinforcement Learning from Human Feedback (RLHF) to align GPT-3
with human instructions. Three-phase process: supervised fine-tuning on
demonstrations, reward model training on human comparisons, PPO policy
optimization. This dramatically improved instruction following and
safety. ChatGPT (Dec 2022) used this approach on GPT-3.5 and became the
fastest-growing consumer application in history.

2.4 Modern Foundation Model Era (2023--2026)
--------------------------------------------

### GPT-4 (2023) --- OpenAI

Multimodal (text + images), estimated 1.8T parameters in an MoE
architecture. Introduced system prompts for instruction. Scored in top
\~10% on most professional licensing exams. Context window expanded to
128K tokens. Spawned a wave of GPT-4-level capability applications.

### LLaMA / LLaMA-2 / LLaMA-3 (2023--2024) --- Meta

Open-weight models trained efficiently on high-quality data. LLaMA-3
(70B, 405B) demonstrated that open models can approach proprietary model
quality. This enabled the open-source ecosystem, including fine-tuning
communities using LoRA and QLoRA techniques. LLaMA-3.3 70B is a current
state-of-the-art open model (Feb 2026).

### Claude Series (2023--2025) --- Anthropic

Constitutional AI (CAI) approach with RLHF. Claude 3.5 (Sonnet, Haiku,
Opus) introduced 200K token context windows, strong reasoning, and
vision capabilities. Claude 3.7 Sonnet (2025) introduced hybrid
reasoning with extended thinking --- switchable between instant response
and deep chain-of-thought reasoning.

### Gemini 1.5 Pro (2024) --- Google

Introduced 1M-token context window using Ring Attention and Multi-Query
Attention innovations. Enables processing entire codebases, books, or
hour-long videos in a single prompt. Gemini 2.0 (2025) added native tool
use and real-time audio/video.

### DeepSeek-R1 (2025) --- DeepSeek AI

Open-weight reasoning model trained with pure reinforcement learning
(GRPO) --- no supervised fine-tuning on chain-of-thought data. Matched
or exceeded o1-preview on math, coding, and reasoning benchmarks at a
fraction of the compute cost. Its release caused significant market
disruption and demonstrated that efficient training techniques could
close the gap with proprietary models.

  **Model**           **Released**   **Params**     **Context**   **Type**   **Key Innovation**
  ------------------- -------------- -------------- ------------- ---------- ---------------------------------------
  GPT-3               2020           175B           4K            Closed     Few-shot in-context learning at scale
  T5                  2020           11B            512           Open       Unified text-to-text pretraining
  GPT-4               2023           \~1.8T (MoE)   128K          Closed     Multimodal, RLHF, MoE scaling
  LLaMA-3.3           2024           70B/405B       128K          Open       Open-weight, high efficiency
  Claude 3.7 Sonnet   2025           Unknown        200K          Closed     Hybrid thinking (instant + extended)
  Gemini 1.5 Pro      2024           Unknown        1M            Closed     1M context, Ring Attention
  DeepSeek-R1         2025           671B (MoE)     128K          Open       RL-only reasoning, efficient training
  Qwen 2.5 72B        2024           72B            128K          Open       Strong multilingual, efficient

3. LLM Types and Architectures
==============================

LLMs differ fundamentally in their architectural design choices. The
three main families --- encoder-only, decoder-only, and encoder-decoder
--- have distinct strengths that determine their suitability for
different tasks.

3.1 Encoder-Only Models
-----------------------

Encoder-only models process the entire input sequence bidirectionally.
Every token attends to every other token in both directions. This makes
them excellent for understanding and classification tasks, where the
goal is to produce a rich representation of the input rather than
generate new text.

### Architecture

Multiple stacked Transformer encoder layers. Each layer applies
multi-head self-attention (bidirectional) followed by a feed-forward
network and layer normalization. The output is a sequence of contextual
embeddings --- one per input token.

-   Canonical models: BERT, RoBERTa, DeBERTa, ELECTRA, ModernBERT (2024)

-   Training objective: Masked Language Modeling (MLM) --- predict
    randomly masked tokens

-   Output: Dense embedding vectors (not generative)

### When to Use Encoder-Only Models

  **Task**                                  **Why Encoder Excels**
  ----------------------------------------- ----------------------------------------------------------------
  Text Classification (sentiment, intent)   Bidirectional context gives full picture before classification
  Named Entity Recognition (NER)            Token-level understanding benefits from full context
  Semantic Search / Embedding Generation    Produces rich contextual embeddings for similarity matching
  Extractive Question Answering             Must identify span in existing text, not generate new text
  Natural Language Inference (NLI)          Comparing premise and hypothesis requires full context

3.2 Decoder-Only Models (Autoregressive)
----------------------------------------

Decoder-only models generate text left-to-right, one token at a time.
Each token can only attend to previous tokens (causal masking). This
architectural choice makes them computationally efficient at generation
and capable of in-context learning through the autoregressive training
objective.

### Architecture

Multiple stacked Transformer decoder layers (without the encoder
cross-attention). Each layer applies causally-masked multi-head
self-attention followed by a feed-forward network. At inference, the
model generates tokens one at a time, feeding each generated token back
as input.

-   Canonical models: GPT series, LLaMA series, Claude, Mistral, Falcon,
    Phi

-   Training objective: Causal Language Modeling (CLM) --- predict next
    token given all previous tokens

-   Dominant paradigm: \~95% of LLMs deployed in 2024-2026 are
    decoder-only

> *Architectural insight: Causal masking means the model sees an average
> of N/2 tokens per token during training (where N is sequence length),
> making decoder-only models surprisingly efficient despite apparent
> limitations.*

### When to Use Decoder-Only Models

  **Task**                         **Why Decoder Excels**
  -------------------------------- --------------------------------------------------------------------
  Text Generation / Completion     Trained to generate coherent continuations
  Instruction Following (chat)     RLHF fine-tuning aligns well with user instructions
  Code Generation                  Sequential token prediction aligns with left-to-right code writing
  Few-shot / Zero-shot reasoning   In-context learning leverages the generation mechanism
  Agentic tool use                 Can generate structured JSON tool calls within generation loop

3.3 Encoder-Decoder (Seq2Seq) Models
------------------------------------

Encoder-decoder models use both components. The encoder processes the
input sequence into a latent representation; the decoder attends to this
representation via cross-attention while generating output tokens
autoregressively. This dual-component design is optimal for
transformation tasks where both understanding and generation are needed.

### Architecture

Encoder: Bidirectional self-attention over input. Decoder: Causal
self-attention + cross-attention to encoder output. The cross-attention
mechanism allows the decoder to selectively focus on relevant parts of
the encoded input at each generation step.

-   Canonical models: T5, BART, mT5, Flan-T5, PegasusX

-   Training: Span corruption (T5), denoising (BART)

-   Still widely used for fine-tuned, task-specific deployments

### When to Use Encoder-Decoder Models

  **Task**                           **Why Enc-Dec Excels**
  ---------------------------------- ------------------------------------------------------------------------------------------------
  Machine Translation                Input and output are different languages --- encoder captures source, decoder generates target
  Summarization                      Encoder comprehends long document; decoder generates compressed summary
  Question Answering (abstractive)   Encode document + question; decode generated answer
  Data-to-text generation            Structured input (tables) encoded; natural language output decoded

  **Dimension**         **Encoder-Only**               **Decoder-Only**          **Encoder-Decoder**
  --------------------- ------------------------------ ------------------------- -------------------------------------------------
  Attention direction   Bidirectional                  Unidirectional (causal)   Encoder: bidirectional; Decoder: causal + cross
  Primary use           Understanding/classification   Generation/completion     Transformation (src → tgt)
  In-context learning   Poor (not generative)          Excellent                 Limited
  Embedding quality     Excellent                      Good (with pooling)       Good
  Inference cost        Low (single pass)              High (autoregressive)     Medium
  Examples              BERT, DeBERTa                  GPT-4, Claude, LLaMA      T5, BART, Flan-T5

4. Core Architecture: The Transformer
=====================================

To make sound architectural decisions about LLMs, tech leads must
understand the internal components of the Transformer. Each component
represents a design choice with performance, cost, and capability
implications.

4.1 The Attention Mechanism
---------------------------

Attention is the core operation enabling LLMs to model relationships
between tokens, regardless of their distance in the sequence. The
fundamental idea: for each token (query), compute a weighted sum of all
other tokens\' values, where the weights are proportional to the
similarity (compatibility) between the query and each key.

### Scaled Dot-Product Attention

Given an input sequence X of dimension d\_model, three learned linear
projections produce Q (queries), K (keys), and V (values). The attention
output is computed as:

> Attention(Q, K, V) = softmax(QK\^T / sqrt(d\_k)) \* V

Where d\_k is the key dimension. The scaling factor sqrt(d\_k) prevents
extremely small gradients when d\_k is large (dot products grow with
dimensionality).

### Intuitive Understanding

-   Query (Q): \'What am I looking for?\' --- the current token\'s
    question about context

-   Key (K): \'What do I offer?\' --- each token\'s indexable signature

-   Value (V): \'What information do I carry?\' --- the content
    retrieved if matched

-   Softmax output: attention weights summing to 1 across all positions

> *Practical implication: Attention computes O(n\^2) interactions for
> sequence length n, making it quadratic in memory and compute. This is
> why extending context windows is expensive and drove innovations like
> Flash Attention, Linear Attention, and Ring Attention.*

4.2 Multi-Head Attention
------------------------

Rather than computing one attention function, multi-head attention
computes h attention functions in parallel, each with different learned
projections. The outputs are concatenated and projected back to
d\_model.

> MultiHead(Q, K, V) = Concat(head\_1, \..., head\_h) \* W\_O
>
> head\_i = Attention(QW\_i\^Q, KW\_i\^K, VW\_i\^V)

### Why Multiple Heads?

Each attention head can specialize in attending to different types of
relationships simultaneously. Empirical analysis shows that heads
develop specializations such as:

-   Syntactic heads: Attend to subject-verb agreement, dependency
    relations

-   Coreference heads: Track pronoun-noun resolution across sentences

-   Positional heads: Focus on adjacent tokens (local context)

-   Semantic heads: Capture topical relatedness regardless of position

Typical configurations: GPT-3 uses 96 heads with d\_model=12288;
LLaMA-3-8B uses 32 heads with d\_model=4096.

4.3 Grouped Query Attention (GQA)
---------------------------------

Standard multi-head attention creates separate K/V projections for every
head, which is expensive at inference time (KV cache grows with n\_heads
\* context\_length). Grouped Query Attention (GQA) shares K/V
projections across groups of query heads.

-   MHA: Each query head has its own K/V head (n\_heads K/V heads total)

-   MQA: All query heads share a single K/V pair (1 K/V head) --- faster
    but quality degrades

-   GQA: Query heads are grouped; each group shares K/V heads ---
    optimal trade-off

LLaMA-3 uses GQA with 8 K/V heads for 32 query heads. This reduces KV
cache memory by 4x with minimal quality loss --- critical for serving
long-context requests efficiently.

4.4 Positional Encoding --- From Sinusoidal to RoPE
---------------------------------------------------

Transformers have no inherent notion of token order --- attention is
permutation-equivariant. Positional information must be explicitly
injected. This has evolved significantly.

### Absolute Sinusoidal Encoding (Original Transformer)

Fixed sine and cosine functions of different frequencies encode each
position. Added to token embeddings before the first layer. Simple but
does not generalize to sequences longer than training length.

> PE(pos, 2i) = sin(pos / 10000\^(2i/d\_model))
>
> PE(pos, 2i+1) = cos(pos / 10000\^(2i/d\_model))

### Learned Absolute Positions (GPT-2, BERT)

Instead of fixed functions, position embeddings are learned parameters.
More flexible, but still fails to generalize beyond training context
length. GPT-2\'s 1024 position embeddings are learned; positions beyond
1024 are undefined.

### Rotary Position Embeddings (RoPE)

Introduced by Su et al. (2021) and adopted by LLaMA, GPT-NeoX, PaLM, and
most modern decoder-only models. RoPE encodes position by rotating the
query and key vectors in the complex plane before computing attention.
Unlike absolute methods, it encodes relative position implicitly through
the dot product.

Key properties of RoPE:

-   Relative position awareness: QK\^T naturally reflects the relative
    position between tokens, not absolute position

-   Long-context extrapolation: With adjustments (YaRN, LongRoPE),
    models generalize to context lengths beyond training

-   No added parameters: RoPE is a mathematical operation on existing
    Q/K vectors

-   Decay with distance: Tokens far apart contribute less to attention
    naturally

> *RoPE is now the de facto standard for positional encoding in
> decoder-only LLMs. Understanding RoPE interpolation/extrapolation is
> essential when extending model context windows.*

### ALiBi (Attention with Linear Biases)

An alternative to RoPE used in MPT and BLOOM. Adds a fixed, non-learned
bias to attention scores proportional to token distance. Simple,
efficient, and extrapolates well to long contexts --- but somewhat less
expressive than RoPE.

4.5 Feed-Forward Networks (FFN)
-------------------------------

After attention, each Transformer layer applies a position-wise
feed-forward network. Two linear transformations with a non-linearity:

> FFN(x) = max(0, xW\_1 + b\_1)W\_2 + b\_2

Modern variants use SwiGLU activation (LLaMA, GPT-4 likely) or GELU
(GPT-3), which outperform ReLU. The FFN is applied independently to each
token position --- no cross-token interaction occurs here (that happens
in attention).

The FFN expansion ratio is typically 4x d\_model (e.g., d\_model=4096 →
FFN inner=16384). The FFN layers constitute \~2/3 of total model
parameters and are where most \'knowledge storage\' occurs.

4.6 Layer Normalization
-----------------------

Normalization stabilizes training. The original Transformer used
post-layer normalization (norm after attention/FFN). Modern LLMs use
pre-layer normalization (norm before) or RMSNorm (Root Mean Square
Normalization --- without mean centering, which is faster).

-   Pre-LN (LLaMA, GPT-4): More stable training, better convergence at
    scale

-   RMSNorm: \~10% faster than LayerNorm; used in LLaMA 2+, Mistral,
    Qwen

5. T5: Text-to-Text Transfer Transformer
========================================

T5 (Raffel et al., 2019) remains architecturally significant and widely
deployed for fine-tuned NLP tasks. Its key contribution is the
unification of all text processing tasks into a single format.

5.1 The Text-to-Text Framework
------------------------------

T5 reformulates every NLP task as a text-to-text problem by prepending
task prefixes to inputs:

  **Task**             **Input (with prefix)**                                 **Expected Output**
  -------------------- ------------------------------------------------------- ---------------------
  Translation          translate English to French: How are you?               Comment allez-vous?
  Summarization        summarize: \[long article text\]                        Brief summary
  Classification       sst2 sentence: This movie was great!                    positive
  Question Answering   question: What year? context: Event happened in 1984.   1984

5.2 Architecture Specifics
--------------------------

T5 uses a standard encoder-decoder Transformer with span corruption
pretraining rather than simple token masking. Random spans of input
tokens are replaced with sentinel tokens (e.g., \<extra\_id\_0\>), and
the decoder must reconstruct only the corrupted spans.

-   Variants: T5-Small (60M) → T5-XXL (11B) → T5-UL2 (20B) → Flan-T5
    (fine-tuned on 1,800 tasks)

-   Flan-T5 (2022): Fine-tuned T5 on a massive mixture of instruction
    tasks. Often outperforms models 5-10x larger on FLAN evaluation
    tasks

-   Key use cases in 2026: Embedding generation, extractive QA,
    structured output, multilingual NLP pipelines

6. Mixture of Experts (MoE)
===========================

Mixture of Experts is an architectural paradigm that dramatically
increases model capacity without proportionally increasing computational
cost. Understanding MoE is essential for evaluating frontier models like
GPT-4, Mixtral, DeepSeek-V3, and Grok-2.

6.1 Core Concept
----------------

In a standard dense Transformer, every parameter is activated for every
token. MoE replaces the FFN layers with a set of parallel \'expert\'
FFNs plus a learned routing network. For each token, the router selects
a subset of experts (typically top-2) to process that token. The other
experts are bypassed.

> MoE(x) = sum\_i \[ g\_i(x) \* Expert\_i(x) \] where only top-k g\_i
> are non-zero

This creates a sparse activation pattern: with 64 experts and top-2
routing, only 3.1% of expert parameters activate per token. You can have
a 640B total parameter model with only 20B active parameters per forward
pass --- the compute of a 20B model with the capacity of a 640B model.

6.2 Routing Mechanisms
----------------------

### Token-Choice Routing (Switch Transformer, 2021)

Each token independently selects its top-k experts via a learned linear
router + softmax. Simple and effective. Risk: load imbalance (some
experts become overloaded while others starve).

-   Solution: Auxiliary load balancing loss during training encourages
    uniform expert utilization

### Expert-Choice Routing

Instead of tokens choosing experts, each expert selects its top-k tokens
from the batch. Guarantees perfect load balance but can result in some
tokens being dropped if not selected by any expert. Used in some Google
systems.

### Shared Experts (DeepSeek-MoE)

DeepSeek-V2/V3 introduced a hybrid where a subset of experts are
always-active (shared experts) while others are routed. Shared experts
capture common knowledge; routed experts specialize. DeepSeek-V3 uses
256 experts with top-8 routing plus 1 always-on shared expert per layer.

6.3 Practical Considerations for MoE in Production
--------------------------------------------------

  **Consideration**        **Dense Model**          **MoE Model**
  ------------------------ ------------------------ -----------------------------------------------
  Compute per token        Full parameters active   Only top-k experts (\~5-15% of params)
  Memory footprint         Proportional to params   All experts must be loaded --- very high VRAM
  Serving infrastructure   Single GPU/node common   Multi-GPU expert parallelism required
  Training stability       Well understood          Requires careful routing, load balance tuning
  Latency                  Predictable              Variable depending on expert dispatch time
  Example                  LLaMA-3-70B (70B)        Mixtral-8x7B (47B total, 13B active)

> *Architecture decision point: MoE models offer better
> capability-per-FLOP during inference but require significantly more
> memory and more complex serving infrastructure. They\'re ideal for
> high-throughput batch inference but challenging for low-latency edge
> deployment.*

6.4 Key MoE Models (2024--2026)
-------------------------------

-   Mixtral-8x7B (Mistral AI): 8 experts, top-2 routing, 13B active
    params. Open weights. Strong performance-per-compute.

-   GPT-4 (OpenAI): Widely believed to be a large MoE (\~16 experts,
    \~1.8T total). Not officially confirmed.

-   DeepSeek-V3 (2024): 671B total, 37B active, 256 experts. Achieved
    GPT-4-level performance at dramatically lower training cost
    (\$5.6M).

-   Grok-2 (xAI): MoE architecture, strong coding and math performance.

7. LLM Selection Framework for Architects
=========================================

Choosing the right LLM involves multiple dimensions: task requirements,
latency constraints, cost envelope, data privacy, and infrastructure
complexity. This section provides a decision framework.

7.1 Key Selection Dimensions
----------------------------

  **Dimension**     **Questions to Ask**                          **Options**
  ----------------- --------------------------------------------- ---------------------------------------------------
  Task type         Generation? Classification? Embedding?        Decoder-only / Encoder-only / Enc-Dec
  Latency           Real-time (\<500ms)? Near-real-time? Batch?   Small model / API / Async batch
  Context length    Short docs (\<8K)? Long docs (\>100K)?        Standard / Extended context models
  Privacy           Data leaves org? Self-hosted allowed?         API (OpenAI/Anthropic) / Open weights on-prem
  Cost              Per-token budget? Volume?                     Proprietary API / Self-hosted open weights
  Reasoning depth   Simple extraction? Multi-step reasoning?      Standard LLM / Reasoning model (o1, R1)
  Multimodality     Text only? Images? Audio?                     Text-only / Multimodal (GPT-4V, Gemini, Claude 3)
  Fine-tuning       Domain adaptation needed?                     Open weights (LLaMA, Mistral) / API fine-tuning

7.2 Model Selection by Use Case
-------------------------------

  **Use Case**                       **Recommended Model Class**                                **Rationale**
  ---------------------------------- ---------------------------------------------------------- --------------------------------------------------
  High-volume semantic search        Embedding model (e.g., text-embedding-3-large, E5-large)   Optimized for embedding quality vs cost
  Document classification at scale   Encoder-only (DeBERTa-v3, ModernBERT)                      Fast inference, high classification accuracy
  Customer-facing chatbot            Claude 3.5 Sonnet / GPT-4o / Gemini 1.5 Flash              Instruction following, safety, multimodal
  Complex multi-step reasoning       Claude 3.7 Sonnet / o1 / DeepSeek-R1                       Extended thinking / chain-of-thought reasoning
  Code generation / copilot          Claude 3.5 Sonnet / GPT-4o / DeepSeek-Coder-V2             Strongest code benchmarks (HumanEval, SWE-bench)
  On-premises / air-gapped           LLaMA-3.3-70B / Mistral-Large / Qwen2.5-72B                Open weights, self-hostable, strong performance
  Edge / mobile inference            Phi-3.5 Mini / Gemma-2-2B / Qwen2.5-3B                     Quantized models for \<4GB VRAM or CPU inference
  Multilingual NLP pipeline          Flan-T5-XL / mT5 / Qwen2.5 (strong multilingual)           Purpose-built multilingual training
  Long-document analysis             Gemini 1.5 Pro (1M tokens) / Claude (200K)                 Native long context without chunking

7.3 Cost Considerations (API Pricing as of Feb 2026)
----------------------------------------------------

API pricing should be evaluated per use case. Key metrics: input token
cost, output token cost, batch discount availability, and throughput
limits.

  **Model**                 **Input (\$/M tokens)**   **Output (\$/M tokens)**   **Notes**
  ------------------------- ------------------------- -------------------------- --------------------------------
  GPT-4o                    \$2.50                    \$10.00                    Best-in-class, high throughput
  GPT-4o mini               \$0.15                    \$0.60                     Strong for simple tasks
  Claude 3.5 Sonnet         \$3.00                    \$15.00                    Strong reasoning, vision
  Claude 3.5 Haiku          \$0.80                    \$4.00                     Fast, cost-effective
  Gemini 1.5 Flash          \$0.075                   \$0.30                     Extremely cost-effective
  Gemini 1.5 Pro            \$1.25                    \$5.00                     1M context window
  Self-hosted LLaMA-3-70B   \~\$0.30--0.80 (infra)    \~\$0.30--0.80 (infra)     Depends on GPU utilization

> *Strategic recommendation: Use tiered routing. Route simple,
> high-volume queries to small fast models (Haiku, Flash, GPT-4o mini).
> Route complex reasoning tasks to premium models (Claude 3.7, o1,
> GPT-4o). This can reduce costs by 60-80% with minimal quality
> degradation.*

8. Summary and Key Takeaways
============================

This document has covered the foundational concepts every tech lead
should understand before making LLM architecture decisions:

-   LLM taxonomy: Encoder-only (understanding), Decoder-only (generation
    --- current dominant paradigm), Encoder-Decoder (transformation
    tasks)

-   History: From Word2Vec (2013) → Transformer (2017) → GPT-3 scale era
    → RLHF alignment (2022) → Frontier models (2023-2026)

-   Core attention mechanism: Scaled dot-product attention is O(n\^2),
    driving innovations like GQA, Flash Attention, and Ring Attention

-   Multi-head attention: Each head specializes in different
    relationship types; GQA reduces KV cache for efficient long-context
    serving

-   RoPE: The standard positional encoding for modern decoder-only LLMs;
    enables context extension via interpolation/extrapolation

-   T5: Unified text-to-text framework; Flan-T5 variants remain
    practical for fine-tuned task-specific deployment

-   MoE: Increases capacity at constant compute cost; requires multi-GPU
    memory; dominant in frontier models (GPT-4, Mixtral, DeepSeek-V3)

-   Selection framework: Match model family, size, and hosting mode to
    task type, latency, cost, and privacy constraints

Document 02 covers LLM Advanced Topics: Fine-tuning strategies (SFT,
LoRA, QLoRA, RLHF, DPO), Reasoning Models, Embedding Models, and Tool
Use (function calling, structured output).
