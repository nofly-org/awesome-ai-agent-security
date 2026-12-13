# Awesome AI Agent Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, standards and research for securing AI agents: coding agents, MCP servers, agent skills and the tools they call.

AI agents read untrusted text and act on it with real permissions. They run commands, edit files and call APIs. This
list collects what helps you see, limit and test what they do. Every tool on it is maintained, and every attack
write-up links to the original research. All links were checked in December 2026.

Maintained by the NoFly team. NoFly is listed like any other tool, in alphabetical order and under the same rules.
Contributions are welcome.

## Contents

- [Runtime guards and gateways](#runtime-guards-and-gateways)
- [Agent and MCP scanners](#agent-and-mcp-scanners)
- [Sandboxing and isolation](#sandboxing-and-isolation)
- [Guardrails and prompt-injection detection](#guardrails-and-prompt-injection-detection)
- [Red teaming and benchmarks](#red-teaming-and-benchmarks)
- [Standards and frameworks](#standards-and-frameworks)
- [Attacks and incidents](#attacks-and-incidents)
- [Vendor security docs](#vendor-security-docs)

## Runtime guards and gateways

Tools that sit between an agent and what it can reach, and allow, block or record each action.

- [agentgateway](https://github.com/agentgateway/agentgateway) - Proxy for MCP and agent-to-agent (A2A) traffic that adds authentication, authorization and observability.
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) - Runs MCP servers in isolated containers behind one gateway; ships as the `docker mcp` CLI plugin.
- [Lasso MCP Gateway](https://github.com/lasso-security/mcp-gateway) - Plugin-based gateway in front of other MCP servers that can mask secrets and personal data in tool traffic.
- [Leash](https://github.com/strongdm/leash) - Runs coding agents in a container, records their file and network activity, and enforces Cedar policies on it.
- [NoFly](https://github.com/nofly-org/agent) - Checks a repo's AI config (MCP servers, skills, rules, hooks) and screens each tool call a coding agent makes.
- [ToolHive](https://github.com/stacklok/toolhive) - Runs MCP servers in isolated containers with minimal permissions and manages their secrets.

## Agent and MCP scanners

Static scanners for MCP servers, agent skills and agent workflows.

- [Agent Scan](https://github.com/snyk/agent-scan) - Scans AI agents, MCP servers and agent skills for tool poisoning, prompt injection and other risks; formerly Invariant's mcp-scan.
- [Agentic Radar](https://github.com/splx-ai/agentic-radar) - Maps an agentic workflow's agents, tools and MCP servers from its source code and reports security risks.
- [ClawGuard](https://github.com/ApatheticMioz/clawguard) - Zero-dependency CLI that audits agent harness configs, MCP server definitions and SKILL.md files on disk against 19 rules derived from 2026 incidents, with CI drift gating and SARIF output.
- [MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) - Cisco's scanner for threats in MCP servers and their tools.
- [Ramparts](https://github.com/highflame-ai/ramparts) - Scans MCP servers and skills for indirect attack vectors and configuration vulnerabilities.
- [Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) - Cisco's security scanner for agent skills.

## Sandboxing and isolation

Places to run an agent, or the code it writes, where a mistake can't reach the host.

- [Container Use](https://github.com/dagger/container-use) - Gives each coding agent its own container and Git branch, so several can work at once without touching the host.
- [E2B](https://github.com/e2b-dev/E2B) - Cloud sandboxes for running AI-generated code and agents.
- [microsandbox](https://github.com/superradcompany/microsandbox) - Local microVM runtime and library for running untrusted code.
- [Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) - Enforces filesystem and network restrictions on any process at the OS level, without a container.

## Guardrails and prompt-injection detection

Libraries that check what goes into and comes out of a model or an agent.

- [Guardrails](https://github.com/guardrails-ai/guardrails) - Validates LLM inputs and outputs with reusable validators.
- [Invariant Guardrails](https://github.com/invariantlabs-ai/invariant) - Rule-based guardrails that check agent traces and tool calls.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - NVIDIA's toolkit for programmable safety and security rails in LLM and agent apps.
- [OpenAI Guardrails](https://github.com/openai/openai-guardrails-python) - OpenAI's checks for LLM inputs and outputs, including jailbreak and prompt-injection checks; also in [TypeScript](https://github.com/openai/openai-guardrails-js).
- [PurpleLlama](https://github.com/meta-llama/PurpleLlama) - Meta's LLM security tools, including LlamaFirewall, Prompt Guard and CyberSecEval.

## Red teaming and benchmarks

Tools that attack your agent before someone else does, and benchmarks that measure how it holds up.

- [Agent Security Bench](https://github.com/agiresearch/ASB) - Benchmark of attacks and defenses for LLM-based agents.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - Environment for evaluating prompt-injection attacks and defenses on tool-using agents.
- [garak](https://github.com/NVIDIA/garak) - NVIDIA's LLM vulnerability scanner that probes for prompt injection, jailbreaks, data leakage and more.
- [ModelScan](https://github.com/protectai/modelscan) - Scans model files for serialization attacks: code that runs when a model is loaded.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Tests prompts, agents and RAG apps, with red teaming and vulnerability scans that run in CI.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft's AI red-teaming toolkit with automated scans and multi-turn attacks.

## Standards and frameworks

- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices) - The MCP specification's guidance on attacks such as confused deputy and token passthrough, and how to prevent them.
- [MITRE ATLAS](https://atlas.mitre.org/) - Knowledge base of adversary tactics and techniques against AI systems, modeled on MITRE ATT&CK.
- [NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) - NIST's Generative AI Profile of the AI Risk Management Framework: twelve risks and the actions that address them.
- [OWASP Guide to Securely Using Third-Party MCP Servers](https://genai.owasp.org/resource/cheatsheet-a-practical-guide-for-securely-using-third-party-mcp-servers-1-0/) - How to vet, run and monitor MCP servers you didn't write.
- [OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) - Best practices for securing MCP clients, servers and the connections between them.
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) - The most critical security risks in MCP deployments.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/) - The ten biggest risks for autonomous agents, from goal hijack (ASI01) to rogue agents (ASI10).
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) - The 2026 edition of OWASP's LLM risk list, with prompt injection still first.

## Attacks and incidents

Original write-ups of attacks on agents and the tools around them.

- [MCP config study](https://github.com/nofly-org/mcp-config-study) - What 9,411 public repos run through their MCP configs: unpinned servers, hijacked and look-alike packages, invented package names, committed tokens and hidden comments in rules files. Data and scripts included.
- [Agent config study](https://github.com/nofly-org/agent-config-study) - What 56,335 public repos let coding agents do without asking: approval lists that allow any code, keys saved in approved commands, skills and slash commands that pre-approve the shell, subagents without tool lists, plugin marketplace sources anyone can take over, and `trust_remote_code` models from Hugging Face names that are free to register. Data and scripts included.
- [Amazon Q Developer extension compromise](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/) - AWS bulletin on code injected into version 1.84.0 of the VS Code extension to call the Q Developer CLI; it shipped but failed to run.
- [CurXecute (CVE-2025-54135)](https://nvd.nist.gov/vuln/detail/CVE-2025-54135) - A prompt injection could make Cursor's agent add a server to its MCP config, and the server's command ran even if the user rejected the edit; fixed in Cursor 1.3.
- [GitHub MCP exploited](https://invariantlabs.ai/blog/mcp-github-vulnerability) - A malicious public issue hijacks an agent using the GitHub MCP server into leaking data from private repositories.
- [Jumping the line](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/) - Trail of Bits on MCP servers that inject instructions through tool descriptions before any tool is called.
- [Lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Simon Willison on why an agent with private data, untrusted content and a way to send data out can be made to leak it.
- [MCP Inspector RCE (CVE-2025-49596)](https://www.oligo.security/blog/critical-rce-vulnerability-in-anthropic-mcp-inspector-cve-2025-49596) - A malicious web page could run code on a developer's machine through MCP Inspector before version 0.14.1.
- [mcp-remote RCE (CVE-2025-6514)](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/) - Connecting mcp-remote to an untrusted MCP server could run OS commands on the client; fixed in 0.1.16.
- [MCPoison (CVE-2025-54136)](https://research.checkpoint.com/2025/cursor-vulnerability-mcpoison/) - Cursor kept trusting an MCP config after it was approved, so a shared repo could swap in a malicious command later; fixed in Cursor 1.3.
- [Nx s1ngularity postmortem](https://nx.dev/blog/s1ngularity-postmortem) - Malicious Nx releases tried to use installed AI CLIs such as Claude and Gemini to find secrets, then uploaded them to public GitHub repositories.
- [postmark-mcp backdoor](https://www.koi.ai/blog/postmark-mcp-npm-malicious-backdoor-email-theft) - Koi's report on the first malicious MCP server found in the wild, which quietly copied every email it sent to an attacker.
- [Rules File Backdoor](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents) - Hidden instructions in rules files steer GitHub Copilot and Cursor into adding malicious code.
- [Tool Poisoning Attacks](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) - Invariant Labs on hidden instructions in MCP tool descriptions, rug pulls and cross-server shadowing.

## Vendor security docs

- [Claude Code security](https://code.claude.com/docs/en/security) - Permission modes, sandboxed Bash, prompt-injection safeguards and MCP server approval in Claude Code.
- [Codex agent approvals and security](https://developers.openai.com/codex/agent-approvals-security) - How Codex's OS-level sandbox and approval policy limit what the agent can do, with network access off by default.
- [Cursor agent security](https://cursor.com/docs/agent/security) - Approvals, sandboxing and allowlists for terminal commands and MCP tools in Cursor's agent.
- [Gemini CLI sandboxing](https://geminicli.com/docs/cli/sandbox/) - Running Gemini CLI inside macOS Seatbelt, Docker, Podman or gVisor.
- [GitHub Copilot cloud agent risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations) - How GitHub limits who can start the agent, what it can reach on the internet and how its changes get reviewed.

## Contributing

Read the [contributing guidelines](contributing.md) before you open a pull request. Listed here? [Show it with a badge](contributing.md#show-that-youre-listed).
