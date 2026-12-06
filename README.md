![Stefan Somin — AppSec and AI-agent security](assets/profile-header.svg)

`Python` · `pytest` · `GitHub Actions`

I investigate permissions, tool calls, shared state and resource lifecycles through controlled experiments. AI helps with source review and test planning; I check its suggestions against code and observations.

**[MatrixBound](https://github.com/Keedz1Off/MatrixBound)** is the common method: map a boundary, state the rule, run normal and negative scenarios, then compare observed effects with the rule. Each area adapts the target, fixtures and observations.

## 1. Programming Practice

My practice writing Python security tests: fixtures, assertions, error paths and regression checks. The repository provides the starting structure for exercises I will write myself.

**Rule → test → assertion → regression.**

[Practice repository](https://github.com/Keedz1Off/programming-practice) · [MatrixBound for test writing](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/AREAS.en.md#programming-practice)

## 2. Cloud Security / DevSecOps

Applying MatrixBound to infrastructure configuration and delivery: permissions, network boundaries, secrets and deployment checks. **Planned work; the infrastructure lab is a README placeholder.**

**Configuration / plan → security rule → isolated scenario → observed access or network effect → CI gate.**

[Adapted Cloud / DevSecOps workflow](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/AREAS.en.md#cloud-security-devsecops)

## 3. Azure Security

An Azure-specific adaptation for identities, RBAC, resource access and network restrictions. **Planned work.**

**Identity & resource → access rule → allowed/denied requests → actual access result → regression.**

[Adapted Azure workflow](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/AREAS.en.md#azure-security)

## 4. AppSec / AI-agent Security

Applying MatrixBound to API authorization, tool permissions, shared state and resource lifecycles.

**Application boundary → invariant → normal/negative scenarios → response & side effects → evidence → regression.**

[Adapted AppSec / agent workflow](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/AREAS.en.md#appsec-ai-agent-security)

- **[FastMCP / MCP SDK](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/main/GUIDE.md)** — reproduced a known client error-handling bug and checked a proposed upstream fix. No authorization bypass demonstrated.
- **[Browser Use](https://github.com/Keedz1Off/browser-use-agent-security-case-study/blob/main/GUIDE.md)** — the tool reported a navigation block while the owned receiver recorded a request. Direct tool test; no proven model-driven SSRF chain.
- **[Learn with GenAI](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/main/GUIDE.md)** — investigated retained SQLite connections and workers; checked a local cleanup patch with the same nine regression tests. An application defect, not a LangGraph library finding.

Each case distinguishes saved evidence from current code execution. [Full catalog and limits](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/CASES.en.md).

Earlier Web3 work: **[Voxel Bench SR-01](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/main/GUIDE.md)** — publicly acknowledged recipe-authorship finding, fixed upstream; current deployment was not revalidated here. [Web3 collection](https://github.com/Keedz1Off/web3-security-portfolio).

[Credits and influences](https://github.com/Keedz1Off/MatrixBound/blob/main/CREDITS.en.md), including Sera5imSec · [Объяснение направлений по-русски](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/AREAS.md)

## Contact

Based in **Lleida, Spain**. Available for paid remote project work, up to **20 hours/week**.

[Email](mailto:keedzyone@gmail.com) · [Telegram](https://t.me/ETHkeedz1) · [GitHub](https://github.com/Keedz1Off)
