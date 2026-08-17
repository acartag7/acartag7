# Arnold Cartagena

Senior platform engineer and technical lead. I build infrastructure automation, developer tooling, and runtime controls for AI agents.

Most of my background is Kubernetes, Kafka, cloud platforms, CI/CD, and internal developer platforms. Lately the work is about making agents follow process: rules checked before a tool runs, short-lived login instead of pasted API keys, and a record of what was allowed.

I am building [Edictum](https://edictum.ai) — runtime governance for AI agents. Contracts enforce what tools can do, before they execute.

Based in Bern, Switzerland. Relocating to Prague, Czechia.

---

## Current work

These are the projects that are actively maintained.

| Project | What it does |
| --- | --- |
| [Edictum](https://github.com/edictum-ai/edictum) | The lock: rules checked before each agent action. Allow, block, or ask a human, and keep a record. SDKs for [Python](https://github.com/edictum-ai/edictum), [TypeScript](https://github.com/edictum-ai/edictum-ts), and [Go](https://github.com/edictum-ai/edictum-go). ([docs](https://docs.edictum.ai)) |
| [mcp-sso](https://github.com/acartag7/mcp-sso) | Enterprise login for remote MCP servers. Your identity provider stays the source of truth; clients stop pasting long-lived API keys into config. |
| [captatum](https://github.com/acartag7/captatum) | Web fetch for agents: read a URL, render JavaScript only when needed, return a provenance receipt. Fetched content is treated as untrusted data, never as instructions. |
| [spec-reviewer](https://github.com/acartag7/spec-reviewer) | Local-first Markdown spec reviewer with source-anchored feedback for agent and human review loops. |

## Also in the toolbox

| Project | What it does |
| --- | --- |
| [qratum](https://github.com/acartag7/qratum) | Local librarian for AI coding sessions. Published `v0.1.0` is the vault-first baseline; the next product direction is specified and not shipped yet. ([qratum.dev](https://qratum.dev)) |
| [engineering-os](https://github.com/acartag7/engineering-os) | The process and quality rules behind how I ship: specs, review gates, and verification loops. |
| [pasteforward](https://github.com/acartag7/pasteforward) | Small CLI that makes image paste work in Claude Code and Codex over SSH. |
| [handoff-guard](https://github.com/acartag7/handoff-guard) | Earlier library: structured-output validation for LLM workflows with retry feedback. Last release February 2026. |

## Research

Frozen companion to the paper, not an active product repo.

- [**Mind the GAP**](https://arxiv.org/abs/2602.16943) — *Text Safety Does Not Transfer to Tool-Call Safety in LLM Agents*. arXiv, Feb 2026.
- [**gap-benchmark**](https://github.com/acartag7/gap-benchmark) — Published benchmark and [dataset](https://huggingface.co/datasets/acartag7/gap-benchmark) behind that paper. The repo is the research artifact; it is not under active development.
- [**ai-monoculture**](https://github.com/acartag7/ai-monoculture) — Measuring architectural convergence across 6 frontier models and 144 completions.

## What I Build

- **Platform automation:** Kubernetes/cloud platforms, GitOps, Terraform, CI/CD, golden paths, and self-service workflows.
- **Data and integration platforms:** Kafka, Kafka Connect, API platforms, event-driven workflows, and cloud migration patterns.
- **AI-assisted engineering systems:** agent workflows, MCP tools, runtime enforcement, review loops, and human-gated automation.
- **Research and evaluation:** practical work on tool-call safety, AI coding workflows, and failure modes in AI-assisted software delivery.

## Best Fit

Roles where I can combine platform engineering, backend systems, developer tooling, and AI-assisted automation:

- Staff / Principal Platform Engineer
- Infrastructure Automation Engineer
- Developer Tools / Internal Developer Platform Engineer
- AI Platform / Agent Tooling Engineer
- Hands-on Technical Lead for platform or automation teams

## Links

- [cv.arnoldcartagena.com](https://cv.arnoldcartagena.com)
- [LinkedIn](https://linkedin.com/in/arnold-cartagena)
- [edictum.ai](https://edictum.ai) · [docs.edictum.ai](https://docs.edictum.ai)
