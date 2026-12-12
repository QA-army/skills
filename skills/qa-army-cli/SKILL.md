---
name: qa-army-cli
description: Use the QA.army CLI to create or reuse Projects and durable plain-language Tests, run them in QA.army cloud, and report typed terminal outcomes. Trigger for app QA setup, regression coverage, or remote Web and Mobile Test runs.
license: MIT
metadata:
  author: QA.army
  tags: qa-army, qa, cli, agent-testing, regression
---

# QA.army CLI

Use `qa-army` (or the short `qa` binary) as the control plane for durable
QA.army Projects, Tests, and cloud Runs.

## Start

1. Run `qa-army status --json`.
2. If no credential is available, follow `https://qa.army/auth.md` and run
   `qa-army auth agent-register --email <login-email>`. Give the user only the
   claim link; read the one-time code from hidden stdin. When the user is not at
   this machine, add `--print-link`, send them the printed `verification_uri`,
   then run `qa-army auth agent-claim` and pipe in the code they relay.
   If the claim link expires before the user approves it, get a fresh link for the same registration (`qa-army auth agent-claim --new-link true`); do not register again.
3. Run `qa-army capabilities --json` before assuming an operation exists.
4. Prefer `qa-army setup` for first-time Project/Test creation and
   `qa-army tests run --test tst_... --wait` for durable regression coverage.

If setup reports that multiple Projects match the application URL, list the
accessible Workspaces, resolve the Workspace the user named or the repository
clearly identifies, and retry with `--workspace <workspaceId>`. Ask the user
when the intended Workspace remains ambiguous. Never choose a different
Workspace merely because it contains the same application URL.

Do not automatically retry an ambiguous or mutating action.

The CLI defaults to `https://api.qa.army`; do not synthesize Test Run URLs.
Return the server-owned URL from the immediate `RUN_STARTED` receipt. Continue
waiting and report the terminal receipt when it arrives.

## Credential boundary

- Never put an API key, WorkOS user code, claim token, assertion, refresh token,
  or access token in a command argument, file, log, or response.
- Use the native credential store. An injected `QA_ARMY_ACCESS_TOKEN` or
  `QA_ARMY_API_KEY` is acceptable only through the caller's secret mechanism.
- The same claimed WorkOS agent identity supports Test Group management, full
  versioned Test updates and Run cancellation. No second credential is needed.
  Test deletion and credential/admin operations remain outside that capability.
- A claimed agent identity may be sent only to `https://api.qa.army`.
- On `401`, let the CLI re-exchange once. On `403`, follow the returned
  machine-actionable remediation; do not broaden scope or substitute a user
  credential silently.

## Durable coverage

Write Tests as 3–10 plain-language steps with one intent per step. Separate
actions from assertions and describe visible user outcomes, not selectors or
implementation details. Use `screenshot` only for a meaningful checkpoint.

Write `test.json` with the complete `SaveTestRequest` from
https://qa.army/skill.md. Include all Test settings, ordered step types,
instructions, and enabled flags. Setup requires `--input "$(cat test.json)"`;
never call internal generation endpoints.

Typical flow:

```bash
qa-army workspaces list --json
qa-army projects list --workspace <workspaceId> --json
qa-army tests create --project <projectId> --input "$(cat test.json)" --json
qa-army tests run --test tst_... --wait --json
```

Report the Project ID, Test ID, Run ID, terminal status, outcome summary, and
live Test Run URL when present.

## Missing operations

Recognized competitor-parity commands that lack a production QA.army API return
`REQUEST_CAPABILITY` and exit code `2`. This is not a test failure and not a
successful operation. Provide the receipt's `request_url` to the user or run:

```bash
qa-army request capability "<command or feature>"
```

Read [references/capabilities.md](references/capabilities.md) when selecting a
command or mapping an unavailable operation. Read
[references/reporting-template.md](references/reporting-template.md) when
preparing the final QA result.

## Organize and inspect E2E evidence

Use `groups list/create/get/update` for native Test Groups. Use `tests handoff-preview --test <testId> [--source-test <sourceTestId>]` and `tests handoff-mappings --test <testId>` to preview and inspect 1-hop verified step reuse (zero Runs charged), and `runs get --run <runId>` to read any recorded `handoff` receipt. Move a Test or change
its enabled state with the current version and full `tests update` definition,
preserving steps, settings and journey metadata. Each Test belongs to one Group.

CLI 0.2.10+ provides `runs evidence --run <runId>` for finalized artifact metadata
and `evidence download --evidence <evidenceId> --output <new-file>` for
integrity-verified bytes. Signed access URLs must never enter logs or reports.
MCP provides `runs.evidence`; use CLI for artifact downloads.

`groups run` takes explicit Project/Group IDs, a stable `--request-key` and
`--input` JSON containing `selection` (1–20 `{test_id, version}` entries). Each
enabled selected Test creates a normal Run; explain that consumption. Missing
immutable version proof blocks start. Inspect partial receipts and reconcile
known Run IDs before retrying with the same selection/key; do not silently
resnapshot or retry uncertain mutations. A dispatch receipt is never a pass.

## Intent System of Record & Policy Amendments

```bash
qa-army memories list --project prj_... --layer business --json
qa-army memories code-map --project prj_... --json
qa-army memories sla --project prj_... --json
qa-army memories sla-update --project prj_... --input '{"target_screen_coverage_pct":80,"target_transition_coverage_pct":80,"freshness_window_hours":168,"block_pr_on_sla_breach":false}'
qa-army memories refresh-summary --project prj_... --json
qa-army memories ingest-signal --project prj_... --request-key sig-001 --input '{"source_provider":"POSTHOG","external_id":"drop-1","title":"Checkout drop","content":"Users abandon step 2","detected_drift":true}'
qa-army prs amend-intent --verification prv_... --request-key amend-001 --input '{"head_sha":"<40-hex-sha>","decision":"AMEND_INTENT","rationale":"Approved checkout intent change."}'
```

## Cloud plan limits

| Plan | Price | Included Cloud Runs | Saved Tests |
| --- | --- | --- | --- |
| Free | $0 (no card) | 100/month (30-day retention) | 10 |
| Hobby | $39/month ($390/year) | 150/month | Unlimited |
| Startup | $149/month ($1,490/year) | 750/month | Unlimited |
| Boost | $499/month ($4,990/year) | 3,000/month | Unlimited |

Authoring and editing saved Tests do not consume Runs. Never exhaust the remaining Free or monthly allowance automatically without an explicit Run request.
