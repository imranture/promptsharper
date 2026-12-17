# Coding-agent task prompts

Prompts aimed at an agent that reads and writes files, runs commands, and works
autonomously for many turns — Claude Code, Cursor, Codex, and similar. The cost
of ambiguity is much higher here than in chat: the agent doesn't produce a wrong
paragraph, it produces a wrong branch.

## Where these drafts usually fail

- **No definition of done.** Without one, the agent stops when it feels finished.
  Tie completion to something checkable: tests pass, build succeeds, the endpoint
  returns X, the script runs clean on the sample input.
- **No scope fence.** The agent refactors adjacent code, renames things, upgrades
  dependencies. State what it may touch and what it must leave alone.
- **Unstated conventions.** Which framework, which test runner, which style,
  which error-handling pattern already used in the repo. If the repo has a
  convention, say "follow the existing pattern in `<file>`" rather than
  describing it.
- **No verification step.** The prompt should say how the agent proves the change
  works, not just that it should work.
- **Symptom-level requests.** "Add a null check here" may be treating a symptom.
  Worth asking the user whether the agent should diagnose the root cause first.
- **No plan-first gate** on large tasks. For anything touching several files, ask
  for a plan and approval before edits.

## What to add

- Entry points: which files, directories, or modules to start from.
- Explicit acceptance criteria, ideally as a command the agent can run.
- Out-of-scope list: files not to touch, no dependency additions, no formatting
  churn, no unrelated fixes.
- Environment facts the agent can't infer: package manager, node/python version,
  how to run tests, what's mocked, what's flaky.
- Behavior on blockage: stop and ask, or make the smallest reasonable assumption
  and note it. Say which.
- Commit/PR expectations if relevant: message format, one commit or several,
  whether to open a PR.

## Ask about

- What does "done" mean — which command should pass?
- Which files or directories are in scope, and what's off limits?
- Existing conventions or a similar file to imitate?
- Should it plan first and wait for approval, or just go?
- Tests: write new ones, update existing, or leave alone?
- If it hits an ambiguity mid-task, stop or assume?

## Skeleton that works well

```
Task: <one sentence, imperative>

Context:
- Repo/area: <paths>
- Relevant existing pattern: <file to imitate>
- Constraints: <versions, no new deps, etc.>

Do:
1. <step>
2. <step>

Done when:
- `<command>` passes
- <observable behavior>

Out of scope:
- <files/areas not to touch>

If blocked or ambiguous: stop and ask rather than guessing.
```
