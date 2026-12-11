---
name: validation-report
description: Reference for a future UAT readiness report; no tool produces one yet (not built). Documents the planned report structure, the four possible outcomes (READY_FOR_UAT, REQUIRES_FIXES, INSUFFICIENT_EVIDENCE, EXECUTION_FAILED), the rule that automated test success is never equivalent to final user acceptance, and what the HTML test-plan report shows today.
---

# Validation Report

Read this skill before presenting a UAT readiness report. Phase 1 has no
real validation runs yet (`platform/` and `artifact-packager/` are
empty placeholders; `transform-adapter/` holds the platform adapters,
which discover tests and scan source for proposed scenarios but run
nothing), so this is forward documentation for later phases, not a
live feature today.

## What *is* real today: the HTML test-plan report

Don't confuse the report below (the full UAT readiness report, still
forward documentation) with the HTML report `analyze_and_prepare`
already generates and returns as `reportUrl`. That report is the
re-displayed, user-approved test plan itself (per `plugin.json`): job
ID, repo commit if available, a runtime-contract summary (build
system, detected platform and runtime version, generated vs.
provided), a type × status counts table, a table of
implemented (and other non-proposed) scenarios, and, when present, a
separate `Proposed (not yet implemented)` section whose rows came from
a static source scan (or from the supplied plan) and have no test
code, grouped by type in collapsible sections that show each type's
count. Placeholder expected results are marked 'Needs confirmation'.
Show its link and wait for the user's explicit
confirmation before `approve_test_plan` — see the `test-plan-review`
skill for the exact sequencing. `approve_test_plan` and
`get_job_status` return the same `reportUrl` so it can be reopened.

Baseline results are a different thing again: they are produced by
`customer-agent/baseline/`, run locally on the legacy code before any
transformation, and are not a validation run. They are shown in the same
HTML report as "Generated tests" and baseline results sections, and are
the reference for a later comparison. Do not present them as a UAT
readiness report.

Baseline results label every test `verified`, `unverified`, `failing-on-baseline`,
`not-run` or `proposed`, and carry a `verification_summary` with a one-line summary.
Read it before you describe the baseline. Unverified means written but never
executed against the legacy code. It is not evidence of coverage: never call an
unverified test "covered", "passed" or "verified". Running unverified tests on a VM,
in Docker or against real services is not built, and a test is unverified only when
the agent marked it (the Power cannot detect an unmarked test that secretly needs a
real service; it shows up as failing-on-baseline).

## Report structure

A UAT readiness report, machine-readable (JSON) and human-readable
(HTML), must include:

- Application identity
- Source and target versions
- Transformation details
- Approved test-plan version
- Build and deployment status
- VM execution details
- Unit test results
- Integration test results
- API test results
- E2E test results
- Total coverage by test type
- Regression differences
- Baseline comparison
- Logs and evidence
- Coverage limitations
- Security and dependency warnings
- UAT readiness recommendation

## The four possible outcomes

```
READY_FOR_UAT
REQUIRES_FIXES
INSUFFICIENT_EVIDENCE
EXECUTION_FAILED
```

Every report resolves to exactly one of these four outcomes — there is no
implicit "probably fine" default.

## Hard rule: automated test success is never final user acceptance

A `READY_FOR_UAT` recommendation summarizes automated evidence (build
status, test results, baseline comparison) — it is not, and must never be
presented as, the user's actual acceptance of the transformed
application. Final acceptance remains a human decision outside this
report. When evidence is incomplete (e.g. blocked tests, missing
baseline data), prefer `INSUFFICIENT_EVIDENCE` over guessing at
`READY_FOR_UAT`, and never silently upgrade a partial result into a
stronger-sounding outcome.

## Phase 1 note

There are no real reports to show yet in Phase 1:
`artifact-packager/` and all of `platform/` remain empty placeholders.
`transform-adapter/` discovers tests and scans source for proposed
scenarios; it does not run them.
This skill exists so the report shape and outcome semantics are already
agreed before the components that produce real reports are built.
