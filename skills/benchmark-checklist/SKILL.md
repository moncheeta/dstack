---
name: benchmark-checklist
description: Vet a performance measurement before reporting or acting on it, checking the limiter, tuning, physical limits, errors, repeatability, relevance and whether the work ran. Use when you run a benchmark or report a speedup or regression.
disable-model-invocation: true
---

# Benchmark checklist

Use this for any performance number: a change's before and after, a regression claim, a tuning loop's harness, a choice between libraries or settings. Answer each question with evidence from a run.

For a quick ballpark the user asked for, one run is enough: still answer 4 and 7, and say it is one run. A choice between options is never a ballpark.

## Before running

- Write the claim you expect to make, in the words you would ship ("export is 30% faster at p50 on the 60k-row dataset"). The questions test that sentence.
- Read the measurement script: what it times, counts and ignores.
- Check machine load and core count. If something else is running and cannot be stopped, interleave the sides so both see the same noise, and say so.

## Questions

1. **Why not twice as fast?** Name the limiter: CPU per process, a profiler, I/O wait, syscall counts, then the hot spot in source. Profile in a run you do not report. If the load generator saturates first, you measured the load generator.
2. **Was each side tuned?** Run both the way production runs them: release builds, production flags, batching, pools, cache state, same versions and data. A side on defaults means you compared configurations. Tune it and measure again before naming a winner.
3. **Did it break a limit?** Compare bytes per second with disk and network bandwidth, operations times cost with cores, time saved with the time the changed part took. Removing 10% of a run makes it at most about 11% faster. A result past a limit measured a cache, a no-op or a bug.
4. **Did it error?** Count failures and non-success responses, and check outputs are correct, not just present. Rejections are fast; timeouts and retries are slow.
5. **Does it reproduce?** At least five runs per side, alternating A, B, A, B. Report median and range. A gap inside the run-to-run spread is no measurable difference. For a close call use a rank-sum test.
6. **Does it matter?** Measure the end-to-end path a user waits on, at realistic sizes and concurrency, and give the micro result as a share of it.
7. **Did the work happen?** Confirm it ran inside the timed region: the request arrived, the rows were written, the result was used. Lazy evaluation, discarded results and timeouts time work that never happened.

## Report

- Lead with the verdict: faster, slower, no measurable difference, or inconclusive.
- Give the number with its unit, run count, range and limiter: "p50 41 ms to 33 ms, median of 7 runs per side, range 32 to 35 ms after, bound by JSON parsing on one core."
- Call it inconclusive when the limiter is unknown, a side ran untuned, or questions 4 or 7 went unchecked, and name the gap.
