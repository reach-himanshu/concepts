**AGENTIC AI**

**Deep Dive**

**Retrieval-Augmented Generation**

Pipelines, Advanced Strategies & Evaluation

*Prepared for Tech Leads & Architects*

February 2026

**Table of Contents**

**1. Why RAG?**

**2. Basic RAG Pipeline**

**3. Chunking Strategies**

**3.1 Fixed-Size Chunking**

**3.2 Sentence/Paragraph Chunking**

**3.3 Semantic Chunking**

**3.4 Hierarchical Chunking**

**3.5 Document-Specific Strategies**

**4. Advanced RAG Strategies**

**4.1 Hybrid Search (BM25 + Dense)**

**4.2 Query Rewriting**

**4.3 Re-ranking**

**4.4 Contextual Compression**

**4.5 Graph RAG**

**4.6 RAG Fusion**

**4.7 Agentic RAG**

**5. Metadata Filtering**

**6. RAG Evaluation**

**6.1 RAGAS Framework**

**6.2 Additional Evaluation Metrics**

**6.3 RAG Testing Strategies**

**7. Production RAG Architecture**

**1. Why RAG?**

Large language models have fundamental limitations: knowledge cutoff
(training data ends at a specific date), hallucination on specific
facts, and no access to private or proprietary data. RAG
(Retrieval-Augmented Generation) solves these problems by retrieving
relevant context at inference time before the LLM generates a response.

The core idea: Instead of relying solely on the LLM\'s parametric memory
(weights), RAG augments the prompt with retrieved documents. The LLM
then generates answers grounded in those documents.

> *Three key benefits of RAG: (1) Accuracy---answers are sourced from
> actual documents, reducing hallucination; (2) Freshness---retrieve
> live data rather than relying on static knowledge cutoff; (3)
> Verifiability---cite sources directly to supporting documents.*

**2. Basic RAG Pipeline**

A complete RAG system has five phases, executed in order:

  ---------------------- ------------------------------------------------------------------------------------------------- ----------------------------------------------------------------
  **Phase**              **Description**                                                                                   **Technologies/Decisions**
  1\. Indexing           Chunk documents into passages, embed each chunk, store embeddings + metadata in vector database   Document loader, chunking strategy, embedding model, vector DB
  2\. Query Processing   Receive user query, embed query using same embedding model                                        Query preprocessing, normalization
  3\. Retrieval          Perform vector similarity search to find top-k most relevant chunks                               ANN algorithm, distance metric, top-k parameter
  4\. Augmentation       Construct prompt: system message + retrieved context + user query                                 Context ordering, summarization, length limit
  5\. Generation         LLM reads augmented prompt, generates response grounded in retrieved context                      LLM choice, temperature, max tokens
  ---------------------- ------------------------------------------------------------------------------------------------- ----------------------------------------------------------------

Each phase involves critical design decisions. Chunking strategy affects
what gets retrieved. Embedding model quality determines relevance
ranking. Vector DB efficiency impacts latency. LLM\'s ability to
synthesize context affects answer quality. Production RAG systems
iterate on each phase.

**3. Chunking Strategies**

How you split documents into chunks is crucial. Poor chunking leads to
context fragmentation (losing related information) or context pollution
(mixing unrelated topics).

**3.1 Fixed-Size Chunking**

Split documents by token count (e.g., 512 tokens per chunk with 50-token
overlap). Simple to implement, consistent chunk sizes. Downside: May cut
semantic units mid-sentence, breaking coherence.

**3.2 Sentence/Paragraph Chunking**

Split at natural boundaries---end of sentences or paragraphs. Preserves
semantic units. Downside: Highly variable chunk sizes (5 to 5000
tokens). Some chunks too small, others too large.

**3.3 Semantic Chunking**

Embed each sentence, compute cosine similarity between adjacent
sentences. When similarity drops below a threshold, insert chunk
boundary. Creates chunks at semantic breaks. Highest quality but 2-3x
more expensive than fixed-size (must embed all sentences).

**3.4 Hierarchical Chunking (Small-to-Big)**

Index small chunks (128 tokens) for precision retrieval. At retrieval
time, return the larger parent chunk (512 tokens) for fuller context.
Combines precision of small chunks with context richness of larger
chunks. Used by LlamaIndex and Langchain.

**3.5 Document-Specific Strategies**

PDFs: Extract headings and structure, apply section-aware chunking.
Code: Split at function/class boundaries. Tables: Keep as atomic units;
convert to Markdown or plain-text descriptions. Conversations: Split by
speaker turn or sliding window.

**4. Advanced RAG Strategies**

**4.1 Hybrid Search (BM25 + Dense)**

Combines sparse keyword matching (BM25 or TF-IDF) with dense vector
search. BM25 excels at exact keyword and entity matching; vector search
excels at semantic similarity. Results are merged using Reciprocal Rank
Fusion (RRF).

> RRF\_score(d) = sum over ranks r: 1/(60 + rank(d, q\_i))

Hybrid search significantly outperforms either method alone, especially
for queries containing proper nouns or exact technical terms. Most
production RAG systems use hybrid search.

**4.2 Query Rewriting**

User queries are often ambiguous or poorly phrased. Query rewriting
improves retrieval:

-   Query expansion: Generate 3-5 alternative phrasings using LLM,
    retrieve for all, merge results.

-   HyDE (Hypothetical Document Embedding): LLM generates a hypothetical
    answer, embed it, use for retrieval.

-   Step-back prompting: Rewrite to a more abstract query to retrieve
    broader context.

-   Multi-query: For complex questions, break into sub-queries, retrieve
    for each.

**4.3 Re-ranking and Late Interaction**

Two-stage retrieval typically uses a fast bi-encoder (top 50 candidates) followed by a more accurate second stage.
- **Cross-Encoders:** See query + document together, making highly accurate relevance judgments. Key re-rankers: Cohere rerank-3.5, Voyage rerank-2, BGE-reranker-v2.
- **Late Interaction (ColBERTv2):** As of 2026, late-interaction models like ColBERTv2 are the standard for high-accuracy RAG. They preserve token-level embeddings until the scoring phase compute, offering cross-encoder accuracy with much lower latency.

**4.4 Contextual Compression**

Instead of injecting full retrieved chunks, use LLM to extract only
relevant sentences/spans from each chunk. Reduces context window usage
and noise. LangChain\'s ContextualCompressionRetriever implements this
automatically.

**4.5 Graph RAG (Microsoft, 2024)**

Extract entities and relationships from documents, build a knowledge
graph. At retrieval time, traverse graph to find connected entities and
relationships. Excellent for complex multi-hop questions (\"What are
Company X\'s partnerships with Company Y competitors?\"). Two retrieval
levels: local (entity subgraph) and global (community summaries).

**4.6 RAG Fusion**

Generate multiple diverse search queries → retrieve for each → merge
with RRF → optionally re-rank → generate answer. Reduces gaps from
single-query retrieval. More compute at retrieval time, higher recall.

**4.7 Agentic RAG**

RAG as a tool in an agent loop. Agent decides when to retrieve, what to
retrieve, how many retrieval rounds needed. Iteratively refines queries.
Corrective RAG (CRAG) evaluates retrieved documents; if relevance is
low, perform web search fallback. Much more flexible than single-pass
RAG.

**5. Metadata Filtering**

Every chunk should have rich metadata: source file, section heading,
publication date, author, document type, category tags. At retrieval
time, pre-filter by metadata before vector search. This dramatically
improves precision for scoped queries.

Example: \"Find billing issues in support tickets from Q4 2025\" →
Filter by doc\_type=support\_ticket AND date\>=2025-10-01 AND
category=billing, THEN vector search within filtered set.

**6. RAG Evaluation**

**6.1 RAGAS Framework**

RAGAS (Retrieval-Augmented Generation Assessment) is the standard
framework for RAG evaluation. Four key metrics:

  ------------------- ------------------------------------------------------------------- -----------------------------------------------------------------------
  **Metric**          **Measures**                                                        **Interpretation**
  Faithfulness        Is answer supported by retrieved context? Detects hallucination.    High: answer not confabulating. Low: model adding unsupported claims.
  Answer Relevancy    Does answer address the question? Is it on-topic?                   High: answers the question directly. Low: tangential/off-topic.
  Context Precision   What fraction of retrieved chunks are actually relevant to query?   High: few distractions. Low: retrieval noisy.
  Context Recall      Are all relevant chunks from corpus retrieved (as proportion)?      High: capture all relevant info. Low: missing relevant chunks.
  ------------------- ------------------------------------------------------------------- -----------------------------------------------------------------------

**6.2 Additional Evaluation Metrics**

-   Answer Correctness: Compare answer against ground truth
    (LLM-as-judge or exact match).

-   MRR (Mean Reciprocal Rank): For retrieval, 1/rank of first relevant
    doc. Max 1.0.

-   NDCG (Normalized Discounted Cumulative Gain): Ranking metric,
    accounts for position.

-   Latency: P50, P95, P99 response times (critical for production).

-   Token usage: Total tokens for cost estimation.

**6.3 RAG Testing Strategies**

-   Unit test each component: Chunking quality (are boundaries
    semantic?), embedding quality (MTEB scores), retrieval precision
    (k-NN accuracy).

-   Create golden dataset: 50-200 question-answer pairs with
    ground-truth chunks.

-   Automated evaluation: Run RAGAS metrics on golden dataset.

-   A/B testing in production: Compare retrieval strategies, rerankers,
    chunking approaches.

**7. Production RAG Architecture**

```mermaid
graph TD
    A[Document Ingestion] --> B[Semantic Chunking]
    B --> C[(Vector DB)]
    D[User Query] --> E{Hybrid Search}
    C --> E
    E --> F[Cross-Encoder Reranking / ColBERTv2]
    F --> G[LLM Synthesis]
    G --> H[Final Response]
```

Production RAG requires careful orchestration:

  -------------------- ----------------------------------------- -------------------------------------------
  **Component**        **Choices**                               **Trade-offs**
  Document ingestion   Batch load or streaming                   Batch = simplicity; streaming = freshness
  Embedding model      3-large, 3-small, BGE, Voyage             Quality vs cost vs latency
  Vector DB            Weaviate, Qdrant, Pinecone, pgvector      SOTA vs self-hosted vs managed
  Hybrid search        BM25 + dense + RRF                        Higher cost, much better recall
  Re-ranking           Cohere, Voyage, BGE                       Improves precision; \~100ms latency
  Caching              Semantic cache for same/similar queries   Reduces LLM calls and cost
  Observability        Log chunks, scores, tokens, latency       Essential for debugging and optimization
  -------------------- ----------------------------------------- -------------------------------------------

Query caching via semantic similarity: If a user asks a query
semantically similar to a cached query, return the cached response.
Implemented using vector search on query cache. Dramatically reduces
redundant LLM calls for repeated/similar questions.

**End of Document**
