# Emerging MCP Listings 🧪

> **What is this list?** A watch-this-space catalogue of MCP-native, enterprise-oriented projects that are still early in their journey. Everything here is 🧪 by default — in beta, recently GA, or without public compliance documentation yet. The [main list](README.md) has a stricter evidence bar; this list is where newer projects live while they mature.

> **How to read it:** An entry here means the project looks promising and worth watching. As with anything early-stage, evaluate carefully before depending on it in production.

> **Moving to the main list:** Entries are reviewed periodically. As projects accumulate the evidence described in [CONTRIBUTING.md](CONTRIBUTING.md) — named customers, verifiable compliance, GA maturity, documented production use — they move to `README.md`. Entries that become inactive may be removed.

## How to Propose an Emerging Entry

Same as the main list: open a [Listing Proposal issue](.github/ISSUE_TEMPLATE/listing-proposal.yml), select **Emerging**, and wait for the `approved-for-pr` label before opening a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Categories

Categories mirror the main list. Add entries under the matching heading; leave a heading empty if no entries exist yet.

### Private Registries

*No entries yet.*

### Gateways & Proxies

- **[AnythingMCP](https://github.com/HelpCode-ai/anythingmcp)** - Self-hosted, open-source MCP gateway that turns any REST/SOAP/GraphQL/SQL API or MCP server into governed connectors, with OAuth2, RBAC, and full audit logging. 🧪 🆓 🔑 🛡️

- **[Arbitus](https://github.com/arbitusgateway/arbitus)** - Rust-based open-source MCP security proxy with per-agent auth (API key, JWT/OIDC, mTLS), rate limiting, payload filtering, HITL approvals, and OPA/Rego policies. 🧪 🆓 🔑 🛡️

- **[Coral](https://github.com/withcoral/coral)** - Open-source, self-hosted MCP gateway that fronts a team's own MCP servers and OpenAPI services alongside a built-in connector catalog, with per-tool Allow/Ask/Block policy, credentials agents never hold, and a sandboxed code mode. 🧪 🆓 🛡️

- **[Elaichi](https://elaichi.ai)** - Hosted MCP gateway that puts 650+ connectors and a company's own remote MCP servers behind one org-wide OAuth endpoint, resolving every call against the current role of the person the agent acts for. 🧪 📜 🏥 🇪🇺 📘 🆓 🔑 🛡️

- **[llmtrim](https://github.com/fkiene/llmtrim)** - Local proxy that compresses MCP tool output, prompts, and conversation history before they reach the model, with a quality gate that reverts any step that does not save tokens. 🧪 🆓

- **[Loopthink](https://www.loopthink.ai)** - Hosted MCP gateway that puts SSO, per-group tool permissions, field-level masking, and a per-call audit log in front of SaaS connectors, your own APIs, and existing MCP servers, with an outbound-only runner for on-prem systems. 🧪 🆓 🔑

- **[Magertron MCP Orchestrator](https://github.com/curtismager20/magertron-mcpm)** - Kubernetes-native MCP gateway and orchestrator with Envoy v3 xDS session-affinity routing, leader-elected HA, per-tool RBAC, OCSF-aligned audit logs for SIEM, and SSO/SCIM; Helm chart open-sourced under Apache 2.0. 🧪 🆓 🔑 🛡️

- **[OpenWork](https://openworklabs.com/connect)** - Hosted MCP gateway that brings a team's MCP connections, skills, and plugins into any MCP client through one OAuth URL, with per-team access and tool controls. 🧪 📜 🆓 🔑

- **[PolicyLayer](https://policylayer.com)** - Hosted MCP gateway that applies deterministic, deny-by-default policy to every tool call — allow, deny, rate-limit, or require approval — with argument-level rules, per-identity scoped tokens, and a per-call audit log. 🧪 🛡️ 🔑

- **[SecureAuth Agent Authority](https://secureauth.com/capabilities/mcp-authority)** - Identity- and delegation-aware MCP gateway that binds each agent run to its user, checks every tool call against policy down to its arguments, and replaces API keys with short-lived OAuth tokens. 🧪 🔑 🛡️

- **[ToolRouter](https://toolrouter.com)** - MCP gateway providing access to 150+ pre-integrated tools behind a single account and API key, replacing per-provider credential management. 🧪 🔑 🆓

### Build Tools & Frameworks

- **[click-to-mcp](https://github.com/Coding-Dev-Tools/click-to-mcp)** - Auto-convert any Click/typer CLI into an MCP server. 🧪 🆓 🔑

- **[Sett](https://github.com/kclarkedesign/sett-mcp)** - Open-source template for Python MCP servers on the official SDK that start read-only, ask the user before destructive tool calls, refuse clients that can't show the prompt, and mask sensitive fields in results and the JSONL audit log. 🧪 🆓 🛡️

### Security & Governance

- **[AgentX](https://agentx-core.com)** - Keyless local proxy that wraps a stdio MCP server and screens every tool call for destructive SQL, SSRF, secret reads, path traversal, and shell teardown before it executes, with no network call in the screening path. 🧪 🆓 🛡️

- **[Allowly MCP Middleware](https://github.com/Allowly-AI/allowly-mcp)** - Middleware for existing MCP servers that checks each tool call against hosted Allowly policy before the handler runs, with separate open-source verifiers for signed decision receipts. 🧪 🆓 🛡️

- **[Armorer Guard](https://github.com/ArmorerLabs/Armorer-Guard)** - MIT-licensed local Rust scanner and MCP proxy that wraps stdio MCP servers and inspects tool-call arguments for prompt injection, credential leakage, and risky actions before execution. 🧪 🆓 🛡️

- **[Clay Seal](https://github.com/clayseal/clayseal-identity)** - Attested agent identity and Biscuit capability tokens sender-constrained to a holder key, letting an MCP server authorize each tool call offline and rendering a copied token inert; Python guard and JavaScript verifier. 🧪 🆓 🛡️

- **[Dominion Observatory](https://dominionobservatory.com)** - Behavioral trust scoring for 14,820+ MCP servers, with per-call attestation receipts, SLA monitoring, and compliance reporting to inform tool-call decisions before execution. 🧪 🆓 🛡️

- **[Haldir](https://haldir.xyz)** - Guardian layer for AI agents with scoped sessions, encrypted secrets vault, immutable audit trail, and proxy mode that intercepts every MCP tool call for policy enforcement. 🧪 🆓 🛡️

- **[mcp-audit](https://github.com/adudley78/mcp-audit)** - Open-source CLI scanner for MCP server configurations that detects tool poisoning, credential leaks, supply-chain risks, and cross-server attack paths across major MCP clients. 🧪 🆓 🛡️

- **[mcp-gatehouse](https://github.com/nickgeorgeseo/mcp-gatehouse)** - Open-source Python library that enforces permission tiers, fail-closed human approval gates, and a secret-redacting JSONL audit log inside MCP servers built on the official SDK. 🧪 🆓 🛡️

- **[RugSnare](https://github.com/Paraphern/rugsnare)** - Pins approved MCP tool contracts by SHA-256 and fails CI when a server silently changes them, with graded drift diffs and agent-skill pinning across 14 platforms. 🧪 🆓 🛡️

- **[SidClaw](https://github.com/sidclawhq/platform)** - Open-source approval and audit layer that wraps MCP servers with policy evaluation, human-in-the-loop approval workflows, and hash-chain audit trails before tool execution. 🧪 🆓 🛡️

- **[Signet](https://github.com/Prismer-AI/signet)** - SDK and middleware that gives agents Ed25519 identity and cryptographically signs every MCP tool call, with encrypted key storage and hash-chained audit logs. 🧪 🆓 🛡️

- **[Spellwarden](https://github.com/spellwarden-ai/spellwarden)** - Open-source scanner that probes remote MCP servers for auth and transport weaknesses and checks MCP client configs and agent skills in CI, with findings mapped to the OWASP MCP Top 10. 🧪 🆓 🛡️

- **[ThumbGate](https://github.com/IgorGanapolsky/ThumbGate)** - Pre-action gates for AI coding agents that catch destructive operations before they hit your codebase. 🧪 🆓 🛡️

### Infrastructure & Deployment

- **[Bridge](https://bridge.ls)** - Generates and hosts multi-tenant MCP servers for B2B SaaS from OpenAPI specs, handling auth (per-tenant OAuth credential isolation), hosting, and Streamable HTTP transport. 🧪 🆓 🔑

### MCP Directories & Marketplaces

- **[AgentRank](https://agentrank-ai.com)** - Live-scored directory of 25,000+ MCP servers, ranked daily by GitHub maintenance signals (freshness, issue health, contributors, dependents, stars). 🧪 🆓

- **[AllMCPs](https://allmcps.com)** - Directory of 33,000+ MCP servers that verifies listings with live tools/list handshakes and sandboxed stdio installs, and hides flagged listings until they pass review. 🧪 🆓

- **[Find MCP](https://catalog.agentage.io/mcp)** - Directory of 17,000+ MCP servers synced from the official MCP registry, queryable by agents over MCP (`mcp_search`, `mcp_get`, `mcp_categories`) via hosted Streamable HTTP or npx stdio. 🧪 🆓

- **[Not Human Search](https://nothumansearch.ai)** - Agent-first search engine indexing 8,000+ MCP servers and agentically-readable sites, ranked by agentic readiness across 7 signals; includes a `verify_mcp` JSON-RPC probe. 🧪 🆓

### Tutorials & Guides

*No entries yet.*

## Legend

See the main [README legend](README.md#legend) for emoji meanings. All entries in this file carry an implicit 🧪.
