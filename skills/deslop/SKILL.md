---
name: deslop
description: Strip machine-generated bloat from an artifact, whether code in a diff, agent-facing docs such as skills, prompts and instruction files, or prose for people, keeping its meaning and behaviour. Use for "deslop" on a diff, a file or a piece of writing.
disable-model-invocation: true
---

# Deslop

Edit the artifact the user names. For code with no target named, take the branch diff from its merge base with the base branch, through the working tree, and touch only lines in it. Keep meaning, behaviour and the intended tone. Make small edits that match the surrounding style. Comments in code are `house-style`'s comment pass.

## Code

- Defensive checks, fallbacks and try/catch blocks on paths the surrounding code treats as trusted.
- Type escapes that only silence the checker: `any`, double casts, `@ts-ignore`, `# type: ignore`, an unwrap added to quiet a warning.
- Dead code, unused parameters and imports, leftover debug output.
- Wrappers, options and abstractions with one caller that add nothing.
- Nesting that an early return flattens.
- Names, error handling and idioms foreign to the file.

Behaviour stays the same. A real bug found on the way is reported, not silently fixed. Run the build and tests after.

## Agent-facing docs

Skills, prompts, briefs, `AGENTS.md`, `CLAUDE.md` and similar files are read on every use, so every line costs.

- Cut what the agent can discover: file trees, tool lists, defaults, how a language works.
- Cut repeats of a rule stated elsewhere in the file.
- Cut shouting and pressure: capitals, "IMPORTANT", "you MUST", "be thorough".
- Turn vague advice into a concrete check or delete it.
- Keep each rule once, as an instruction with its reason when the reason is not obvious.

## Prose

1. No trailing "-ing" phrases that add no fact ("ensuring...", "highlighting...").
2. No hype words: additionally, crucial, delve, enhance, foster, landscape, pivotal, robust, seamless, showcase, testament, underscore, vibrant.
3. "Is" or "has", not "serves as", "stands as", "boasts", "features".
4. No "not just X, but Y", no forced threes, no "from X to Y" off a real scale.
5. One name per thing, repeated.
6. No vague attributions. Name the source or cut it.
7. No em dashes, en dashes or hyphens used as dashes, and no parentheses standing in for them.
8. A colon introduces a list or an example, never joins two clauses.
9. Bold only what the reader must not miss. Sentence case headings. No decorative emoji. Straight quotes.
10. No chatbot phrases, praise openers or generic conclusions.
11. Cut filler: "in order to" is "to"; "it is important to note that" goes. At most one hedge.
12. No abstract metaphor nouns (paradigm, north star, flywheel, surface). Use the concrete word.
13. Say what it does, with the mechanism or the number. Cut a sentence that could sit unchanged in another project's docs.
14. One idea per sentence, active voice, the actor named. Cut adverbs.
15. Plain words: "use", not "utilize" or "leverage". Whole sentences; spell out arrows and abbreviations.

## Reply

One to three sentences: what was cut, the patterns hit most, and for code that the checks pass.

Re-explaining your own last answer is `bro`'s job.
