# MatrixBound Demo

Stefan Somin's portfolio for testing security rules in APIs and AI-agent workflows. The case studies summarize the checks and their recorded outcomes.

```mermaid
flowchart LR
    Rule["Security rule"] --> Cases["Allowed and denied cases"]
    Cases --> Evidence["Observed response and effect"]
    Evidence --> Result["Test result"]
```

For example, the FastMCP case asks whether a rejected tool call gives the client an error. The comparison records what the client observed on the original SDK and with a proposed upstream fix.

## Case studies

- [FastMCP / MCP Python SDK](../fastmcp-case-demo/README.md) — error handling after a rejected tool call.
- [Browser Use](../browser-use-case-demo/README.md) — a reported navigation decision compared with independent network evidence.
- [LangGraph integration](../langgraph-integration-demo/README.md) — access and state consistency in a synthetic integration host.
- [Learn with GenAI](../genai-lifecycle-demo/README.md) — cleanup of connections and workers after errors.
- [FastAPI mutation benchmark](../fastapi-mutation-demo/README.md) — how a regression suite responded to deliberate faults.

## Programming practice

[Python testing practice](https://github.com/Keedz1Off/programming-practice) focuses on writing tests from a rule and checking observable outcomes.

Cloud Security / DevSecOps remains a planned application area.

## Credits

Boundary-matrix presentation was influenced by [Sera5imSec's EKS reference](https://github.com/Sera5imSec/eks-boundary-matrix-ci). Each case identifies the scope and provenance of its results.
