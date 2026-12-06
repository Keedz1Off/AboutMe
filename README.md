![Stefan Somin — AppSec and AI-agent security](assets/profile-header.svg)

`Python` · `pytest` · `GitHub Actions`

I investigate permissions, tool calls, shared state and resource lifecycles through controlled experiments. AI helps with source review and test planning; I check its suggestions against code and observations.

## MatrixBound

**One testing workflow for AppSec and AI-agent security.**

- Map a trust boundary and define the rule that must hold.
- Design normal and negative scenarios; run a scoped experiment.
- Check the actual effects, save the evidence and add appropriate regression checks.

[Main guide](https://github.com/Keedz1Off/MatrixBound) · [Method](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/METHOD.en.md) · [По-русски](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/START-RU.md)

## Selected cases

- **[FastMCP / MCP SDK](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/main/GUIDE.md)** — reproduced a known client error-handling bug and checked a proposed upstream fix. No authorization bypass demonstrated.
- **[Browser Use](https://github.com/Keedz1Off/browser-use-agent-security-case-study/blob/main/GUIDE.md)** — the tool reported a navigation block while the owned receiver recorded a request. Direct tool test; no proven model-driven SSRF chain.
- **[Learn with GenAI](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/main/GUIDE.md)** — investigated retained SQLite connections and workers; checked a local cleanup patch with the same nine regression tests. An application defect, not a LangGraph library finding.
- **[Voxel Bench SR-01](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/main/GUIDE.md)** — publicly acknowledged recipe-authorship finding, fixed upstream. Current deployment was not revalidated here.

Each case distinguishes saved evidence from current code execution. [Full catalog](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/CASES.en.md) · [Credits and influences](https://github.com/Keedz1Off/MatrixBound/blob/main/CREDITS.en.md), including Sera5imSec.

## Learning and practice

- **[Infrastructure / DevSecOps](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/INFRASTRUCTURE.en.md)** — work in progress.
- **[Programming Practice](https://github.com/Keedz1Off/programming-practice)** — scaffold for my own implementation exercises.
- **[Web3 background](https://github.com/Keedz1Off/web3-security-portfolio)** — earlier case collection.

## Contact

Based in **Lleida, Spain**. Available for paid remote project work, up to **20 hours/week**.

[Email](mailto:keedzyone@gmail.com) · [Telegram](https://t.me/ETHkeedz1) · [GitHub](https://github.com/Keedz1Off)
