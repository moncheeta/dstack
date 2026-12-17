---
name: arena
description: Give the same task to several parallel candidates, pick the strongest as a base, graft the best parts of the others into it, and verify the result. Use for "arena this" or when one attempt at a non-trivial artifact would fix the wrong shape.
disable-model-invocation: true
---

# Arena

Keep a list of the phases (Frame, Fan out, Judge, Pick, Graft, Verify) and tick each off.

## Frame

1. Name the artifact every candidate produces. Every candidate gets the same prompt, so the prompt is the contract.
2. Write a rubric of 3 to 6 concrete, gradeable criteria for this task. Candidates never see it.
3. Choose at least three seats. A plan, design or research artifact runs on Gemini Neon (xhigh). Code runs on Claude Opus and Fable. Mix models when range matters more than depth.
4. Give each candidate its own output location: a git worktree where possible, otherwise its own scratch directory.

## Fan out

Spawn every candidate in one message, in the background, with the subagent tool: `Agent` in Claude Code, `spawn_agent` in Codex, `Task` in Cursor, `invoke_subagent` in Antigravity. If the harness cannot select a named model, use its closest and record which ran. With no subagent tool, produce the candidates yourself, one after another, without looking back at earlier ones.

Each brief holds the task, the shared context paths, the output location, and a request for the artifact plus a short rationale naming the alternatives considered and rejected. A candidate that produces nothing drops out. Go on with the rest and note it.

## Judge

Spawn one read-only judge on Claude Opus or Fable, whichever wrote fewer candidates. It scores each candidate by path label on each rubric criterion and recommends a base. Meanwhile read every candidate end to end and score them yourself, criterion by criterion.

## Pick

Agreement with the judge confirms the base. Disagreement means a bias or a vague criterion: reread both rationales before deciding. Between near ties, take the one a later maintainer can extend most safely, then the smaller interface.

## Graft

Walk each other candidate once for what is worth porting, usually one or two things. Fold each in by hand so the base keeps one mental model. If candidates converge, ship the shared shape. If they diverge wildly, the frame was underspecified: reframe and rerun.

## Verify

Build, run and test the result like any other output. A problem found here means a weak frame (rerun) or a missed graft (graft again).

## Output

The artifact and a short note: the base and why, the judge's verdict, each graft and its source, what was rejected and why, dropouts, the models that ran, and the verification result.

Splitting a large job into disjoint slices is `swarm`'s job.
