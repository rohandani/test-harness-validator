---
name: generate-baseline-tests
description: Use when analyze_and_prepare has returned a generationBrief for a legacy repo and baseline tests must be written, saved, run locally and recorded before any transformation. Documents the agent procedure for writing tests from the brief, save_generated_tests, the confirmation gate for run_baseline_tests, polling, and how to present the results honestly.
---

# Generate Baseline Tests

Read this skill when `analyze_and_prepare` returned a `codebaseAnalysis` and a
`generationBrief`, and before you write any test file, call
`save_generated_tests` or call `run_baseline_tests`.

The baseline is the behavior of the legacy code before transformation, recorded
as tests, a plan, a coverage figure and a results file. It is a reference for
later comparison. It is not a validation run and no transformation is involved.

## What does what

- The Power (the MCP server) scans the source, builds the brief, validates and
  stores files, rebuilds the plan, analysis and report, and runs the tests
  locally after the user confirms. The Power calls no AI model and no network
  of its own (the confirmed Python run uses the network for the package install).
- You (the calling agent) write the test files. The Power does not write test code.
- Nothing you write goes anywhere except `save_generated_tests`, and that tool
  writes only under `<repoPath>/upload_artifacts/<jobId>/generated-tests/`.
  Never edit, create or delete files in the user's own source or test folders,
  and never edit `.gitignore`, config or requirement files.

## The sequence

1. `analyze_and_prepare` (see the `getting-started` skill). Read
   `codebaseAnalysis` (what the static scan found and what existing tests
   cover) and `generationBrief` (what is still missing).
2. Write the tests the brief lists and call `save_generated_tests`. Repeat until
   `remaining.generationBrief` has no entries or the user says to stop.
3. Call `run_baseline_tests` without `confirmed`, show the user the whole
   `description` text verbatim, and ask. Only after a yes in this conversation
   call it again with `confirmed: true`.
4. Poll with `statusOnly: true` until the run is not `running`, then read the
   measured coverage (see "After a completed run" below) and present the results.
5. The user reviews the plan, the generated tests and the results in
   `report.html`, then `approve_test_plan` and `push_artifacts_to_s3` follow as usual.

## Read the preflight and the target Python version first
`analyze_and_prepare` also returns `preflight`, a static report (nothing was executed) with a
plain `summary`. Show the summary to the user. It says which Python version the project
asks for and where that came from (`runtime_version_request`; `confidence: "guess"` means no
file named a version), which frameworks, databases and test runners were found, what the
run will cover (`areas`, each `will run`, `will be mocked or use a temporary database`,
`cannot be covered by a local run` or `not detected`), `readiness` (`ready`, `partial` or
`unlikely`) and `unpinned_dependencies`. Unpinned packages mean pip installs current
releases, so results may differ from production; this is a warning, not a block. For a
platform without a preflight the object says "preflight is not built for ..."; say that.
`generationBrief.targetRuntime` and the last lines of `generationBrief.conventions` name the
target Python version. Write syntax and standard-library usage that works on it (for
example no `match` statement or `X | Y` annotation below 3.10, no builtin generics such as
`list[int]` at runtime or `zoneinfo` on 3.8). The syntax check in `save_generated_tests` uses
that interpreter when it is on the machine (or already known to `uv`); otherwise it uses
`python3` and a warning says "checked with Python A, target is B". The local run supports
Python 3.8 and newer; an older or unreadable version gives a `not-run` with reason
`unsupported python version` (not built), and no other version is substituted. For a
version range (for example `>=3.8`) the run looks for the lowest supported minor on the
machine, then in `uv`, and only then for a newer host Python that satisfies the range
(the lowest such one). An exact pin never falls back. A fallback to a newer host Python
is reported in the `warnings` of the response and in the results: tell the user that the
run used Python A, not the minimum B, and that results may differ from the original
environment.
## Warnings that the project changed
`save_generated_tests` and `run_baseline_tests` compare the project with a fingerprint taken
by `analyze_and_prepare`. When a response has `repo_changed_since_analysis: true` or a warning
that the analyzed project changed, tell the user plainly: the baseline may no longer describe
the analyzed code. It is a warning only; nothing is blocked or reverted. Do not change
project files yourself to make the warning go away.
## Reading codebaseAnalysis and generationBrief

- `codebaseAnalysis.counts` and `coverage` are a static scan of the source:
  routes, functions, database access points, external service calls, config
  reads, error paths. Say so; it is not a run, and a scan can miss things.
  `notBuilt` lists what the platform does not support. For any other
  platform there is no connectivity analysis, no runner and no syntax check: say
  "not built" instead of implying support.
- `generationBrief.mode` is `all-types` when the repo has no tests (write every
  test type for every target) or `gaps` when tests exist (write only what is
  missing). Each entry has an `id`, a `targetId`, a `kind`, the test type to
  write, `suggestedPath` and hints.
- Group entries by `suggestedPath`: one file per path, with one test per entry.
- When `generationBrief.truncated` is true, the brief shows `included` of
  `found` entries. Write those, save, and the response of `save_generated_tests`
  carries the next `remaining.generationBrief`. Repeat.
- When `generationBrief.undiscoveredTestFiles` is not empty (or, with `mode`
  `all-types`, the repo has a test folder), open those files before writing
  tests. They look like tests the static scan could not discover, so they may
  already cover part of the brief.
- Follow `generationBrief.conventions` for file names, locations and test style.

## The eight rules (verbatim from the brief)

1. Tests are deterministic and offline. Mock every external service call.
2. Use a temporary database file or in-memory connection; never the project's real DB file; never read real credentials or .env values.
3. Never touch the network.
4. Assert only behavior visible in the code. If an expected value cannot be derived by reading the code, record a clearly marked characterization value or mark the test TODO-confirm; do not guess.
5. One concern per test, descriptive names.
6. Write only under generated-tests/ (via save_generated_tests); do not edit any other file in the repo.
7. Show the HTTP method and path as literals in API tests (for example client.put("/customers/1", ...)), so the static coverage check can see them.
8. Never create, edit or delete any file in the analyzed project except by calling save_generated_tests, which writes only under upload_artifacts/. Never modify source, test, dependency or configuration files, and never install packages into the project. If a test needs something changed in the project, put a note in the test file and tell the user instead.

## Rules 9 to 11 (verbatim from the brief) and which rule wins

The brief holds eleven rules. Rules 1 to 3 describe the tests the Power runs now.
Rules 9 to 11 add what to do with tests that cannot run offline, and they take
precedence over rules 1 to 3 only for tests marked as needing an external resource:

9. Rules 1 to 3 describe tests that the Power runs now. Write tests for every relevant test type for each target, including tests that need a real database server, a real third-party service, real credentials or a running application, and do not leave a target untested because it cannot run offline. A test marked as needing an external resource (rule 10) is written to be run later in another environment and is never run by the Power; it must still contain no real credential and no URL with a password, and it must read its connection settings from environment variables with no default secret, at call time and not at import time. Test files are imported by the offline run, so a library that only a test needing a real service uses must be loaded inside that test or its fixture, never at the top of the file, and tests that need a real service belong in their own files where practical.
10. If a test can be written with mocks, stubs, patched dependencies, a temporary database file or an in-memory database it must NOT be marked as needing an external resource. Mark a test only when it truly needs the real thing, using the marker described in the conventions. If the conventions describe no marker for this platform, do not invent one.
11. A marker only ever makes a test unverified: the Power does not run it and never counts it as verified or as coverage. A reason is a short name (for example postgres, http-service, running-app, credentials); never put a secret, a URL or a credential in it.

## Writing every test type

`generationBrief.typeGuide` has one line per type: `smoke` once for the
application, `unit` per public function, `api` per route, `error-handling` per
route or function with error paths, `regression` per route or function (in
`all-types` mode), `database` per database access point, `external-service` per
external call site, `integration` once per source file that has a route or
function plus database or external calls, and `e2e` once for the application.
Write every type the brief lists. Do not skip a target because it cannot run
offline: write the test and mark it (next section).

- `integration` and `e2e` entries are satisfied only by a generated test of the
  same type, in both modes, so a repo that already has unit tests is still asked
  for them. Name the file so that it classifies as that type (use the
  `suggestedPath`). They sort last, and the cap of 100 entries cuts them first:
  `truncated`, `included` and `found` say so, and the next
  `save_generated_tests` response carries the rest.
- When `generationBrief.coveredByUnverifiedOnly` is present, those routes and
  functions are named only by tests that were written but never run. They are not
  listed as gaps, and they are not covered in the sense of verified. Say so.

## Marking tests that need an external resource (Python)

Mark a test only when it truly needs a real database server, a real third-party
service, real credentials or a running application. If mocks, patched
dependencies, a temporary database file or an in-memory database are enough,
write the test that way and do not mark it. Do not invent a marker for another
platform; no other platform has one (not built).

The three forms, with string-literal reasons only:

```python
@pytest.mark.needs_external("postgres")                      # one test
def test_order_is_stored_in_postgres(): ...

pytestmark = pytest.mark.needs_external("running-app")       # the whole module; a list also works

@pytest.mark.needs_external("http-service", "credentials")   # a unittest.TestCase class
class PaymentTests(unittest.TestCase): ...
```

- A reason is a short name: `postgres`, `mysql`, `mongodb`, `redis`, `http-service`,
  `running-app`, `credentials`, or another short name such as `kafka`. Lowercase
  letters, digits, space and `. _ : + -`, 1 to 60 characters, at most 5 per test, no
  word over 24 characters. A URL is rejected. The Power cannot prove that a short
  reason holds no secret, so never put a secret, URL or credential in a reason.
- Read connection settings from environment variables with no default secret,
  at call time and not at import time.
- Keep tests that need a real service in their own files. pytest imports every
  generated test file, including a file in which every test is marked, so its
  top-level code runs in the offline run: import `psycopg2`, `pymysql`, `redis` and
  similar libraries inside the test function or the fixture, never at the top of
  the module. The same holds for `generated-tests/conftest.py`, which is imported in
  every run: its top-level imports must work offline with the project's installed
  packages.
- Do not add the marker to any project file. The Power registers it itself inside its
  own run, and `save_generated_tests` reports `markedTests`, `requires` and
  `saved.verification` for what you saved, with a warning naming the file and line of
  a malformed marker.
- To run an unverified test yourself, register the marker in your own pytest configuration, for example `markers = needs_external(*reasons): the test needs a real service` under `[pytest]` in `pytest.ini`, or run pytest without `--strict-markers`. Tell the user this when you hand over marked files.

## Labels

Every test gets one label in `baseline-results.json`: `verified` (ran and passed),
`unverified` (marked, written, never run against the legacy code; status
`not-run`), `failing-on-baseline` (ran and failed), `not-run` (did not run and is
not unverified) and `proposed`. A marked test is `unverified` only when the run
reached the pytest step that deselects it; a run that stopped earlier (install
failed, no toolchain, pytest older than 3.6, nothing confirmed) keeps it `not-run`.
Say these three things plainly whenever you report results:

- Unverified means written but never executed against the legacy code. It is not evidence of coverage.
- Running unverified tests on a VM, in Docker or against real services is not built.
- A test is unverified only when the agent marked it; the Power cannot detect an unmarked test that secretly needs a real service, and such a test shows up as failing-on-baseline.

## Writing Python tests

- Use the file names in `suggestedPath` (for example `generated-tests/test_generated_api_app.py`).
- Write tests as module-level functions with a one-line signature, `def test_name(args):`,
  or as `unittest.TestCase` methods. The Power's scan cannot see anything else.
- Do not use `-> None`, `async def`, `class TestX:` groups or a signature split over lines.
  `save_generated_tests` rejects such a file with `undiscoverable-tests`; rewrite it and save again.
- `__init__.py` is rejected (`reserved-name`); file base names must be unique.
- `generated-tests/conftest.py` is accepted by `save_generated_tests`. Use it for fixtures shared by several generated files, because generated files must not import each other. The Power does not scan it for tests or count it in line coverage.
- Use `tmp_path` or `:memory:` databases and `monkeypatch` or `unittest.mock` for HTTP
  and other service calls. The run is offline. Tests that truly need the real
  thing are marked (see "Marking tests that need an external resource").

## Calling save_generated_tests

- `files` is an array of `{ path, content }` with paths like `generated-tests/<name>.py`.
- The first save sends its files with the default `keepExisting`. Every later batch
  sends `keepExisting: true` and only the new files, so earlier files are never
  resent. A call that omits earlier files without `keepExisting: true` replaces the
  set and names the removed files in `droppedFromPreviousSave`. Tell the user about every
  entry in `droppedFromPreviousSave`. To replace on purpose, send the complete set.
- An empty `files` array rebuilds the plan, analysis and report without changing the files.
- The tool validates everything first and writes nothing if one file is rejected. Read
  `problems` (each has a `path`, a `code` and a message), fix every listed file and
  save again. A syntax error is a `syntax-error` problem; a file whose tests the
  discovery cannot see is `undiscoverable-tests`.
- It never runs a file. It compiles Python files to check the syntax, and for the other
  platforms it checks only the file name and discovery rules and warns that it did not
  syntax-check.
- If the response mentions preserved hand edits (`.test-plan.replaced-*` or
  `.generated-tests.edited-*` entries in the job folder), tell the user. They are kept
  on purpose. Never delete them.
- A job that is `APPROVED` cannot be changed; start a new job instead.

## Asking before the run

`run_baseline_tests` executes the project's own tests and your generated tests on the
user's machine. It does nothing unless called with `confirmed: true`.

1. Call it without `confirmed`. It returns `status: "confirmation_required"` and a
   `description`. Show the `description` to the user verbatim and ask for a yes.
2. Only after a yes in this conversation call it again with `confirmed: true`.
3. The scope of that yes: it covers the run described and a later run of the same
   generated file set, nothing else. If `save_generated_tests` changed any file after
   the yes (for example while fixing a failing test), call `run_baseline_tests`
   without `confirmed` again, show the new description, and ask again. The user may
   pre-approve re-runs in their own words ("yes, and re-run after fixes, at most 2
   times"). That covers only re-runs after your fixes to generated tests, never a
   change to a project file, and you say each time that you rely on it.
4. A host with `python3` but without the `venv` or `ensurepip` module (Debian or
   Ubuntu without `python3-venv`) gets a `no toolchain` answer that names the package
   to install. When the project names a Python version, the run needs a matching
   interpreter on the PATH or `uv`; with neither, the answer says to install one of them
   (for a version range, a newer host Python that satisfies the range is used as a last
   resort, with a warning you pass on to the user).
   If `uv` has to download the interpreter, the `description` says the run uses the
   network for that and that uv keeps it in its own data folder (for example
   `~/.local/share/uv`). Tell the user; do not try to install anything yourself.
   When the version is unsupported or unreadable, the `description` says "This run will
   NOT execute anything" and the reason, with no steps: tell the user, do not ask for a
   yes, and do not call the tool with `confirmed: true` expecting a run.
5. The description also says that the Power loads one small pytest plugin that
   removes marked tests before they start, that every generated test file is
   imported (its top-level code runs offline), and, when marked tests exist, a
   line such as `Marked tests: 3 unverified (need: http-service, postgres) in 2
   file(s)`. Show it as written; it is not a promise that the label will be
   `unverified` if the run stops early.
6. Say what the description says about the limits: the tests run with the user's
   privileges, this is not a sandbox, the home folder is a temporary empty one (a
   project test that reads files in the real home folder fails in this run), and
   proxy settings only make ordinary HTTP clients fail fast.

## Start, then poll

- A confirmed call returns `status: "started"` at once, with a `runId` and `startedAt`.
  Tell the user the run takes several minutes.
- Then call `run_baseline_tests` with `statusOnly: true` and `waitSeconds: 20`
  repeatedly until `status` is not `running`. Never call with `confirmed: true` again
  while it is `running`.
- Do not call `approve_test_plan` or `save_generated_tests`, and do not push, while a
  run is active; they are refused.
- `statusOnly` never starts or writes anything and can still read the results of an
  `APPROVED` job.
- Lost-run rule: after a `started` response, a poll that answers `no-run`, or
  `source: "results-file"` with a `finishedAt` earlier than the `startedAt` you were
  given, means the run was lost (the MCP server was restarted, and a run does not
  survive that). Say so. Do not report the `not-run` file as the outcome of the run.
  Ask the user whether to start again.

## After a completed run: read the measured coverage

When `run.status` is `completed`, read `line_coverage` and `by_component` in the returned
results (or `upload_artifacts/<jobId>/results/coverage-summary.json`) before you present
them. The brief picks targets by a static name match, so a function that is only named
inside a mock counts as covered there but not in the measured figures. If a source file
has low measured line coverage, or an external service or database component shows 0
exercised, write more tests for those targets, save them with `save_generated_tests`
(`keepExisting: true`), and re-run. The re-run needs the user's yes again, and it counts
toward the same limit of 2 re-runs as a fix. The pre-approval described above does not
cover it. If the figures are still low after that, report them as they are.

## Failures and the fix-and-rerun limit

- One generated test file that pytest cannot import is reported as an `error` for that
  file, and the other generated files still run. A collection error in the project's
  own tests stops that pytest invocation, as it does when the user runs `pytest`
  themselves, and the rest of the project's scenarios show as `not-run`.
- For a failing generated test you may fix the generated file, save it, and re-run, at
  most 2 re-runs, each under the consent rule above. Never edit the project's own tests
  or source to make a test pass. If a test still fails, leave it and report it as
  `failing-on-baseline`; the user decides what to do with it.

## Presenting results honestly

Report, in this order: what ran and what did not (`run.status`, and `reason` and
`detail` when it did not complete), the summary line (`summary.summaryLine`, for
example `3 verified, 2 unverified (need: http-service, postgres), 1 failing on
baseline`), the counts by type and by component, the failing tests by name, the
unverified tests with what each needs (`unverified[]`), and coverage with its basis (a measured line coverage figure from the
run, or the static coverage when nothing ran). Say what was not run and why. Name the
limits: static analysis can miss routes and queries, the host Python version can differ
from the runtime contract (see `run.environment` and the warnings), results record
which `python3` ran, and failure messages are normalized but not guaranteed identical
between runs. Do not call tests that did not run "passing", never call an unverified
test "covered", "passed" or "verified", and never describe a proposed scenario as a
test that exists. A route or function with `covered_by_unverified_only` is named only
by tests that were never run. A `hint:` warning about a connection-style failure is a
guess from the message, and the test stays `failing-on-baseline`. When the plugin's
list of deselected tests was not available, say that the labels come from a static
reading of the files.

## What this Power does and does not do

- Does: static analysis, a brief, validated storage of the files you write, a plan,
  report and results built from them, a confirmed local run for Python, reuse of
  approved tests through `upload_artifacts/reference/`.
- Does not: write tests itself, call an AI model, run anything without `confirmed: true`,
  run on a VM, run non-Python projects, transform code. These are not built.
  Running unverified tests in Docker or against real services is not built either,
  and the marker exists for Python only.
- `upload_artifacts/reference/` holds tests approved for an earlier job. It is trusted
  exactly as much as the repository that contains it. Files in `reference/` that a
  later job superseded may be deleted by the user; the Power never deletes them.
- Under `generatedTestsApproval` `required` (the default) approval records digests of
  the generated tests, analysis and results, and a push refuses if they changed. Under
  `none` they are not checked. See `config/README.md`.
