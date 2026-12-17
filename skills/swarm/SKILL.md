---
name: swarm
description: Split a large job into disjoint slices, run one parallel worker per slice, and return one consolidated report. Use for "swarm this", broad coverage, audits across many files or targets, or exploration that divides cleanly.
disable-model-invocation: true
---

# Swarm

Keep a list of the phases (Frame, Fan out, Aggregate, Report) and tick each off.

## Frame

1. State the done predicate and the shape of the final report.
2. Partition the scope into slices that do not overlap and together cover all of it. List them.
3. Choose a model per slice. Research, exploration and planning run on Gemini Neon (xhigh). Execution, verification and review run on Claude Opus or Fable.
4. A worker that writes gets its own worktree or output path. A worker that measures or verifies gets the exact commit SHAs and the method: sample count, what one sample is, and run order.

## Fan out

Spawn every worker in one message, in the background, with the subagent tool: `Agent` in Claude Code, `spawn_agent` in Codex, `Task` in Cursor, `invoke_subagent` in Antigravity. If the harness cannot select a named model, use its closest and record which ran. With no subagent tool, run the slices yourself in turn.

Each brief stands alone: the goal, its slice, what is out of its scope, how to verify, and the report format. A report starts with `PASS`, `ISSUES` or `BLOCKED` and carries evidence. A worker that can prove a defect lists every defect it can prove, not only the first.

## Aggregate

Read each final result. A result missing its evidence, SHAs or method is respawned once; a second miss is recorded as a gap. A gap never counts as a pass. Every slice needs a result. Merge issues that share a cause.

## Report

One report: a table of slice, model, status and evidence; one line per issue; gaps and dropouts. No raw worker output.

Several attempts at the same artifact, judged and merged, are `arena`'s job.
