# Awesome-AI-Agent-Integration-Protocol-MCP

# Awesome AI Agent Integration Protocol (MCP) [![Awesome](https://awesome.re)](https://awesome.re)

Top AI Agent Integration Protocol MCP (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source Model Context Protocol (MCP) servers, official & community MCP SDKs, MCP gateways & proxies, developer tools & inspectors, MCP-compatible clients & agent frameworks, workflow automation platforms with MCP support, and commercial SaaS/hosted MCP platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Official & Core Model Context Protocol (MCP) SDKs & Reference Servers](#official--core-model-context-protocol-mcp-sdks--reference-servers)
  - [MCP Gateways, Proxies, Routers & Bridges](#mcp-gateways-proxies-routers--bridges)
  - [Popular Open-Source MCP Servers (DevTools, Databases, Cloud & Browsers)](#popular-open-source-mcp-servers-devtools-databases-cloud--browsers)
  - [MCP Developer Tools, Inspectors, CLI & Registry Frameworks](#mcp-developer-tools-inspectors-cli--registry-frameworks)
  - [Open-Source MCP Clients, Agent Frameworks & Workflow Engines](#open-source-mcp-clients-agent-frameworks--workflow-engines)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Official & Core Model Context Protocol (MCP) SDKs & Reference Servers

* [Model Context Protocol Specification & Docs](https://modelcontextprotocol.io) - Open protocol created by Anthropic standardizing how applications and AI agents provide context, tools, and prompts to LLMs. ([Source Code](https://github.com))
* [Official MCP Reference Servers](https://github.com) - Collection of official reference MCP server implementations for Filesystem, Git, GitHub, PostgreSQL, SQLite, Puppeteer, Slack, and Google Drive.
* [FastMCP (Python)](https://gofastmcp.com) - The fast, Pythonic way to build MCP servers and clients with automatic schema generation, authentication, and OpenAPI/FastAPI conversion. ([Source Code](https://github.com))
* [MCP Python SDK](https://github.com) - Official Python implementation of the Model Context Protocol supporting stdio, SSE, and Streamable HTTP transports.
* [MCP TypeScript SDK](https://github.com) - Official TypeScript/JavaScript SDK for building MCP servers and clients in Node.js and edge environments.
* [MCP Go SDK / mcp-go](https://github.com) - High-performance Go implementation of the Model Context Protocol for building compiled, single-binary MCP servers.
* [MCP Rust SDK (rmcp)](https://github.com) - Official Rust implementation of the Model Context Protocol for memory-safe, low-latency agent integrations.
* [FastAPI-MCP](https://github.com) - Zero-configuration tool for automatically exposing existing FastAPI endpoints as Model Context Protocol (MCP) tools.

### MCP Gateways, Proxies, Routers & Bridges

* [Docker MCP Gateway / MCP Toolkit](https://github.com) - Open-source gateway and container runtime for securely running, isolating, and routing multiple containerized MCP servers.
* [LiteLLM MCP Gateway](https://litellm.ai) - Open-source AI proxy and gateway supporting centralized MCP server management, OAuth/API key governance, and tool routing across LLMs. ([Source Code](https://github.com))
* [MetaMCP](https://github.com) - Open-source MCP aggregator and proxy that unifies multiple MCP servers into a single endpoint with GUI workspace and tool management.
* [mcp-proxy](https://github.com) - Bidirectional bridge converting between stdio-based MCP servers and SSE / Streamable HTTP remote transports.
* [Supergateway](https://github.com) - Open-source CLI utility to run stdio MCP servers over SSE or WebSockets for remote agent consumption.
* [mcpo (MCP-to-OpenAPI Proxy)](https://github.com) - Simple proxy that exposes any standard MCP server as an OpenAPI-compatible HTTP server for Open WebUI and REST clients.
* [IBM ContextForge MCP Gateway](https://github.com) - Open-source federated MCP gateway, registry, and proxy adding authentication, rate limiting, and observability to MCP fleets.

### Popular Open-Source MCP Servers (DevTools, Databases, Cloud & Browsers)

* [Playwright MCP (Microsoft)](https://github.com) - Official Microsoft MCP server enabling AI agents to interact with web pages using structured accessibility snapshots without vision models.
* [GitHub MCP Server](https://github.com) - Official Go-based MCP server providing AI agents with deep integration into GitHub repositories, issues, pull requests, and Actions.
* [DesktopCommanderMCP](https://github.com) - Open-source MCP server giving AI assistants terminal command execution, file editing, and process management capabilities.
* [DBHub / Toolbox for Databases (Google)](https://github.com) - Open-source MCP server by Google for connecting AI agents securely to PostgreSQL, MySQL, BigQuery, AlloyDB, and Spanner.
* [Qdrant MCP Server](https://github.com) - Official semantic memory MCP server backed by the Qdrant vector database for storing and retrieving agent context.
* [Firecrawl MCP Server](https://github.com) - Open-source MCP server empowering agents with web scraping, crawling, and structured data extraction capabilities.
* [Kubernetes MCP Server](https://github.com) - Native Go MCP server enabling AI agents to inspect, debug, and manage Kubernetes and OpenShift clusters.
* [Figma-Context-MCP](https://github.com) - Open-source MCP server providing AI coding agents with structured layout and design context directly from Figma files.

### MCP Developer Tools, Inspectors, CLI & Registry Frameworks

* [MCP Inspector](https://github.com) - Official visual developer tool and web UI for testing, debugging, and inspecting MCP server tools, resources, and prompts.
* [mcp-cli](https://github.com) - Command-line interface for interacting with MCP servers, testing tool calls, and chatting with local or cloud LLMs.
* [ToolHive (Stacklok)](https://github.com) - Open-source utility and registry manager that simplifies deploying, sandboxing, and securing MCP servers in containers.
* [PulseMCP / Open MCP Registry](https://github.com) - Community-driven open-source registry specification and catalog for discovering and verifying MCP servers.

### Open-Source MCP Clients, Agent Frameworks & Workflow Engines

* [Cline](https://cline.bot) - Autonomous open-source AI coding agent for VS Code with native MCP client support and a built-in MCP server marketplace. ([Source Code](https://github.com))
* [Continue](https://continue.dev) - Open-source AI code assistant for VS Code and JetBrains supporting custom MCP servers for docs, issues, and database context. ([Source Code](https://github.com))
* [LibreChat](https://librechat.ai) - Self-hosted open-source AI chat platform featuring multi-provider LLM support, Agents, and native MCP server integration. ([Source Code](https://github.com))
* [Open WebUI](https://openwebui.com) - Self-hosted AI interface supporting local Ollama models, RAG, and MCP tool integrations via OpenAPI/mcpo bridges. ([Source Code](https://github.com))
* [n8n](https://n8n.io) - Fair-code / open-source workflow automation platform capable of acting as both an MCP Server Trigger and an MCP Client for AI agents. ([Source Code](https://github.com))
* [Activepieces](https://activepieces.com) - Open-source no-code automation platform offering 250+ integrations exposed as hosted or self-hosted MCP servers for AI agents. ([Source Code](https://github.com))
* [LangGraph & LangChain MCP Adapters](https://github.com) - Open-source lightweight wrapper converting MCP tools into LangChain and LangGraph agent-compatible tools.
* [PydanticAI](https://pydantic.dev) - Type-safe Python agent framework with built-in support for connecting to stdio and HTTP MCP servers. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Composio](https://composio.dev) - Managed integration platform providing 250+ authenticated SaaS tools and hosted MCP servers with built-in OAuth management for AI agents.
* [Pipedream Connect (MCP)](https://pipedream.com) - Developer integration platform offering thousands of pre-built API actions and managed MCP servers with end-user OAuth handling.
* [Smithery](https://smithery.ai) - Hosted registry, discovery hub, and serverless runtime for deploying, configuring, and connecting remote MCP servers to AI clients.
* [Zapier MCP](https://zapier.com) - Hosted MCP service giving AI assistants like Claude and Cursor instant access to over 7,000 apps and 30,000+ actions through a single MCP URL.
* [Deel MCP Server](https://deel.com) - Official MCP integration enabling AI agents to securely query global HR, payroll, contractor compliance, and workforce data inside Deel.
* [Toolhouse](https://toolhouse.ai) - Cloud-native AI tool infrastructure and managed MCP platform providing ready-to-use code execution, web search, and memory tools for agents.
* [Trigger.dev](https://trigger.dev) - Cloud background-job and agent workflow platform supporting long-running AI agent tasks, retries, and tool/MCP execution.
