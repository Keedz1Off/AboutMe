# Learn with GenAI

Stefan Somin's case study of resource cleanup in an AI application.

**Rule.** The application should release its SQLite connections and workers when a request finishes or fails.

The analysis identified resources retained after failures. The same nine regression tests were used to check a local cleanup change. The result applies to the application and the resources observed in the test environment.

[MatrixBound Demo](../MatrixBound-demo/README.md)
