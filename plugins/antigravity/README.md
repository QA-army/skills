# QA.army for Google Antigravity

Official [QA.army](https://www.qa.army) plugin for Google Antigravity — **the verification cloud for small software teams and the agentic AI QA platform**.

Connects Antigravity to the hosted OAuth 2.1 QA.army MCP server (`https://mcp.qa.army/mcp`) alongside QA.army skills and the QA.army verification agent so you can author plain-language Web, iOS, and Android E2E tests, trigger Cloud Runs, inspect replayable SHA-256 evidence, and review GitHub PR verification verdicts without leaving your workspace.

## What's included

- **Hosted OAuth 2.1 MCP Server (`qa-army`)**: `https://mcp.qa.army/mcp` (21 tools including one-shot `test_url`, Test CRUD, Cloud Runs, Run evidence, GitHub PR verifications, Screen Graph, and QA signals).
- **Skills**: `qa-army-cli` and `qa-army-test-writing`.
- **Agent**: `qa-army-bot` for end-to-end verification and replay-backed verdicts.

## Install

```sh
agy plugin install https://github.com/QA-army/skills/tree/main/plugins/antigravity
```

## Pricing & Privacy

- Start free with **$0 Cloud Free** (`10` saved Tests + `100` Cloud Runs/month renewing monthly, no credit card required) or self-host via [`QA-army/qa.army`](https://github.com/QA-army/qa.army).
- [Documentation](https://docs.qa.army) · [Privacy Policy](https://www.qa.army/privacy) · [Terms of Service](https://www.qa.army/terms)
