# Changelog

What changed in the factory package, newest first, one entry per merged pull request. Each heading is the version the installer records in a repo's `.claude/factory/VERSION`: the package's commit and date when the PR merged. To see which entries a repo is missing, compare its `VERSION` with these headings.

## `1f36612 2026-12-09` · Client-side review ([#9](https://github.com/bholdman/code-factory/pull/9))

Review bots kept finding client bugs after every factory reviewer had passed. On StockHaus PR #50 they found:

- a cancelled draft that came back when a dialog opened by itself;
- state copied from props that missed a repeated `null` after a refresh;
- a maximum-length value that overflowed its card at 390px;
- an error message placed inside a row that the refresh removed.

The server side had been traced thoroughly; the client hadn't.

- **Rulebook:** new rules §2.6 (client state transitions), §2.7 (messages and focus), §2.8 (data extremes) and §5.9 (client state tests). Existing numbers are unchanged.
- **New `factory-reviewer-diff`** (Opus, or the strongest model for size M or larger): a fresh-eyes reviewer.
  - It sees only the diff: not the plan, the builder's report or earlier findings.
  - It asks, hunk by hunk, what input, action sequence or server response breaks each line, and reports only findings with a concrete failure path.
  - It runs with `factory-reviewer-code` in every round and after the PR opens.
- **Code reviewer:** traces client state against events (§2.6, §2.7). Its report gains a **Client state** section, and **Failure modes** now covers the client as well as the server.
- **UI reviewer:** a data-extremes pass (§2.8). It enters the longest allowed values, unbroken, screenshots them at 390px and desktop width, reaches every empty state, and reports them under **Extremes checked**.
- **UX reviewer:** must run the app when it can start, and walks the state transitions. A "code only" review must quote the command that failed. Its default model is now Opus.
- **Builder:** handles every event that should reset each piece of state. Where the repo has no DOM test library, the decision logic goes in pure helpers with unit tests. Each new text field is checked at its maximum length at 390px, and the report gains a **Browser check** line.
- **Orchestrator** (`build.md`, `conventions.md`):
  - It relaunches a UI or UX review once if it read only the code when the app could start.
  - Reviewers that start the app get a worktree that's already prepared, and their own port.
  - The builder's deviations stay out of the diff reviewer's brief.
  - UI and UX reviews of a new or reworked flow run on the strongest model.
- **Plan template:** "Risks and edge cases" asks for each new component's state and the events that reset it, and each new input's maximum length.
- **Replay:** the new reviewers flagged all four PR #50 bugs from its round-1 diff.
- **Upgrade note:** if your repo has its own `.claude/rules/audit-rulebook.md`, the installer leaves it alone, so merge in §2.6–§2.8 and §5.9 by hand. Agents cite these rules by number. If your copy already uses those numbers for its own rules, move yours to the next free numbers. The next `/factory:retro` can retire `## Factory lessons` entries that the new rules now cover.

## `221f8cc 2026-12-09` · Secrets in library and runtime errors ([#8](https://github.com/bholdman/code-factory/pull/8))

On StockHaus #6 (PR #48), two security review rounds passed a Square client that leaked its access token. A token with a trailing newline makes Node's fetch throw an error that quotes the header value, and the client logged and re-threw that message.

- **Security reviewer:** traces every secret to every sink, including errors raised by libraries and the runtime (fetch/undici, pg, Node). New **Prove it** rule: a "can't leak" claim needs a run with malformed values and injected failures, or it is marked unverified. New **Later rounds** rule, and an **Evidence** line for each secret path.
- **Code reviewer:** a **Caught errors** check under failure modes.
- **Builder:** tests a malformed secret, and a dependency error whose message contains the secret.
- **Rulebook:** §4.3 now covers library and runtime errors. New §5.8, secret paths tested with bad values (High).
- **Build rounds:** later rounds also re-run any reviewer whose area the fix touched, briefed to re-check the whole flow, after the PR opens as well.

## `ca4f120 2026-11-19` · Keep it simple ([#7](https://github.com/bholdman/code-factory/pull/7))

A request for a flag-gated page was built as a gate on every controller: 63 files and 24 specs, where 15 files and no spec changes would have done. Nothing told the planner or builder to prefer the small version or to show the cost before choosing.

- **`conventions.md`:** new "Keep it simple" section:
  - Take the simplest approach that meets the criteria, never at the cost of security or required behaviour.
  - Look for the one place the code already sends everyone.
  - Count the cost in files, changed tests and new mechanisms.
  - Say so before a choice makes the work significantly bigger.
  - Put each option's size in the question.
- **Plans:** keep the scope fence small. When options differ in size, state what each costs, and make a choice that raises the work an open question.
- **Builder:** a plan that takes significantly more than it describes is BLOCKED, with both versions and what each costs.
- **`/factory` router:** names the rule for every mode.

## `ce8a9e5 2026-11-17` · `/factory:retro` ([#5](https://github.com/bholdman/code-factory/pull/5))

The factory has no memory between runs, so a lesson reaches the next build only if someone writes it down. #4 merged before this commit arrived; this PR carries it.

- **New command `/factory:retro`:**
  - It collects factory issues closed since the last retro: their comments, PR reviews and plan changes after approval.
  - It opens a `factory/retro-<date>` PR that adds lessons to `## Factory lessons` in CLAUDE.md, under Planning, Building and Review. A lesson goes in the team rulebook instead only if the repo already has one.
  - `--since`, `--last` and `--dry-run` options.
- **New agent `factory-retro-analyst`** (Fable, relaunched on Opus):
  - For each finding, it records where the finding was caught and the earliest stage that could fairly have caught it.
  - It keeps a lesson only when two issues show it, or one shows a late blocker or major.
  - It also lists suggestions for the factory package.
- **Lessons are read:** by the plan writer, the builder and the code reviewer, each from its own subsection.
- **Wiring:** the router, setup's file check and `claude-md-snippet.md`. The README gains "Learning from past builds".

## `6858fc1 2026-11-13` · Batch planning examples ([#4](https://github.com/bholdman/code-factory/pull/4))

- **README:** "Batch examples" under "Planning: with you or in batch":
  - the commands;
  - how batch differs from planning one issue with you;
  - what to do after a batch run;
  - how build gates order dependent stories.

## `23440ef 2026-11-11` · Plan on Fable ([#3](https://github.com/bholdman/code-factory/pull/3))

- **`factory-spec-writer`** runs on Fable.
- **Fallback:** when a subagent's model isn't available or is rate-limited, the command relaunches it on the next model down (Fable, then Opus, then Sonnet) and reports it.
- **`/factory:plan` and `/factory:design`:** ask for Fable in their frontmatter. Design runs in the session, not a subagent.
- **README:** model notes and the optional `fallbackModel` setting.

## `5103e4f 2026-11-11` · Installer ([#2](https://github.com/bholdman/code-factory/pull/2))

- **New `scripts/factory-install.sh`:** installs the factory into a repo, or updates one that has it.
  - Factory files are replaced. Repo files (`settings.json`, the board workflow) are added when missing and never overwritten.
  - `--check`, `--prune` and `--force` options. A file with uncommitted edits is protected.
  - Records `.claude/factory/VERSION`.
- **New `scripts/test-factory-install.sh`:** runs the installer against throwaway repos.
- **README:** "Updating a repo that already has the factory".
- **`build.md`:** finishes an interrupted post-PR fix round before taking new findings.

## `f503c88 2026-11-11` · Popups, review after the PR opens, failure modes ([#1](https://github.com/bholdman/code-factory/pull/1))

Of 27 past builds, 18 PRs took more commits after they opened, mostly fixes from review bots and humans, with no factory review and no trace on the issue.

- **Asking a human:** every question in a session goes through the popup, with suggested answers and the recommendation first. Unattended runs put the question on the issue. A blocked build asks in the session, records the answer and carries on.
- **After the PR opens:** each finding is verified, then fixed through the builder with a failing test first. The fix is reviewed and recorded as `## Factory review — after PR, round N`, and the PR body is kept true.
- **Builds:**
  - An interrupted build resumes.
  - Certainly-right minor findings get one tidy pass.
  - `factory:in-review` is removed when the PR merges.
- **Review:**
  - The code reviewer traces each changed entry point (twice, out of order, concurrently, failing halfway), with matching rulebook rules §2.3 and §5.5.
  - Size M+ and risky changes get the strongest model.
  - A small screen change gets one frontend reviewer.
  - The UX reviewer runs the app when it can start.
  - Reviewers test only the areas they touch; the approver runs the full suite once.
- **Plans and PR bodies:**
  - Plans gain "Human steps" and "Changes after approval", and write open questions as choices.
  - PR bodies gain human steps, deviations and "How to verify by hand".
- **Environment:** a `Factory worktree prep:` setting, a service check before each test run, and a rule to treat mass failures as the environment first.
- **Status, audit, guard:**
  - `/factory:status` flags merged PRs whose issue is still open and leftover labels.
  - `/factory:pr-audit` lists commits after the last factory review.
  - The guard hook blocks `refs/heads/<branch>` push targets.

## `df8f6ae 2026-10-19` · Design options as a Design artifact

Committed directly, before pull requests.

- **`/factory:design`:** draws the options on a Design artifact in Claude and snapshots the chosen option from the canvas's files. Claude Design tools and a printed brief are fallbacks.
- **New `Factory design system:` setting.** The plan's Design section moves right after Steps.

## `4a7f6ce 2026-10-19` · Initial release

- The `/factory:*` commands: setup, plan, design, build, pr-audit and status.
- The spec-writer, builder, reviewer and approver agents.
- The audit rulebook, the guard hook and the kanban board workflow.
