---
name: how
description: Explain how a part of the codebase works now, its structure, runtime path and where a change belongs, for an engineer new to it. Use for "how does X work", a walkthrough before a change, or "where should this live".
disable-model-invocation: true
---

# How

Answer "how does X work" from the code as it is today.

1. Restate X in one line. If it reads two ways, take the likelier one, say so and go on.
2. Spawn one read-only explorer on Gemini Neon (xhigh) with the subagent tool: `Agent` in Claude Code, `spawn_agent` in Codex, `Task` in Cursor, `invoke_subagent` in Antigravity. If the harness cannot select that model, use its strongest research model and say which ran. With no subagent tool, explore yourself under the same brief:

   > Explore the code read-only and explain X to a senior engineer new to this area. Cover the parts and which one owns each piece of state, the runtime path of one representative call with file and symbol names, the boundaries and invariants a change must respect, and where a new change of this kind belongs. Cite paths. Mark what you inferred rather than read.

3. Open two or three of the cited paths and confirm they say what the explanation claims. Fix or cut what does not hold.
4. Present the explanation with its structure intact, adding only context from this conversation.

The reasons behind a design come from the record, through `why`.
