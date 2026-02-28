**AGENTIC AI DEEP DIVE**

**Document 08**

Tool Use, Model Context Protocol (MCP) & Agent-to-Agent Communication

Audience: Tech Leads & Architects \| February 2026

**1. Tool Use Fundamentals**

Tools extend LLMs beyond text generation by enabling them to search
databases, execute code, call APIs, write files, and interact with
external systems. Tool use transforms a language model from a text
predictor into an action-taking agent capable of perceiving and
manipulating real-world state. Modern standards for tool invocation
include OpenAI function calling (2023), Anthropic tool use API (2024),
Claude MCP (2024), and Google Gemini tool calling.

**The Tool Use Value Chain**

-   Definition: Models receive structured tool definitions with
    description and input schema

-   Selection: LLM decides which tool to call based on the task

-   Invocation: LLM generates tool name plus arguments as JSON

-   Execution: Host application executes tool safely and securely

-   Integration: Tool result fed back to LLM for further reasoning

-   Iteration: LLM may call additional tools based on result

**2. Function Calling and Tool Use API Mechanics**

**2.1 Standard Tool Definition Format**

Modern LLM APIs accept tool definitions following a standard schema.
This JSON schema describes what a tool does and what arguments it
accepts:

> {
>
> \"name\": \"search\_knowledge\_base\",
>
> \"description\": \"Search internal KB for relevant articles\",
>
> \"input\_schema\": {
>
> \"type\": \"object\",
>
> \"properties\": {
>
> \"query\": {\"type\": \"string\",
>
> \"description\": \"Search query\"},
>
> \"top\_k\": {\"type\": \"integer\",
>
> \"description\": \"Number of results\", \"default\": 5},
>
> \"filter\": {\"type\": \"string\",
>
> \"enum\": \[\"technical\", \"hr\", \"legal\"\]}
>
> },
>
> \"required\": \[\"query\"\]
>
> }
>
> }

**2.2 Tool Call Lifecycle**

The full lifecycle of a tool call spans multiple message exchanges
between client and LLM:

  ---------- ------------ -------------------------------------------------------------- -------------------------------------------------
  **Step**   **Actor**    **Action**                                                     **Failure Mode**
  1          Client       Inject tool definitions into system prompt or API parameters   Invalid schema causes parse errors
  2          LLM          Generate tool\_call response with name + arguments             LLM may hallucinate non-existent tools
  3          Client       Intercept tool\_call response from LLM                         Missing error handling for invalid tool names
  4          Client       Validate and execute tool with provided arguments              Tool execution timeout or exception
  5          Client       Return tool\_result to conversation with result data           Result data too large, truncated
  6          LLM          Continue generation with tool result in context                Context window overflow
  7          LLM/Client   Repeat if additional tool calls needed                         Infinite loop if termination not defined
  8          LLM          Generate final text response when done                         User-facing output quality depends on all steps
  ---------- ------------ -------------------------------------------------------------- -------------------------------------------------

**2.3 Parallel Tool Calls**

Modern LLMs can emit multiple independent tool calls in a single
response, enabling parallel execution. If a research agent needs to
search for topic A, topic B, and topic C, it can invoke three
search\_web calls simultaneously. This reduces N serial tool call
latencies (N times latency) to roughly 1 parallel latency. Parallel
execution is powerful for decomposable tasks but requires careful result
merging.

**2.4 Tool Design Best Practices**

Well-designed tools dramatically improve agent behavior and reliability:

**Tool Design Principles**

-   Clear descriptions: LLM selects tools based on description text; be
    precise and specific

-   Single responsibility: Each tool should have one clear purpose

-   Graceful failures: Tools should return structured error objects, not
    raise exceptions

-   Structured returns: Always return JSON; never return raw text
    requiring parsing

-   Input validation: Tool should validate and reject invalid arguments
    with clear error messages

-   Predictable latency: Avoid tools that might timeout or hang
    indefinitely

**Bad vs Good Tool Design**

> *Bad: Tool name \'query\_system\' with description \'Query the
> system\'. What system? What query? Creates LLM confusion.*
>
> *Good: Tool name \'search\_customer\_db\' with description \'Search
> customer database by name, email, or phone. Returns customer records
> with ID, name, email, phone, account\_status.\'*

**2.5 Tool Security Considerations**

Tools can have significant side effects---they may modify data, transfer
funds, or send communications. Security is paramount:

**Security Layers for Tool Use**

-   Authentication: Tools must validate that the calling agent has
    permission

-   Authorization: Different agents/users have different tool access
    levels

-   Input validation: Sanitize all LLM-generated arguments before
    execution

-   Rate limiting: Prevent tool abuse in runaway agent loops (max 10
    calls per minute per agent)

-   Read-only enforcement: Write operations require explicit approval;
    read is default

-   Audit logging: Log every tool invocation with full arguments, user
    context, timestamp

-   Sandboxing: Code execution tools must run in isolated containers/VMs

**3. Model Context Protocol (MCP)**

**3.1 What is MCP and Why It Matters**

Model Context Protocol (MCP) is an open protocol introduced by Anthropic
in November 2024 that standardizes how AI applications connect to data
sources and tools. MCP solves the M times N integration problem: Without
a standard, N AI applications each need M custom integrations to N
tools, resulting in N times M implementation efforts. MCP creates a
single standard, so N applications can each connect to any
MCP-compatible server.

**Key Problems MCP Solves**

-   M times N integration: Tool providers build once (MCP server); apps
    connect once (MCP client)

-   Standardized discovery: Clients programmatically discover tools,
    resources, and prompts available on a server

-   Separation of concerns: Tool vendors and AI app developers work
    independently

-   Ecosystem growth: MCP servers can be shared, version-controlled, and
    distributed

**3.2 MCP Architecture**

MCP defines two primary roles: MCP Host (the AI application like Claude
Desktop, LangChain, or a custom agent) connects to MCP Servers (which
expose tools, resources, and prompts). Communication can occur over
stdio (local subprocess) or HTTP plus Server-Sent Events (remote
servers).

```mermaid
graph LR
    A[MCP Host / AI App] <-->|JSON-RPC over stdio / SSE| B[MCP Server 1: Database]
    A <-->|JSON-RPC over stdio / SSE| C[MCP Server 2: File System]
    A <-->|JSON-RPC over stdio / SSE| D[MCP Server 3: Internal APIs]
```

**Transport Options**

-   stdio: Local subprocess communication. Secure, low latency, suitable
    for local tools

-   HTTP plus SSE: Remote server communication. Network accessible,
    enables cross-org tool sharing

-   WebSocket: Bidirectional, real-time communication (proposed in MCP
    2.0)

**3.3 MCP Core Primitives**

**Tools (Model-Controlled)**

Functions the LLM can invoke. Server exposes tools via tools/list;
client calls tools/call. Schema identical to OpenAI function calling.
Tools represent stateless actions: fetch data, compute results, call
APIs.

**Resources (Application-Controlled)**

Data that the application provides to the model as read-only context.
Files, database rows, API responses, static knowledge. Server exposes
resources/list and resources/read. Resources can be static or
template-based with URI parameters. Example: A knowledge base server
exposes resources://knowledge/article/\[id\] for retrieval.

**Prompts (User-Controlled)**

Reusable prompt templates exposed by MCP servers. Discoverable via
prompts/list. Can include embedded resources, arguments, and multi-turn
message structures. Surfaced in UIs as slash commands or workflow
templates. Example: A writing assistant server might expose
prompts://essay-outline with parameters for topic and length.

**Sampling (Server-Initiated LLM Calls)**

Servers can request the client LLM to generate text. Enables servers to
use AI capabilities without having their own LLM access. Important for
advanced server-side reasoning (e.g., an analytics server that uses LLM
to interpret query results).

**3.4 MCP Message Flow and JSON-RPC**

MCP uses JSON-RPC 2.0 for all communication. Standard request/response
pattern. Example initialization and tool invocation:

> // Client to Server: Initialization handshake
>
> {
>
> \"jsonrpc\": \"2.0\", \"id\": 1,
>
> \"method\": \"initialize\",
>
> \"params\": {\"protocolVersion\": \"2024-11\", \"capabilities\":
> {\...}}
>
> }

**3.5 Building an MCP Server**

MCP servers can be built with official SDKs (Python,
JavaScript/TypeScript). A basic server structure:

> import mcp
>
> server = mcp.Server(\'my-mcp-server\')
>
> \@server.list\_tools()
>
> async def list\_tools():
>
> return \[
>
> mcp.Tool(name=\'fetch\_data\',
>
> description=\'Fetch data from database\',
>
> inputSchema={\...})
>
> \]

**3.6 MCP Ecosystem and Adoption**

As of February 2026, major organizations have released MCP servers:
GitHub, Slack, Google Drive, PostgreSQL, Stripe, Jira, Salesforce, AWS,
Cloudflare, Brave Search, filesystem, SQLite, and many more. Anthropic
maintains an MCP Registry. Claude Desktop and Claude Code natively
support MCP, accelerating adoption.

**3.7 MCP Security**

Since MCP servers expose capabilities to untrusted models:

-   Authentication: As of the 2025/2026 specs, OAuth 2.0 flows and API keys natively integrate with MCP. For enterprise architects, managing OAuth token handshakes seamlessly between the Host and the Server (so the LLM can act on behalf of the user) is the standard authorization mechanism for tools.

-   Authorization: Server validates each tool call against caller
    permissions

-   Input validation: All tool arguments must be validated and sanitized

-   Transport security: TLS for remote connections (mandatory for
    production)

-   Scope limitation: Expose minimal necessary tools to each client

-   Audit logging: Log every MCP call for compliance and debugging

**4. Agent-to-Agent (A2A) Protocol**

**4.1 What is Agent-to-Agent Communication**

Agent-to-Agent (A2A) is an open protocol developed by Google (2025) that
enables AI agents to communicate with each other in a standardized way.
While MCP solves the LLM-to-tool problem, A2A solves the agent-to-agent
delegation problem. An orchestrator agent needs to discover, call, and
receive responses from specialist agents.

**Key Design Principles**

-   Agents are opaque: Orchestrator doesn\'t care about implementation

-   Asynchronous: Long-running tasks supported via streaming and async
    responses

-   Capability discovery: Agent Cards describe capabilities (like HTTP
    OPTIONS)

-   Modality-agnostic: Supports text, structured data, files, audio

**4.2 A2A Components**

**Agent Card**

JSON document served at /.well-known/agent.json. Describes agent
capabilities, supported input/output modes, endpoint URL,
authentication. Clients discover agents via Agent Cards.

**Task**

Unit of work. Has ID, status lifecycle (submitted to working to
completed/failed), and output artifacts. Long-running tasks return async
task IDs rather than blocking.

**Artifacts**

Outputs from agent tasks. Can be text, structured data (JSON), files, or
forms. Enables flexible response types.

**4.3 MCP vs A2A Comparison**

  ---------------- --------------------------- -----------------------------
  **Dimension**    **MCP**                     **A2A**
  Primary use      LLM-to-tool connection      Agent-to-agent delegation
  Server type      Tool/resource servers       Agent servers
  Response style   Synchronous (inline)        Async tasks with streaming
  Discovery        tools/list endpoint         Agent Card at /.well-known/
  Origin           Anthropic (2024)            Google (2025)
  Complementary    Can use both together       Can use both together
  Best for         Tools, APIs, data sources   Multi-agent workflows
  ---------------- --------------------------- -----------------------------

**5. Tool Ecosystem Overview**

  ---------------- --------------------------- ----------------------------------------- ----------------------------------
  **Category**     **Examples**                **Integration Pattern**                   **Security Considerations**
  Web search       Brave Search, Tavily        API with auth tokens                      Rate limiting, abuse prevention
  Code execution   E2B sandbox, Docker         Subprocess + container isolation          Complete sandboxing required
  Databases        SQL tools, vector DBs       Connection pooling, prepared statements   Query validation, access control
  File system      Read/write/list             Permissions, path validation              No directory traversal
  Browser          Playwright-based            Headless browser control                  No access to user credentials
  Communications   Email, Slack, Calendar      OAuth, webhook integration                PII handling, rate limits
  APIs             HTTP tool, Stripe, GitHub   REST/GraphQL wrappers                     Credential storage, scope limits
  ---------------- --------------------------- ----------------------------------------- ----------------------------------

**6. Production Tool Implementation**

**6.1 Tool Testing Strategy**

Before deploying tools to production agents, establish comprehensive
test coverage:

-   Unit tests: Each tool works correctly in isolation with various
    argument combinations

-   Integration tests: Tool plays correctly in agent loops (mock
    orchestrator)

-   Error handling: Graceful failures with informative error messages

-   Performance tests: Tool latency and throughput within SLOs

-   Security tests: Input validation prevents injection attacks

**6.2 Tool Monitoring and Observability**

Monitor tool performance and reliability in production:

-   Call rate: Requests per minute per tool

-   Success rate: What percentage of calls succeed vs fail

-   Latency: P50, P95, P99 latency per tool

-   Error types: Which errors occur most frequently

-   Cost: External API costs aggregated by tool

**7. Conclusion**

Tool use is the bridge between LLMs and real-world action. Modern
protocols like MCP and A2A provide the infrastructure for scalable,
maintainable tool ecosystems. Well-designed tools with clear semantics,
proper error handling, and security controls enable production-grade
agentic systems. As the ecosystem matures, standardized tool definitions
and protocols will become as foundational to AI development as APIs and
SDKs are to traditional software engineering.
