---
name: implement-plan
description: Implement a plan or feature by splitting it into a tree of agents that work in parallel. Level 0 coordinates the whole feature, Level 1 coordinates one repository or independent area, Level 2 leaves implement the smallest tasks. Use when implementing a plan, or a feature that spans several repositories or splits into non-conflicting parts of one repository.
argument-hint: "<plan file or feature description>"
---

# Implement a plan as an agent tree

This skill does one thing: it splits implementation work into a tree of agents,
runs the independent branches in parallel, and joins the results back up the
tree. It does not decide *what* to build: that comes from the plan.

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
   rules).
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
7. Write the tree into the plan (format below) before spawning anything.

Splitting rules:

- Split only along real independence: disjoint files and a fixed contract. If
  two tasks would edit the same file, merge them or give the file to the parent.
- Never deeper than Level 2. A node with only one child collapses into its
  parent (a one-leaf repository is just a Level 1 that implements directly).
- Small work needs no tree. If the whole thing is a few files in one repo, do it
  directly.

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

**Level 0** writes no feature code. It holds the tree, the contracts and the
reports.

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

## 5. Finish (Level 0)

1. Check every node reported `done`; resolve `blocked` and `Needs from parent`
   items or re-brief the node.
2. Validate across repositories: contracts match on both sides, end-to-end or
   smoke checks where the project has them.
3. Update the plan: tick nodes, record branches, PRs and anything left open.
4. Report to the user what was built, where, how it was checked, and what
   remains.

## Execution tree format (goes in the plan)

```markdown
## Execution tree (implement-plan)

Contracts:
- POST /api/mfa/verify {code: string} -> 204 | 401 {error}

Wave 1
- L1 auth (backend/auth, branch feat/41-mfa)
  - L2 TOTP enrolment API: owns src/mfa/enrol/**
  - L2 login verify step: owns src/mfa/verify/**
  - L1 owns: SecurityConfig.java, db migration
- L1 frontend (frontend, branch feat/88-mfa)
  - L2 enrolment screen: owns src/pages/mfa-enrol/**
  - L2 login challenge screen: owns src/pages/login-mfa/**
  - L1 owns: src/routes.tsx, src/i18n/*.json

Wave 2 (after wave 1)
- L0: cross-repo check of the verify flow
```
