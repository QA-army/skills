# QA.army Skills

Installable **Agent Skills (`SKILL.md`)** and shared setup contracts for [QA.army](https://www.qa.army/) (built by [Perirun](https://perirun.com)). MIT licensed.

Compatible with `gh skill install`, `npx skills add`, Claude Code (`.claude/skills/`), OpenAI Codex (`.codex/skills/`), Cursor, GitHub Copilot (`.github/skills/`), and Windsurf.

## Install

```sh
# Claude Code / Claude Marketplace
/plugin install qa-army --marketplace QA-army/skills

# Google Antigravity
agy plugin install https://github.com/QA-army/skills/tree/main/plugins/antigravity

# GitHub CLI
gh skill install QA-army/skills

# Vercel / Agent Skills CLI
npx skills add QA-army/skills

# Codex (hosted OAuth MCP)
codex mcp add qa-army --url https://mcp.qa.army/mcp
```

For remote OAuth MCP clients (**Claude**, **Claude Duet**, **ChatGPT**, **Muse**, **Perplexity**, **Grok**), connect `https://mcp.qa.army/mcp`. Using a prompt-only agent? Point it directly at [qa.army/skill.md](https://qa.army/skill.md) or paste [contracts/setup-pr-qa.md](contracts/setup-pr-qa.md).

## Included skills and contracts

| Artifact | Path | Purpose | Status |
| --- | --- | --- | --- |
| **QA.army CLI skill** | [`skills/qa-army-cli/SKILL.md`](skills/qa-army-cli/SKILL.md) | Agent authentication (`qa-army auth agent-register`), capability discovery, Project/Group/Test lifecycle, and terminal Run receipts | **Available** |
| **Test-writing skill** | [`skills/qa-army-test-writing/SKILL.md`](skills/qa-army-test-writing/SKILL.md) | Selecting one high-value user journey, separating `act` from observable `assert` steps, keeping secrets in Test Accounts, and saving via OpenAPI | **Available** |
| **Agentic PR QA setup contract** | [`contracts/setup-pr-qa.md`](contracts/setup-pr-qa.md) | One-approval setup prompt for QA.army Cloud (`$0` Free plan: **10 saved Tests + 100 Cloud Runs / month** (30-day retention), no credit card) | **Available** |
| **Claude / Duet plugin** | [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) | Official Claude Code, Claude Marketplace, and Claude Duet plugin bundling hosted OAuth MCP ([`.mcp.json`](.mcp.json)), skills, command, and agent | **Available** |
| **Antigravity plugin** | [`plugins/antigravity/plugin.json`](plugins/antigravity/plugin.json) | Official Google Antigravity plugin bundling hosted OAuth MCP (`mcp_config.json`), logo, skills, and verification agent | **Available** |
| **Codex plugin** | [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) | OpenAI Codex plugin manifest and marketplace catalog ([`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json)) bundling hosted OAuth MCP and skills | **Available** |
| **Grok Build / Grok Bot plugin** | [`.grok-plugin/plugin.json`](.grok-plugin/plugin.json) | Packages the hosted OAuth MCP server ([`.mcp.json`](.mcp.json) → `https://mcp.qa.army/mcp`), [`commands/setup-qa-army.md`](commands/setup-qa-army.md), [`agents/qa-army-bot.md`](agents/qa-army-bot.md), and the skills below | **Available** |
| **Self-hosted Rung 0 skill** | `skills/qa-army-self-host/SKILL.md` | Booting self-hosted `AGPL-3.0-only` [`QA-army/qa.army`](https://github.com/QA-army/qa.army) (`MIT` subpackages per `NOTICE`) + [`open-device-router`](https://github.com/QA-army/open-device-router) (`odr`, `MIT`) locally at `$0` | **Planned (with `qa.army` `v0.1`)** |
| **PR regression & Fix-PR triage skill** | `skills/qa-army-pr-triage/SKILL.md` | Inspecting PR failure receipts and reviewing server-verified draft fix PRs before human merge | **Planned (rollout)** |

## Grok Build / Grok Bot plugin

This repository includes a standard Grok plugin manifest so Grok Build and compatible plugin clients can install QA.army's hosted OAuth MCP server (`https://mcp.qa.army/mcp`), setup command, bot agent definition, and skills together:

- `.grok-plugin/plugin.json` — Plugin manifest (`name: "qa-army"`, `license: "MIT"`).
- `.mcp.json` — Streamable HTTP OAuth MCP server config pointing to `https://mcp.qa.army/mcp`.
- `commands/setup-qa-army.md` — One-approval `/setup-qa-army` command to discover the app URL, authenticate, author one plain-language Test, and execute one Cloud Run with evidence.
- `agents/qa-army-bot.md` — Focused QA.army agent persona wired to the 21 shipped MCP tools on `https://mcp.qa.army/mcp`.

```sh
grok plugin install qa-army --trust
```

## How `skills` fits in the QA.army & Perirun surface

`QA-army/skills` stays a standalone, zero-build repository so coding agents can mount `skills/*/SKILL.md` cleanly without cloning worker or browser code:

- **Control plane adapters:** Pair these skills with [`QA-army/cli`](https://github.com/QA-army/cli) (`qa-army` / `qa`) or [`QA-army/mcp`](https://github.com/QA-army/mcp) (hosted OAuth 2.1 Streamable HTTP at `https://mcp.qa.army/mcp` and local `stdio` MCP server).
- **Rung 0 — Open Source (`$0`):** [`QA-army/qa.army`](https://github.com/QA-army/qa.army) (`AGPL-3.0-only` root, `MIT` subpackages per `NOTICE`: local UI, `Temporal`, memory, `e2e`/`Midscene` runners) + [`QA-army/open-device-router`](https://github.com/QA-army/open-device-router) (`MIT`, `odr` `$0` browser, iOS Simulator, and Android sessions).
- **Rung 1–3 — QA.army Cloud ([www.qa.army](https://www.qa.army/pricing)):** `$0` Free (`10` saved Tests + `100` Cloud Runs/mo renewing monthly, `2` managed concurrent, `30-day` retention), Hobby (`$39/mo`, `150` Runs/mo, `2` managed concurrent, `90-day` retention), Startup (`$249/mo` / `$2,490/yr` list; `$149/mo` launch offer locked for 12 mo for the first 20 teams on monthly billing; `750` Runs/mo, `5` managed concurrent, `180-day` retention), and Boost (`$499/mo`, `3,000` Runs/mo, `15` managed concurrent, `365-day` retention). BYOK concurrency is uncapped across all plans.
- **Rung 4 — Perirun Sovereign Edge ([perirun.com](https://perirun.com)):** Air-gapped perimeter verification inside your own VPC or on-prem hardware (`Talk to us`).
- **Community, Privacy & Support:** [QA.army Discord](https://discord.gg/8RVerm2eF) · [Documentation](https://docs.qa.army) · [Privacy Policy](https://www.qa.army/privacy) · [Terms of Service](https://www.qa.army/terms).

## Contributing

Read [SOUL.md](SOUL.md) and [AGENTS.md](AGENTS.md). Validate every documented command, flag, and endpoint against [`QA-army/cli`](https://github.com/QA-army/cli), [`QA-army/mcp`](https://github.com/QA-army/mcp), and `https://api.qa.army/v1/openapi.json`, and run consuming parity checks whenever shared contracts change. This repository has no npm build; never place credentials or private runtime instructions here.

Codex: open this repo folder as the project and select Worktree from `main`. `.codex/environments/environment.toml` provides setup, cleanup, and actions.
