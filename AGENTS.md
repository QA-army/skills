# AGENTS.md — `QA-army/skills`

## End-to-end engineering ownership

- Own the change from acceptance criteria and QA.army E2E coverage through implementation, review, merge, release, and live verification. Coordinate with the designated reviewers and release owner, and follow through until the outcome is verified. Fix and rerun failed checks within scope. Report any blocker and keep the work open.
- Merge on green required CI for the exact PR head, an approved commit identity (`engineering@qa.army` or `coding@qa.army`) and review. The QA.army App check is required only in `platform`, `qa.army` and `landing-marketing`. Founder approval is required before anything publishes publicly.
- Call engineering work finished only after the PR is merged, the intended changes are live in production or the intended release channel, and the affected journey is verified against the live revision. Record the merged PR, the deployment or publication, and the verification evidence.

Operating contract for coding agents and maintainers working in `QA-army/skills` (built by [Perirun](https://perirun.com) for [QA.army](https://www.qa.army/)). Read [SOUL.md](SOUL.md) first.

## Scope and repository structure

`QA-army/skills` is the standalone, zero-build public repository for installable Agent Skills and shared setup prompts:

1. **Standard `skills/<skill-name>/SKILL.md` layout:** Keep every skill directly discoverable by `gh skill install QA-army/skills`, `npx skills add QA-army/skills`, Claude Code, Codex, Cursor, and GitHub Copilot, with valid YAML frontmatter (`name`, `description`, `license`).
2. **Shared setup contract (`contracts/setup-pr-qa.md`):** Canonical handoff prompt shared across product onboarding and marketing surfaces, including exact Free-plan terms (`10` saved Tests and `100` Cloud Runs per month, `2` managed concurrent, uncapped BYOK concurrency, `30-day` retention, `$0`, no credit card, renews monthly).
3. **Cross-rung alignment:** Keep skill instructions accurate for `https://api.qa.army` Cloud today, and add Rung 0 local [`QA-army/qa.army`](https://github.com/QA-army/qa.army) (`AGPL-3.0-only` root, `MIT` subpackages per `NOTICE`) / [`QA-army/open-device-router`](https://github.com/QA-army/open-device-router) (`MIT`) workflows only as their matching CLI/MCP/OpenAPI endpoints ship. Community Discord: https://discord.gg/8RVerm2eF.

## Non-negotiable rules

1. **Document only shipped, verified behavior.** Every CLI command, MCP tool name, REST path, and JSON payload in `skills/**` and `contracts/**` must exist in released [`QA-army/cli`](https://github.com/QA-army/cli), [`QA-army/mcp`](https://github.com/QA-army/mcp), or `https://api.qa.army/v1/openapi.json`. Mark upcoming skills or flags explicitly as `planned` or `DOGFOOD-PENDING` — never instruct an agent to call internal endpoints (such as `test-generations`) or unshipped flags.
2. **Enforce observable assertions and receipt verification.** Every test-authoring skill must separate `act` from observable `assert` outcomes, forbid selector brittle coupling, forbid mocking inaccessible boundaries as end-to-end passes, and require terminal Run receipts with screenshots before reporting success.
3. **Zero secrets in prompts, tests, or git.** Instruct agents to use the native credential store (`qa-army auth agent-register`), governed runtime environment variables, and assigned `account_id` Test Accounts — never raw passwords, OTP secrets, WorkOS codes, or bearer tokens in Test JSON, CLI arguments, or logs.
4. **Public hygiene.** Keep internal workstation paths, customer names, private runbooks, and cloud account details strictly out of this repository.
5. **Parity sync.** When `skills/qa-army-cli/` changes here, synchronize the bundled `skills/qa-army-cli/` copy in `QA-army/cli` and verify `qa.army/skill.md` / `contracts/setup-pr-qa.md` consumers.

## Validation before completion

Inspect `git diff` on a clean branch from `main`, verify YAML frontmatter on every `SKILL.md`, confirm every referenced CLI subcommand against `QA-army/cli/docs/CAPABILITIES.md`, and check all links before opening or merging a pull request.
