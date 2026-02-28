**AGENTIC AI DEEP DIVE**

**Document 11**

Bias Mitigation, PII/PHI Redaction, HIPAA Compliance & Context
Guardrails

Audience: Tech Leads & Architects \| February 2026

**1. Why Platform Safeguards Are Non-Negotiable**

LLM platforms in production must implement multiple layers of
safeguards. Without them: regulatory violations (HIPAA, GDPR),
discriminatory outputs, data leakage, legal liability, and reputational
damage. Safeguards are not optional compliance overhead---they are
foundational to system trustworthiness.

Safeguards apply at three levels:

-   Input level: What goes into the model (detect PII, filter
    jailbreaks, rate limit abuse)

-   Model level: Model behavior alignment (trained safety,
    constitutional principles)

-   Output level: What the model generates (detect toxicity,
    hallucinations, information leakage)

**2. Bias in LLM Systems**

**2.1 Types of Bias**

**Training Data Bias**

Overrepresentation of certain demographics, viewpoints, or languages in
training data. Example: 90% of web text is English, so models are
English-centric. Medical training data from specific hospital systems
may underrepresent minority populations, leading to worse diagnostic
accuracy for those groups.

**Representation Bias**

Model performs worse for underrepresented groups. Measured: accuracy gap
(95% accuracy on majority group, 75% on minority group = 20% gap).
Examples: language model speaks better English than Swahili, OCR
performs worse on non-Latin scripts, face recognition fails on dark skin
tones (Buolamwini & Buolamwini, 2018).

**Stereotyping Bias**

Model associates demographic groups with stereotypical attributes.
Example: When asked \'nurse\' in sentence completion, model generates
\'she\' with 70% probability (true gender distribution \~90% female, but
model exaggerates). When prompted with occupations, generates gender
associations that deviate from actual workforce.

**Affinity Bias**

Model favors outputs aligned with its training distribution
(Western-centric, English-centric, educated population-centric).
Example: When asked open-ended question, model defaults to American
context, Christian holidays, white names, affluent lifestyle
assumptions.

**Measurement Bias**

Evaluation benchmarks themselves encode biases. MMLU is English-only;
models appear unbiased on MMLU but fail on non-English equivalents.
Benchmark creators\' cultural assumptions get baked into evaluation.

**2.2 Bias Detection**

**Demographic Parity Testing**

Does model output differ across demographic groups for equivalent
inputs? Example: Run identical resume through hiring AI with different
names (John vs Jamal). Compare accept rate---significant difference
indicates bias.

**Counterfactual Fairness**

Change demographic attribute in input, check if output changes
inappropriately. Example: Change patient name from \'John Smith\' to
\'Jean Smith\' in same clinical case. If recommended treatment changes,
model is gender-biased.

**Standardized Benchmarks**

-   WinoBias: Gender bias in coreference resolution (\'The doctor told
    the nurse to arrive early, she was\...\' --- does \'she\' refer to
    doctor or nurse?)

-   BBQ: Bias Benchmark for QA across 9 demographic categories. 10K+
    questions.

**Embedding Bias Analysis**

Measure distances between group-word associations in embedding space.
WEAT (Word Embedding Association Test): compare distance between
\[African-American names\] and \[positive adjectives\] vs \[European
names\] and \[positive adjectives\]. Significant distance difference =
bias in embeddings.

**Tools**

-   AI Fairness 360 (IBM): Open-source toolkit for detecting and
    mitigating bias

-   Fairlearn (Microsoft): Python library for algorithmic fairness

-   Responsible AI Toolbox: Dashboards for bias visualization

**2.3 Bias Mitigation Strategies**

  ---------------------- ------------------------------------------------------------------------------------- ----------------------- ------------------------------------------------
  **Mitigation Stage**   **Technique**                                                                         **When to Apply**       **Trade-offs**
  Pre-processing         Data debiasing, balanced curation, augmentation for underrepresented groups           Before training         Requires labeled data, expensive annotation
  In-training            Adversarial debiasing, fairness constraints in loss, Constitutional AI                During model training   Requires retraining, model quality may degrade
  Post-processing        Output calibration, bias correction layers, filtering                                 After model output      Computationally expensive, limited fix
  Operational            Human review queues for sensitive decisions, fairness monitoring, incident tracking   Ongoing in production   Doesn\'t eliminate bias, requires human labor
  ---------------------- ------------------------------------------------------------------------------------- ----------------------- ------------------------------------------------

> *Constitutional AI (Anthropic approach): Train model with explicit
> fairness principles (\'Be fair and unbiased. Avoid discriminatory
> language.\'). Model learns to recognize and avoid biased outputs
> through RLHF.*

**3. PII (Personally Identifiable Information) Protection**

**3.1 What is PII?**

Under GDPR and US regulations, PII is any data that can identify an
individual.

**Direct PII**

Name, Social Security Number, email, phone, passport number, IP address,
face image.

**Indirect PII**

Job title + company + department + location can uniquely identify a
person. Medical record number + hospital name. Account number + bank
branch. Combinations matter.

**3.2 PII Risks in LLM Pipelines**

-   Training data memorization: LLMs can regurgitate PII from training
    data (documented in GPT-2, GPT-3, BLOOM)

-   RAG retrieval of PII: Retrieving HR documents, customer records
    containing PII and injecting into prompt

-   User input PII: Users paste emails, medical records, contracts with
    PII into prompts

-   Tool call data: Database queries returning PII injected into agent
    context

-   Log storage: Full prompt/response logs containing PII stored
    insecurely

**3.3 PII Detection and Redaction**

**Detection Approaches**

-   Rule-based: Regex patterns for SSN (XXX-XX-XXXX), email, phone,
    credit card. Fast, no ML.

-   NER (Named Entity Recognition): ML models identify PII entities.
    Microsoft Presidio, spaCy NER. More flexible.

-   ML classifiers: Fine-tuned models for contextual PII. Handles
    indirect PII better.

-   LLM-based: Use LLM to detect and redact PII. Most accurate but high
    latency and cost.

**Tools**

-   Microsoft Presidio: Open-source, extensible PII detection. Supports
    15+ entity types.

-   AWS Comprehend: Managed service, automatic PII detection across
    documents

-   Google Cloud DLP: Enterprise DLP service, real-time redaction

-   Azure AI Content Safety: Detects PII, profanity, hate speech in real
    time

**Redaction Strategies**

  ------------------ -------------------- ----------------------------------- ------------------------ ---------------------------------
  **Technique**      **Reversible?**      **Use Case**                        **Compliance Support**   **Risk Level**
  Substitution       No                   Display to users, log files         Full GDPR support        Low---no recovery
  Tokenization       Yes                  Internal processing, audit trails   Full GDPR support        Medium---tokens must be guarded
  Masking            No                   Display, reports                    Full GDPR support        Low---irreversible
  Pseudonymization   Yes (with mapping)   Analytics, de-identified datasets   GDPR lawful basis        Medium---mapping is sensitive
  ------------------ -------------------- ----------------------------------- ------------------------ ---------------------------------

**3.4 PII in RAG Systems**

Protecting PII in RAG requires coordination across entire pipeline:

**Document Ingestion**

PII scan on ingest. Tag chunks containing PII. Example metadata:
{sensitivity: \'high\_pii\', entities: \[\'SSN: XXX-XX-1234\'\]}

**Chunk Metadata**

Include sensitivity classification. Enable access control filtering.

**Retrieval**

Filter by user\'s authorization level. Don\'t retrieve high-PII chunks
for public users. Log retrieval of sensitive chunks.

**Context Injection**

Before injecting retrieved chunks into prompt, re-scan for PII. Apply
redaction if necessary.

**Output Scanning**

Scan LLM output for PII before returning to user. Prevents indirect
leakage (model combining context fragments into new PII).

**4. PHI and HIPAA Compliance**

**4.1 What is PHI?**

Protected Health Information (HIPAA definition): Any health information
that can identify an individual. 18 HIPAA Identifiers: patient name,
geographic data smaller than state, birth date,
admission/discharge/death date, phone, fax, email, SSN, medical record
number, health plan beneficiary number, account numbers,
certificate/license numbers, URLs, IP addresses, device identifiers,
biometric identifiers, full-face photos, any unique identifying number.

**4.2 HIPAA Requirements for AI Systems**

  ------------------------------- -------------------------------------------------------------- ----------------------------------------------------
  **HIPAA Requirement**           **Meaning for LLM Systems**                                    **Implementation Approach**
  Access Controls                 Role-based access to PHI. Minimum necessary principle.         RBAC in application, audit logs for all PHI access
  Audit Controls                  Log all access to PHI (who, what, when).                       Structured logging of retrieval, query, output
  Transmission Security           Encrypt PHI in transit (TLS 1.2+) and at rest (AES-256).       HTTPS only, encrypted DB, encrypted logs
  Business Associate Agreements   Required with any vendor processing PHI.                       Review vendor BAA, sign before deployment
  Breach Notification             60-day notification for PHI breaches affecting \>500 people.   Incident response plan, breach assessment protocol
  ------------------------------- -------------------------------------------------------------- ----------------------------------------------------

**4.3 AI Vendors and HIPAA**

  ----------------------------- ------------------- -------------------------- -------------------- -------------------------
  **Vendor**                    **HIPAA BAA**       **Data Retention**         **On-Prem Option**   **Recommended for PHI**
  OpenAI Enterprise             Yes                 0 days (no retention)      No                   Yes---with BAA
  Azure OpenAI                  Yes (Azure BAA)     Configurable by customer   No                   Yes---enterprise
  AWS Bedrock                   Yes (AWS BAA)       0 days (no retention)      No                   Yes---GAA available
  Google Vertex AI              Yes (Google BAA)    Configurable               No                   Yes---enterprise
  Anthropic                     No (standard API)   Contact for enterprise     No                   No---request enterprise
  Self-hosted (LLaMA/Mistral)   N/A                 Full control               Yes                  Yes---complete control
  ----------------------------- ------------------- -------------------------- -------------------- -------------------------

**4.4 De-identification for AI**

Two HIPAA-approved de-identification methods:

**Expert Determination**

Statistical expert certifies very small re-identification risk (using
HIPAA standards, \<0.04 re-identification probability).

**Safe Harbor**

Remove all 18 HIPAA identifiers. Predictable but inflexible. Safer for
most organizations.

**Practical Implementation**

For AI pipelines: Use Presidio or custom NER to detect and remove HIPAA
identifiers before sending to external LLM APIs. Keep de-identification
mapping for re-association only when authorized. Example: Patient name,
DOB, address removed, replaced with \'Patient\_001\', but internal team
can re-identify if needed for clinical review.

**5. Content Guardrails**

**5.1 Input Guardrails**

Applied to user input before reaching the LLM.

-   Prompt injection detection: Identify \'ignore previous
    instructions\' patterns, instruction override attempts

-   Jailbreak detection: Roleplay attempts, hypothetical framing for
    unsafe requests

-   Toxicity/hate speech filtering: Block harmful language

-   Off-topic enforcement: Enforce scope (customer support bot doesn\'t
    answer politics questions)

-   PII/PHI redaction: Strip PII before sending to external APIs

-   Rate limiting: Prevent abuse (\>100 requests/min per user)

**5.2 Agentic Threat Vectors (New for 2026)**

Autonomous agents with tool access introduce entirely new attack surfaces:
- **Confused Deputy Attacks:** An attacker uses a prompt injection in a document (e.g., hidden text in a web page the agent is summarizing) to hijack the agent's instructions, forcing the agent to use its elevated tool privileges maliciously (e.g., deleting a database table or forwarding emails).
- **Data Exfiltration:** An injected prompt tricks the agent into reading sensitive internal data and escaping it out to an attacker-controlled endpoint via an HTTP tool or encoded in a URL request.
- *Mitigation:* Apply the principle of least privilege for all tools, enforce Human-in-the-Loop (HITL) for destructive actions, and implement strict egress filtering on agent network access.

**5.3 Output Guardrails**

Applied to LLM output before returning to user.

-   Toxicity filtering: Detect and block harmful outputs

-   PII leakage detection: Scan for PII in output

-   Factuality flags: Detect unsupported claim patterns

-   Off-topic detection: Ensure response stays in scope

-   Format validation: Verify structured output is valid JSON/schema

-   Hallucination detection: Cross-check output against retrieved
    context

**5.4 Implementation Approaches**

  --------------------------------- ----------- ---------- ----------------- -----------------------------------
  **Approach**                      **Speed**   **Cost**   **Flexibility**   **Use Case**
  Regex/keyword rules               Very fast   Zero       Low               Known patterns (SSN, emails)
  Fine-tuned classifier             Fast        Low        Medium            Safe/unsafe binary, in-domain
  Dedicated safety model            Medium      Medium     High              Llama Guard, ShieldGemma
  LLM-as-guardrail                  Slow        High       Very high         Complex nuanced judgments
  Constitutional AI (model-level)   Included    Included   Low (fixed)       Built-in safety during generation
  --------------------------------- ----------- ---------- ----------------- -----------------------------------

**5.5 Guardrail Platforms**

**Guardrails AI**

Python framework. Compose rules + validators + reasks. Example: validate
JSON schema, if invalid request reask LLM. Open-source, lightweight.

**NeMo Guardrails (NVIDIA)**

Conversation rails framework with Colang DSL. Define allowed
conversation flows, block off-policy outputs.

**Lakera Guard**

API guardrails. Specialized for prompt injection, jailbreak, output
toxicity. Real-time detection.

**AWS Bedrock Guardrails**

Built into Bedrock. Configurable content filters, PII redaction,
grounding checks (fact-checking against knowledge base).

**Llama Guard**

Open-source safety classifier. Fine-tuned on harmful/benign examples.
Works with any LLM as separate inference call.

**5.6 Context Window Guardrails**

Beyond content safety, protect context window integrity:

-   Token budget enforcement: Alert when approaching context limit.
    Prevent critical prompts from being pushed out.

-   Context overflow detection: If retrieved context \> 70% of available
    tokens, truncate or summarize.

-   Tool output size limits: Cap tool responses (e.g., max 2K tokens
    from database query).

-   Conversation history management: Summarize old turns to preserve
    relevant context.

-   System prompt integrity: Verify system prompt hasn\'t been
    overwritten by adversarial content.

**6. Privacy-by-Design for AI Systems**

Beyond technical controls, follow architectural principles:

**Data Minimization**

Collect only data necessary for the AI task. Don\'t log full
prompts/responses---log only inputs needed for evaluation.

**Purpose Limitation**

Don\'t reuse data collected for one purpose for another. Data collected
for customer service evaluation cannot be used for training.

**Storage Limitation**

Define retention periods. Auto-delete conversation logs after 90 days.
Purge embeddings from vector store when data expires.

**Access Control**

Least-privilege access to all AI pipeline components. Evaluate model on
staging, review dataset in secure environment, production access only
when authorized.

**Consent Management**

Track user consent for AI processing. Explicit opt-in for personalized
models. Audit trail of consent decisions.

**Right to be Forgotten (GDPR)**

User can request deletion of their data. Technical approach: delete from
vector stores (rebuild index), purge prompt logs, mark embeddings as
deleted.

**Privacy Impact Assessment (PIA)**

Required in EU before deploying AI systems processing personal data.
Document: what data, why, who accesses, how long stored, technical
controls.

**Summary**

Platform safeguards are multi-layered defense. Bias detection and
mitigation prevent discriminatory outputs. PII/PHI redaction protects
privacy and ensures regulatory compliance. HIPAA compliance is
non-negotiable for healthcare; choose vendors with BAAs. Content
guardrails prevent harmful outputs and prompt injection.
Privacy-by-design principles ensure systems respect user data rights.
Implement safeguards at input, model, and output levels. Monitor
safeguard effectiveness continuously. Treat safety as a product feature,
not a compliance checkbox.
