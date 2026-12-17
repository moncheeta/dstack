---
name: correct
description: Find the mistakes agents keep repeating in this repository and change the repository so each becomes impossible, preferring architecture, then types, then a lint naming the fix, then a test, and docs last. Use for "correct" or after the user corrects the same mistake twice.
disable-model-invocation: true
---

# Correct

Change the repository so the next agent cannot make the mistakes the user keeps correcting. Assume every contributor sees only the files it opened, copies the nearest example and takes the shortest path that compiles. A change that looks right from one file must be right for the whole repository.

## Find the classes

Read recent commits, reverts, review comments, agent instruction files and comments that explain workarounds. Group the mistakes into classes. A class counts once it has happened twice.

## Fix each class at the highest level that works

1. **Architecture.** One owner per piece of state, one supported way per task. Hide internals so the wrong import fails. One source of truth in place of hand-synced lists. Delete old ways and dead code an agent would copy.
2. **Types.** Make the bad state unwritable. If bad code still compiles, add a lint or CI check whose error names the file, type or function to use. If the pattern is already common, fail only on new occurrences.
3. **Tests.** Test the behaviour. Fix or delete tests that pass when the behaviour breaks or fail when only internals change.
4. **Docs or agent rules,** last and only for judgment calls. Nothing fails when an agent skips them.

## Prove

Fix the most frequent classes now, one commit each. Show each new check failing on a real past mistake. Run the same command locally and in CI. An exception sits on the offending line with a reason.

## Keep the table

The agent instruction file holds a table pairing each rule with what enforces it. On each new correction, fix the mistake and add the rule. A rule already listed but unenforced is a repeat: enforce it at the highest level in the same change. Drop a rule once its mistake cannot happen.

Reply with each class, its evidence, the level chosen, and why no higher level worked.

Turning a session's lessons into edits of skills is `reflect`'s job.
