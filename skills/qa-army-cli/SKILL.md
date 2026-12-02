---
name: qa-army-cli
description: Use QA.army CLI 0.2.12 to create or reuse Projects and plain-language Tests, run saved Tests in QA.army Cloud, and inspect Run and pull request evidence. Use for app QA setup, regression coverage, or remote Test runs.
license: MIT
metadata:
  author: QA.army
  tags: qa-army, qa, cli, agent-testing, regression
---

# QA.army CLI

Use `qa-army` or `qa` for Projects, saved Tests, and Cloud Runs. This guide
targets [CLI 0.2.12](https://github.com/QA-army/cli/releases/tag/v0.2.12).

## Start

1. Confirm the installed version with `qa-army --version` and check the
   credential source with `qa-army status --json`.
2. If setup needs a claimed identity, follow [QA.army authentication](https://qa.army/auth.md)
   and run `qa-army auth agent-register --email <login-email>`. This release
   opens the claim page in the system browser and reads the one-time code from
   hidden stdin. Have the user approve the claim and enter the code there.
   The 0.2.12 command accepts only `--email`.
3. Run `qa-army capabilities --json` and `qa-army docs <topic> --json` to
   check which operations and flags the installed binary exposes.
4. Use `qa-army setup --app-url <url> --project-name <name> --input <SaveTestRequest-JSON>`
   for the first Web Test, or `qa-army tests run --test tst_... --wait --json`
   for a saved Test.

If setup reports that multiple Projects match the application URL, list the
accessible Workspaces, resolve the Workspace the user named or the repository
clearly identifies, and retry with `--workspace <workspaceId>`. Ask the user
when the intended Workspace remains ambiguous. Never choose a different
Workspace merely because it contains the same application URL.

The CLI defaults to `https://api.qa.army`. Setup emits a `RUN_STARTED`
receipt before it waits. Return the server-owned `run_url` and keep waiting
for the terminal receipt. For `tests run`, `--wait` returns the final Run.
Without `--wait`, it returns `STARTED` after dispatch. Poll an already-started
Run with `qa-army runs wait --run run_... --json`.

## Choose the target

| Rung | Product | Scope and limits |
| --- | --- | --- |
| 0 | [MIT self-hosted QA.army](https://github.com/QA-army/qa.army) and [OpenDeviceRouter](https://opendevicerouter.com) | $0 with unlimited local Tests and Runs using your own model key and machine or CI. Use the self-hosted UI and runner for journeys and `odr` for device sessions. |
| 1 | QA.army Cloud Free | $0 without a card. Unlimited seats, 10 saved Tests, 100 one-time Cloud Runs, 2 concurrent Runs, 7-day artifact retention, and up to 3 opt-in Verified Fix Draft PRs (15 Runs). The grant is lifetime and pauses at zero. |
| 2 | QA.army Cloud Starter and Pro | Starter is $39/month or $390/year with 100 Runs/month, 4 concurrent Runs and 30-day retention. Pro is $149/month or $1,490/year with 500 Runs/month, 10 concurrent Runs and 90-day retention. Both have unlimited saved Tests and seats. Monthly Runs expire at the end of the period. |
| 3 | QA.army Dedicated Agent | $499/month or $4,990/year with one isolated 24/7 agent, continuous production-signal monitoring, 2,000 Runs/month, 25 concurrent Runs, 5 dedicated SMS/OTP numbers, SSO and 180-day retention. |
| 4 | [Perirun](https://perirun.com) | Standalone sovereign deployment in the customer's perimeter. Annual licensing is scoped to parallel verification lanes and nodes. Use the Talk to us path. |

The Cloud wallet meters a Web Run up to five minutes at 1 Run, a Mobile Run
at 2, and a Verified Fix Draft PR at 5. Fix Draft PRs require human review
and merge. CLI 0.2.12 speaks the Cloud API. Use the corresponding product
workflow for local MIT or Perirun execution.

## Credential boundary

- Never put an API key, WorkOS user code, claim token, assertion, refresh token,
  or access token in a command argument, file, log, or response.
- Use the native credential store. An injected `QA_ARMY_ACCESS_TOKEN` or
  `QA_ARMY_API_KEY` is acceptable only through the caller's secret mechanism.
- `setup` takes a claimed identity or an injected access token. Other
  supported operations prefer an injected API key, then an injected access
  token, then a native profile key, then a native claimed identity.
  Profile-key administration requires an injected user access token.
- The same claimed WorkOS agent identity supports Test Group management, full
  versioned Test updates and Run cancellation. No second credential is needed.
  Test deletion and credential/admin operations remain outside that capability.
- Use native profile and claimed-agent credentials only with `https://api.qa.army`.
- On `401`, let the CLI re-exchange once. On `403`, follow the returned
  machine-actionable remediation; do not broaden scope or substitute a user
  credential silently.

## Durable coverage

Write Tests as 3–10 plain-language steps with one intent per step. Separate
actions from assertions and describe visible user outcomes, not selectors or
implementation details. Use `screenshot` only for a meaningful checkpoint.

Write `test.json` using the [`SaveTestRequest` schema](https://api.qa.army/v1/openapi.json)
and the [QA.army skill](https://qa.army/skill.md). Provide the Test's `name`,
`enabled`, `allow_web_search`, `deep_thinking` and ordered `steps` with
`type`, `instruction` and `enabled`. The save contract accepts `act`,
`assert`, `login`, `signup`, `verify_otp`, `verify_link`, `files`,
`screenshot` and `microphone`. Enabled authentication steps require an
assigned Test Account. Signup and verification steps also require their typed
`onboarding` fields. Use a JSON object with `--input "$(cat test.json)"`.

Typical flow:

```bash
qa-army workspaces list --json
qa-army projects list --workspace <workspaceId> --json
qa-army tests create --project <projectId> --input "$(cat test.json)" --json
qa-army tests run --test tst_... --wait --json
```

Report the Project ID, Test ID, Run ID, terminal status, outcome summary,
and server-owned Run URL. Check the finalized evidence catalog for a
screenshot before reporting a pass.

## Pull request evidence

The QA.army GitHub App posts the `QA.army` check for qualifying PRs. The
check covers the matching preview and configured dynamic and regression suites.
Confirm the check for the current PR revision and verify both suites' Runs,
finalized evidence, and cleanup.

```bash
qa-army prs list --project prj_... --json
qa-army prs get --verification prv_... --json
qa-army prs approval-links --project prj_... --json
qa-army runs list --test tst_... --trigger deploy --json
```

Use a supported user access token for `prs approval-links`. The receipt
covers up to 10 QA-observed PRs. Report its freshness, evidence reasons and
truncation, and leave approval and merging to the reviewer.
See [configuration and permissions](references/capabilities.md) for deployment
watch, dynamic settings, and explicit reruns.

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

Use `groups list/create/get/update` for native Test Groups. Move a Test or change
its enabled state with the current version and full `tests update` definition,
preserving steps, settings and journey metadata. Each Test belongs to one Group.

Use `runs evidence --run <runId>` for finalized artifact metadata
and `evidence download --evidence <evidenceId> --output <new-file>` for
integrity-verified bytes. Signed access URLs must never enter logs or reports.
MCP provides `runs.evidence`; use CLI for artifact downloads.

`groups run --project prj_... --group tgr_... --request-key <key> --input <JSON>`
requires a `selection` with 1–20 unique `{test_id, version}` entries. Each
selected enabled Test creates a normal Run under the Cloud wallet. The CLI
checks the immutable Test version before starting. Inspect partial receipts and
reconcile known Run IDs before retrying with the same selection and key. Verify
terminal evidence for each dispatched Run.
