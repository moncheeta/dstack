---
name: house-style
description: Default conventions for comments, docs, compatibility, file layout and commits, plus a comment review pass over a diff. Use for "house style" when starting work in a codebase that follows them, or to review a change against them.
disable-model-invocation: true
---

# House style

Sensible defaults. A codebase's own written conventions win where they differ.

## Rules

- **Comments:** only the non-obvious why, such as a workaround, a constraint or a surprising choice. The code says what it does.
- **Docs:** state the design as it is. History belongs in commits and changelogs, so a reader never has to diff the page against a past version.
- **Compatibility:** for code only you or your own tools use, change callers and data together and delete the old path, with no shims, legacy parameters or migrations left behind. Keep them for published APIs, file formats and anything with outside users.
- **Files:** small, one concern each, named for that concern. A reader opens the one file a change touches.
- **Commits:** one commit per feature. A later fix to that feature goes in with `git commit --fixup=<commit>` and is folded in with `git rebase -i --autosquash` before the branch is shared.

## Comment pass

Run this when invoked on a change. The scope is what the user names, otherwise the branch diff from its merge base with the base branch, through the working tree.

Delete every comment in scope except:

- legal and license headers;
- doc comments that define a public API contract;
- non-obvious behaviour forced by something outside your code: a dependency, platform, vendor or protocol;
- links to an issue or spec for a constraint the code cannot express;
- formatter and lint directives whose rule is wrong or style-only.

A comment explaining a surprise in your own code goes, and the code it explains gets a rename, an extraction or a type that makes the comment unneeded. Flag that code rather than rewrite it unasked. A suppression of a lint or type rule that catches real bugs goes, with the code behind it flagged. A comment claiming an outside rule you cannot check stays, listed for review with the rule quoted. When unsure whether an exception applies, delete.

Reply with the files touched, the deletion count, the flagged code, and the comments kept for review.
