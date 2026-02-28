**AGENTIC AI**

**Deep Dive**

**Agentic Frameworks**

LangChain, CrewAI & Microsoft Agentic Framework

*Prepared for Tech Leads & Architects*

February 2026

**Table of Contents**

1. What is an Agentic Framework?
--------------------------------

2. LangChain / LangGraph
------------------------

2.1 LangChain Overview
----------------------

2.2 Core Abstractions
---------------------

2.3 LangGraph
-------------

2.4 LangSmith
-------------

2.5 Strengths and Challenges
----------------------------

3. CrewAI
---------

3.1 Overview
------------

3.2 Core Concepts
-----------------

3.3 Memory Architecture
-----------------------

3.4 When to Use CrewAI
----------------------

3.5 Strengths and Challenges
----------------------------

4. Microsoft Agentic Frameworks
-------------------------------

4.1 AutoGen / AG2
-----------------

4.2 Semantic Kernel
-------------------

4.3 Azure AI Foundry Agent Service
----------------------------------

4.4 Comparison: LangChain vs CrewAI vs AutoGen vs Semantic Kernel
-----------------------------------------------------------------

5. Emerging Frameworks to Watch
-------------------------------

1. What is an Agentic Framework?
================================

An agentic framework is an orchestration library that combines LLMs,
tools, memory, and planning into autonomous agent systems. Every agentic
framework must provide: LLM abstraction layer (support multiple model
providers), tool/function integration (schema management, validation,
execution), memory management (conversation history, long-term memory),
agent loop (observe-think-act cycle), streaming support, and
observability hooks (logging, tracing).

The agent loop follows ReAct (Reasoning + Acting): the agent reasons
about what tool to use, calls the tool, observes the result, and repeats
until it reaches a conclusion.

2. LangChain / LangGraph
========================

2.1 LangChain Overview
----------------------

LangChain is the largest LLM orchestration ecosystem. Available in
Python and TypeScript. Founded 2022, rapidly matured. Two layers:
LangChain (component library) and LangGraph (graph-based agent
orchestration, v0.1+ in 2024).

LangChain v0.3 (late 2024) deprecated legacy chains in favor of LCEL
(LangChain Expression Language)---a declarative, composable syntax for
building pipelines.

2.2 Core Abstractions
---------------------

-   Runnables: Composable units with .invoke(), .stream(), .batch().
    Chainable via pipe operator (\|).

-   Chains: Sequences of Runnables. Built from LLMs, retrievers,
    parsers.

-   Agents: LLM-powered decision maker using ReAct or Tool Calling.
    Loops until reaching a conclusion.

-   Tools: Callable functions with schema descriptions. LangChain
    validates and executes.

-   Memory: ConversationBufferMemory, VectorStoreMemory for semantic
    search, etc.

-   Retrievers: Abstracted interface to vector databases. 50+
    integrations.

-   Document Loaders: 100+ connectors (PDF, web, S3, databases, APIs).

-   Output Parsers: JSON, Pydantic models, structured output.

2.3 LangGraph
-------------

LangGraph is stateful graph-based agent orchestration. Nodes represent
actions (LLM calls, tool execution, processing). Edges define
conditional routing. State is a shared dictionary passed through the
graph. Enables cycles (loops), branching, and human-in-the-loop
checkpoints.

> \# LangGraph ReAct agent structure:
>
> Nodes: agent\_node (LLM), tool\_node (execute)
>
> Edges: agent\_node -\> (branch) -\> tool\_node -\> agent\_node (loop)
>
> until: agent decides FINISH

2.4 LangSmith
-------------

LangSmith is the observability and testing platform for LangChain.
Traces every LLM call, tool invocation, and token usage. Supports
dataset management for evaluation, prompt versioning, and CI/CD testing
for LLM pipelines. Essentially DevOps for AI.

2.5 Strengths and Challenges
----------------------------

  ----------------------------------------- ---------------------------------------------
  **Strengths**                             **Challenges**
  Largest ecosystem (100+ integrations)     Steep learning curve; many abstractions
  Excellent observability (LangSmith)       Rapid breaking changes (v0.x)
  Supports Python and TypeScript            Documentation sometimes lags implementation
  Flexible graph-based agents (LangGraph)   Complex state management in graphs
  ----------------------------------------- ---------------------------------------------

3. CrewAI
=========

3.1 Overview
------------

CrewAI is a multi-agent orchestration framework with a simpler mental
model than LangGraph. Define Agents (role + goal + backstory), define
Tasks, assemble into a Crew, kick off execution. Version 0.80+
(2024-2025) added Flows (event-driven pipelines), enterprise features,
and improved memory.

3.2 Core Concepts
-----------------

-   Agent: Has role, goal, backstory, LLM, tools, memory. Behaves like a
    team member with a specific job.

-   Task: Has description, expected\_output, agent assignment,
    dependencies (e.g., Task B depends on Task A).

-   Crew: Assembles agents and tasks. Two execution modes: sequential
    (tasks run in order) or hierarchical (manager agent delegates to
    workers).

-   Flow: Event-driven pipeline (new in v0.80+) that can include Crews,
    direct LLM calls, and custom Python code.

Example: Create a Researcher agent (role: data researcher) and a Writer
agent (role: content writer). Assign Task 1 (research) to Researcher,
Task 2 (write) to Writer. Crew executes Task 1 first, passes output to
Task 2.

```mermaid
graph LR
    A[Manager Agent] -->|Delegates| B[Researcher Agent]
    A -->|Delegates| C[Writer Agent]
    B -->|Task 1 Output| C
    C -->|Final Answer| A
```

3.3 Memory Architecture
-----------------------

-   Short-term: In-context conversation history per agent.

-   Long-term: SQLite-persisted for cross-run learning and context.

-   Entity memory: Structured knowledge about entities encountered.

-   Contextual memory: Combination of all memory types for retrieval.

3.4 When to Use CrewAI
----------------------

Best for: Multi-agent teams with clear role separation. Not best for:
Single-agent systems, complex state branching, real-time low-latency
applications.

3.5 Strengths and Challenges
----------------------------

  ------------------------------------------ ------------------------------------
  **Strengths**                              **Challenges**
  Simple mental model (role-based agents)    Limited state branching capability
  Built-in memory management                 Smaller ecosystem vs LangChain
  Hierarchical execution (manager pattern)   Less mature (emerging framework)
  Straightforward task dependencies          Token efficiency on large tasks
  ------------------------------------------ ------------------------------------

4. Microsoft Agentic Frameworks
===============================

4.1 AutoGen / AG2
-----------------

Microsoft Research\'s multi-agent conversation framework. Agents
communicate via messages; an orchestrator coordinates. Two key patterns:
two-agent (assistant + proxy) and group-chat (multiple agents). Built-in
code execution sandbox.

-   AssistantAgent: LLM-powered with tools.

-   UserProxyAgent: Acts on behalf of human; can auto-execute code.

-   GroupChatManager: Orchestrates multi-agent conversations with
    speaker selection strategy.

4.2 Semantic Kernel
-------------------

Production-grade SDK available in C\#, Python, Java. Enterprise focus
with plugin/kernel function architecture. Planners (sequential, function
calling, Handlebars templates) auto-generate execution plans. Deep Azure
OpenAI integration.

-   Kernel: Central orchestrator.

-   KernelFunction: Decorated Python/C\# functions exposed as tools.

-   Planner: Auto-generates execution plan from goal + plugins.

-   ProcessFramework (2024): BPMN-inspired stateful workflows.

4.3 Azure AI Foundry Agent Service
----------------------------------

Fully managed service (2024) for building agents. Uses Azure OpenAI
models. Built-in tools: Code Interpreter, File Search, Bing Search.
Thread-based conversation. Enterprise security and RBAC. Comparable to
OpenAI Assistants but on Azure infrastructure.

4.4 Comparison: LangChain vs CrewAI vs AutoGen vs Semantic Kernel
-----------------------------------------------------------------

  ------------------ ---------------------------- --------------------- -------------------------- -------------------------
  **Aspect**         **LangChain**                **CrewAI**            **AutoGen**                **Semantic Kernel**
  Primary Use        Component library + graphs   Multi-agent teams     Multi-agent conversation   Enterprise productivity
  Languages          Python, TypeScript           Python                Python, .NET               C\#, Python, Java
  Learning Curve     Steep                        Moderate              Moderate                   Steep (enterprise)
  Multi-agent        Yes (LangGraph)              Yes (role-based)      Yes (native)               Limited
  Observability      LangSmith (excellent)        Basic logging         Basic logging              Azure Monitor
  State Management   Complex                      Simple                Message-based              Process-based
  Code Execution     Via tools                    Via tools             Sandboxed                  Via plugins
  Community          Largest (10k+ stars)         Growing (4k+ stars)   Moderate (5k+ stars)       Enterprise
  Best For           Flexible agents, RAG         Clear agent roles     Multi-agent chats          Enterprise .NET
  ------------------ ---------------------------- --------------------- -------------------------- -------------------------

5. Emerging Frameworks to Watch
===============================

The 2026 trend is shifting away from heavy, abstract frameworks toward lightweight, code-first frameworks using native primitives (Python typing, TypeScript schemas).

PydanticAI
----------

A code-first Python framework built on top of Pydantic. It treats Agentic state and tool inputs/outputs purely as strongly-typed Pydantic models. Highly favored in 2026 for its low abstraction overhead and deterministic structured outputs.

SmolAgents (Hugging Face)
-------------------------

A lightweight library focused on local execution and simplicity. Strongly prefers "code agents" (agents that write Python code to solve tasks rather than JSON tool calls) for superior reasoning and transparency. Fast gaining traction for its minimalism.

LlamaIndex Workflows
--------------------

Event-driven agent workflows. Simpler than LangGraph, focused on data
retrieval and RAG. Version 0.1+ (2024) brings Temporal workflow
execution.

Haystack (by DeepSet)
---------------------

Search-first agentic framework. Excellent for retrieval and search-heavy
pipelines. Component-based like LangChain but simpler.

Agency Swarm
------------

Role-based multi-agent framework with communication patterns. Emerging
as middle ground between CrewAI simplicity and LangGraph flexibility.

DSPy
----

Not orchestration per se, but important for agent development:
programmatic prompt optimization. Instead of manual prompt engineering,
DSPy compiles natural language program to optimized prompts via few-shot
examples and LLM feedback.

OpenAI Assistants API
---------------------

Managed alternative to building agents yourself. Thread-based
conversations, built-in tools (Code Interpreter, File Search). Trades
flexibility for simplicity.

> *As of February 2026, LangChain remains dominant due to ecosystem size
> and maturity, but CrewAI is rapidly gaining adoption for its
> simplicity. Choose based on your team\'s expertise and complexity
> tolerance.*

**End of Document**
