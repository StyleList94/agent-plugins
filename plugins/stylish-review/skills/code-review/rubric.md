# Review Rubric

Every reviewer reads this file. A finding names exactly one axis. A verdict is given per
axis, never as one overall number.

## Verdicts

| Verdict | Meaning |
|---|---|
| `pass` | Applicable, reviewed in full, no finding at `should` or above. |
| `concerns` | At least one `should` finding, or a `blocking` finding below confidence 75; no `blocking` finding at 75 or more. |
| `blocking` | At least one `blocking` finding with confidence 75 or more. |
| `n/a` | The axis's activation predicate is false for this diff. State which predicate. |
| `not-run` | Applicable but could not be reviewed (no stated intent, app would not start). State why. Never counts as `pass`. |

A finding scored 0 (false positive or out of scope) counts toward no verdict. An axis reviewed
only in part (a linked ticket that could not be read, a visual comparison that could not run)
is never `pass`: with no finding at `should` or above it is `not-run`, and the reason names the
part that did not run.

Finding severity:
- `blocking`: a user, a consumer or data is harmed if this merges.
- `should`: a real defect or debt with bounded harm; fix in this PR unless the author says why not.
- `nit`: optional. Only for axes that allow it (see each axis).

Severity follows the harm, never the paperwork. A case the stated intent does not mention
is graded by what happens to the user or the data when it occurs: a user sent to the wrong
place, a stuck state or a lost write is at least `should` even when no requirement names the
path.

Scope: a finding is in scope when the diff adds, changes, or newly bounds or exposes the code
path it describes. "Pre-existing" applies only to a path the diff left untouched.

## Evidence bar (all axes)

- Every finding quotes the code or document it rests on, with `file:line`.
- A behavioural claim ("this leaves stale state", "this path writes twice") may be `blocking`
  or `should` when it was reproduced, or when the whole function was read and the finding
  states a concrete scenario: the steps or inputs, and the state the user or the data ends
  in. Without either, it is phrased as a question and capped at `nit`. Wording a scenario as
  a question does not lower its severity.
- A claim of absence ("no caller handles X") names the search scope and the command used.
- A rule cited from a document is checked against the code's history (`git log -S`) when the
  document and the code disagree; documents go stale.

## Axes

### 1. intent (category `intent`)

Activation: always. `not-run` when no stated intent exists (empty PR body, no linked issue,
no description from the user, and commit messages that only name files).

Question: does the change do what was asked, all of it, and nothing else?

- Read the stated intent: PR body, linked issue or ticket (follow a ticket key or link
  through whatever tracker tool the host has), spec or design document the PR links, the
  user's description in local mode. Commit messages of the diff count as stated intent when
  nothing else exists.
- List each stated requirement and mark it done, partly done or missing in the diff.
- File one finding for every requirement marked partly done or missing; the tally alone is
  not a finding. A requirement covered by another axis's finding is still filed here, citing
  that finding.
- Flag scope creep: behaviour changes the stated intent does not mention.
- Severity: a missing requirement is `blocking`; a partly done one and unannounced scope are
  `should`.

### 2. completeness (category `completeness`)

Activation: the diff changes code that runs in production. `n/a` for tests-only, docs-only,
prototype or experiment code (say which).

Question: does the change hold up beside the happy path?

Check each that applies and name only the ones that applied:
- Values from outside (URL, query, form, API response, stored row): empty, zero, `'0'`,
  missing, duplicated, oversized, non-ASCII.
- Formats with a parser (HTML, URL, query, number, date, JSON) parsed with it, not a regex.
- Every failure path ends in a decided state, distinct from empty and loaded; locks, timers
  and mounted roots released on failure; the user can retry.
- Derived values (counts, flags, caches) recomputed or dropped when their source changes.
- A late async answer is applied only while its request is still current.
- Re-entry: for every state the change stores (browser storage, cache, cookie, row) and every
  external call it makes, walk each way the code is reached again and name the state it ends
  in: back/forward restore from the page cache (scripts do not run again), a second tab,
  arrival through a different path than the intended one, a retry after partial success, and
  a late result that lands after a timeout was reported.
- A check and the write it guards are one step.
- An unknown outcome after a timeout is reconciled, not retried blindly.
- Every external wait has a deadline shorter than its caller's.
- Boundary patterns (origin, host, path) are anchored; outside paths are confined.
- Interactive UI has a name, role, state, focus management and reduced motion.

Severity: data loss, double charge or a stuck state is `blocking`; the rest `should`.

### 3. functional (category `bug`)

Activation: always when code changed.

Question: will the changed lines misbehave at runtime?

- Read the changed lines plus enough of the enclosing function to know its inputs.
- Real bugs only: wrong condition, wrong variable, off-by-one, unhandled `null`, wrong
  await, broken contract with a caller.
- Skip anything a linter, typechecker or existing CI step catches.

### 4. tests (category `tests`)

Activation: the diff changes logic (not only markup, styles, copy or config).

Question: would a regression of this change be caught?

- A business rule, a boundary contract (request/response shape, persisted row, emitted event)
  or easy-to-get-wrong branching added in the diff has a test that fails when it is removed.
- Tests that touch time use fake timers; no real sleeps or raised timeouts.
- Tests assert behaviour, not class names, DOM structure, call order or mock call counts
  (unless the call is the contract).
- Fixtures are fictional.
- Visual, layout and copy changes do not need a test; do not ask for one.

Severity: an untested business rule or contract is `should`; a test that cannot fail is
`should`; style of tests is `nit`.

### 5. rules (category `claude-md`)

Activation: always.

Question: does the change follow the instructions that govern each changed file?

- Read the host instruction files that apply to each changed file (global, repository and
  nested CLAUDE.md or AGENTS.md) and every file they import or index as policy.
- Flag only a rule that is quoted verbatim from one of those files and that the diff breaks.
- A policy outranks existing code: matching the surrounding code is not a defence.

Severity: as the broken rule implies; never above `should` for pure style.

### 6. architecture (category `architecture`)

Activation: the diff adds or changes a module boundary, an exported surface, a dependency,
a data flow between layers, or more than one module.

Question: does the change sit in the right place and keep the boundaries intact?

- Dependency direction: lower layers do not import higher ones; experiment code is never
  imported by production code.
- Deciding is separated from doing: logic in pure functions, effects at the edge.
- An existing utility, component or service already does this; the diff duplicates it.
- A changed exported surface (export, response shape, persisted row, event, config key,
  route): list every consumer and say whether each still works. Report "N of N checked".
- Use `git log -p`, `git blame` on the touched regions and past PR comments on these files
  as evidence of documented intent. A change that contradicts recorded intent is a finding.

Severity: a consumer broken by a changed surface is `blocking`; misplacement `should`.

### 7. semantic (category `semantic`)

Activation: always when code or docs changed.

Question: does every name and every sentence still say what the code does?

- Names, types and signatures match behaviour after the change.
- A comment, doc comment, README, API description or error message the change made false is
  corrected in the same diff.
- When the meaning of a value or response changes (a 404 now means "moved", a flag now means
  its opposite), every reader of it is updated. List the readers.
- Comments that restate code, or describe the change instead of the code, are `nit`.

### 8. security (category `security`)

Activation: the diff touches any of: authentication or authorization, input from outside,
an HTML/SQL/shell/eval sink, secrets or credentials, file paths from outside, outbound
requests to a user-supplied target, permissions, personal data, model input or output.
Otherwise `n/a`.

Question: can an outsider make this do something it should not?

- Every entry point validates, then authenticates, then authorizes, each time.
- Untrusted content (user input, fetched pages, tool or model output) reaches a sink only
  encoded for that sink.
- No secret, token or personal data in code, logs, fixtures or client bundles.
- Personal data is masked before it is stored, logged or sent to a model.

Severity: an exploitable path is `blocking`. Hardening with no reachable exploit is `should`.

### 9. maintainability (category `maintainability`)

Activation: always when code changed.

Question: will the next person be able to change this safely?

- Over-engineering: an abstraction with one user, an option no caller passes, a
  configuration layer for a single value, speculative generality.
- Refactoring debt the diff adds: copy-pasted logic, a function or component that now does
  two jobs, a boolean parameter that switches behaviour.
- Product direction: when the stated intent or linked document names a direction, the change
  does not build against it. Without such a source, skip this item; never guess the vision.

Severity: `should` at most; `nit` allowed.

### 10. ux (category `ux`)

Activation: the diff changes rendered UI (components, templates, styles) AND the app can be
started locally or a preview URL exists. UI changed but nothing can run: `not-run`.

Question: does the screen look and behave as intended?

- Screenshot first: capture the affected screen before reading the UI code, at a desktop
  width and at 390px (320px for overlays), after animations settle.
- Hand the screenshots to the design axis when a design source exists.
- For removed or moved elements, check the jobs they did: live regions, fallbacks for
  unknown values, layout anchors.
- New dialogs and popovers have an accessible name and a viewport-bounded width.

Severity: broken or unreachable UI is `blocking`; visual drift `should`; polish `nit`.

### 11. design (category `design`)

Activation: the diff changes rendered UI. The code checks run without the app; the visual
comparison needs a design source and the ux axis's screenshots. Without them the axis ran in
part (see *Verdicts*): its findings still count, but it is never `pass`.

Question: does the UI match the visual design, in what renders and in how the code says it?

- Design source: a design-tool link or exported spec in the stated intent, including the
  linked ticket (design links usually live there, not in the PR body). Read its values
  (spacing, size, radius, colour, typography, breakpoints) as numbers; never guess a value.
- Visual comparison: rendered measurements and screenshots against those numbers, per
  changed element.
- Code expression: colours, spacing, radius, typography, shadows and breakpoints use the
  repository's design tokens or theme utilities, and existing design-system components are
  used instead of hand-built equivalents. A literal is acceptable only where no token
  exists. Report the count of literals versus token uses in the changed files.
- Pixel-equal output written as hard-coded literals is a finding, not a pass.

Severity: a screen that does not match the design in layout or hierarchy is `blocking`;
value drift and literals where tokens exist are `should`; sub-pixel drift `nit`.

## Never a finding

- Pre-existing issues the diff did not touch.
- What a linter, typechecker or existing CI step catches.
- Style nitpicks no governing instruction names.
- Intentional changes that look odd in isolation (refactors, deletions) when the intent
  explains them.
- A warning silenced in code (lint-ignore and equivalents). A defect on the silenced line is
  still a finding on its own axis.
