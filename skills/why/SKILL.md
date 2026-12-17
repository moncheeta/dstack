---
name: why
description: Explain why code or a design is the way it is, from the written record of commits, reviews and issues. Use for "why does X work this way", "why did we pick Y", regressions, postmortems or the origin of a threshold.
disable-model-invocation: true
---

# Why

Answer from the record, not from reading the code.

1. Find the change that introduced the target: `git log -S`, `git log -L`, `git blame` on the lines, then the commit message.
2. Follow it outward: the review or pull request discussion, linked issues, design notes, benchmarks named in them.
3. Walk each later change to the target the same way. A reverted or reworked decision carries its own reason.
4. If the trail is thin, widen to release notes, changelogs and upstream history of a dependency.

Report:

- **Decision:** what was chosen and when.
- **Reasons:** each one quoted or paraphrased from a cited source.
- **Alternatives:** what the authors weighed and rejected.
- **Inferences:** your own reading, marked as yours.
- **Gaps:** what the record does not answer.

How the code runs today is `how`'s question.
