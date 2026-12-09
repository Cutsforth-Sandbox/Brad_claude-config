---
name: pr-review
description: The "PR Review [Number]" request, expanded — summarize a PR in plain language, plan the reviews and tests that best assess it in an efficient order, and present that plan for approval before running anything.
argument-hint: "[PR number]"
disable-model-invocation: true
---

# PR Review $ARGUMENTS

> PR $ARGUMENTS: Analyze and summarize, and make suggestions for the types of review or test that could best assess this PR: <PR URL> Be sure to verify any unverified assertions and assumptions.
>
> Once all the reviews and tests that would benefit are determined, establish an execution order that will be most efficient and reduce unproductive redundancy. Prioritize testing that you can do on your own and which is high value (If a test that needs me is high value, that is fine). If the results of one test would reduce the usefulness of a subsequent test, keep that in mind. We want to be as thorough as we can on the first round of review and not rely on multiple rounds for maximum efficiency.
>
> Present a summary of the PR (What the originating ticket is doing and the changes this PR Makes) in plain, understandable language (I may not have jargon context) and the test/review plan to me for approval before execution

## How to apply

- PR URL: replace `<PR URL>` in the request above with the PR's URL.
  - No argument given: ask the user for the PR number first.
  - `$ARGUMENTS` is already a PR URL: use it as-is.
  - Otherwise: run `gh pr view $ARGUMENTS --json url -q .url` in the current directory. If that fails (not in a git repo, no GitHub remote, or gh cannot pick one), ask the user for the repository as `owner/name` before doing anything else, then run `gh pr view $ARGUMENTS --repo <owner/name> --json url -q .url`.
- Deliverables: a plain-language summary covering both what the originating ticket is for and what this PR changes (no assumed jargon; explain terms the user may not know), the reviews/tests that would benefit, verification of the PR's unverified assertions and assumptions, and an efficient execution order with redundancy removed.
- Ordering: put high-value tests you can run alone first; high-value tests needing the user are fine. Where one test's result would make a later one less useful, order or drop accordingly.
- Make the first round exhaustive: plan to surface every finding in round one rather than leaving any for later rounds.
- Stop after presenting; run none of the reviews or tests until the user approves.
