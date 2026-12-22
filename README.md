# agent-team

A Claude Code skill that runs a task with a small team of subagents. The main session plans and coordinates.
It hands code reading to `explorer`, edits and test runs to `worker`, doc lookups to `researcher`, and the
task's acceptance tests to `tester`. Once the interfaces are pinned, the tester writes those tests while the
workers build in parallel, split by area, and afterwards it verifies the work against them. At fixed
checkpoints the coordinator consults `advisor`, a read-only reviewer on Fable: before committing to a plan,
when stuck or changing approach, before calling the task done, and to settle a dispute over a failing test.

The run survives usage limits. It keeps a handover file and arms a watchdog cron. When the limit resets,
it resumes the run itself.

## Layout

It is a Claude Code plugin, and the repo is also its own one-plugin marketplace.

| Path | What it is |
| --- | --- |
| `.claude-plugin/plugin.json` | The plugin manifest |
| `.claude-plugin/marketplace.json` | Lists this repo as a marketplace with the one plugin |
| `skills/agent-team/SKILL.md` | The coordinator's instructions |
| `skills/agent-team/scripts/reset-time.py` | Reads the reset time from a usage-limit message and prints the cron for the resume |
| `agents/explorer.md` | Read-only code explorer (Opus, medium effort) |
| `agents/worker.md` | Makes one scoped change and runs its tests (Opus, medium effort) |
| `agents/researcher.md` | Finds and summarises authoritative docs (Opus, medium effort) |
| `agents/tester.md` | Writes the acceptance tests while the workers build, then verifies the work against them (Opus, xhigh effort) |
| `agents/advisor.md` | Reviews the plan, a stuck run, the finished work or a disputed test at the checkpoints, read only (Fable, high effort) |

Inside a session the subagents are named `agent-team:explorer`, `agent-team:worker`,
`agent-team:researcher`, `agent-team:tester` and `agent-team:advisor`.

## Presets

A preset is a small JSON file in `skills/agent-team/presets/` that overrides the model
and effort each subagent runs on, per role; roles it leaves out keep their frontmatter
defaults. Turn one on by setting `skills/agent-team/presets/active.json` to
`{"preset": "<name>"}` — or name it in the message that starts a run, which wins. Set
`active.json` to `{"preset": null}` to go back to the defaults.

These presets ship with the plugin:

| Preset | Use |
| --- | --- |
| `glm-zai` | GLM through z.ai with `[1m]` ids: Flash for explorer, 5.4 for worker/researcher/tester (`high` on tester); Fable advisor. See setup notes below. |
| `claude-low` | Cheaper Claude run: Sonnet for explorer, worker, and researcher; Opus for tester at `high`; Fable for advisor. |
| `claude-medium` | **Recommended** balanced Claude stack: Sonnet for explorer and researcher; Opus for worker and tester (`xhigh`); Fable for advisor. |
| `claude-high` | Full Opus on all four working roles (tester at `xhigh`); Fable for advisor. |
| `claude-default` | Same models as `claude-high` — the agents' frontmatter defaults captured as a preset. |

**`glm-zai` setup:** the code roles use Z.ai's `[1m]` model ids for Claude Code:
`glm-5.3-flash[1m]` for the explorer, `glm-5.4[1m]` for the worker, researcher and
tester (tester at `high` effort, not `xhigh`, to avoid GLM marathon-thinking loops);
the advisor intentionally stays on Fable. `claude-code-router` must pass the `[1m]`
suffix through to the API unchanged. For the full 1M context window instead of Claude
Code's 400K auto-compact default, set `"autoCompactWindow": 1000000` in
`~/.claude/settings.json` or `export CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` before
starting Claude Code.

Name a preset in the message that starts a run, or set `active.json` to
`{"preset": "claude-medium"}` (or another name). `glm-zai` is the active default in
the repo (`presets/active.json`).

## Install

In Claude Code:

```text
/plugin install agent-team --marketplace p-dealwis/agent-team
```

On versions before 2.1.275, add the marketplace first:

```text
/plugin marketplace add p-dealwis/agent-team
/plugin install agent-team@agent-team
```

To get updates automatically, open `/plugin`, go to Marketplaces, pick `agent-team` and choose Enable
auto-update. Every push to `main` is a new version, so there is no version number to bump. To update by
hand, run `claude plugin marketplace update agent-team`, then `claude plugin update agent-team@agent-team`.

### Moving from the old install

The skill used to be a clone at `~/.claude/skills/agent-team` with its agents linked into
`~/.claude/agents`. After installing the plugin, remove both, or every name shows up twice:

```bash
for a in explorer researcher tester worker; do
  [ -L ~/.claude/agents/$a.md ] && rm ~/.claude/agents/$a.md
done
rm -rf ~/.claude/skills/agent-team
```

## Use

```text
/agent-team <task>
/agent-team resume <path to agent-team-handover.md>
```

Its full name is `/agent-team:agent-team`, if another skill is also called `agent-team`.

You can also ask for something to be done "by the agent team".

## Requirements

- Claude Code with subagents and Opus access. The tester runs at `xhigh` effort, which costs more, so the
  skill uses it only for the write and verify steps.
- Fable access for the advisor (`model: fable`). It is the most expensive model on the team, so the skill
  calls it only at the checkpoints.
- `CronCreate` for the usage-limit watchdog. Cron jobs live only in their session. If the session closes,
  run `/agent-team resume <handover path>` in a new session.
- Python 3.9 or later for `reset-time.py`. Older versions can't read named time zones.
