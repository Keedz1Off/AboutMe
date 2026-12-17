# FastMCP / MCP Python SDK

Stefan Somin's regression case study of a known error-handling issue.

**Rule.** When the server rejects a tool call, the client should receive an error and the tool should stay uncalled.

```mermaid
flowchart LR
    Request["Server rejects the tool call"]
    Request --> Original["Original SDK"] --> Waiting["Client still waiting at the cutoff"]
    Request --> Proposed["Proposed upstream fix"] --> Error["Client receives the expected error"]
```

The original SDK still had a waiting client at the two-second observation cutoff. With the proposed upstream fix, the same check observed the expected error within that window. The conclusion covers that error-handling scenario. Stefan ran the comparison and checked the observations. The SDK maintainers proposed the change.

[MatrixBound Demo](../MatrixBound-demo/README.md)
