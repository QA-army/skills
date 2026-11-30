# QA.army Skills

Installable **Agent Skills (`SKILL.md`)** and shared setup contracts for [QA.army](https://www.qa.army/) (built by [Perirun](https://perirun.com)). MIT licensed.

Compatible with `gh skill install`, `npx skills add`, Claude Code (`.claude/skills/`), OpenAI Codex (`.codex/skills/`), Cursor, GitHub Copilot (`.github/skills/`), and Windsurf.

## Install

```sh
# GitHub CLI
gh skill install QA-army/skills

# Or Vercel / Agent Skills CLI
npx skills add QA-army/skills
```

Using a prompt-only agent? Point it directly at [qa.army/skill.md](https://qa.army/skill.md) or paste [contracts/setup-pr-qa.md](contracts/setup-pr-qa.md).

## Included skills and contracts

| Artifact | Path | Purpose | Status |
| --- | --- | --- | --- |
| **QA.army CLI skill** | [`skills/qa-army-cli/SKILL.md`](skills/qa-army-cli/SKILL.md) | Agent authentication (`qa-army auth agent-register`), capability discovery, Project/Group/Test lifecycle, and terminal Run receipts | **Available** |
| **Test-writing skill** | [`skills/qa-army-test-writing/SKILL.md`](skills/qa-army-test-writing/SKILL.md) | Selecting one high-value user journey, separating `act` from observable `assert` steps, keeping secrets in Test Accounts, and saving via OpenAPI | **Available** |
| **Agentic PR QA setup contract** | [`contracts/setup-pr-qa.md`](contracts/setup-pr-qa.md) | One-approval setup prompt for QA.army Cloud (`$0` Free plan: **10 saved Tests + 100 one-time Runs**, no credit card) | **Available** |
| **Self-hosted Rung 0 skill** | `skills/qa-army-self-host/SKILL.md` | Booting self-hosted MIT [`QA-army/qa.army`](https://github.com/QA-army/qa.army) + [`open-device-router`](https://github.com/QA-army/open-device-router) (`odr`) locally at `$0` | **Planned (with `qa.army` `v0.1`)** |
| **PR regression & Fix-PR triage skill** | `skills/qa-army-pr-triage/SKILL.md` | Inspecting PR failure receipts and reviewing server-verified draft fix PRs before human merge | **Planned (rollout)** |

## How `skills` fits in the QA.army & Perirun surface

`QA-army/skills` stays a standalone, zero-build repository so coding agents can mount `skills/*/SKILL.md` cleanly without cloning worker or browser code:

- **Control plane adapters:** Pair these skills with [`QA-army/cli`](https://github.com/QA-army/cli) (`qa-army` / `qa`) or [`QA-army/mcp`](https://github.com/QA-army/mcp) (`stdio` MCP server).
- **Rung 0 — Open Source (`$0` MIT):** [`QA-army/qa.army`](https://github.com/QA-army/qa.army) (local UI, `Temporal`, memory, `e2e`/`Midscene` runners) + [`QA-army/open-device-router`](https://github.com/QA-army/open-device-router) (`odr` `$0` browser, iOS Simulator, and Android sessions).
- **Rung 1–3 — QA.army Cloud ([www.qa.army](https://www.qa.army/pricing)):** Free, Hobby, Startup, and Boost.
- **Rung 4 — Perirun Sovereign Edge ([perirun.com](https://perirun.com)):** Air-gapped perimeter verification inside your own VPC or on-prem hardware (`Talk to us`).

Planned Cloud pricing: Free ($0, 10 saved Tests, 100 lifetime Cloud Runs), Hobby ($39/month or $390/year, 150 Runs/month), Startup ($159/month or $1,590/year, 500 Runs/month), and Boost ($699/month or $6,990/year, 2,100 Runs/month). Every plan includes unlimited team members, Workspaces and Projects. For a dedicated VPC or a custom enterprise plan, talk to us at hello@qa.army. Paid plans are request-only until the product enforces these terms. Read your Workspace’s current allowance and the [Plans and Usage guide](https://docs.qa.army/account/plans-and-usage) before asking a user to start Runs. The approved wallet charges 1 Run for Web up to five minutes, 2 for Mobile and 5 for an opt-in Verified Fix Draft PR.

## Contributing

Read [SOUL.md](SOUL.md) and [AGENTS.md](AGENTS.md). Validate every documented command, flag, and endpoint against [`QA-army/cli`](https://github.com/QA-army/cli), [`QA-army/mcp`](https://github.com/QA-army/mcp), and `https://api.qa.army/v1/openapi.json`, and run consuming parity checks whenever shared contracts change. This repository has no npm build; never place credentials or private runtime instructions here.

Codex: open this repo folder as the project and select Worktree from `main`. `.codex/environments/environment.toml` provides setup, cleanup, and actions.
