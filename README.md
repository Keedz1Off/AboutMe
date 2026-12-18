![Stefan Somin — AppSec and AI-agent security](assets/profile-header.svg)

I build repeatable security checks for AI agents and APIs. I define what should happen, compare it with the application's behavior, and use CI to run the checks after changes.

[Run the FastMCP case study demo](https://github.com/Keedz1Off/fastmcp-case-demo) · [See the passing CI run](https://github.com/Keedz1Off/fastmcp-case-demo/actions/runs/50324066469) · [Browse the MatrixBound case studies](https://github.com/Keedz1Off/MatrixBound-demo)

## 1. Programming Practice

I use Python to check client responses and whether a tool ran. The FastMCP demo tests both outcomes with a real client and server. [Python tests](https://github.com/Keedz1Off/fastmcp-case-demo/blob/main/test_demo.py) · [Practice notes](https://github.com/Keedz1Off/programming-practice)

## 2. Cloud Security / DevSecOps

The FastMCP checks run in GitHub Actions. I plan to adapt the workflow to infrastructure permissions and network rules. [Workflow code](https://github.com/Keedz1Off/fastmcp-case-demo/blob/main/.github/workflows/checks.yml)

## 3. AppSec / AI-agent security

- **FastMCP SDK.** I ran a regression check against the original SDK and an upstream proposal. The proposal delivered the expected error within the two-second observation window. [Case study](https://github.com/Keedz1Off/fastmcp-case-demo#case-study)
- **FastAPI.** Ten tests passed on the baseline. The same suite detected all five faults seeded in the test app. [Mutation benchmark](https://github.com/Keedz1Off/fastapi-mutation-demo)
- **Browser Use, LangGraph, and Learn with GenAI.** I investigated navigation outcomes, state consistency, and resource cleanup in controlled environments. [Case studies](https://github.com/Keedz1Off/MatrixBound-demo#case-studies)

AI assists with review and implementation. The FastMCP demo publishes the checks and the CI result so you can verify the behavior directly.

[Earlier Web3 work](https://github.com/Keedz1Off/web3-security-portfolio) · [Credits and influences](https://github.com/Keedz1Off/MatrixBound-demo#credits)

## Contact

Lleida, Spain · Available for paid remote projects up to 20 hours/week.

[Email](mailto:keedzyone@gmail.com) · [Telegram](https://t.me/ETHkeedz1) · [GitHub profile](https://github.com/Keedz1Off)
