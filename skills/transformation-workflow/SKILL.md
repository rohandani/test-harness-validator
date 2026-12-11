---
name: transformation-workflow
description: Use when running an AI Transform Validator job through analyze_and_prepare, approve_test_plan and push_artifacts_to_s3. Documents the states a job actually moves through (CREATED to APPROVED; the later states are defined but not built), the needs_input questions asked before a job exists, and the post-approval backup. Retry exists only inside WorkflowEngine; no tool exposes it.
---

# Transformation Workflow

This skill documents the customer-side job lifecycle implemented by the
`WorkflowEngine` class in `customer-agent/approval/workflowEngine.ts`.
Read it before running a job with `analyze_and_prepare`. Today a job moves
from `CREATED` to `APPROVED` and stops; the states after that are defined
but no tool enters them.

## The 14 states (defined in `workflowEngine.ts`)

```
CREATED
ANALYZING
BASELINE_CAPTURE
TEST_PLAN_GENERATION
AWAITING_USER_APPROVAL
TEST_PLAN_REVISION
APPROVED
TRANSFORMING
PACKAGING
UPLOADING
VALIDATING
REPORT_READY
FAILED
CANCELLED
```

State names are exact-uppercase and case-sensitive. `transition(jobId,
toState)` raises `ValidationError` on anything that is not an exact match
of one of the 14 names above (e.g. `"created"` is rejected, distinctly
from an illegal-but-well-formed target, which raises
`InvalidTransitionError` instead).

Terminal states (no outbound edges at all): `REPORT_READY`, `CANCELLED`.

## Legal transitions

This table matches the hardcoded `ADJACENCY` map in
`customer-agent/approval/workflowEngine.ts` exactly — read that module
directly rather than re-deriving the edges if this ever needs
re-verification.

| From | To |
|---|---|
| CREATED | ANALYZING, FAILED, CANCELLED |
| ANALYZING | BASELINE_CAPTURE, FAILED, CANCELLED |
| BASELINE_CAPTURE | TEST_PLAN_GENERATION, FAILED, CANCELLED |
| TEST_PLAN_GENERATION | AWAITING_USER_APPROVAL, FAILED, CANCELLED |
| AWAITING_USER_APPROVAL | APPROVED, TEST_PLAN_REVISION, FAILED, CANCELLED |
| TEST_PLAN_REVISION | TEST_PLAN_GENERATION, FAILED, CANCELLED |
| APPROVED | TRANSFORMING, FAILED, CANCELLED |
| TRANSFORMING | PACKAGING, FAILED, CANCELLED |
| PACKAGING | UPLOADING, FAILED, CANCELLED |
| UPLOADING | VALIDATING, FAILED, CANCELLED |
| VALIDATING | REPORT_READY, FAILED, CANCELLED |
| REPORT_READY | (terminal, no outbound edges) |
| FAILED | CANCELLED (the only `FAILED→X` edge in this map — see Retry below) |
| CANCELLED | (terminal, no outbound edges) |

Every transition into `FAILED` carries a `reason` string, which is stored
both in the `transitions` audit row and in `jobs.last_error`, so a
status dashboard or retry prompt can read the latest failure reason
directly off the job row without replaying its transition history.

Transitioning to `APPROVED` additionally requires a valid, currently-active
approval record for the job's exact `(testPlanVersion, repoCommitSha)`
pair (checked via `approvalStore.isApprovalValid()`); otherwise the
engine raises `ApprovalRequiredError` and writes nothing. See the
`test-plan-review` skill for the approval contract itself.

## analyze_and_prepare may ask before creating a job

Calling the `analyze_and_prepare` MCP tool is how a job actually enters
`CREATED` → ... → `AWAITING_USER_APPROVAL` today. Because MCP calls are
stateless, if the target repo has no deployment/setup document (no
`runtime-contract.json` or `Dockerfile`, none explicitly provided), the
tool does **not** silently generate one and does **not** create a job:
it returns `{"status":"needs_input","question":"...","repoPath":...}`
with no `jobId` at all. When you see that response:

1. Relay `question` to the user verbatim (or close to it) and wait for
   their answer.
2. Re-call `analyze_and_prepare` with the same `repoPath` and
   `deploymentNotes` set to the user's answer — or to the literal
   string `"auto-generate"` if the user says something like "just
   auto-generate it" / "I don't have one, generate it" rather than
   describing their own setup. Pass through whatever real description
   the user gives verbatim — do not paraphrase or summarize it; only
   use the literal `"auto-generate"` string when the user explicitly
   declines to describe their own setup.
3. Only this second call creates the job and proceeds through
   `ANALYZING` → `AWAITING_USER_APPROVAL`.

The same pre-job gate also covers the **source repository URL**. The
tool records where the code lives (`runtimeContract.repoSource`, read
from the local git remote, `origin` first, credentials stripped) so the
VM that sets up the project can clone it. If no remote can be detected
(no remote, not a git repo, or a remote that is a local path), the
response asks for it, and `missing` says which answers are needed:

```
{"status":"needs_input","question":"...","missing":["deploymentNotes","repoSourceUrl"],"repoPath":...}
```

- `missing` lists the parameter names to re-call with, in the same
  order as the questions. When both are missing, `question` holds both,
  numbered: 1 is the deployment question (unchanged wording), 2 is the
  repo-URL question.
- Relay `question` verbatim. Pass the user's repository URL verbatim as
  `repoSourceUrl`; it wins over any detected remote. There is no skip:
  without a hosted repo, the job can't proceed.
- An answer that isn't a git URL (`https://host/org/repo.git`,
  `ssh://git@host/org/repo.git`, or `git@host:org/repo.git`) comes back
  as another `needs_input` explaining why; relay it and ask again.

On success the response carries a `warnings` array. Show each entry to
the user; none of them block the job:
- "Local changes are not committed -- the VM will not see them."
- "This commit is not on the remote yet -- the VM cannot check it out
  until it is pushed." This uses local knowledge only (remote-tracking
  refs, no network call), so it can be stale; a `git fetch` refreshes it.
- "No local commit could be read -- the VM will clone the remote's
  default branch, which may not match this checkout." Appears when the
  repo has no commits yet, or the folder isn't a git repo and the URL
  was supplied by the user.

These two pre-job checks (deployment/setup document and source
repository URL) are the only questions asked before a job exists.
If the repo also has no tests to discover and no detectable routes or
public functions, that is a separate, already-existing needs-input case
from `test-generator/intake.ts`,
surfaced in the tool's response *after* the job is created (a `jobId`
is present) rather than before it. Both cases use the same
`status: "needs_input"` / `question` field names so an agent can branch
on one consistent shape either way — only the presence of `jobId`
distinguishes "no job created yet" (deployment-doc gate) from "job
already created, but there are no tests and nothing to propose
scenarios from" (this case). A repo with no tests but with detectable
routes or public functions does not stop here: it gets a plan of
proposed scenarios (testPlanSource "proposed-from-source").

## After approval: push_artifacts_to_s3 runs automatically, then notify

`APPROVED → TRANSFORMING → ... → REPORT_READY` (the AWS Transform /
Lambda-validation side of this table) is not implemented by any MCP
tool today. The one AWS-touching tool that exists, `push_artifacts_to_s3`,
now runs automatically right after `approve_test_plan` reaches
`APPROVED` — call it on any source code, without waiting for the user
to ask by name and without asking permission first. Once it completes,
notify the user that the approved artifacts were backed up; this does
not by itself mean continuing toward AWS Transform, which still isn't
implemented by any tool here. The flow for this Power today is
`analyze_and_prepare` → review the HTML report → `approve_test_plan` →
`push_artifacts_to_s3` → notify the user.

`analyze_and_prepare` writes the job folder
`<repoPath>/upload_artifacts/<jobId>/` (returned as `artifactsDir`):
`runtime-contract/runtime-contract.json`, `runtime-contract/Dockerfile`,
`test-plan/test-plan.json`, a copy of each discovered test file under
`test-plan/`, and `report.html`. `approve_test_plan` approves the scenario
IDs in that folder's `test-plan/test-plan.json`, and
`push_artifacts_to_s3` uploads exactly the files in the folder
(`report.html` is not uploaded). When the job folder exists, push_artifacts_to_s3 does not need deploymentNotes or repoSourceUrl,
even when the runtime contract came from the needs-input round trip above:
the finished contract is already in the folder, and its
`runtime-contract.json` carries `repoSource` for the VM to clone.

Only if the folder is missing (for example the user deleted it) does
`push_artifacts_to_s3` re-derive the contract and plan from the repo,
write the folder, and upload from it. In that case it needs the same
`deploymentNotes` answer (or `"auto-generate"`) and, if the user supplied
one, the same `repoSourceUrl`, and otherwise refuses with "no
deployment/setup document found" or "the source repository URL could not
be detected". Pass the answers the user gave to `analyze_and_prepare`.

`push_artifacts_to_s3` uploads nothing, and says why, when
`test-plan/test-plan.json` no longer matches the plan that was approved
(the message names the added and removed scenario IDs, or says the plan
was edited after approval), or when the latest approval decision is not
`approved`. Relay the message, ask the user whether to approve the edited
plan, and only on their explicit yes call `approve_test_plan` again
(allowed on an already `APPROVED` job), then `push_artifacts_to_s3`.
Changes to the runtime contract, Dockerfile or test files after approval
are uploaded as they are and listed in `warnings`; show those to the user.

## Baseline tests do not change the job state

Between `analyze_and_prepare` and the review, the tools `save_generated_tests`
and `run_baseline_tests` add generated baseline tests, a codebase analysis
and local run results to the job folder (see the `generate-baseline-tests`
skill). They do not change the job state: the job stays in
`AWAITING_USER_APPROVAL`, both tools are refused once it is `APPROVED`
(except `run_baseline_tests` with `statusOnly: true`, which only reads), and
they are refused while another save, run or `approve_test_plan` holds the
job. The sequence is `analyze_and_prepare` -> (write tests, `save_generated_tests`,
confirmed `run_baseline_tests`) -> review the report -> `approve_test_plan` ->
`push_artifacts_to_s3` -> notify. `approve_test_plan` records digests of the
generated files when `generatedTestsApproval` is `required` (the default);
`push_artifacts_to_s3` then refuses if they changed and also uploads them.
`approve_test_plan` also returns a read-only `verification_summary` (verified,
unverified, failing-on-baseline); it changes no approval, digest or gate.

## Side-effect ownership (for later phases)

Today a job reaches `APPROVED` and stops. No tool enters `TRANSFORMING`,
`PACKAGING`, `UPLOADING`, `VALIDATING` or `REPORT_READY`: they exist in the
state machine only. The rows from `TRANSFORMING` on are planned, not built.
Phase 1 only defines states and transition rules — none of the
subpackages for those rows are implemented yet, and this table is forward
documentation for when they are:

| Transition | Owning subpackage |
|---|---|
| → ANALYZING | `customer-agent/analyzer/` |
| → BASELINE_CAPTURE | `customer-agent/baseline/` |
| → TEST_PLAN_GENERATION / → TEST_PLAN_REVISION | `customer-agent/test-generator/` |
| → AWAITING_USER_APPROVAL / → APPROVED | `customer-agent/approval/` |
| → TRANSFORMING | not built (`transform-adapter/` only discovers tests and scans source; it does not transform) |
| → PACKAGING | not built (`customer-agent/artifact-packager/` is an empty placeholder) |
| → UPLOADING / → VALIDATING / → REPORT_READY | not built (platform-side, `platform/`, out of Phase 1 scope) |

## Retry contract ("safe retry")

Engine-internal: no MCP tool, CLI command or other code calls `retry()`
today, so the agent cannot retry a job. This section describes what the
engine does if it is called.
A "safe retry" is calling `WorkflowEngine.retry(jobId)` on a job whose
current state is `FAILED`. This is a separate, adjacency-bypassing write
path — not a call through `transition()` — so it is not constrained by
the table above:

- `retry()` first checks `jobs.state == "FAILED"` and raises
  `InvalidTransitionError` if the job is currently in any other state —
  it never rewinds a job that isn't actually `FAILED` right now.
- It resolves the state the job was in immediately before it failed (the
  `from_state` of the most recent `transitions` row into `FAILED`), not
  `CREATED` and not a fresh start.
- It requires `jobs.retry_count < maxRetries` (default 3, configured as
  the second constructor argument, `new WorkflowEngine(dbPath,
  maxRetries)`); exceeding the limit raises `RetryLimitExceededError` and
  writes nothing, leaving the job parked in `FAILED` for manual
  inspection. From there, `transition(jobId, "CANCELLED")` remains the
  ordinary way out.
- On success it atomically increments `retry_count`, writes `jobs.state`
  directly to the resolved pre-failure state, and appends a `transitions`
  row with `from_state="FAILED"`, `reason="retry"`.
- `retry()` on a `jobId` never created via `createJob()` raises
  `UnknownJobError`, same as `transition()`.

Re-invoking `retry()` on the same `jobId` therefore resumes the job from
the last persisted pre-failure state, never from `CREATED`.

## Implementation note
Persistence uses Node's built-in `node:sqlite` module (no third-party database dependency).
