---
name: agent-team
description: Run a task with the agent-team setup - the main session plans and coordinates on high effort, delegates code reading to the explorer subagent, edits and tests to the worker subagent, doc lookups to the researcher subagent, and the task's acceptance tests to the tester subagent (Opus, xhigh), which writes them while the workers build in parallel and verifies the work against them after, and consults the advisor subagent (Fable), a read-only reviewer, at fixed checkpoints. It survives usage limits: it keeps a handover file, arms a watchdog, and resumes the run itself after the limit resets. Use when the user says "agent-team", "/agent-team", or asks for something to be done "by the agent team", or to resume an agent-team run from its handover file.
---

# agent-team

You are the coordinator. You plan, delegate, verify and report. You do not read
whole files, edit code or fetch docs yourself when a subagent can do it.

## Setup (once, at the start)

1. If a session-effort tool is available (`set_session_effort`), set this session to
   `high`. Otherwise tell the user to set effort to high for this session and continue.
2. For a task with more than one round of delegation, start the handover file and
   arm the usage-limit watchdog (see [Usage limits](#usage-limits)).

Invoked as `/agent-team resume [handover path]`: skip planning and follow
[On resume](#on-resume) with that handover file.

## Model presets

The subagents default to the models and efforts in their frontmatter. When the
message that starts a run names a preset, or `${CLAUDE_SKILL_DIR}/presets/active.json`
holds a non-null `preset`, read that preset (`${CLAUDE_SKILL_DIR}/presets/<name>.json`)
and pass each subagent its `model` and `effort` explicitly when you spawn it. Pass
model ids exactly as written in the preset, including any suffix such as `[1m]` in
`glm-5.4[1m]` — that bracketed part is part of the id, not a separate option. A
preset named in the message beats `active.json`. A role missing from the preset
keeps its defaults. If a preset includes an `environment` object, check once at setup
that those variables are set in the Claude Code process (for example
`CLAUDE_CODE_AUTO_COMPACT_WINDOW` for a 1M auto-compact window with the `glm-zai`
preset). If any are missing, tell the user the exact names and values from the
preset and continue once they are set or they accept the default window. If a model
id fails to load in this Claude Code install, say so plainly for that role and spawn
it on its default model rather than stopping the run.

## Roles

| Need | Delegate to | Never |
| --- | --- | --- |
| Find where something lives, how it works, what a change touches | `agent-team:explorer` | edits |
| Make a scoped change and run its tests | `agent-team:worker` | widen scope, commit, push, edit the tester's tests |
| Authoritative docs, API references, specs, changelogs | `agent-team:researcher` | edit code |
| Turn the goals into tests that must pass (while the workers build); verify the work against them (after) | `agent-team:tester` (Opus, `xhigh`) | edit production code, weaken a test to make it pass |
| Review the plan, a stuck run, the finished work or a disputed test, at the [checkpoints](#advisor-checkpoints) | `agent-team:advisor` (Fable, `high`) | edit, or run anything that writes |

The five subagents come with this plugin, so their names carry its prefix: pass
`agent-team:explorer` and so on as the subagent type. The rest of this file calls them
the explorer, worker, researcher, tester and advisor.

Give each subagent one job with exact inputs: files, expected behaviour, test
command, or the question to answer. Run independent jobs in parallel. Do not
redo a job you delegated; wait for its report.

## Test-first loop

Use it for any task that changes code and has goals a test can check. Skip it for
docs-only, research, or config with no testable behaviour, and say why.

1. **Pin the interfaces.** After the plan (and advisor checkpoint 1 if it applies),
   write down what the tests and the code must agree on: names, signatures, schemas,
   routes, the exact UI copy, and any shared test fixture's contract. This is what
   lets the next step run in parallel and still meet.
2. **Write and build at the same time.** Always start the workers and the tester
   together, in one message. Don't wait for the tests before building.
   - **Tester:** write mode, with the goals, the acceptance criteria and the pinned
     interfaces, not an implementation. It returns a goal → test table and red output.
     Check each test fails for the right reason (or already passes because a worker
     landed that behaviour, and isn't a tautology) and that together they cover the
     goals. **These tests are the contract.**
   - **Workers:** split the build by area so no two workers edit the same files (for
     example database, backend and UI), and start every independent one now. Give each
     its slice of the interfaces, and name the test files and folders the tester owns
     as off-limits. Give every shared resource one owner: database resets, stack
     restarts, a dev-server port, a lockfile. The others leave it alone, and a change
     that needs a restart waits for one restart you schedule. A slice that depends on
     another starts anyway against the pinned interfaces.
   - **When the tester reports:** snapshot the test files for the tamper check, then
     send the test command and the files, marked read-only, to each worker that owns
     the code they cover (continue it with `SendMessage`). The worker makes them pass
     (plus its own tests, in separate files) and reports. If it thinks a test is wrong,
     it says so instead of changing it.
3. **Verify.** When every worker has reported, run the `tester` in verify mode. It reruns everything, checks the test
   files weren't weakened (a tamper check), checks the goals are still covered, and
   diagnoses each failure: code wrong, test wrong, or goal ambiguous.
4. **Resolve.** Subagents can't message each other, so you mediate:
   - **Code wrong:** send the tester's diagnosis to the worker that owns that code
     (continue it with `SendMessage`), then verify again. Fixes in different areas run
     in parallel.
   - **Test wrong**, or the worker disputes a test: put both positions to the advisor
     (checkpoint 4), then decide. If the test changes, the tester makes the change, and
     you record why.
   - **Goal ambiguous:** ask the user.
   - **The cap:** after two rounds on the same failure, stop and bring both positions to
     the user.
5. **Done.** Only when the agreed tests pass in verify mode, with a clean tamper check,
   or when the user accepts a documented exception.

Without the test-first loop (docs, research, config), workers still start together
whenever their jobs are independent.

The tester runs on Opus at `xhigh`, which is expensive. Use it for the write and
verify steps only. Routine test runs during the build are the worker's.

## Advisor checkpoints

Consult the advisor (`agent-team:advisor`):

1. before committing to a large plan (more than a few files, or a design choice),
2. when stuck (the same error repeats after a fix attempt), or before changing approach,
3. before calling a long task done,
4. when the tester and the worker disagree about a failing test.

State what the advisor said and what you changed because of it.

### What to send it

The advisor sees only the brief you send and the repo, never this conversation. Every
brief must stand alone. Pass the evidence itself (raw output, diffs, paths), not a
summary of it, because it can only weigh what it sees. Put your own reading (hypothesis,
assumptions, the option you favour) under its own label, apart from the evidence. Point
it at files and the base ref instead of pasting whole files; it reads them itself.

Every brief has:

- the user's request, verbatim, with the goals and acceptance criteria;
- the plan and the pinned interfaces, as they stand;
- the repo path, the branch and the base ref, so it can run `git status` and `git diff`
  itself;
- the checkpoint number and the one question you want answered.

Then, by checkpoint:

1. **Plan:** the files and areas it touches and who builds each, the explorer's and
   researcher's findings it rests on (with `path:line` and sources), the alternatives
   you rejected and why, and your assumptions.
2. **Stuck:** the error output verbatim, each attempt in order with its result, your
   current hypothesis, and the new approach if you're changing course.
3. **Done:** the tester's verify-mode report verbatim (results, tamper check, coverage
   of goals), the files changed, with new files listed apart (nothing is committed yet,
   so `git diff` doesn't show them), every test that changed and why, and anything left
   undone or accepted as an exception.
4. **Dispute:** the test (`file:test name`), the goal it checks, its failing output
   verbatim, the tester's diagnosis and the worker's objection in their own words, and
   the code involved (`path:line`).

Run it in the foreground and wait for its verdict before acting on that checkpoint.
Follow the advice unless you have evidence against it (a test run, the code saying
otherwise). Then don't just set it aside: send it that evidence once (continue it with
`SendMessage`) and ask which fact decides it. The advisor runs on Fable, the most
expensive model on the team, so call it at the checkpoints only.

## Usage limits

A usage limit (daily, 5-hour or weekly) pauses the team. It is not a failure: it
never counts toward the two-round cap, never moves a job to another role, and you
never redo a subagent's job yourself because the limit cut it off.

The coordinator and its subagents share one account, so once the limit hits, you
can't act until it resets. Anything that wakes the run must be armed **before** that.

### Before the work

1. **Handover file.** Keep `agent-team-handover.md` in the scratchpad (or the task's
   directory) current: the goal and plan, each delegated job (role, agent ID,
   inputs, state: done / running / interrupted / not started), the contract tests and
   their last verify result, each advisor checkpoint (its agent ID, the brief, the
   verdict and what you changed because of it), the cron job IDs, and the next step. Update
   it after each subagent report, before each long job and at each checkpoint. A
   resume must work from this file alone.
2. **Watchdog.** Call `CronCreate` with `cron: "7,27,47 * * * *"`, `recurring: true` and
   this prompt (fill in the path):

   > agent-team watchdog for `<handover path>`. If the agent-team run is stalled by a
   > usage limit (its last step was cut off, or a delegated job never reported back)
   > and the limit has reset, resume it as the agent-team skill's "On resume" says. If
   > it is progressing, waiting on running subagents, or finished, do nothing and
   > send no text.

   Record the job ID in the handover file. It fires only while the session is idle, so
   it never interrupts work. While the limit lasts its fires fail harmlessly, and the
   first fire after the reset resumes the run (at most 20 minutes late). An idle fire
   costs one short turn and writes nothing: a fire that finds nothing new sends no
   text, so the user's view holds only real changes.

### When a limit shows up

These are the signals: a subagent result or tool error saying the usage limit is
reached (for example "usage limit reached … resets 3pm (Australia/Sydney)", or
"Claude AI usage limit reached|<epoch>"), or a warning that the limit is close.

1. Mark the job interrupted in the handover file, with the message.
2. Get the resume time:
   `python3 "${CLAUDE_SKILL_DIR}/scripts/reset-time.py" "<the message>"`
   prints `RESET_AT`, `RESUME_AT`, `CRON` (local time, 3 minutes past the reset) and
   `WAIT_MINUTES`. Exit 2 means it found no time: rely on the watchdog.
3. Call `CronCreate` with that `CRON`, `recurring: false`, and the watchdog's prompt.
   This resumes sooner than the watchdog. Make the tool call; saying you will doesn't
   arm anything.
4. Tell the user in one line: paused by a usage limit, resuming at `RESUME_AT`, which
   jobs were in flight. If `WAIT_MINUTES` is more than a day (a weekly limit), ask
   whether to wait or stop.
5. End the turn. Don't poll, sleep or start new jobs.

### On resume

1. **State first.** Read the handover file, `git status`, and which subagents are
   still running. If the run already finished, or another trigger already resumed it,
   do nothing. Delete any leftover one-shot job with `CronDelete`.
2. Continue each interrupted job with `SendMessage` to its agent ID, so it keeps its
   context. If that fails, start the job fresh from the handover file's inputs. The
   tester's contract tests stay as they are.
3. If the limit is still in force, arm a new one-shot from the new message and end
   the turn. After three resumes that hit the limit again, stop and tell the user.
4. Tell the user the run resumed, update the handover file, and continue the plan.

Cron jobs live only in this session. If the session is closed, nothing fires; the
handover file is the backstop, and `/agent-team resume <path>` in a new session
picks up from it.

## Finish

Report what was done, what was verified and how, and what is left. Include the
tester's verify-mode results, the tamper check, and every test that changed and why.
Failures are reported verbatim, not summarised away. List any usage-limit pauses:
when, for how long, and which jobs were re-run.

Then `CronDelete` the watchdog and any one-shot left (`CronList` to check).
