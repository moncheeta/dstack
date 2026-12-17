---
name: verify-this
description: Prove or disprove one stated claim about behaviour with fresh before-and-after evidence, returning VERIFIED, NOT VERIFIED or INCONCLUSIVE. Use for "verify this", "prove it works", "did this fix it" or "show me the evidence".
disable-model-invocation: true
---

# Verify this

Verification proves or disproves a specific claim with repeatable evidence. It is not a recap.

1. Restate the claim in falsifiable form: the condition, what is observed, and the threshold. A vague claim ("the code is cleaner") gets a request for a measurable one.
2. Pick the smallest local check that could disprove it: a focused test, a repro script, a CLI transcript, an HTTP request and response, a screenshot, a heap snapshot.
3. Capture the baseline on the old state: the merge base, the parent commit, or the broken repro.
4. Capture the treatment on the new state with the same command, data, warmup and environment.
5. Compare the raw artifacts side by side.
6. Return exactly one verdict.

Keep artifacts in a scratch directory outside the repo. When they may hold sensitive data, keep only the minimal evidence inline.

## Verdicts

- `VERIFIED`: baseline and treatment differ in the claimed direction, past the threshold, with no confound.
- `NOT VERIFIED`: unchanged, wrong direction, or short of the threshold.
- `INCONCLUSIVE`: no valid baseline, a noisy signal, a failed capture, or an environment difference.

## Output

```text
VERIFIED | NOT VERIFIED | INCONCLUSIVE
Claim: <falsifiable claim>
Evidence: <artifact>: baseline=<...> treatment=<...> threshold=<...>
Reasoning: <one paragraph naming the evidence and any confound>
```

Never soften a negative result. Performance numbers are `benchmark-checklist`'s job.
