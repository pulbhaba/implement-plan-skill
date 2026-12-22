---
name: implement-plan
description: Implement a plan or feature by splitting it into a tree of agents that work in parallel, each with a small, fresh context. Level 0 coordinates the whole feature and keeps only the plan and short reports, Level 1 coordinates one repository or independent area, Level 2 leaves implement the smallest tasks. Saves context and cost compared with one session doing every task, and finishes sooner. Use when implementing a plan, or a feature that spans several repositories or splits into non-conflicting parts of one repository.
argument-hint: "<plan file or feature description>"
---

# Implement a plan as an agent tree

This skill does one thing: it splits implementation work into a tree of agents,
runs the independent branches in parallel, and joins the results back up the
tree. It does not decide *what* to build: that comes from the plan.

It has three aims, in this order:

1. **Save context.** One session that implements task after task carries every
   file it read, every diff and every test log into each later task, and pays
   for all of it again on every turn. Here each task runs in a fresh agent that
   loads only what that task needs, and the main session keeps only the plan,
   the tree and short reports. See [Context budget](#context-budget).
2. **Save cost.** Smaller contexts mean fewer tokens per turn, and every agent
   runs on the cheapest model that can do its task. See
   [Choose the model](#choose-the-model).
3. **Finish sooner.** Independent tasks run in parallel.

```
Level 0  root        whole feature      coordinate, set contracts, integrate, validate
   |
Level 1  branch      one repo / area    split into leaves, integrate, run checks, commit
   |
Level 2  leaf        smallest task      implement in owned files, test, report
```

Example, "add MFA": L0 -> L1 `auth` (leaves: TOTP enrolment API, verify-on-login
step) and L1 `frontend` (leaves: enrolment screen, login challenge screen).

## 1. Build the tree (Level 0, main thread)

1. Read the plan. If there is none, write one first (follow the project's plan
   rules). If the plan does not say enough about the code to split it, send
   one **scout** agent per repository to return a short map (relevant paths,
   entry points, patterns to follow, checks to run) instead of reading the code
   yourself.
2. Split into **Level 1 nodes**: one per repository, or, in a single
   repository, one per independent feature area.
3. Split each Level 1 node into **leaves**: the smallest tasks that can be built
   and tested alone.
4. Fix the **contracts** before anyone starts: API paths, request and response
   shapes, event names, shared types, config keys. Every agent that touches a
   contract gets the same text.
5. Give every file **one owner**. Files many tasks touch (route tables, i18n
   catalogs, lockfiles, migrations index, DI wiring) belong to the parent node,
   which edits them after its children finish.
6. Order by dependency: tasks that need another's output go in a later **wave**.
   Everything inside a wave runs in parallel.
7. Give every node a **model tier** ([Choose the model](#choose-the-model)).
8. Write the tree, with tiers, into the plan (format below) before spawning
   anything.

Splitting rules:

- Split only along real independence: disjoint files and a fixed contract. If
  two tasks would edit the same file, merge them or give the file to the parent.
- Never deeper than Level 2. A node with only one child collapses into its
  parent (a one-leaf repository is just a Level 1 that implements directly).
- Don't split too fine. Every agent pays to read its instructions and the code
  around its task, so a leaf should be one coherent change (a screen, an
  endpoint with its tests), not a single function. Batch small mechanical
  edits in one repository into a single `light` leaf.
- Small work needs no tree. If the whole thing is a few files in one repo, do it
  directly.

### Choose the model

An agent spawned without a model usually inherits the main session's, which is
often the most expensive one. So **set the model explicitly on every spawn**,
scouts, integrators and verifiers included.

| Tier | Use for | Claude Code `model` |
|---|---|---|
| `light` | scouts; renames, strings, i18n, config, boilerplate; small changes that copy an existing pattern; running checks and reporting | `haiku` |
| `standard` | the default: ordinary features with tests, Level 1 integration, cross-repository verification | `sonnet` |
| `heavy` | only where a mistake is subtle or costly: security-critical logic, concurrency, risky data migrations, unclear design, hard debugging | `opus` |

- Pick the tier from the task, not the level. When unsure between two, take the
  cheaper one if the checks would catch a mistake, otherwise the dearer one.
- `heavy` needs a reason, written next to the node in the tree. If most nodes
  are `heavy`, the plan is probably too vague: settle the design at Level 0,
  then hand out `standard` leaves.
- Never use a model dearer than the main session's unless the user asks. A
  model the user names always wins over this table.
- **Escalate on evidence.** If an agent fails for lack of ability, retry once,
  one tier up, in a fresh agent with the failed report in its brief. If the
  cause was a bad brief or a missing contract, fix that and keep the tier.
- In Claude Code, pass `model` on each Agent call and don't use
  `subagent_type: "fork"`: a fork ignores `model` and carries the whole main
  context. In other tools, map the tiers to their small, mid and top models; if
  the model can't be chosen per agent, skip the tiers.

## 2. Run the tree

The tree describes coordination, not who spawns whom. In most agent tools only
the main thread can spawn agents (subagents cannot start their own), so
**Level 0 spawns every agent** and the levels map like this:

| Step per wave | Who | Runs |
|---|---|---|
| a. Prepare | L0 | create each repository's branch (`git switch -c ...`) |
| b. Leaves | L0 spawns all L2 leaves of the wave, every repository, in **one message** | in parallel |
| c. Integrate | L0 spawns one **L1 integrator** per repository that had leaves, in one message, with its leaves' reports | in parallel |
| d. Check | L0 | read L1 reports, then start the next wave |

In a tool whose subagents can spawn their own, Level 1 may instead spawn its
leaves itself (steps b and c inside one Level 1 agent). The duties stay the
same.

**Level 0** writes no feature code and does not read source files, diffs or
logs. It holds the tree, the contracts and the reports.

**Level 1 (integrator)** reads its repository's instructions (`AGENTS.md` or
similar agent instruction files, README), applies the leaves'
`Needs from parent` items, edits the shared files it owns, runs the
repository's full checks, fixes integration breaks, commits on the branch, and
reports up. If the repository has only one
leaf, skip the leaf: one Level 1 agent implements and integrates.

**Level 2 (leaf)** implements its task in its owned files only, adds or updates
tests, runs the narrowest relevant checks, and reports up. A leaf never commits,
pushes, switches branches, or edits a file it does not own: if it needs one, it
says so in its report and the integrator makes the change. Leaves of one
repository share its working tree, which is safe because their files don't
overlap.

## 3. Briefs

Each agent knows only its brief. Every brief contains:

- **Goal**: the task in one or two sentences, and where it sits in the tree
  (`L1 frontend > L2 login challenge screen`).
- **Scope**: repository path, files or directories it owns, files it must not
  touch.
- **Contracts**: the exact shared shapes, copied in, not referenced.
- **Rules**: the repository instructions to read; for a Level 1 integrator,
  also its leaves' reports, the shared files it owns, and the Level 1 duties
  above, copied in.
- **Done when**: concrete acceptance criteria and the checks that must pass.
- **Report**: the format below; keep it short.

## 4. Reports (up the tree)

```
Node: L2 login challenge screen (frontend)
Status: done | blocked | partial
Changed: path/one.tsx, path/one.test.tsx
Checks: npm test -- login-challenge (12 passed)
Needs from parent: add route `/login/mfa` to src/routes.tsx
Risks: none
```

Parents read reports, not transcripts. A Level 1 report lists its leaves'
results, the integration it did, the full check results, and the branch and
commit.

## Context budget

These rules are what make the tree cheaper than one long session. Every agent
follows them.

- **One task, one fresh agent.** Never run unrelated tasks one after another in
  the same session or agent: that is the pattern this skill replaces. Reuse an
  agent (send it a follow-up) only for its own task, such as fixing what it
  reported as blocked, because it already holds that context.
- **Level 0 stays lean.** It reads the plan, writes briefs, and reads reports.
  Anything that needs code, diffs, logs or test output goes to an agent.
- **Briefs point, they don't paste.** Give paths, contracts and acceptance
  criteria; the agent reads the files it needs. Copy in only what must be
  exact (contracts, the duties of its level).
- **Reports are short.** No code, no full diffs, no full logs. Quote only the
  few failing lines that matter. Parents read reports, never transcripts.
- **Integrators get reports, not leaf histories.** A Level 1 integrator reads
  the leaves' reports and the changed files, nothing else from the leaves.
- **Match the model to the task.** Set a model on every spawn, `standard`
  unless the task calls for another tier ([Choose the model](#choose-the-model)).
- **Record state in the plan.** Tick nodes and note branches in the plan file as
  reports arrive, so a new session can resume from the plan instead of from a
  long conversation.

## 5. Finish (Level 0)

1. Check every node reported `done`; resolve `blocked` and `Needs from parent`
   items or re-brief the node.
2. Validate across repositories: contracts match on both sides, end-to-end or
   smoke checks where the project has them. If this needs reading code or
   running suites, give it to one verifier agent and read its report.
3. Update the plan: tick nodes, record branches, PRs and anything left open.
4. Report to the user what was built, where, how it was checked, and what
   remains.

## Execution tree format (goes in the plan)

```markdown
## Execution tree (implement-plan)

Contracts:
- POST /api/mfa/verify {code: string} -> 204 | 401 {error}

Wave 1
- L1 auth (backend/auth, branch feat/41-mfa) [standard]
  - L2 TOTP enrolment API [standard]: owns src/mfa/enrol/**
  - L2 login verify step [heavy: auth bypass risk]: owns src/mfa/verify/**
  - L1 owns: SecurityConfig.java, db migration
- L1 frontend (frontend, branch feat/88-mfa) [standard]
  - L2 enrolment screen [standard]: owns src/pages/mfa-enrol/**
  - L2 login challenge screen [light: copies the login form]: owns src/pages/login-mfa/**
  - L1 owns: src/routes.tsx, src/i18n/*.json

Wave 2 (after wave 1)
- Verifier: cross-repo check of the verify flow [standard]
```
