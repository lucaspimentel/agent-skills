---
name: review-pr
description: "Review a pull request for issues and feedback."
argument-hint: "[findings|fix|post]"
disable-model-invocation: true
---

Review a pull request and provide actionable feedback on the changes.

## Modes

The skill has three modes, selected by an optional argument:

- `findings`: display review findings only; never modify code or post to GitHub
- `fix`: display findings, then apply selected local fixes as commits
- `post`: display findings, then post selected review comments to GitHub via `gh api`

If no argument is provided, run the Findings Phase first, then use `ask_user_question` / `AskUserQuestion` to ask whether to `fix`, `post`, or `stop`.

## Review Steps (all modes)

1. Resolve the repository (`owner/repo`), PR number, and head branch/SHA with `gh pr view`. When reviewing inline (not delegating), also fetch the full diff with `gh pr diff`. If the diff is empty, stop and tell the user.
2. Skip generated/vendored files: lock files (`*.lock`, `package-lock.json`, `yarn.lock`), `*.designer.cs`, auto-generated code, vendored dependencies.
3. For large PRs, prioritize the most-changed files first.
4. When the local checkout matches the PR (same repo and head commit), read surrounding code and grep callers and tests to catch issues outside the diff hunks; otherwise fall back to PR metadata and diff.
5. Review against: correctness, security, contracts/backwards compatibility, test coverage, PR intent/scope alignment, and design/architecture (duplication, over-engineering, wrong abstraction, dead code).
6. Focus on actionable issues, not positive feedback.

## Delegation

When the host provides a subagent delegation tool, delegate the Findings Phase to a subagent instead of reviewing inline. Resolve the repository (`owner/repo`), PR number, and head branch/SHA from Review Steps step 1 first (do not fetch the full diff in the parent context) so the dispatch can name its target and later flows have the head SHA. Try dispatch targets in this order, skipping any that a prior dispatch error already ruled out; fall back to an inline review under Review Steps only when no rung applies.

1. A reviewer agent: one whose role is code review (in pi's subagent extension: `reviewer`).
2. A read-only agent: an unknown-agent error lists the available agents; pick one whose toolset is restricted to read-style tools and includes read-only GitHub access (in pi's subagent extension: `scout`).
3. Any remaining listed agent, even one with write tools: the dispatch task's read-only rule is then the only guard, so state it prominently.
4. No delegation tool: run the Findings Phase inline yourself.

### Dispatch task

Subagents run in isolated context, so the dispatch must be self-contained. Include:

- The repository (`owner/repo`) and PR number, an instruction to fetch the PR details and diff itself with its read-only gh tool, and an instruction to report an empty diff and stop.
- The read-only rule: review only, no file modifications, no git mutations, and no writes to GitHub (never `gh api` writes or review posting).
- The review rules from Review Steps: the generated/vendored skip list, large-PR prioritization, local callers/tests lookup when the checkout matches the PR, and the full review criteria.
- The full findings contract from the Findings Phase section, restated: severity emoji labels with their definitions, sort order, header plus rationale/fix format, and the no-issues outcome.

### Presenting the result

Relay the subagent's findings verbatim: they are the review output, not raw material to rewrite. Check them against the findings contract before presenting, and repair missing required elements inline if needed (for example, missing severity labels). Everything after the Findings Phase is always yours: mode selection, `ask_user_question` / `AskUserQuestion`, Fix Flow, and Post Flow are never delegated.

## Findings Phase (always run first)

- Display all review findings in CLI output only.
- Label each issue with a severity emoji: 🔴 CRITICAL, 🟠 HIGH, 🟡 MEDIUM, 🟢 LOW.
- Sort findings by severity (most critical first), then by file path and line number:
  1. 🔴 **CRITICAL**: Security vulnerabilities, data loss, crashes
  2. 🟠 **HIGH**: Logic errors, bugs, incorrect behavior, broken callers, contract or backwards-compatibility breaks
  3. 🟡 **MEDIUM**: Performance issues, missing error handling, test gaps, PR intent/scope mismatches, design/architecture issues (duplication, over-engineering, wrong abstraction, dead code)
  4. 🟢 **LOW**: Minor improvements, readability/style suggestions
- Format each issue as a one-line header (`<emoji> <SEVERITY> file_path:line_number: <short summary>`) followed by 1-2 lines explaining why it is an issue and suggesting a concrete fix (note `(deleted line)` when the line exists only on the base side).

If no issues were found, say so and stop regardless of mode.

## After Findings

Behavior after the Findings Phase depends on the mode:

- **`findings` mode**: stop here.
- **`fix` mode**: continue to "Fix Flow" below.
- **`post` mode**: continue to "Post Flow" below.
- **No mode argument**: use `ask_user_question` / `AskUserQuestion` with options `fix`, `post`, `stop`. Then run the corresponding flow (or stop).

## Fix Flow

DO NOT post any comments to GitHub in this flow.

### Step 1: Verify Branch and Working Tree

Verify the local checkout's `HEAD` matches the PR's `headRefOid` (`git rev-parse HEAD`) and the working tree is clean. If not, stop and tell the user.

### Step 2: Select Issues

Use `ask_user_question` / `AskUserQuestion` to let the user pick which issues to fix. For 1 issue, ask a yes/no question (2 options); for 2 or more, use multi-select prompts of 2-4 options each (grouping up to 4 questions per call, avoiding a 1-option remainder such as 4+1 by splitting as 3+2). If none are selected, stop.

### Step 3: Apply, Verify, and Commit

Work through each selected issue in severity order (most critical first):

1. Make the code change.
2. Run relevant tests or build checks to verify the fix; if verification fails, fix the failure or ask the user instead of committing broken code.
3. Stage and commit the change following the `git-commit` skill.

Skipped issues are not touched.

### Step 4: Final Summary

If any changes were committed, show a summary listing:
- Issues fixed, with the commit subject for each
- Issues skipped

If no changes were made, no summary is needed.

## Post Flow

### Step 1: Deduplicate Against Existing Comments

Fetch existing PR review comments, conversation comments, and review bodies (`pulls/N/reviews`), and exclude any findings already raised on the PR. Note skipped duplicates in CLI output.

### Step 2: Select Findings to Post

Use `ask_user_question` / `AskUserQuestion` to let the user pick which remaining findings to post (recommend omitting `🟢 LOW` nits unless wanted). For 1 finding, ask a yes/no question (2 options); for 2 or more, use multi-select prompts of 2-4 options each (grouping up to 4 questions per call, avoiding a 1-option remainder such as 4+1 by splitting as 3+2). If none are selected, stop.

### Step 3: Submit Review

Post all selected findings in a single review via `gh api`:

- Endpoint: `repos/OWNER/REPO/pulls/PR_NUMBER/reviews`
- ALWAYS use `event: "COMMENT"`
- NEVER use `REQUEST_CHANGES` or `APPROVE`; human review is required
- Set `commit_id` to the PR head SHA
- Include footer in review `body`: `"\n\n---\n*Review by an AI agent*"`
- Check `gh pr diff` when mapping findings: place diff-hunk findings in `comments[]` with `path`, `line` (with `start_line`/`start_side` for multi-line ranges), `side` (`RIGHT` for additions/context, `LEFT` for deletions), and `body`
- Roll any off-diff findings (such as broken callers, missing tests, or cross-file architecture issues) into the top-level review `body` above the footer, since GitHub rejects inline comments outside the diff with HTTP 422

### Comment body guidelines

- Reference code directly with `file_path:line_number`
- Explain why something is an issue, not just what
- Suggest a concrete fix when possible
