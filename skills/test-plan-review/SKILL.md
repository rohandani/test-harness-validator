---
name: test-plan-review
description: Use before displaying a generated test plan for user approval, or before interpreting any user response to a displayed plan. Documents what must be shown, the four allowed user actions (approve/revise/reject/add-or-remove scenarios), and why only an explicit approve_test_plan call counts as approval.
---

# Test Plan Review

Read this skill before displaying a test plan for approval, and before
acting on anything the user says in response to it.

## Show the HTML report and wait for explicit confirmation first

`analyze_and_prepare` writes a self-contained HTML UAT/test-plan report
to disk and returns it as `reportUrl` (an absolute `file://` URL) in its
success response; `approve_test_plan` and `get_job_status` also return
`reportUrl` so the same report can be reopened later. Before calling
`approve_test_plan`:

1. Tell the user the report is ready and give them the `reportUrl` link
   to open in a browser (e.g. "Open this link to review the test plan
   before approving: `file://...`").
2. Wait for the user's explicit confirmation of what they want to do
   with it (approve / revise / reject) — do not infer approval from the
   fact that the report was generated or opened, and do not proceed to
   `approve_test_plan` on your own initiative just because analysis
   finished.
3. Only once the user has explicitly said what decision to record, call
   `approve_test_plan` with that decision.

This is in addition to, not instead of, the application overview /
scenario summary described below — the HTML report is the re-displayed
artifact being approved; the summary below is what to say about it.

## What must be displayed

Before transformation, present a concise test-plan review that includes:

- Application overview
- Number of proposed tests by category
- Critical workflows
- API endpoints covered
- E2E scenarios
- Expected results
- Missing coverage
- Unverified assumptions
- Known risks

## The four user actions

The user reviewing a displayed plan may:

1. **Approve** the plan as displayed.
2. **Revise** — request modifications (add scenarios, remove scenarios,
   change expected outcomes).
3. **Reject** the plan outright.
4. **Add or remove scenarios** as part of a revision before re-approval.

If changes are requested, the plan is updated and presented again before
any further approval attempt. For "Revise" and "Add or remove
scenarios", use the `test-plan.json` edit procedure in "Proposed
scenarios" below: it is the only way an edit reaches approval and
backup.

## Proposed scenarios

Rows with `implementation_status: "proposed"` are proposals from a
static scan of the application source, not tests. No test code exists
for them. Present them for the developer to confirm, edit, or remove,
using the procedure below.

- List every scenario with `expected_result_basis: "placeholder"` as an
  expected result to confirm.
- Fill "Missing coverage" from the proposals: the per-type counts from
  `proposal_summary.counts`, and any truncation.
- List the proposals under "Unverified assumptions".
- Never describe a proposed scenario as an existing, run, or passing
  test.
- Approving records the proposals as planned work.
- "Number of proposed tests by category" keeps counting the whole plan:
  per `test_type`, the implemented count and the proposed count, as in
  the report's type × status counts table. It is not mapped to
  `proposal_summary.counts`, which leaves out implemented scenarios.

When `proposal_summary.truncated` is true, tell the user, per type,
'`included` of `found` proposals are shown', before asking for a
decision.

When `proposal_summary.scan_limits.file_limit_hit` is true, or any
`scan_limits` skip count is above 0, tell the user, in the report's
wording, which source or test files were not scanned, before asking for
a decision.

If source files change after `analyze_and_prepare`, run it again and
review the new report before approving. `approve_test_plan` records the
scenario IDs in the job folder's `test-plan/test-plan.json`, which is the
plan as analyzed plus any edits the developer made to that file.

When the plan has more than 20 proposed scenarios, present them per
type with their counts and a few examples each, and point the developer
to the report's `Proposed (not yet implemented)` section, where they
are grouped by type, for the full list. List placeholder expected
results, 'Missing coverage', and the proposals under 'Unverified
assumptions' the same way: the count per type, then the full list only
if the developer asks. The three list instructions above apply as
written only to plans of 20 proposals or fewer.

### Editing or removing proposed scenarios

`approve_test_plan` and `push_artifacts_to_s3` take no plan argument.
Each reads the plan from the job folder `<repoPath>/upload_artifacts/<jobId>/`
(the `artifactsDir` in the `analyze_and_prepare` response) and records or
uploads every scenario in it. Only when that folder is missing do they
re-derive the plan from the repo.

Simplest edit: show the user `artifactsDir`. Edits they make to
`<artifactsDir>/test-plan/test-plan.json` before approval are what get
approved and uploaded; no second `analyze_and_prepare` call is needed.
The file must stay valid JSON with a `scenarios` array whose entries each
have a non-empty `id`, or `approve_test_plan` refuses and records
nothing. `report.html` in that folder shows the plan as analyzed and is
not regenerated after an edit, so tell the user it will not show their
edits.

If `push_artifacts_to_s3` refuses because `test-plan.json` no longer
matches the plan that was approved (it names the added and removed
scenario IDs, or says the plan was edited after approval), nothing was
uploaded. Tell the user what changed and ask whether to approve the
edited plan. Only on their explicit yes call `approve_test_plan` again
(it works on an already approved job), then `push_artifacts_to_s3`.
Never re-approve on your own to get past the refusal.

The repo-root procedure below also works, and is the one to use when the
edited plan should be reused by later runs on this repo.

To edit or remove scenarios before approving, copy the file at
`testPlanFile` from the `analyze_and_prepare` response to
`test-plan.json` at the repo root (a file copy, not retyped), delete
its `proposal_summary`, edit or delete scenarios, and call
`analyze_and_prepare` again. That file is then used exactly as written
(`testPlanSource: "existing-in-repo"`), and approval and backup cover
only its scenarios. Approving without doing this approves and backs up
every proposal as listed. The same holds for the job folder's
`test-plan/test-plan.json` if nobody edits it.

Instructions for the agent:

- Never retype the plan from the response; edit the copied file in
  place. Copy with a file copy command (for example
  `cp "<testPlanFile>" "<repo>/test-plan.json"`), then make each edit
  as a targeted change to that file.
- If the response has no `testPlanFile`, or the copy fails (for example
  you cannot read the Power's directory), tell the developer the path
  and that the copy did not happen, and ask them to copy it. Do not
  fall back to retyping.
- Write `test-plan.json` only when the developer asks to change or drop
  scenarios, and tell them its path. It is a new file in their repo.
- Tell the developer that the file is used by every later run on this
  repo until they delete it, and that no new proposals are made while
  it exists. Committing it is their choice; the Power never commits.
- The new `analyze_and_prepare` call creates a new `jobId`. Approve
  that job, not the earlier one.
- Approval is still tied to the commit SHA (`git rev-parse HEAD`). An
  untracked `test-plan.json` does not change it.
- Tell the developer, in these words: "This file makes the
  uncommitted-changes warning appear. The plan reaches S3 in the
  backup, not through the clone, so the warning does not affect the
  plan."

## Generated baseline tests in the plan

When the job has baseline tests (see the `generate-baseline-tests` skill),
the plan also holds scenarios with `origin` `generated` (written by the
calling agent and saved with `save_generated_tests`) or `reference`
(approved for an earlier job). Review them like the others:

- Say which scenarios are existing tests (`implemented`), which are
  generated tests, and which are still proposals. A generated or reference
  test has test code; a proposal does not.
- Tell the user that the generated tests were written by the agent from a
  static scan of the source, were only syntax-checked by the Power, and
  were not run unless `results/baseline-results.json` says so.
- If `results/` exists, give the results with their basis: what ran, what
  failed on the legacy code (`failing_on_baseline`), what was not run and
  why. When the response of `approve_test_plan` or the report says the
  results are stale (the generated files changed after the run), say so and
  offer to run again; do not present stale results as current.
- The setting `generatedTestsApproval` decides what approval records. Under
  `required` (the default) approval records digests of the generated tests,
  analysis and results, and a push refuses if any of them changed or was
  removed afterwards; under `none` they are not checked. Tell the user which
  setting is in force when the response includes `generatedTests`.
- Approving also promotes the approved generated tests to
  `upload_artifacts/reference/` for the next job, except tests that fail on
  the legacy code, which are held back and named in the response.

### Verified and unverified tests in the plan

Generated tests may be marked as needing an external resource (a real database
server, a real service, real credentials, a running application). Those are
labelled `unverified`: written, never run against the legacy code. Use plain
words with the user:

- `verified`: ran against the legacy code and passed. `unverified`: written, not
  run. `failing-on-baseline`: ran and failed. `not-run`: did not run (this is
  also what a marked test is when the run stopped before the test step).
  `proposed`: a placeholder, no test code.
- Never call an unverified test "covered", "passed" or "verified". Unverified
  means written but never executed against the legacy code. It is not evidence of
  coverage. Running unverified tests on a VM, in Docker or against real services
  is not built.
- A test is unverified only when the agent marked it; the Power cannot detect an
  unmarked test that secretly needs a real service, and such a test shows up as
  failing-on-baseline.
- Read `verification_summary` in the `approve_test_plan` response and show its
  `line` to the user together with the approval outcome. Its `basis` is
  `results-file` after a fresh real run (for example `3 verified, 2 unverified
  (need: http-service, postgres), 1 failing on baseline`), or `static-reading`
  before a run, when the results are stale or from a run that executed nothing
  (it says how many tests are marked and that the rest are not run yet; read
  `resultsNote` for why the results file was not used). `unavailable` means the
  line could not be built; the approval still stands. It arrives with the
  decision, so it cannot inform that decision: before asking, use the `line` in
  `results/baseline-results.json` (`verification_summary`) and the report.
- Routes and functions with `covered_by_unverified_only` are named only by
  unverified tests; do not count them as covered by a run.

## Hard rule: a conversational "looks good" is never approval

Approval is a specific, recorded decision against a specific displayed
`testPlanVersion` and `repoCommitSha` — never an inferred reading of the
user's conversational tone. The only way to record a decision is an
explicit call to `recordApproval()` in
`customer-agent/approval/approvalStore.ts` (wrapped by the
`approve`/`revise`/`reject` CLI subcommands, invoked as `node
dist/customer-agent/approval/index.js approve --job-id ... --plan-version
... --commit-sha ... --scenario-id ...`, or via `npm run approval --
approve ...` after `npm run build`), which:

- Requires `jobId`, `testPlanVersion`, `repoCommitSha`, and the exact
  `scenarioIds` being approved (an empty list is legal, e.g. for a
  `rejected` decision) — there is no implicit default decision.
- Validates that `jobId` was already created via
  `WorkflowEngine.createJob()`; an unknown `jobId` raises
  `UnknownJobError` before anything is written, rather than silently
  creating a job record.
- Validates every submitted scenario ID against the plan previously
  recorded for that exact `(jobId, testPlanVersion)` via
  `recordTestPlan()`; an ID not in that set, or no plan recorded at all
  for that version, raises `UnknownScenarioError`.
- Generates `approvalId` and `approvedAt` internally — never
  caller-supplied — and invalidates any prior active approval for the job
  before inserting the new one as `active`.
- Is the only thing `WorkflowEngine.transition(jobId, "APPROVED")` checks
  (via `isApprovalValid()`); the engine never accepts narration or
  conversational agreement as a substitute.

Approval is tied to an exact `(testPlanVersion, repoCommitSha)` pair. If
the plan or the underlying repository revision changes, the prior
approval is invalidated and a fresh `recordApproval()` call against the
new pair is required — do not proceed past `AWAITING_USER_APPROVAL` on the
strength of an approval recorded against a version that no longer matches
what is about to be transformed.

## After approval: automatically back up artifacts, then notify the user

Once `approve_test_plan` returns `finalState: "APPROVED"`, call
`push_artifacts_to_s3` next automatically — do not wait for the user to
ask for it by name, and do not ask permission first. This runs on any
source code, not a curated list. After it completes, notify the user
that the approved artifacts were backed up (the bucket and job id are
enough for the notification; the raw S3 keys are available in the tool
response if more detail is needed). See the `transformation-workflow`
skill for the same rule from the workflow-lifecycle side.
