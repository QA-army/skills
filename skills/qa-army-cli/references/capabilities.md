# QA.army CLI capability map

This reference is for the [CLI 0.2.12 release](https://github.com/QA-army/cli/releases/tag/v0.2.12).
Check `qa-army capabilities --json` and `qa-army docs <topic> --json` on
the installed binary.

## Available

| Area | Commands |
| --- | --- |
| Identity | `auth agent-register --email`, `auth status`, `auth logout`, `status`, `logout`, `signout` |
| First setup | `setup`, `create test` |
| Workspaces | `list`, `create`, `get`, `update` |
| Projects | `list`, `create`, `star`, `unstar` |
| Membership | `members list`, `invitations create` |
| Test Groups | `list`, `get`, `create`, `update`, `run` (explicit selection, 0.2.10+) |
| Tests | `list`, `get`, `create`, `update`, `archive`, `delete`, `run` |
| Runs | `list`, `create`, `get`, `start`, `watch`, `wait`, `cancel`, `evidence` (0.2.10+) |
| Evidence bytes | `evidence download --evidence` with `--output` to a new file |
| Native build registration | `builds list`, `builds reserve`, `builds complete` |
| Deployment watch | `prs watch`, `prs watch-update` (0.2.11+, existing connected GitHub watch, Workspace Owner) |
| Account | `api-keys list`, `api-keys create`, `api-keys revoke` |

`tests run` queues one durable saved Test in QA.army cloud. `--wait` returns the
terminal outcome. Use `--test` for the Test ID. With `--wait`, the optional
`--timeout` (1,000–3,600,000 ms) and `--interval` (100–30,000 ms) control
polling. The same bounds apply to `runs wait --run`. Use `runs watch --run`
with optional `--after` for lifecycle events. Use `runs list --test` with
optional `--trigger manual` or `--trigger deploy`, `--limit` (1–50, default 20)
and `--before` from the previous page. Local-browser, environment and
uploaded-app flags are capability requests.

`tests archive --test` requires the current `--version`. The CLI also accepts
`tests delete --test` and fetches the version before sending the same archive
request. This requires server permission to archive.

## [request capability]

| Area | Recognized missing commands |
| --- | --- |
| Agent bootstrap | `agent init` |
| Local browser | `run`, `tests run --local` |
| Project lifecycle | `projects get`, `projects update`, `projects delete` |
| Environments | `projects environments`, `environments-create`, `environments-delete` |
| Project credentials/files | `projects credentials`, `credentials-create`, `files` |
| Test Groups | `groups delete`, `groups add-test`, `groups remove-test` |
| Test toggles | `tests enable`, `tests disable` |
| Group/mobile variants | `tests run --group`, platform/app/environment flags |
| Mobile artifacts | `upload-app` |
| Automation | `ci`, `pr run-dynamic` |

Do not emulate these operations with unrelated endpoints. Return the stable
capability receipt so product work can add the correct server-owned contract.

## Product memory (release validation pending)

Use `qa-army memories list --project prj_...` to read scoped knowledge. Every
Memory command takes `--project`. Use `--input` JSON with `create`, `update`,
`settings` and `import`. The `update`, `approve`, `reject`, and `archive`
commands require `--memory mem_... --version N`. The `delete` alias also sends
an archive decision. `settings` accepts `{ "auto_learn": true }`. Use `graph`
or `summary` to inspect existing records, and `history` to propose Memory from
recent Runs. `clear` archives Project Memory and disables automatic updates.

Use an authenticated user session or profile API key. Setup-only WorkOS agent credentials do not authorize memory management. Treat observations as historical evidence, requirements as intended behavior, and document imports as proposals requiring review. Never store credentials. Memory usage does not establish correctness or prove improvement.

## Existing deployment watch

A claimed agent acting for a Workspace Owner can read an existing connected
GitHub watch with `prs watch --integration <integrationId>` and update it with
`prs watch-update --integration <integrationId> --input <JSON>`. Send the full
`{repository_id, test_group_ids, enabled}` body, preserving the existing numeric
repository ID string and all Groups not intentionally removed. Groups must belong
to that Project. Read back the result; do not automatically retry an uncertain
write or treat saved configuration as a Run result. MCP 0.1.4 exposes `prs.watch`
and `prs.watch_update`. Integration creation, consent, and dynamic PR settings
remain separate operations.

## Dynamic PR Tests and approval links

For a qualifying Project, a governed claimed WorkOS agent can read reports with
`qa-army prs list --project prj_...` and `prs get --verification prv_...`, and
request an explicit new attempt with
`prs rerun --verification prv_... --request-key rerun-pr-001`.
MCP equivalents are `prs.list`, `prs.get`, and `prs.rerun`. The server checks
the claiming user's current Workspace access, preview and revision
qualification, idempotency and Run limits.

Use a supported user session or profile credential for dynamic settings,
configuration, usage, cancellation, and promotion. Read settings with
`prs settings --integration int_...` and usage with `prs usage --workspace wsp_...`.
The Workspace Owner configures an existing GitHub and Vercel integration with
`prs configure --integration int_... --request-key configure-pr-001 --input <JSON>`.
The body has `enabled`, `max_tests` (1–3), `test_account_ids` (up to three
unique assigned sandbox accounts), and `sandbox_confirmed`.

Both `prs cancel` and `prs rerun` require `--verification` and a stable
`--request-key`. Promotion also takes `--test` and `--group` and creates an
editable copy of an immutable generated Test. A rerun can consume up to three
new Runs. Explain the cost and reconcile uncertain results before any retry.

`prs approval-links --project prj_...` and `prs.approval_links` require a
supported user access token. The response covers up to 10 QA-observed PRs.
Return the server's links, QA state, freshness, reasons and truncation.
Reviewers own approval and merge decisions.

## Daily clarification (release validation pending)

`qa-army memories questions --project prj_...` / `memories.questions` reads the stable UTC-day Project questions. Ask the customer before selecting intended behavior; never submit a default choice. `qa-army memories answer --project prj_... --input JSON` / `memories.answer` accepts `day`, `question_id`, prior answer `revision` (0 initially), `choice` (0–2), `skipped`, and optional `elaboration`. Skip uses null choice. Respect conflicts and refresh before correction.

All non-skipped answers become owner-review proposals, including owner answers. Treat them as declared intent, not observed Run facts. Publication and canonical retrieval remain server-owned. Inspect earlier conflicting answers before approval. Historical Test expectations and Run snapshots are unchanged. An exhausted set is not permission to invent questions, answers, evidence or confidence.

To revisit a saved set, select its date in Memory, use CLI `memories questions --project prj_... --day YYYY-MM-DD`, or pass `day` to MCP `memories.questions`. The historical API is `GET /v1/projects/{projectId}/memory/clarifications/{day}`. Only existing sets are returned; prior answers remain correctable with revision checks.
