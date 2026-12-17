---
name: interrogate
description: Send adversaries to break a change or design, keeping only findings a run proves. Reports findings without fixing them. Use for "interrogate", "adversarial review", "tear this apart", "find blind spots" or "stress test this".
disable-model-invocation: true
---

# Interrogate

Adversaries hunt for failures nobody has named yet. A finding survives only when a run proves it.

## Frame

The scope is what the user names, otherwise the branch diff from its merge base with the base branch, through the working tree. Restate the change's intent in your own words, from the user's message, the commits and any pull request text. Ask when the intent is unclear.

## Fan out

Spawn at least two adversaries in one message, in the background: one on Claude Opus and one on Fable. Use the subagent tool: `Agent` in Claude Code, `spawn_agent` in Codex, `Task` in Cursor, `invoke_subagent` in Antigravity. If the harness cannot select a named model, use its strongest and record which ran. With no subagent tool, run each adversary pass yourself in turn.

Give each its own worktree with the scope's uncommitted changes copied in, plus the scope, the intent and this brief:

> Break this change. Prove each finding with a run against the real code: a failing test, a repro script, or command output that shows the wrong behaviour. For a design or plan, build a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run, including style, naming, structure and risks that need a future change to matter. No findings is a valid result.

## Verify

Rerun each finding's command yourself. Keep it when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings with one root cause. Keep every verified finding from every adversary.

## Output

- **Intent:** the restatement.
- **Findings:** per finding, the command, its output, the expected output, how it breaks the intent, and which adversaries found it. "No verified findings" when none survive.
- **Dropped:** per adversary, how many findings were dropped and why.
- **Models:** which ran.

Do not apply fixes. Checking one claim you already hold is `verify-this`'s job.
