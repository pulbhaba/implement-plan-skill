# Implement-plan skill

An agent skill that implements a plan or feature as a tree of agents working
in parallel:

```
Level 0  root     whole feature     coordinate, set contracts, integrate, validate
Level 1  branch   one repo / area   integrate its leaves, run checks, commit
Level 2  leaf     smallest task     implement in owned files, test, report
```

The point is as much context as parallelism. One session that implements task
after task drags every file, diff and log it has seen into each later task and
pays for them again on every turn. Here each task runs in a fresh agent with a
small context, and the main session keeps only the plan, the tree and short
reports. That saves tokens and cost, keeps the main session usable for longer,
and lets independent tasks finish in parallel.

Every agent is spawned with an explicit model instead of inheriting the main
session's: `light` for scouting and mechanical edits, `standard` by default,
`heavy` only with a stated reason. In Claude Code these map to Haiku, Sonnet
and Opus; edit the table in [SKILL.md](SKILL.md#choose-the-model) to change that.

It works for one feature across several repositories (for example MFA in an
auth service and a web frontend) and for several non-conflicting features in
one repository. The skill fixes shared contracts first, gives every file one
owner, runs independent tasks in waves, and joins the results back up the tree
through short, fixed-format reports. It also defines an "Execution tree"
section for plans, so a plan can say how it will be implemented.

Most agent tools let only the main thread spawn agents, so Level 0 spawns every
agent and Level 1 runs as an integrator after its leaves. Where subagents can
spawn their own, Level 1 can spawn its leaves directly.

## Install

Copy `SKILL.md` into a directory named `implement-plan` in your agent's skills
directory, for example `~/.codex/skills/implement-plan/SKILL.md` or
`~/.agents/skills/implement-plan/SKILL.md`.

## Use

Ask your agent to implement a plan with the skill, or invoke it by name with
the plan file:

```
/implement-plan plans/012-mfa.md
```

To make it the default, add a line like this to your project's `AGENTS.md`:

> Every implementation plan is implemented with the `implement-plan` skill and
> includes an `## Execution tree (implement-plan)` section.

See [SKILL.md](SKILL.md) for the full rules, brief and report formats, and an
example execution tree.

## License

MIT. See [LICENSE](LICENSE).
