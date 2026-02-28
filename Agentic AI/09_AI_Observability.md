**AGENTIC AI DEEP DIVE**

**Document 09**

AI Observability --- Tracing, Monitoring & Debugging LLM Systems

Audience: Tech Leads & Architects \| February 2026

**1. Why AI Observability is Different**

Traditional software observability (logs, metrics, traces) is
insufficient for LLM applications because LLMs are fundamentally
non-deterministic. The same input can produce different outputs on
different invocations. Failures are often soft (wrong answer,
hallucination, poor reasoning) rather than exceptions. Prompt changes
are behavior changes. LLM calls are expensive---cost visibility matters.
Latency is variable and unpredictable, influenced by generation length
and model behavior.

**The AI Observability Stack**

-   Traces: Full request lifecycle including every LLM call, tool
    invocation, retrieval step

-   Spans: Individual operations within a trace (embedding, LLM call,
    tool execution)

-   Metadata: Model used, token counts (input/output), latency, cost,
    temperature settings

-   Evaluations: Automated quality assessments of LLM outputs
    (correctness, relevance, hallucination)

-   Datasets: Curated examples for comparison and regression testing

-   Feedback: Human or automated quality signals (thumbs up/down,
    scores)

**2. Key Metrics to Instrument**

**2.1 Performance Metrics**

Track these metrics to understand system performance and user
experience:

  ---------------- ----------------------------------------- ----------------------- -------------------------------
  **Metric**       **Description**                           **Target Threshold**    **Alert Condition**
  TTFT             Time to First Token (streaming latency)   Less than 500ms         Greater than 1000ms
  Total Latency    End-to-end request duration (P95)         Less than 3 seconds     Greater than 5 seconds
  Throughput       Requests per second                       Model dependent         50 percent drop from baseline
  Token Velocity   Output tokens per second                  50-100 tokens/sec       Less than 30 tokens/sec
  Context Window   Tokens used vs max                        Less than 75 percent    Greater than 90 percent
  Error Rate       Failed requests (percent)                 Less than 0.5 percent   Greater than 2 percent
  ---------------- ----------------------------------------- ----------------------- -------------------------------

**2.2 Cost Metrics**

Cost visibility is critical for LLM systems where pricing is
token-based:

-   Input tokens per request: Counted at request start, informs prompt
    compression needs

-   Output tokens per request: Counted at generation end, indicates
    generation length

-   Cost per request: (input\_tokens \* input\_price + output\_tokens \*
    output\_price) aggregated

-   Cost per session / user: Daily or monthly cost per user for capacity
    planning

-   Model distribution: Which models are being called, at what volume,
    for cost allocation

-   Cache hit rate: How often prompt caching saves tokens (Claude
    supports prompt caching)

**2.3 Quality Metrics**

Quality metrics require evaluation, often powered by automated
LLM-as-judge scoring:

  -------------------- ----------------------------------- ---------------------------------------- -----------------------------------
  **Metric**           **Description**                     **Measurement**                          **Target**
  Task Success Rate    Percent of requests meeting goal    Automated eval or human review           Greater than 95 percent
  Hallucination Rate   Percent with factual errors         LLM-as-judge eval against ground truth   Less than 5 percent
  Relevance Score      Is answer relevant to question      LLM-as-judge 1-5 scale                   Greater than 4.0
  Coherence Score      Is output logically consistent      LLM-as-judge 1-5 scale                   Greater than 4.0
  Tool Call Success    Percent of tool calls succeeding    Count successful vs failed               Greater than 95 percent
  Retry Rate           How often failed steps need retry   Failed / total attempts                  Less than 10 percent
  User Satisfaction    Thumbs up/down or NPS rating        Explicit user feedback                   Greater than 80 percent satisfied
  -------------------- ----------------------------------- ---------------------------------------- -----------------------------------

**2.4 Reliability Metrics**

Reliability metrics focus on system stability and availability:

-   Error rate: Model API errors, timeout rate, infrastructure failures

-   Retry rate: How often requests must be retried due to transient
    failures

-   Fallback rate: How often fallback models or responses are used

-   Uptime: Percent of time system is available (target 99.9 percent for
    production)

-   Mean time to recovery: How quickly system recovers from failures

**3. Distributed Tracing for LLM Systems**

**3.1 OpenTelemetry for LLMs**

OpenTelemetry (OTel) is the industry standard for distributed tracing.
In 2024, the OpenTelemetry community published semantic conventions for
LLM observability (OTLP spec for gen\_ai span attributes). Every LLM
call should generate a span with these standard attributes:

> gen\_ai.system: \'openai\', \'anthropic\', \'google\_vertex\_ai\',
> \'local\'
>
> gen\_ai.operation.name: \'chat\', \'embeddings\', \'tool\_call\'
>
> gen\_ai.request.model: \'gpt-4o\', \'claude-3-5-sonnet\', \'gemini-2\'
>
> gen\_ai.request.temperature: 0.7 or 1.0
>
> gen\_ai.usage.input\_tokens: 512
>
> gen\_ai.usage.output\_tokens: 256
>
> gen\_ai.response.finish\_reason: \'stop\', \'tool\_calls\', \'length\'

**3.2 Trace Structure for Agentic Systems**

An agentic request produces a nested trace with multiple spans:

> Root Span: Agent Run (total latency, total cost)
>
> Child Span: LLM Call 1 (Planning LLM call)
>
> Child Span: Tool Call (Search database)
>
> Grandchild Span: Database Query Execution
>
> Child Span: LLM Call 2 (Synthesis of results)
>
> Child Span: LLM Call 3 (Final generation)
>
> *Importance of trace correlation: Every LLM call in an agent run
> should share a root trace ID for end-to-end visibility. This enables
> cost rollup, latency analysis, and debugging of agent behavior.*

**3.3 Prompt and Response Logging**

Log full prompts and responses at debug level (not production by default
due to privacy and token cost). Best practices:

-   Structured logging: Use JSON format, not free text

-   Prompt hash: Include SHA-256 hash of prompt for deduplication and
    version tracking

-   PII scrubbing: Remove or redact personally identifiable information
    before logging externally

-   Retention policy: Logs older than 30 days deleted for compliance
    (adjust per org policy)

-   Sensitive data: Never log API keys, credentials, or sensitive
    business data

**4. Observability Platforms**

**4.1 LangSmith**

LangSmith is the observability platform from LangChain creators. Deep
integration with LangChain and LangGraph. Key features:

-   Automatic tracing: All chain/agent runs traced without code changes

-   Human feedback: Collect thumbs up/down or custom scores on outputs

-   Dataset management: Curate and version test datasets

-   Prompt hub: Version and deploy prompts alongside code

-   Evaluation pipeline: Run automated evaluations on every run

-   Playground: Test prompts and chains interactively

**4.2 Langfuse**

Open-source observability alternative to LangSmith. Self-hostable or
cloud-hosted. Framework-agnostic (Python, JavaScript, any HTTP client).
Strong for teams wanting data control. Features include scoring,
datasets, prompt management, user analytics, and cost tracking.

**4.3 Helicone**

Proxy-based observability. Route API calls through Helicone proxy to
auto-capture everything (no code changes needed). Strong cost analytics,
rate limiting, caching. Supports: OpenAI, Anthropic, Gemini, Azure
OpenAI, and others. Best if you want zero-setup observability.

**4.4 Braintrust**

AI evaluation platform with tracing. Real-time scoring of outputs. CI/CD
evaluation pipeline. Prompt versioning. Dataset management. Strong for
teams running systematic evaluations and A/B testing prompts.

**4.5 Arize Phoenix**

Open-source LLM observability. Strong for embedding analysis (UMAP
projections of embeddings for cluster analysis). Drift detection (when
embedding distributions shift). RAG retrieval quality analysis. Great
for debugging embedding and retrieval issues.

**4.6 OpenLIT**

OpenTelemetry-native LLM observability. Exports to any OTel-compatible
backend (Grafana, Datadog, New Relic). Best for teams with existing
OpenTelemetry infrastructure who want to avoid vendor lock-in.

  -------------- ----------------- --------------- --------------------- ---------------------
  **Platform**   **Open Source**   **Self-Host**   **Framework**         **Best For**
  LangSmith      No                Cloud only      LangChain/LangGraph   LangChain users
  Langfuse       Yes               Yes             Any                   Data control
  Helicone       No                Cloud only      API proxy             Zero-setup
  Braintrust     No                Cloud only      Any                   Evals at scale
  Phoenix        Yes               Yes             Any                   Embedding analysis
  OpenLIT        Yes               Yes             Any                   OTel infrastructure
  -------------- ----------------- --------------- --------------------- ---------------------

**5. LLM-Specific Debugging Techniques**

**5.1 Prompt Debugging**

When LLM output is incorrect or unexpected, follow this debugging
process:

-   Step 1: Reproduce exactly with same model version, temperature=0,
    same exact prompt

-   Step 2: Ablation testing by removing prompt sections to isolate
    which instruction causes behavior

-   Step 3: Clarify ambiguity by identifying contradictory or unclear
    instructions

-   Step 4: Edge case testing with empty input, very long input,
    adversarial input

-   Step 5: Compare models to see if problem occurs with multiple models
    or specific to one

-   Step 6: Constraint strengthening by adding explicit prohibitions or
    requirements

**5.2 RAG Debugging**

Common RAG failure modes and diagnostic approaches:

  --------------------------------- ----------------------------------------------- --------------------------------------------------------- ---------------------------------------------------
  **Failure Mode**                  **Symptoms**                                    **Root Cause Likely**                                     **Fix Strategy**
  Wrong chunks retrieved            Good answer from wrong source                   Poor embedding quality or chunking                        Evaluate embedding model, adjust chunk size
  Missing chunks                    LLM says \'I do not know\' for knowable facts   Index doesn\'t cover topic or retrieval query malformed   Expand training data, improve query reformulation
  Retrieved but ignored             Retrieved correctly but LLM ignores             Context window full or reranking issue                    Truncate history, implement reranking
  Hallucination despite retrieval   LLM adds facts not in context                   Temperature too high or prompt unclear                    Lower temperature, strengthen grounding prompt
  --------------------------------- ----------------------------------------------- --------------------------------------------------------- ---------------------------------------------------

**5.3 Agent Loop Debugging**

Debug running agent systems:

-   Trace each step: Use observability platform to see exact LLM
    input/output at each step

-   Tool call arguments: LLM often generates slightly wrong argument
    formats; validate and log

-   Identify infinite loops: Max iterations hit? Check loop termination
    conditions and exit criteria

-   Track state evolution: What did agent state object look like at each
    step? Compare to expected

-   Check tool results: Are tools returning expected results? Add tool
    result validation

**6. Alerting and SLOs for LLM Systems**

Define Service Level Objectives (SLOs) for production LLM applications.
SLOs establish targets that the system should meet:

  -------------------- ------------------------- -------------------------- ------------------------------
  **SLO Name**         **Target**                **Alert Threshold**        **Action**
  P95 Latency          Less than 3 seconds       Greater than 4 seconds     Investigate LLM slowdown
  Error Rate           Less than 0.5 percent     Greater than 1 percent     Page on-call engineer
  Task Success Rate    Greater than 95 percent   Less than 90 percent       Rollback recent changes
  Cost per User/Day    Less than \$0.50          Greater than \$1.00        Investigate token waste
  Context Overflow     Less than 0.1 percent     Greater than 0.5 percent   Enable context compression
  Hallucination Rate   Less than 5 percent       Greater than 10 percent    Review recent prompt changes
  -------------------- ------------------------- -------------------------- ------------------------------

**6.1 Alerting Best Practices**

Good alerting prevents alert fatigue while catching real issues:

-   Alert on sudden spikes in cost: LLM loops or token abuse (use
    5-minute window)

-   Alert on degraded model performance: Prompt-injection attempts
    showing in logs

-   Alert on high error rates from providers: API availability issues
    (use 10-minute window)

-   Alert on latency regressions after prompt updates: Compare P95
    latency before/after

-   Alert on hallucination increase: Automated eval score drop (weekly
    evaluation window)

**7. Cost Control and Optimization**

**7.1 Cost Visibility and Control**

LLM applications must implement cost controls to prevent surprise bills:

-   Per-request cost calculation: Track input and output tokens,
    multiply by model pricing

-   Per-user budget: Limit cost per user per day (e.g., USD 1.00 max)

-   Per-session cap: Terminate sessions exceeding cost threshold

-   Model selection: Route cheaper models (Haiku, Sonnet) for simple
    tasks

-   Prompt caching: Claude supports prompt caching; reduces cost on
    repeated prompts

-   Batch processing: Use batch APIs for non-interactive tasks (20-50
    percent cost savings)

**7.2 Cost Optimization Strategies**

Reduce LLM costs without sacrificing quality:

-   Compression: Summarize conversation history to reduce context size

-   Caching: Cache expensive retrieval results and embeddings

-   Model downgrade: Use smaller models where accuracy allows (Haiku
    instead of Opus)

-   Batching: Process multiple requests in parallel (API time, not wall
    time)

-   Few-shot reduction: Minimize examples to reduce input tokens

-   Context trimming: Keep only recent messages in agentic loops

**8. Production Readiness Checklist**

> *Before deploying LLM systems to production, ensure: (1) Observability
> in place (traces, metrics, costs); (2) Alerting configured (SLOs
> defined, thresholds set); (3) Cost controls enabled (per-user budget,
> model selection); (4) Error handling robust (retries, fallbacks); (5)
> Human oversight integrated (HITL gates where needed); (6) Data privacy
> respected (PII scrubbing, logging policies).*

**9. Conclusion**

AI observability is fundamentally different from traditional software
observability because LLM behavior is probabilistic, outputs are
complex, failures are soft, and costs are token-driven. Organizations
building production LLM systems must invest in observability
infrastructure early. Distributed tracing with OpenTelemetry, quality
metrics evaluated with LLM-as-judge, cost tracking per request, and
alerting on SLOs are the foundation. As LLM systems grow in complexity
and scale, observability becomes the difference between controlled
deployment and chaos.
