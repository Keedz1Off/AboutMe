![Stefan Somin — AppSec and AI-agent security](assets/profile-header.svg)

`Python` · `pytest` · `GitHub Actions`

I investigate permissions, tool calls, shared state and resource lifecycles through controlled experiments. AI helps with source review and test planning; I check its suggestions against code and observations.

**[MatrixBound Demo](demos/MatrixBound-demo/README.md)** shows how I test security rules with small, repeatable experiments.

## 1. Programming Practice

My practice writing Python security tests: fixtures, assertions, error paths and regression checks. The repository provides the starting structure for exercises I will write myself.

**Rule → test → assertion → regression.**

[Practice repository](https://github.com/Keedz1Off/programming-practice) · [Testing practice](demos/MatrixBound-demo/README.md#programming-practice)

## 2. Cloud Security / DevSecOps

Applying MatrixBound to infrastructure configuration and delivery: permissions, network boundaries, secrets and deployment checks. **Planned work; the infrastructure lab is a README placeholder.**

**Configuration / plan → security rule → isolated scenario → observed access or network effect → CI gate.**

## 3. AppSec / AI-agent Security

Applying MatrixBound to API authorization, tool permissions, shared state and resource lifecycles.

**Application boundary → invariant → normal/negative scenarios → response & side effects → evidence → regression.**

[Public case studies](demos/MatrixBound-demo/README.md#case-studies)

- **[FastMCP / MCP SDK](demos/fastmcp-case-demo/README.md)** — reproduced a known client error-handling bug and checked a proposed upstream fix. No authorization bypass demonstrated.
- **[Browser Use](demos/browser-use-case-demo/README.md)** — the tool reported a navigation block while the owned receiver recorded a request. Direct tool test; no proven model-driven SSRF chain.
- **[Learn with GenAI](demos/genai-lifecycle-demo/README.md)** — investigated retained SQLite connections and workers; checked a local cleanup patch with the same nine regression tests. An application defect, not a LangGraph library finding.

The public summaries describe the observed results and the scope of each check.

Earlier Web3 work: **[Voxel Bench SR-01](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/main/GUIDE.md)** — publicly acknowledged recipe-authorship finding, fixed upstream; current deployment was not revalidated here. [Web3 collection](https://github.com/Keedz1Off/web3-security-portfolio).

[Credits and influences](demos/MatrixBound-demo/README.md#credits), including Sera5imSec

## Contact

Based in **Lleida, Spain**. Available for paid remote project work, up to **20 hours/week**.

[Email](mailto:keedzyone@gmail.com) · [Telegram](https://t.me/ETHkeedz1) · [GitHub](https://github.com/Keedz1Off)
