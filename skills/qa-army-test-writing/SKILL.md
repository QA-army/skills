---
name: qa-army-test-writing
description: "Choose and write one meaningful plain-language QA.army Test for the most important user journey. Use during project setup or when turning a code change or reported failure into coverage."
license: MIT
---

# QA.army test writing

Use [auth.md](https://qa.army/auth.md) for authentication and the
[OpenAPI contract](https://api.qa.army/v1/openapi.json) for API mechanics.
A **Test author** is the QA engineer, developer, or QA.army agent who defines what to check and what counts as passing.
QA.army also calls Tests *journeys* or *flows*. Describe the user's journey in the title and use **Test** when directing someone to the saved instructions.

- Do not automatically retry an ambiguous or mutating action.
- If the claim link expires before the user approves it, get a fresh link for the same registration (`qa-army auth agent-claim --new-link true`); do not register again.

## Choose one useful Test

Inspect the requirements, relevant code or diff, existing coverage, and target
environment. Treat implementation as evidence, not authority for intended behavior.

Choose the smallest journey that proves an important user outcome. Prefer
high-impact behavior affected by the change or missing from existing coverage.
For initial setup, create one Test covering the application's primary value,
not merely a successful login.

Include cross-application boundaries when the outcome depends on them.
Name the test data, the values and records the Test uses, and the state each item needs. An existing saved Test can be test data when the journey opens or edits it.
Use an action-oriented Test title such as **Open Project Integrations**. If a required value, permission, or record is missing, check whether an authorized setup Step can supply it. Ask for the specific missing item when the Test cannot proceed.

## Write observable steps

- Name the **Environment** where the Test runs, such as QA.army Staging or PR #231 Preview. Use the actual PR number. Reserve *sandbox* for a stated isolation boundary, such as a browser session.
- Name the **Test Account** the Test uses to sign in and the access it needs. For example, the Staging Sign-in Account needs access to a Project in the PR Testing Workspace. Quote the labels that actually appear on screen. Keep credentials out of instructions and Evidence.
- Identify each **Test input** (for example, the website URL the user enters) and **starting condition** (the signed-in user can open a Project in the intended Workspace). A new user signs up. An existing user signs in. Either may see onboarding if setup is incomplete.
- Name who performs any **setup step** and how. For **Open Project Integrations**, reuse a Project the Test Account can open. If the Workspace is empty and creation is authorized, the Test creates the Project during onboarding and verifies its name. For **Create your first Project**, creation is the behavior to check.
- Distinguish the QA.army Project that owns the saved Test from a Project created inside the application during a Run. Use purpose-specific names such as **Integrations Test Project** for a reusable record and **Temporary Project for PR #231** for one this Run creates and will remove.
- Identify a **handoff** by the named output a later Step uses. For example, verify the name of the created Project, then open that same Project. The **assertion** checks both the Project name and the Integrations heading.
- Use ordered plain-language steps with one action or assertion per step.
  Describe visible controls rather than selectors.
- Specify expected values or states. "Verify it works" is not an assertion.
- Follow actions to their real outcome. A click, toast, or redirect proves
  only itself. Check persistence after refresh or a new session when relevant.
- Bound asynchronous waits. Never automatically repeat an action that may
  already have succeeded.
- Use isolated test data; clean up only what this Test created.
- Report inaccessible boundaries as coverage gaps. Do not substitute mocks
  and claim end-to-end success.

## Save directly through the Test API

The coding agent authors the Test. Send the complete `SaveTestRequest` to
`POST https://api.qa.army/v1/projects/{projectId}/tests` with the bearer token
and a stable `Idempotency-Key`. Reuse an existing matching Test when available.
AI Test generation is internal to the UI; do not call `test-generations` or
send a prompt for the server to expand.

The request uses the same types and ordered steps as the Test editor:

| UI option | API `type` | Authoring rule |
| --- | --- | --- |
| Act | `act` | One bounded user action, followed by internal outcome verification |
| Assert | `assert` | One observable expected outcome |
| Login | `login` | Reference an existing same-Project `account_id`; never embed credentials |
| Signup | `signup` | Use a canonical assigned `account_id` and `onboarding` with `url`, `email_label`, `password_label`, and `submit_label`; never embed credentials |
| Verify OTP | `verify_otp` | Use the canonical assigned `account_id` and `onboarding` with `url`, `code_label`, `submit_label`, `sender`, `subject`, `mail_profile`, and `success_text`; never embed credentials |
| Verify link | `verify_link` | Use the canonical assigned `account_id` and `onboarding` with `origin`, `path`, `sender`, `subject`, `mail_profile`, and `success_text`; never embed credentials |
| Files | `files` | State the file interaction and available test data |
| Screenshot | `screenshot` | Capture a useful checkpoint; this is not an assertion |
| Microphone | `microphone` | State the audio interaction and prerequisites |

JavaScript steps (`javascript`) are rejected because the execution runtime does
not support them; use lowercase wire values.

Steps run in array order. Set `enabled: false` to retain a step but skip it.
Keep explicit Verify steps for independent and final journey expectations. Screenshot-only Tests are valid: passing means the requested captures completed, not that product behavior was verified. Availability of a step type does not
establish that its required account, file, device, or browser capability exists.
If a prerequisite is missing, resolve it before running; never promise a pass.

ACT accepts an optional `verification` object with `expectation`, `timeout_ms` (default 30000, 1000–120000), and up to eight `checks` containing a visible `query` and scalar `equals` value. Exact values preserve their type. When omitted, the server infers and freezes an outcome before execution; ambiguous intent produces an actionable error before mutation. A completed click alone cannot pass ACT. Reobservation is read-only and bounded to three observations and the Run deadline. Explicit Assert steps remain separate and Screenshot remains a capture primitive.

For an application whose signup entry uses these controls, an authored payload is:

```json
{
  "name": "Signup entry point",
  "description": "Verify a visitor can start signup",
  "group_id": null,
  "enabled": true,
  "allow_web_search": false,
  "deep_thinking": false,
  "location_override": null,
  "viewport": {
    "width": 1440,
    "height": 900
  },
  "device_name": null,
  "steps": [
    {
      "type": "act",
      "instruction": "Open the Project homepage",
      "enabled": true
    },
    {
      "type": "assert",
      "instruction": "Verify the Get started link is visible",
      "enabled": true
    },
    {
      "type": "act",
      "instruction": "Click Get started",
      "enabled": true,
      "verification": { "expectation": "The signup form is visible" }
    },
    {
      "type": "assert",
      "instruction": "Verify the signup form has visible Email and Password fields",
      "enabled": true
    },
    {
      "type": "screenshot",
      "instruction": "Capture the signup form",
      "enabled": true
    }
  ]
}
```

Adapt the controls and expectations to evidence from the actual application.
The response contains `test.id`; use it with the normal Run API. For CLI setup,
save the authored payload as `test.json` and use:

```sh
qa-army setup --app-url https://your-app.example --project-name "Your project" --input "$(cat test.json)"
```

For an existing Project, use `qa-army tests create --project prj_... --input
"$(cat test.json)"`, then run the returned Test only when execution was requested.
Both commands save the supplied steps directly without server-side generation.

## Preserve execution truth

When execution is requested, follow the API contract to run the Test and
wait for its terminal result. Preserve the server's outcome:

- The $0 Free plan includes 10 saved Tests and 100 Cloud Runs per month with 30-day
  retention. No credit card is required, and the allowance renews monthly.
- Creating or editing Tests does not authorize execution. Start one Run only
  when the user explicitly requests it; never spend the remaining allowance
  merely because it is available.

- `PASSED`: every required expectation was observed and requested captures completed.
- `FAILED`: the product violated an expectation.
- `ERROR`: execution could not establish a trustworthy product result.
- `CANCELLED`: the Run stopped before completion.

Report the Run URL, Environment, tested revision, expected and observed behavior, and the first Step that failed or stopped. Link the specific Evidence, such as the screenshot showing onboarding or the assertion result for the Integrations heading.
For the QA.army check, report its overall verdict and the Regression and Dynamic results separately. Regression reruns saved Tests for known journeys. Dynamic checks behavior relevant to the change. Include each relevant Run's recorded result.

Attribute a blocker to the operation that produced it. For example, a CLI response of `401` when listing Projects describes that CLI request. Establish the signed-in Test Account's access by executing its Test. A Staging CLI profile is named configuration, while a Staging CLI session is an authenticated sign-in.
Identify the Workspace owner, Project creator, or setup job owner by their actual role. When a Project setup job supplies test data, give its invokable name and what it creates.

Never turn missing evidence or unexecuted steps into a pass. If waiting ends
before completion, report the last observed status; do not invent a terminal result.

Stop after the requested result. Do not expand coverage, schedule recurring
Runs, or promise unavailable capabilities unless asked.

## Product memory

Published requirements can inform expected behavior. Historical observations do not establish correctness: preserve the user’s intended assertion and verify current evidence. Imported document proposals need owner review. Never include passwords, tokens, or signed URLs in memory or Test text. Frozen Run memory revisions remain audit context even when current records are archived.


## Preserve generated journeys

When editing a Test created with journey discovery in the QA.army app, preserve its optional `journey` metadata. It can identify source Steps from several Tests, their IDs and versions, inferred transitions, identity captures/checks, and unresolved prerequisites. Keep the original primitive types of cited fragments. CLI and MCP save the Steps you supply. Use their supported authoring operations. Keep independent Verify and Screenshot Steps alongside ACT's internal verification.

Use `{{binding.name}}` only with a saved journey binding observed in an earlier enabled ACT or Verify step. Read a unique visible entity/account identifier, then compare the freshly observed identifier in the final Verify. Do not guess identities, copy expected values into observations, or treat prose such as “remember this game” as a binding. Credentials are never identity bindings.

Review unresolved prerequisites before execution. A graph outage or stale source must not become unrelated fallback coverage. A generated plan, inferred connection, or previous successful receipt is not current proof: report the new Run's server verdict and committed evidence. Preserve failed findings as failures; never repeat an ambiguous mutation to obtain a pass.

## Maintain existing coverage

Read the Test and its current version, then send the complete editable
definition with `qa-army tests update --test <testId> --version <version>
--input <JSON>`. Preserve steps, settings and journey metadata. Set `group_id`
to an authorized Test Group, or `enabled: false` when prerequisites are missing.
Keep the intended assertions; saving an edit does not execute the Test.
The same claimed WorkOS agent identity supports Test Group management, Test
updates and Run cancellation. Test deletion, credential access and administration
remain outside that capability. Never substitute missing screenshots or
unexecuted steps with a passing result.

## Select regression Test Groups for pull requests

When the user requests deployment-triggered regression coverage, a claimed agent
acting for a Workspace Owner can manage an existing connected GitHub deployment
watch with CLI 0.2.11 or MCP 0.1.4. Reuse the same identity; this does not create an
integration, grant repository access, or authorize provider consent.

1. Read the watch with `qa-army prs watch --integration <integrationId>`
   or MCP `prs.watch`. Confirm its Project and repository.
2. Preserve every currently selected Test Group unless the user requested its
   removal. Add only existing Groups from that same Project.
3. Submit the complete `{repository_id, test_group_ids, enabled}` body with
   `qa-army prs watch-update --integration <integrationId> --input <JSON>`.
   Keep the existing repository ID as a numeric string. MCP `prs.watch_update`
   accepts those fields plus `integration_id` in one object.
4. Read the watch again and compare its repository, complete Group selection,
   and enabled state with the intended change.

This replaces the selection; it is not an add-one-Group operation. No version
precondition or request key is accepted. Coordinate one writer, reconcile changes
and conflicts from a fresh read, and do not automatically retry an uncertain
update. Selecting a Group does not enable disabled Tests or satisfy their
prerequisites.

Saving a watch does not start a manual Run or establish a pass. The next matching
qualified deployment requests regression coverage. Track the exact revision and
actual Runs, then inspect terminal results and evidence. Dynamic PR Tests use
separate configuration and permissions.
