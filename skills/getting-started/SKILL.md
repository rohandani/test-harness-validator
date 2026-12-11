---
name: getting-started
description: Use when a user asks to run, use, or try this Power (FA Test Harness / AI Transform Validator) on a codebase without specifying any steps themselves -- e.g. "use FA Test Harness on this repo", "run the test harness here", "validate this legacy app". Documents the exact end-to-end sequence so no prior knowledge of tool names or flow is required from the user.
---

# Getting Started: Running This Power End to End

A user pointing this Power at a repo does not need to know any tool
name below or specify steps themselves. Follow this sequence
automatically once asked, pausing only where explicitly marked.

## The full sequence

1. **Analyze**: call `analyze_and_prepare` with the repo path the user
   gave.
   - If it returns `status: "needs_input"` (no deployment/setup doc
     found and none provided), relay the exact `question` field to the
     user and wait for their answer — do not guess or proceed. Once
     they answer, call `analyze_and_prepare` again with that answer
     (or `"auto-generate"` if they say to just generate one) as
     `deploymentNotes`. Pass through whatever real description the
     user gives verbatim — do not paraphrase or summarize it; only use
     the literal `"auto-generate"` string when the user explicitly
     declines to describe their own setup.
   - `needs_input` can also ask for the **source repository URL** (the
     repo has no git remote, or isn't a git repo), either alone or
     combined with the deployment question in one numbered `question`.
     Relay `question` verbatim and read the `missing` array to know
     which parameters to fill: `"deploymentNotes"` and/or
     `"repoSourceUrl"`. Pass the user's repository URL verbatim as
     `repoSourceUrl` (GitHub, Bitbucket, or another git host). There is
     no skip for this one: if the user has no hosted repo, tell them
     the job can't proceed until the code is pushed to a git host. If
     the URL is rejected as not a git URL, relay that message and ask
     again.
   - If it returns `status: "unrecognized_platform"`, the repo's platform is not one this Power
     has enabled. Relay the `message` (it names the platforms that are enabled), tell the user
     that more platforms can be turned on with the `AI_TRANSFORM_VALIDATOR_PLATFORMS` setting
     (see the README), and stop: do not try to work around it.
   - Otherwise it succeeds immediately with a `jobId`, a generated or
     discovered test plan, a `reportUrl`, a `testPlanFile` (a JSON copy
     of the plan beside the report, used only to edit it), an
     `artifactsDir` (the job folder
     `<repoPath>/upload_artifacts/<jobId>/`), and
     `runtimeContract.repoSource` (where the VM will clone the code
     from).
   - Show the user `artifactsDir`. It holds
     `runtime-contract/runtime-contract.json`,
     `runtime-contract/Dockerfile`, `test-plan/test-plan.json`, a copy of
     each discovered test file under `test-plan/`, and `report.html`
     (the file `reportUrl` points at). Edits the user makes to
     `<artifactsDir>/test-plan/test-plan.json` before approval are what
     get approved and uploaded, with no second `analyze_and_prepare`
     call. `report.html` shows the plan as it was analyzed and is not
     regenerated after an edit. The folder is excluded from git through
     `.git/info/exclude`; if a `warnings` entry says it could not be,
     show that entry.
   - `testPlanSource: "proposed-from-source"` is a success with no
     question: the repo has no tests, so the plan holds proposed
     scenarios from a static scan of its routes and public functions.
     They are not tests and have no test code. The test-plan
     `needs_input` (with a `jobId`) happens only when there are no
     tests and nothing detectable to propose scenarios from (or, for an
     unrecognized platform, no tests under `src/test/java`).
   - When `proposal_summary.truncated` is true, tell the user, per
     type, '`included` of `found` proposals are shown', before asking
     for a decision.
   - When `proposal_summary.scan_limits.file_limit_hit` is true, or any
     `scan_limits` skip count is above 0, tell the user, in the
     report's wording, which source or test files were not scanned,
     before asking for a decision.
   - To edit or remove scenarios before approving, copy the file at
     `testPlanFile` from the `analyze_and_prepare` response to
     `test-plan.json` at the repo root (a file copy, not retyped),
     delete its `proposal_summary`, edit or delete scenarios, and call
     `analyze_and_prepare` again. That file is then used exactly as
     written (`testPlanSource: "existing-in-repo"`), and approval and
     backup cover only its scenarios. Approving without doing this
     approves and backs up every proposal as listed. Never retype the
     plan from the response; edit the copied file in place. See the
     `test-plan-review` skill for the agent instructions that go with
     this procedure.
   - The response also carries `codebaseAnalysis` (a static scan of the
     source: routes, functions, database access, external service calls,
     config reads and which of them existing tests cover; a scan, not a
     run), `generationBrief` (the baseline tests still missing),
     `reference` (whether tests approved for an earlier job were reused
     from `upload_artifacts/reference/`; pass `referenceTests: "ignore"`
     to start without them), `coverageNote` and `nextSteps`. Show the
     user a short summary of `codebaseAnalysis`.
   - It also carries `preflight`: a static report (nothing was executed)
     of what a local baseline run will and will not cover. Show its
     `summary` to the user. It names the Python version the project asks
     for and the file it came from (a guess is marked as one), the
     frameworks, databases and test runners found, per-area verdicts
     (`will run`, `will be mocked or use a temporary database`,
     `cannot be covered by a local run`, `not detected`), `readiness`
     (`ready`, `partial`, `unlikely`) and `unpinned_dependencies` (a
     warning, never a block). The local run supports Python 3.8 and
     newer; for an older or unreadable version the run does not start
     (not built). For a platform without a preflight the object says
     "preflight is not built for <platform>".
   - If the response's `warnings` array is non-empty (for example
     "Local changes are not committed -- the VM will not see them.",
     "This commit is not on the remote yet -- the VM cannot check it
     out until it is pushed.", or "No local commit could be read -- the
     VM will clone the remote's default branch, which may not match
     this checkout."), show every entry to the user before the review
     pause. Warnings do not block anything.
2. **Baseline tests (before the review)**: when the response has a
   `generationBrief` with entries, follow the `generate-baseline-tests`
   skill: write the tests the brief lists, call `save_generated_tests`
   (first batch with the default `keepExisting`, later batches with
   `keepExisting: true`), then call `run_baseline_tests` without
   `confirmed`, show the user the returned `description` verbatim, and
   call it with `confirmed: true` only after the user says yes in this
   conversation. The run is Python only (3.8 and newer; it uses a host
   interpreter that matches the project's version, or `uv` when the user has it; for a
   version range a newer host Python is a warned last resort),
   happens locally in a disposable
   copy of the repo, takes several minutes, and is read with
   `statusOnly: true` and `waitSeconds: 20` polls until it is no longer
   `running`. The job folder then also holds `generated-tests/` (the
   saved test files), `analysis/codebase-analysis.json` and `results/`
   (`baseline-results.json`, `coverage-summary.json`, raw JUnit and
   coverage files); `report.html` is rebuilt by these tools and shows a
   "Generated tests" section and the results. The user may skip this
   step; the plan and its approval work as before. None of these tools
   changes the job state.

   The agent writes tests for every relevant type, including tests that need a
   real database, a real service or a running application. A test that truly
   needs one is marked, saved, approved and backed up, and labelled `unverified`:
   written but never executed against the legacy code, and not evidence of coverage.
   Running unverified tests on a VM, in Docker or against real services is not
   built, and the Power cannot detect an unmarked test that secretly needs a real
   service (it shows up as `failing-on-baseline`). The run response has a one-line
   summary (`summary.summaryLine`), and `approve_test_plan` returns a
   `verification_summary` of the same kind (read-only, it changes no approval):
   show it to the user with the outcome.
3. **Review (mandatory pause)**: tell the user the report is ready and
   give them the `reportUrl` link. Wait for their explicit decision
   (approve / revise / reject) — see the `test-plan-review` skill for
   the exact display/wait rules. Do not skip this or infer approval
   from analysis finishing.
4. **Approve**: once the user has explicitly said to approve, call
   `approve_test_plan` with their decision. When the job folder has
   generated tests, analysis or results, the setting
   `generatedTestsApproval` decides what approval records: under
   `required` (the default) their digests are recorded and a later push
   refuses if any of them changed; under `none` (set in
   `config/<env>.json` or with the environment variable
   `AI_TRANSFORM_VALIDATOR_GENERATED_TESTS_APPROVAL`) they are not
   checked, and the user gets a warning. An approved job's generated
   tests are also copied to `upload_artifacts/reference/` for the next
   job; the response's `reference` says what was promoted or held back.
   The tool is refused while a save or a run is active for the job.
5. **Back up (automatic, no separate request needed)**: once approved,
   call `push_artifacts_to_s3` automatically — do not wait for the
   user to ask for a backup by name. It uploads exactly the files in the
   job folder, so it needs no `deploymentNotes` or `repoSourceUrl`. Only
   if the folder was deleted does it re-derive from the repo and ask for
   those answers again; then pass the same answers the user gave in step
   1. If it refuses because `test-plan.json` no longer matches the plan
   that was approved, show the user the added and removed scenario IDs
   it names, ask whether to approve the edited plan, and only on their
   explicit yes call `approve_test_plan` again, then
   `push_artifacts_to_s3`. Show any `warnings` it returns. The push
   uploads `generated-tests/`, `analysis/` and `results/` files too
   (`uploadedBaselineFiles` in the response); `report.html` and
   `upload_artifacts/reference/` are never uploaded. See the
   `transformation-workflow` skill for this rule from the
   workflow-lifecycle side.
6. **Notify**: tell the user the backup completed (bucket and job id
   are enough; raw S3 keys are in the tool response if more detail is
   wanted). When `testPlanSource` was `proposed-from-source`, say that
   the backup holds the runtime contract and the test plan only: there
   were no test files to upload.

## What this Power does not do yet

Be upfront about this rather than letting a user assume otherwise: no
tool here triggers AWS Transform itself, deploys the transformed code,
or compares a transformed version against the original. No test code
is written by the Power itself for proposed scenarios (the calling
agent writes baseline tests through `save_generated_tests`), and nothing
compares a transformed version against the original. The baseline run
is local and Python only; for any other platform there is no
runner, no connectivity analysis and no syntax check (not built), and
there is no VM execution. Steps 1–6
above are the complete, real, working flow today — state that plainly
if asked what happens next.

## Minimal example of what should trigger this sequence

A bare request like "use FA Test Harness on `/path/to/repo`" or "run
the test harness here" is enough to start step 1 — no further detail
is required from the user before beginning, and no clarifying question
should be asked except the ones `needs_input` may raise in step 1.
