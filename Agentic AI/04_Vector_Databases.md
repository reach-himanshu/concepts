**AGENTIC AI**

**Deep Dive**

**Vector Databases**

Architecture, Types & Platform Comparison: Weaviate, Qdrant, Pinecone

*Prepared for Tech Leads & Architects*

February 2026

**Table of Contents**

1. What is a Vector Database?
-----------------------------

2. Vector Index Algorithms
--------------------------

2.1 HNSW
--------

2.2 IVF
-------

2.3 ScaNN
---------

2.4 DiskANN
-----------

2.5 Compression Techniques
--------------------------

3. Key Concepts
---------------

4. Weaviate
-----------

4.1 Overview
------------

4.2 Architecture
----------------

4.3 Key Features
----------------

4.4 Example Query
-----------------

4.5 Strengths and Weaknesses
----------------------------

5. Qdrant
---------

5.1 Overview
------------

5.2 Architecture
----------------

5.3 Key Features
----------------

5.4 Strengths and Weaknesses
----------------------------

6. Pinecone
-----------

6.1 Overview
------------

6.2 Architecture
----------------

6.3 Key Features
----------------

6.4 Strengths and Weaknesses
----------------------------

7. Comprehensive Comparison
---------------------------

8. Selection Decision Guide
---------------------------

1. What is a Vector Database?
=============================

A vector database is a specialized database optimized for storing,
indexing, and querying high-dimensional vector embeddings. The core
operation is Approximate Nearest Neighbor (ANN) search: given a query
vector, find the k vectors in the database most similar to it by cosine
similarity, dot product, or Euclidean distance.

Vector databases differ fundamentally from relational databases.
Traditional SQL indexes optimize for exact match and range queries.
Vector databases optimize for similarity search in high-dimensional
space---a computationally different problem requiring specialized
algorithms.

2. Vector Index Algorithms
==========================

2.1 HNSW (Hierarchical Navigable Small World)
---------------------------------------------

HNSW is the most widely adopted ANN algorithm as of 2025. It builds a
multi-layer graph where upper layers enable long-range navigation
(coarse search) and lower layers enable local fine-grained search. Each
node has M connections (typically 5-48).

Query traversal starts at the top layer, follows connections to the
nearest neighbor, then moves to the next layer. This hierarchical
approach balances exploration and precision.

Parameters: M (degree/connections per node, typically 16),
efConstruction (quality of indexing, 200-400), ef (search quality at
query time, 200).

> *HNSW is used by Weaviate, Qdrant, pgvector, Chroma. It provides
> excellent recall (\>99%) with reasonable latency for datasets up to
> 100M vectors.*

2.2 IVF (Inverted File Index)
-----------------------------

IVF clusters vectors (using k-means) into cells. At query time, search
only nearby cells, not the entire index. IVF-Flat performs exact
distance computation within clusters. IVF-PQ (Product Quantization)
compresses vectors further.

IVF is very memory-efficient and suits billion-scale datasets.
Trade-off: Lower recall than HNSW (typically 90-95%) unless searching
many clusters.

2.3 ScaNN (Scalable Approximate Nearest Neighbors)
--------------------------------------------------

Google\'s ANN algorithm using anisotropic vector quantization. Often
fastest for large-scale retrieval with tight latency constraints
(millisecond SLAs). Used internally at Google.

2.4 DiskANN
-----------

Microsoft\'s disk-based ANN algorithm. Stores most data on SSD rather
than RAM, enabling billion-scale vector search with commodity hardware.
Critical for cost-sensitive large-scale deployment.

2.5 Compression Techniques
--------------------------

-   Product Quantization (PQ): Divide vector into subvectors, quantize
    each independently. Achieves 96x compression with minimal recall
    loss.

-   Binary Quantization: Each dimension becomes 1 bit. Extreme
    compression (32x), approximately 10% recall loss.

-   Scalar Quantization (SQ): float32 to int8 or int4. 4x compression,
    minimal quality loss.

  **Algorithm**   **Recall**   **Speed**   **Memory**       **Best For**
  --------------- ------------ ----------- ---------------- ------------------------
  HNSW            \>99%        Fast        High             100M vectors, balanced
  IVF             90-95%       Very Fast   Low              Billions of vectors
  ScaNN           \>98%        Fastest     Medium           Tight latency SLA
  DiskANN         \>99%        Fast        Very Low (SSD)   Billion-scale, cost

3. Key Concepts
===============

Understanding terminology helps in evaluating vector databases:

-   Payload/Metadata: Non-vector data stored alongside each vector
    (title, URL, date, tags). Used for filtering.

-   Filtered ANN: Apply metadata filter during search. Pre-filter
    (before ANN) reduces search space but may miss results.
    During-filter is ideal.

-   Collections: Logical grouping of vectors (like tables in SQL). Each
    collection has its own index.

-   Multi-tenancy: Multiple isolated datasets in one cluster. Critical
    for SaaS platforms.

-   Replication: Multiple copies for high availability and read scaling.

-   Sharding: Horizontal scaling---split data across multiple nodes.

4. Weaviate
===========

4.1 Overview
------------

Weaviate is open-source (Apache 2.0) with a managed cloud offering
(Weaviate Cloud Services - WCS). It is GraphQL-native, enabling complex
queries. Modular vectorizer architecture allows plugging any embedding
model (OpenAI, Cohere, Hugging Face, local models).

Version 1.24+ (2024) introduced multi-tenancy and named vectors
(multiple vectors per object). Weaviate is schema-first: define classes
before inserting data.

4.2 Architecture
----------------

-   Index: HNSW with optional Product Quantization compression.

-   Hybrid search: BM25 (keyword search) plus vector search in one
    query.

-   API: GraphQL for queries, REST for administration, gRPC for
    high-throughput.

-   Modules: Built-in text2vec-openai, text2vec-cohere, generative
    modules.

4.3 Key Features
----------------

-   Named vectors: Store multiple embedding vectors per object (e.g.,
    title embedding + content embedding).

-   Multi-tenancy: Tenant-isolated data within shared cluster (states:
    lazy, active, inactive).

-   Generative modules: One-shot RAG---retrieve objects, pass to LLM,
    return answer in single API call.

-   Replication: Built-in 3-node HA with tunable consistency.

-   Kubernetes-native: Deploy via Helm charts.

4.4 Example Query (GraphQL)
---------------------------

> query HybridSearch {
>
> Get {
>
> Article(
>
> hybrid: { query: \"quantum computing\" }
>
> where: { path: \[date\], operator: GreaterThan }
>
> limit: 5
>
> ) {
>
> title
>
> content
>
> \_additional { score }
>
> }
>
> }
>
> }

4.5 Strengths and Weaknesses
----------------------------

  **Strengths**                        **Weaknesses**
  ------------------------------------ -------------------------------------------
  GraphQL is powerful and expressive   Steep learning curve for GraphQL syntax
  Built-in RAG generative modules      Overkill for simple vector search
  Excellent multi-tenancy              Multi-tenancy adds operational complexity
  Open-source plus managed cloud       Cloud pricing can be high

5. Qdrant
=========

5.1 Overview
------------

Qdrant is open-source (Apache 2.0) written in Rust. Emphasis on high
performance, low memory footprint, and advanced filtering. Qdrant Cloud
for managed deployment. Version 1.9+ (2024) added sparse vectors, BM42
algorithm, and discovery API.

5.2 Architecture
----------------

Rust implementation ensures very low latency and efficient memory usage.
HNSW index with multiple quantization options (Scalar, Product, Binary).
Payload indexing for efficient metadata filtering applied during search
(not post-filter).

> Collection: { points: { vector, payload, id }, index: HNSW }

5.3 Key Features
----------------

-   Sparse vectors (native): First-class support for BM25/SPLADE sparse
    embeddings alongside dense vectors. True hybrid search natively.

-   Multi-vector per point: Multiple named vectors per payload object.

-   Payload filtering during ANN: Filters applied during graph traversal
    maintain recall.

-   Snapshots: Point-in-time backup/restore.

-   Distributed mode: Sharding plus replication for scale.

-   On-disk indexing: Store HNSW on SSD, memory-constrained deployments.

5.4 Strengths and Weaknesses
----------------------------

  **Strengths**                                         **Weaknesses**
  ----------------------------------------------------- -------------------------------------
  Native sparse vector support (best-in-class hybrid)   Smaller ecosystem than Weaviate
  Rust equals blazing fast plus low memory              Less documentation/community
  Excellent filtering capability                        No GraphQL (REST+gRPC only)
  Open-source with strong team                          Self-hosting requires ops expertise

6. Pinecone
===========

6.1 Overview
------------

Pinecone is fully managed, cloud-native (closed source). No
self-hosting. Serverless and Pod-based tiers. Pinecone Serverless (2024)
decouples storage and compute, enabling consumption-based pricing.

6.2 Architecture
----------------

Proprietary index optimized for Pinecone\'s cloud infrastructure. REST
plus gRPC APIs plus official SDKs (Python, TypeScript, Java, Go).
Namespaces for logical data partitioning.

6.3 Key Features
----------------

-   Serverless: Zero cost at rest; pay per query/write. Ideal for
    variable workloads.

-   Pod-based: Dedicated infrastructure (p1, s1 pod types) for
    predictable latency.

-   Metadata filtering: Post-filter with rich metadata.

-   Hybrid search: Sparse plus dense via sparse-dense fusion.

-   Multi-region: Enterprise feature for global distribution.

6.4 Strengths and Weaknesses
----------------------------

  **Strengths**                            **Weaknesses**
  ---------------------------------------- ---------------------------------------
  Fully managed equals zero ops overhead   Vendor lock-in (closed source)
  Serverless pricing model                 No self-hosting option
  Developer-friendly SDKs                  Sparse vector support less mature
  Fast setup, no infrastructure            Cold start latency in Serverless tier

7. Comprehensive Comparison
===========================

  **Aspect**                **Weaviate**                       **Qdrant**                         **Pinecone**
  ------------------------- ---------------------------------- ---------------------------------- -----------------------------
  License / Hosting         OSS (Apache 2.0) + managed cloud   OSS (Apache 2.0) + managed cloud   Closed source, managed only
  Index Algorithm           HNSW + PQ                          HNSW, quantization options         Proprietary
  Sparse Vectors            No                                 Yes (BM42, native)                 Yes (sparse-dense fusion)
  Multi-vector per record   Yes (named vectors)                Yes (named vectors)                No
  Metadata Filtering        Post-filter in queries             During-filter (in ANN)             Post-filter
  Query Language            GraphQL + REST                     REST + gRPC                        REST + gRPC
  Multi-tenancy             Yes (v1.24+)                       Via namespaces                     Yes (namespaces)
  Replication / HA          Built-in 3-node                    Distributed mode                   Managed by Pinecone
  Learning Curve            High (GraphQL)                     Moderate (REST)                    Low (simplicity)
  Best For                  Complex queries, multi-vector      Performance, sparse search         Simplicity, managed

8. Selection Decision Guide
===========================

Choice depends on your constraints:

-   Fully managed, simplicity priority, variable load: Pinecone
    Serverless

-   Open-source, self-hosted, performance critical: Qdrant

-   Open-source, schema flexibility, built-in RAG: Weaviate

-   Existing PostgreSQL infrastructure: pgvector plus pgvectorscale

-   Billion-scale, hybrid cloud: Zilliz (managed Milvus)

> *Key insight: As of 2025, Qdrant leads in pure performance; Weaviate
> leads in feature completeness; Pinecone leads in ease of deployment.
> The best choice is context-dependent.*

**End of Document**
