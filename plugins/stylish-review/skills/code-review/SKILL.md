---
name: code-review
description: Use when the user wants their changes reviewed, a PR or a local diff, either walked through finding by finding (apply, modify, defer, dismiss) or scored per review axis without interaction. Auto-detects the PR for the current branch, falls back to the local diff. Trigger phrases include "review my changes", "review my PR", "check my diff", "walk me through the review", "go through findings one by one", "interactive review", "score this PR", "review scorecard".
argument-hint: "[PR-number] [--local] [--base <rev>] [--report]"
tools: Bash, Read, Edit, Glob, Grep, AskUserQuestion, TaskCreate, TaskUpdate, Agent
---

## Agent compatibility

For Codex, apply these mappings throughout this workflow:
- Read applicable global, repository, and nested AGENTS.md instructions instead of assuming ~/.claude/CLAUDE.md exists. Review only rules that govern each changed file. Keep the existing `claude-md` category tag for compatibility; it means host instruction compliance.
- Use available subagent tools and host-selected models; Haiku and Sonnet are Claude examples, not required models. Bound concurrency to the host limit. If delegation is unavailable, run the same review roles sequentially and disclose that execution mode.
- TaskCreate, TaskUpdate, and TaskList refer to a finding ledger. If those tools are unavailable, persist the ledger as JSON under the target repository's Git metadata directory: resolve it with `git rev-parse --git-path stylish-review/findings.json`. Store the repository, base and head revisions, stable finding IDs, evidence, scores, proposed fixes, status and user decisions. Update after each decision. Read it on resume and revalidate evidence against the current files; do not blindly reuse stale patches.
- The “no report file” rule below applies to narrative reports, not this private ledger. Report the ledger path and deferred IDs at wrap-up. No cross-session persistence may be claimed without a durable ledger or host task storage.
- Asking a question is a blocking workflow step: never interpret a timeout or missing reply as Apply, Dismiss, or permission.


This skill is shared by Claude Code and Codex, through native plugins or the skills CLI.
Use the host's available tools for shell commands, file reads, edits, and user questions.
Tool names in this document describe capabilities; do not call tools that the host does not expose.
If a question tool is unavailable, ask in conversation and wait for the answer before dependent actions.
Respect the host's instruction hierarchy and the user's existing authorization.
In Codex, follow applicable AGENTS.md instructions; in Claude Code, follow applicable CLAUDE.md instructions.
Resolve bundled files relative to the directory containing this loaded SKILL.md, even when the target repository is elsewhere.
Claude slash-command examples are examples of user intent. In Codex, invoke the discovered skill by its name; for cross-skill steps, load the named sibling skill if available.
If a required sibling skill is missing, report the dependency rather than inventing its instructions.

# Code Review

Review a diff (PR or local) along the axes defined in `rubric.md` (bundled next to this file), give a verdict per axis, and then either walk the user through every finding with an apply/modify/defer/dismiss decision (default) or stop at the scorecard (`--report`).

Every finding is kept regardless of confidence score. The score informs the user's decision; it never filters.

## Step 1 — Detect input mode

Parse the invocation arguments:

- A numeric token → **PR mode** with that PR number. Fetch the diff via `gh pr diff <N>`.
- `--local` → **local mode** (skip auto-detection).
- `--base <rev>` → local mode against that revision.
- `--report` → **report mode**: run Steps 1–6, print the scorecard and the findings, and stop. No tasks, no questions, no edits.
- Otherwise auto-detect:
  1. Check that `gh` is installed and the working directory is inside a GitHub repo. If either check fails, fall back to local mode silently.
  2. Run `gh pr view --json number 2>/dev/null`. If it returns a number → **PR mode** with that number.
  3. If no PR is found → **local mode**.

For local mode without `--base`, detect the base branch by trying `main`, then `master`, then `develop`, in that order. Use the first one that exists locally or on the remote (`git rev-parse --verify <name>` or `git rev-parse --verify origin/<name>`). If none exist, ask the user which branch to diff against (report mode: stop and say so).

The local diff covers the working tree, not only commits: `git diff $(git merge-base <base> HEAD)` (committed, staged and unstaged changes since the merge base), plus each untracked file from `git ls-files --others --exclude-standard`, reviewed as a new file.

In PR mode the diff and the files reviewers read must come from one commit. Read `headRefOid` (`gh pr view <N> --json headRefOid`), take the diff with `gh pr diff <N>`, then read `headRefOid` again; if it changed, repeat until two reads agree, and use that SHA for the rest of the review. Reviewers read the files in the working tree, so compare the SHA with `git rev-parse HEAD`. When they differ, ask whether to check out the PR (`gh pr checkout <N>`) or stop; after a checkout, compare `HEAD` with the SHA again and, if they differ, start over from the first `headRefOid` read. Report mode does not ask: fetch the head from the repository `gh` resolved the PR in, not from `origin`, which may be a fork (`git fetch "$(gh repo view --json url --jq .url)" pull/<N>/head`), check that `FETCH_HEAD` equals the SHA (if not, the PR moved: start over), add a detached worktree at it in a temporary directory, review there, and remove that worktree at the end. When they match but the working tree has uncommitted changes, say so in the banner: reviewers read those changes too. Before printing the scorecard, read `headRefOid` once more; if it moved, say in the banner that the review covers the recorded SHA.

Print a one-line banner so the user can sanity-check the detected mode before the heavy work begins:

```
📍 PR #42 review mode (auto-detected)
📍 Local diff review mode (main + working tree, 12 files) · report only
```

## Step 2 — Pre-flight

Compute the diff and the list of changed paths.

- If the diff is empty, exit with `No changes to review.`
- If the diff exceeds ~5000 lines, warn the user and confirm before proceeding (report mode: proceed and note it in the output).

Gather, in the main agent:

1. **Instruction files.** Paths of the host instruction files that govern the changed files: the user's global file, the repository root file, and any nested file in a directory on the path of a changed file (CLAUDE.md in Claude Code, AGENTS.md in Codex; read both when both exist). Add every file those instruction files import (`@path`) or list as policy. Reviewers read these paths themselves.
2. **Stated intent.** PR mode: `gh pr view <N> --json title,body,closingIssuesReferences` and the issues or tickets it links (follow a ticket key or link through whatever tracker tool the host has; skip silently if none). Local mode: what the user said about the change. Always: the commit messages in the diff range. Save it as one text block.
3. **Design source.** Any design-tool link or exported spec found in the stated intent, including linked tickets.
4. **Run surface.** Whether the app can be started locally (a dev script the repository documents) or a preview URL exists for this change.
5. **CLI conventions** from the user's global instruction file (for example `fd` over `find`, `rg` over `grep`). These travel with every subagent prompt.

Then decide each axis's activation from the predicates in `rubric.md`, using only the changed paths, the diff and items 2–4. Record, per axis, `active`, `n/a: <predicate>` or `not-run: <reason>`.

## Subagent dispatch conventions

Subagents inherit nothing from the user's instruction files by default. Every dispatch prompt in Steps 3 and 4 MUST include:

- **Absolute working directory** — the absolute path of the target repo. Especially important for monorepos where a directory name repeats in the path, which reads like a typo but is correct.
- **The diff command** and the changed paths.
- **The absolute path of `rubric.md`** and the names of the axes this subagent owns. The subagent reads the rubric itself; do not paraphrase it.
- **CLI tool conventions** from Step 2.
- **Strict output format** — end the prompt with "Return ONLY the JSON, no prose."
- **Absolute paths only** — never relative paths inside subagent prompts.

Build this block once after Step 2 and prepend it to each subagent prompt.

## Step 3 — Reviewer groups (parallel, Sonnet)

Dispatch every group that owns at least one active axis, in one message. A group whose axes are all `n/a` or `not-run` is not dispatched.

| Group | Axes | Also receives |
|---|---|---|
| A. Intent | `intent`, `completeness` | stated intent block |
| B. Correctness | `bug`, `tests` | — |
| C. Structure | `architecture`, `maintainability` | stated intent block; may run `git log -p`, `git blame` on touched regions and read past PR comments on the modified files (`gh pr list --state merged`, `gh pr view <N> --comments`), excluding the PR under review |
| D. Rules and meaning | `claude-md`, `semantic` | instruction file paths from Step 2 |
| E. Security | `security` | — (only when the security predicate holds) |
| F. Screen | `ux`, `design` | design source, run surface (only when UI changed) |

Group F starts the app or opens the preview itself, captures screenshots before reading UI code, and shuts down anything it started. When the app cannot run, it reports `ux` as `not-run` and still reviews the `design` code checks; `design` then ran in part (`rubric.md` → *Verdicts*) and is never `pass`.

Each group returns:

```typescript
type GroupResult = {
  verdicts: Array<{
    axis: string;                     // a category tag from rubric.md
    verdict: "pass" | "concerns" | "blocking" | "n/a" | "not-run";
    reason: string;                   // one sentence; for n/a and not-run, the predicate or cause
  }>;
  findings: Array<{
    file: string;                     // path relative to repo root
    line_range: string;               // e.g. "42-47"
    category: string;                 // the axis tag from rubric.md
    severity: "blocking" | "should" | "nit";
    description: string;              // one paragraph
    evidence: string;                 // quoted code or document snippet with file:line
    reproduced: boolean;              // behavioural claim reproduced or whole function read
  }>;
};
```

A finding's verdict effect follows `rubric.md` → *Verdicts*. The group decides its own axes' verdicts; the main agent recomputes them after Step 4 (see Step 5).

## Step 4 — Verify each finding (parallel, Haiku)

For every finding from Step 3, dispatch one agent in parallel. It reads the relevant lines as they exist now, re-checks the evidence bar and the scope rule in `rubric.md`, grades the severity again from the harm (rubric → *Verdicts*, severity rules), and returns:

```typescript
type Verification = {
  score: 0 | 25 | 50 | 75 | 100;      // confidence the finding is real
  severity: "blocking" | "should" | "nit";
  harm: string;                       // one sentence: what happens to whom when it occurs
  validity_assessment: "seems valid" | "partially valid" | "questionable" | "likely false positive";
  suggested_fix: {
    before: string;                   // current code, just the lines that change
    after: string;                    // proposed code
    rationale: string;                // one short sentence
  } | null;                           // null only when there is no concrete change
};
```

Score rubric:
- **0** — False positive, or pre-existing under the scope rule in `rubric.md` (a path the diff left untouched).
- **25** — Might be real; could not verify.
- **50** — Real but low-impact in context.
- **75** — Real and likely to bite, or a rule quoted verbatim from a governing instruction file.
- **100** — Confirmed real and frequent.

A finding with `reproduced: false` whose claim is behavioural is capped at 50.

## Step 5 — Normalize and build the scorecard (main agent)

This step runs in the main agent: ordering and verdicts must be deterministic.

- Severity: use the verifier's `severity`. When it differs from the reviewer's, keep both in the finding and show the verifier's `harm` sentence.
- Dedupe: same `file`, overlapping `line_range` (or within 3 lines), same issue → keep the highest score, merge the others' evidence.
- Sort: severity (`blocking`, `should`, `nit`), then score descending, then `file` ascending, then the numeric start of `line_range` ascending.
- Recompute each active axis's verdict from its surviving findings per `rubric.md` → *Verdicts*, using the Step 4 scores. Keep `n/a` and `not-run` from Step 2 or the group, with their reasons.
- If more than 30 findings remain, ask: `View all`, `Top 30 only`, or `Abort` (report mode: keep all).

## Step 6 — Print the scorecard

```
🧭 Review scorecard — PR #42 (14 files)
| Axis            | Verdict  | Findings | Note |
|-----------------|----------|----------|------|
| intent          | concerns | 1        | requirement 3 of 4 missing |
| completeness    | blocking | 2        | |
| ...             |          |          | |
| ux              | not-run  | 0        | app did not start: <cause> |
```

Every axis appears, including `n/a` and `not-run`, with its reason. In report mode, follow it with the sorted findings (axis, severity, score, file:line, description, suggested fix) and stop.

## Step 7 — Bulk task creation

For each finding, call TaskCreate with:

- **subject** — `[sev/score] file:line — short description` (keep under ~80 chars)
- **description** — axis, severity, original description and evidence, validity assessment, suggested fix (before/after with rationale) or "no actionable fix"
- **activeForm** — `Reviewing <axis> finding in <file>`

Tasks start as `pending`.

## Step 8 — Sequential walkthrough loop

Iterate the tasks in Step 5 order. For each task:

1. `TaskUpdate(taskId, status: in_progress)`.
2. Display: axis, severity and score; the description and evidence; the validity assessment; the suggested fix as a before/after diff in fenced code blocks.
3. Ask (single-select). With a suggested fix, 4 options:
   - **Apply** — Apply the suggested fix as-is.
   - **Modify and apply** — The user tweaks the fix first.
   - **Defer** — Leave it for later.
   - **Dismiss as false positive** — The finding is wrong.

   With `suggested_fix: null`, 3 options: **Write a fix** (the user describes the change; build the before/after from it, then continue as Modify and apply), **Defer**, **Dismiss as false positive**.
4. Branch:
   - **Apply** — Re-read the file (line-shift guard), Edit with the before/after, `TaskUpdate(completed)`.
   - **Modify and apply** — Ask what to change, build the revised before/after, Edit, `TaskUpdate(completed)`.
   - **Defer** — Leave the task `in_progress` and move on.
   - **Dismiss as false positive** — `TaskUpdate(completed, metadata: {dismissed: true})`.

### Line-shift guard

Earlier fixes in the same file may have shifted line numbers. Before any Edit:

1. Re-read the file region.
2. Verify the original `before` text still exists at the expected location.
3. If not, search the file for the `before` text by exact match. If found exactly once, use that location.
4. If found zero or more than one time, stop and tell the user the line shifted. Offer `Skip this finding` or `Open the file for manual edit` (print the path and line range).

Never silently apply an Edit when the location is uncertain.

### Multi-site fixes — never use `replace_all`

When the same fix applies to several identical occurrences in one file, perform one Edit per site, each with enough unique surrounding context to match exactly one location. Some sandboxes reject bulk replacements in repositories other than the session's own, and bulk replacements are harder to review.

## Step 9 — Wrap-up

```
🔍 Review complete
  ✅ Applied:   N
  🚫 Dismissed: M
  ⏸️  Deferred:  K  (still in TaskList)
```

Then reprint the scorecard with verdicts recomputed: an applied fix removes its finding; a dismissed finding no longer counts. Don't write any report file.

## Edge cases reference

| Case | Handling |
|---|---|
| Empty diff | Exit with `No changes to review.` |
| Diff > 5000 lines | Warn and confirm (report mode: proceed, note it) |
| > 30 findings after normalization | Ask: View all / Top 30 only / Abort (report mode: keep all) |
| `gh` CLI not installed | Silent fallback to local mode |
| PR head differs from `HEAD` | Ask to check out or stop (report mode: review in a temporary detached worktree) |
| PR head moves during the review | Diff and files stay on the recorded SHA; the banner says so |
| Uncommitted or untracked changes | Part of the local diff; in PR mode, named in the banner |
| No `main`/`master`/`develop` branch | Ask for the base (report mode: stop and say so) |
| No stated intent | `intent` is `not-run`; `maintainability` skips product direction |
| UI changed, app cannot run | `ux` is `not-run`; `design` reviews code checks only and is never `pass` |
| A group returns nothing | Its active axes are `not-run: reviewer returned no result`, never `pass` |
| Line shift makes Edit ambiguous | Stop, offer skip or manual edit |
| Same fix at multiple sites | One Edit per site; never `replace_all` |
| Cross-repo target | Absolute paths in every subagent prompt |
| User aborts mid-loop | Deferred items stay in TaskList |

## Why the design looks like this

- **Axes from a rubric file** — what to look for and when an axis applies live in one place that every reviewer reads, so a reviewer cannot drift into its own idea of "review".
- **Activation predicates** — an axis that does not apply is skipped and says why; one that applies but could not run says `not-run`. Neither is ever shown as a pass.
- **Grouped reviewers** — axes that read the same material share one subagent, which keeps the cost near the old five-reviewer pipeline while covering more axes.
- **One verification agent per finding** — scoring and the fix proposal read the same lines, so one pass does both.
- **Scores inform, never filter** — the user is the final judge in the walkthrough; report mode shows everything with its score.
