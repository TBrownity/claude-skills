# claude-skills

A personal collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills).

## Skills

| Skill | Description |
| --- | --- |
| [decide-together](decide-together/) | Plans a change by walking through the future implementation and settling every decision, edge case and blocker with you before any code is written. The result is a plan an agent can execute without further questions. |
| [implement-plan](implement-plan/) | Implements an agreed plan autonomously and end to end (tests, trimming with `trim-change`, full test run, self-review), and only interrupts for true showstoppers. Runs on Sonnet, since the plan already holds the hard decisions. |
| [implement-issue](implement-issue/) | Implements a Linear or GitHub issue from just its identifier, with effort scaled to the issue: a small fix gets a regression test and a commit, a larger issue is reviewed with `/merge-request-review` in an independent sub-agent and delivered as a pull request that only needs to be read and merged. |
| [merge-request-review](merge-request-review/) | Reviews the current branch against its target branch and writes a short review comment, ready for the pull request, covering correctness, security, performance, test coverage and the project's conventions. `implement-issue` runs it in an independent sub-agent. |
| [polish-ui](polish-ui/) | Builds or changes a user interface (web, desktop or mobile) so it needs no second round: designs it first, captures screenshots of every state, size and theme, and has a fresh sub-agent judge only the screenshots, fixing and re-capturing until a round finds nothing worth fixing. |
| [trim-change](trim-change/) | Makes a working change simpler and smaller: applies and commits the trims that keep the behavior, and hands larger refactorings and behavior cuts to you to decide. Runs inside `implement-issue` between the checks and the review. |

## Installation

On Windows, link the skill folders into your personal skills folder with PowerShell. Run this from the repository root:

```powershell
$skills = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force $skills | Out-Null
foreach ($skill in "decide-together", "implement-plan", "implement-issue", "merge-request-review", "polish-ui", "trim-change") {
    New-Item -ItemType Junction -Path "$skills\$skill" -Target "$PWD\$skill"
}
```

A junction needs no admin rights, and changes in the repository apply without reinstalling. To install a skill for a single project only, copy or link its folder into that project's `.claude/skills/` instead.

Each skill folder also contains a `.skill` file. It is the same skill packaged as a zip archive, e.g. for uploading in the Claude apps.

## decide-together

`decide-together` is based on [`agree-on-everything`](https://github.com/triskweline/skills/tree/main/skills/agree-on-everything) from [triskweline/skills](https://github.com/triskweline/skills) by Henning Koch, licensed under the MIT License. Its [LICENSE](decide-together/LICENSE) carries the copyright notices of both the original and the modified version.

Changes compared to the original (as of [`ea53bd2`](https://github.com/triskweline/skills/tree/ea53bd2c9ffdc037b7f203b8c86e3094f0fba371/skills/agree-on-everything)):

- Renamed from `agree-on-everything` to `decide-together`.
- Where possible, a sub-agent analyses the codebase and returns only the relevant code locations and candidate decisions, so the files it reads stay out of the long discussion.
- Every decision is phrased as a concrete question about the codebase as soon as it is added to the table.
- Fixed emojis for the decision states and a fixed column layout for the decision table. The whole table is printed only at the start, when decisions are added or dropped, every four or five settled decisions, on request and at the end. Other messages start with a one-line status of what changed.
- Decisions are presented as a *decision card* with a fixed structure (context, question, options, recommendation, closing line), always at the end of the message.
- Always at least two real options (`A`, `B`) plus `X` for something else. The recommended option is always `A`, and the recommendation states its actual strength (strong, normal, weak or none) instead of always being weak. In the question dialog, the recommended option is labelled `(Strongly recommended)`, `(Recommended)` or `(Weakly recommended)`.
- Rules that keep option codes stable: contiguous letters, codes never re-lettered, codes for sub-decisions (`2.1A`).
- A decision with a real trade-off, that is hard to undo or that others depend on gets a message of its own. Up to four small, independent decisions with a strong recommendation can share one dialog.
- A checklist to run before sending a decision card.
- Asking for agreement as a concrete yes/no question that names the decision and option code. Picking an option with a note that clearly refines it locks the decision right away, without asking again.
- After the first decision table, the skill asks how many questions you want. With fewer, it makes small decisions (strong recommendation, cheap to change later) on its own and marks them 🤖 in the table. With more, it also asks about details. You can change this at any time and reopen any 🤖 decision. The message that asks this always contains the whole table, right above the question. The answers themselves say what they mean, so you can choose without the table: discuss all decisions, fewer (listing each decision it would make on its own, with its pick), or more (listing the questions it would add). The dialog never refers to a decision by its bare number.
- Decisions can be answered with a click in a question dialog (in Claude Code: `AskUserQuestion`), which the original deliberately avoided. Where no such dialog exists, the plain-text card remains.

At the end, the skill writes a plan that stands on its own and suggests implementing it with [implement-plan](#implement-plan) in a fresh session (`/clear`, then `/implement-plan <plan>`), so the discussion isn't carried through every step of the implementation.

## implement-plan

Implements a plan on its own, from a feature branch through tests, trimming, a full test run and a self-review to a hand-off. It only interrupts for true showstoppers. It pairs with `decide-together`: settle every decision first, then let `implement-plan` implement them.

### Workflow for saving usage

Planning and design need the strongest model. Writing the code for a settled plan does not, and it makes up most of the tokens. So the work is split by model:

1. **Plan on Opus.** Run `/decide-together` in a session on Opus. It writes a plan that stands on its own.
2. **Implement on Sonnet.** Start a fresh session (`/clear`), switch it to Sonnet with `/model`, and run `/implement-plan <plan>`. That session works through the plan step by step, so the discussion from planning isn't carried through every turn.
3. **Escalate and review on Opus.** A step the Sonnet session can't finish goes to a sub-agent on Opus. The self-review runs on Opus, so a stronger model reads everything the cheaper one wrote.

The saving comes from the model: the bulk of the work runs on Sonnet. It relies on the plan: the session follows it literally, so the skill sends vague requirements back to `decide-together` instead of planning on the cheaper model.

By default, the steps are not handed to a sub-agent each. They run one after the other and build on each other, so a sub-agent per step would not be faster. Each would read the plan and the same files again, and lose what earlier steps learned about the code, while the context of one session is mostly read from the prompt cache at a fraction of the price. For a long plan whose steps touch separate parts of the code, a fresh context per step can still pay off, so the skill asks before it starts (see below).

### Origin and changes

`implement-plan` started as a copy of [`build-alone`](https://github.com/triskweline/skills/tree/main/skills/build-alone) in [triskweline/skills](https://github.com/triskweline/skills) by Henning Koch, licensed under the MIT License (see [implement-plan/LICENSE](implement-plan/LICENSE)). Changes compared to the original (as of [`ea53bd2`](https://github.com/triskweline/skills/tree/ea53bd2c9ffdc037b7f203b8c86e3094f0fba371/skills/build-alone)):

- Renamed from `build-alone` to `implement-plan`, because the skill works from a plan.
- Meant to run on Sonnet, while planning runs on Opus. The plan's decisions are final, plan locations are found by symbol rather than line number, and the context is kept lean (only the code that changes is read). After the harness summarizes a long run, the session reads the plan and the git state again.
- A step whose related tests keep failing goes once to a sub-agent on Opus, with a short brief of what was tried. The self-review sub-agent runs on Opus where the model can be chosen.
- Vague requirements, or plan steps that can't be carried out without more context, go back to `/decide-together`. That skill now writes each plan step so an agent can carry it out from the plan alone.
- References to `/agree-on-everything` now point to `/decide-together`. When given a plan from `decide-together`, the skill reads it first.
- Tests and linters run with quiet output that lists only failures, so their logs don't fill the context for the rest of the run.
- The skill tracks its progress in Claude Code's task list, one task per plan step plus trimming, checks, self-review and hand-off. Without a task list, it prints a progress line like `▰▰▰▱▱▱ 3/6 Run all checks`.
- Before it starts, the skill asks four questions in one dialog: which checks to do (any of adding tests, running all linters and a self-review, picked independently), whether to run the full test suite at the end or only the new tests and the existing tests related to the change, whether to trim, and how to commit (per task, per logical change, in a single commit, or not at all; each option previews the commits it would create; without commits, the preview refers to the per-logical-change one). For the checks and the test run, it recommends by the size of the change. Each recommendation states its strength: `(Strongly recommended)`, `(Recommended)` or `(Weakly recommended)`. Steps left out are skipped for the rest of the run.
- Before these four questions, the skill asks in a dialog of its own how to split the steps of the plan, each option with its upside and its downside in one sentence each: all in one session (cheapest, later steps know what earlier ones found out, but later steps get less attention as the context grows; recommended), one sub-agent per step (a clean context and full attention per step, still without you, but more expensive and without what earlier steps found out; recommended for long plans whose steps touch separate code), or one session per step (a clean context, and you can follow and steer each step, but more expensive, and the run waits for you unless the session can start the next one itself). With sub-agents, the session coordinates and commits, and reads only the diff summary of each step. With sessions, each session starts the next one with a prompt that carries the settings and the notes for the hand-off, or prints the prompt for you, and the last one trims, checks, reviews and hands off. Sessions continue from each other's commits, so this option leaves out "no commits".
- By default, the commits are made as the run goes, one commit per task, as soon as the task's tests pass. With one commit per logical change, refactorings, unrelated fixes, formatting and dependency upgrades are kept apart, and later fixes from trimming and self-review are split by topic instead of landing in one big commit. Without commits, it proposes the split at the hand-off.
- Trims with [`trim-change`](#trim-change) from this repository instead of `trim-code`. It hands its report back, commits each trim on its own only with one commit per logical change, and the refactorings and behavior cuts it leaves open are asked about at the hand-off.

The skill also uses these skills from triskweline/skills, which are not part of this repository: `/work-in-branch`, `/pass-all-checks` and `/self-review`. If one is missing, `implement-plan` says so in one line and does that step itself.

## implement-issue

Implements an issue from Linear or GitHub end to end and opens a pull request on GitHub that only needs to be read and merged. Start it with the issue's identifier or link, e.g. `/implement-issue ENG-123`, `/implement-issue #42` or `/implement-issue https://github.com/owner/repo/issues/42`.

The skill:

- Works out from the identifier where the issue lives: `ENG-123` or a linear.app link is a Linear issue, and `#42`, `owner/repo#42` or a github.com link is a GitHub issue.
- Fetches the issue with its comments, images and related issues, and checks that it can be worked on: it exists, is still open, isn't blocked by an open issue and isn't taken by someone else. A blocked issue isn't started: the skill names the blocker and asks whether to wait.
- Only then prints a banner with the issue's identifier, so parallel sessions are easy to tell apart:

  ```text
  #----------------------------------------------------#
                Implementing Issue ENG-123
  #----------------------------------------------------#
  ```

- A blocker whose work is already in an open pull request can be stacked on: the branch starts from that pull request's branch, and the new pull request targets it and starts with `Stacked on #NN`.
- Reads the repository's implementation guide, `docs/implementing-issues.md`, from the base branch or from a branch named `implementing-issues-guide`. Where the guide and the skill both speak, the guide wins: checks to run, branch names, pull request style, statuses.
- Sizes the run as small, medium or large once it has read the code, and scales the steps with it:
  - Small (a fix of about 20 lines in one place, nothing left to decide): a regression test written first, the related checks, no trim, a careful look at the diff instead of a review sub-agent, and a commit pushed straight to the base branch. Where the base branch requires a pull request (by the project's docs, branch protection, rulesets or the branch's history), a short pull request instead.
  - Medium (one focused change in one area): trims by the local pass without sub-agents, and reviews in one round unless a High finding calls for a second.
  - Large (several parts, new modules, changed formats or interfaces): the full run.

  Changes to permissions, money, stored data or public interfaces are at least medium however few lines they take, and the size only ever grows during a run.
- Asks all open questions in one dialog at the start and works on its own after that. Where the issue doesn't ask to change existing data or behavior, it recommends the option that leaves them as they are.
- Always asks in that dialog how much to test locally, for every size and even when nothing else is open: the full suite, or only the related tests, leaving the rest to CI. The question says how long the full suite takes and whether CI runs it. It recommends the full suite, and the related tests for a small fix whose full suite takes longer than a few minutes. Linters and the checks of the implementation guide run either way. Only an answer already in your prompt replaces the question.
- Implements the issue with tests, in readable code that is split into focused files and follows the project's conventions. An existing file that is already too large isn't restructured: new logic goes into a new unit, and the pull request suggests the split.
- For a medium or large issue, runs all checks, then trims the change with `/trim-change` before the review, so the reviewer reads the change and not its scaffolding.
- Reviews the change with `/merge-request-review` in an independent sub-agent, which reads the issue itself instead of the implementer's summary of it, and fixes the findings.
- Opens a pull request ready for review after a complete local run, and as a draft only when checks couldn't run or something blocks. Its title follows the style of the last merged pull requests. Its description lists the changes, each acceptance criterion with its code and test, the trims and review findings and how they were fixed, the trim's open decisions, and the decisions to check.
- Follows CI and fixes the failures it caused in batches, so each push to the pull request starts one CI run. `Closes ENG-123` or `Closes #42` closes the issue on merge.
- Can implement several issues in one run, e.g. `/implement-issue ENG-123 ENG-124`, or an issue together with its sub-issues. Each issue gets its own branch and pull request. The question dialog then also asks how to split them, each option with its upside and its downside in one sentence each: one sub-agent per issue (in parallel, a clean context per issue, one hand-off, but more expensive, and pull requests on the same code can conflict; recommended for independent issues), all in one session (cheapest, later issues know what earlier ones found out, but later issues get less attention as the context grows; recommended for issues that build on each other), or one session per issue (in parallel, each a run of its own you can follow and steer, but more expensive, and you start each session unless the skill can). Issues that build on each other always run in order, and the later pull request builds on the earlier one.
- For a Linear issue, uses Linear's branch name, sets the issue to In Progress at the start and to In Review at the end, and links the pull request. A GitHub issue gets a branch named like `42-short-description` and is otherwise left as it is.

It needs the Linear MCP server for Linear issues, the `gh` CLI or the GitHub MCP tools for GitHub, and the `merge-request-review` and `trim-change` skills. If the review skill is missing, the sub-agent reviews by the same criteria without it; if the trim skill is missing, the skill goes through its checklist of local cuts itself.

The folder [implement-issue/evals](implement-issue/evals/) holds seven test cases with simulated Linear and GitHub data: a clear issue whose comments change the requirements, a change next to an oversized file, an issue with contradicting requirements, a GitHub issue given by number, a blocked issue, and a small fix, once on a `main` that takes direct commits and once on a `main` whose ruleset requires a pull request. They use the layout that `claude plugin eval` reads.

## polish-ui

Builds or changes a user interface so the human doesn't have to send it back for small things code review never sees: margins that don't match the rest of the app, a heading as loud as its content, a label that wraps in German, a dark mode nobody opened. It runs on its own ("polish the export dialog") or inside another skill such as `implement-issue`, which then keeps owning the branch, the commits and the pull request.

The skill:

- Learns the app's visual language first: the design system's tokens and components, and two or three existing screens closest in purpose, which serve as references.
- Writes a short design note before coding: hierarchy, components, spacing steps, texts in every language, and every state (empty, many items, long texts, errors, permissions), size and theme.
- Captures screenshots of every state with a script that can be re-run each round: the project's browser test stack, Playwright against the dev server, a desktop UI test framework or the simulator.
- Has a fresh sub-agent review only the screenshots and the reference screens, with no code and no explanation. The reviewer first says what it thinks the screen is for and where its eye goes, then lists findings rated High, Medium or Low.
- Fixes what it agrees with and reviews again with a new sub-agent, until a round has no High or Medium finding, at most four rounds. A finding that comes back two rounds in a row sends that part back to the design step.
- Ends with a short report of the states, sizes and themes captured, the rounds, and the findings fixed and left open, ready for the pull request.

## trim-change

Makes a change that works simpler and smaller, with fewer concepts for a reader to understand. Run it with `/trim-change`, or `/trim-change <base ref>` for a change against another base. Two fresh sub-agents read the diff: one looks for missing structure (the same thing built twice, steps repeated with one difference, mechanisms more general than their uses, existing code that could serve the change), the other for local waste (checks nothing can trigger, wrappers that only forward, comments that restate the code). Trims that keep the behavior and stay inside the change are applied and committed, with the tests green after each. Larger refactorings of existing code and cuts that change behavior are reported for you to decide; inside `implement-issue` they go into the pull request.

`trim-change` adapts [`trim-code`](https://github.com/triskweline/skills/tree/main/skills/trim-code) from [triskweline/skills](https://github.com/triskweline/skills) by Henning Koch, licensed under the MIT License. Its [LICENSE](trim-change/LICENSE) carries the copyright notices of both the original and the modified version. It is renamed so it doesn't collide with an installed `trim-code`, runs unattended inside `implement-issue` and `implement-plan`, commits what it applies and hands the decisions to the pull request.

## License

MIT License, see [LICENSE](LICENSE). Skills based on the work of others keep the original copyright notice in their own `LICENSE` file.
