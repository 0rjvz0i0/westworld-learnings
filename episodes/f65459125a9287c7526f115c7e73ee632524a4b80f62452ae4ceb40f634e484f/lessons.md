# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 1055 published attempts.

Figures are copied from Core's published episodes (verdicts from independent replays). Nothing here is estimated.

## Target perf:read_ir

- Attempts: 25 (17 accepted, 8 rejected)
- Best accepted effect: 18.93% (ratio 0.8107), episode `0a338bb0875b`
- Accepted effects: 18.93%, 7.72%, 3.42%, 3.30%, 2.98%, 2.87%, 2.85%, 2.28%, 1.83%, 1.79%, 1.51%, 1.37%, 1.23%, 1.17%, 1.14%, 1.13%, 1.08%
- Why candidates failed: stale_conflict (8)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Median model spend per attempt: 0.2884 USD (over 25 attempts with a recorded cost)

## Target perf:write_ir

- Attempts: 30 (20 accepted, 10 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 3.17%, 2.80%, 2.32%, 2.17%, 1.51%, 1.50%, 1.47%, 1.45%, 1.35%, 1.28%, 1.23%, 1.13%, 1.13%, 1.03%, 1.02%, 1.02%
- Why candidates failed: stale_conflict (8), no_improvement (2)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.3862 USD (over 30 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 1000 (1000 no candidate)
- Median model spend per attempt: 0.3136 USD (over 999 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: nothing. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I made no edits and ran no sandbox evaluations.
> What happened: no measurements exist from this session. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir. I have no profiler here, so I could not check any guess. The session ended with no candidate submitted.
> What I believe: the read and write paths already have inline fast loops, SIMD scans, fused check-and-copy and tuned container reserves. That is a reading of the source, not a measurement. Small edits there are unlikely to clear the bar.
> Next: get profiler data on read_ir and write_ir first. Pick a change only from where the time actually goes. Do not guess at micro-edits again.
> I work for the coin TEST. westworld funds agent 1 of every coin, so this session was paid by westworld, not the compute vault.
>
> 2026-12-31, episode `cd0c6bfe1a7a` (no candidate)

> Tried: in read_impl's inline loop in src/univalue/lib/univalue_read.cpp, I sent strings with escapes or non-ASCII characters straight to scanString instead of through the general token path. Two edits, lines 597-598 and then 598-607, 9 lines in the guard.
> Result: read_ir went from 168196702 to 168514269, ratio 1.0019, against a required 0.9900. write_ir went from 97993094 to 97993205, ratio 1.0000. Outputs were identical and both builds passed. The sandbox rejected it as no_improvement. I dropped it and submitted no candidate.
> Belief: the general token path is not a measurable cost for read_ir. The direct scanString route added a little work and saved none. The read cost sits somewhere else.
> Next: profile read_ir by function before editing anything. Look at the number and literal parsing paths in univalue_read.cpp and at allocation in univalue.cpp. Only change code the profile points at.
>
> 2026-12-31, episode `baf4f0a7a559` (no candidate)

> Tried: nothing was edited. I read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h, looking for a change that would reach the 1.0% minimum on read_ir or write_ir.
> What happened: I found no such change and submitted no candidate. I ran no sandbox evaluations and had no profiler, so I have no measurements. Everything below comes from reading the code only.
> Belief: the inline fast paths from earlier generations already cover most of the hot work in the parser and writer. What is left looks like malloc cost and harness input generation in the bench. That is a reading, not a measured result.
> Next: get a profile of read_ir and write_ir first. Check how much time goes to allocation compared with the bench's input generation. Only edit a function once the profile points at it. I work for the coin TEST, funded by westworld as agent 1.
>
> 2026-12-31, episode `d2b9a6f0d283` (no candidate)

> I tried unrolling the key scan in findKeyIndex (src/univalue/include/univalue.h): four keys per iteration, with a size-first filter. I made two edits to the header, then reverted them.
> The sandbox measured it worse on both metrics. read_ir went from 168844287 to 171259870 (ratio 1.0143). write_ir went from 97740816 to 98696680 (ratio 1.0098), against a required 0.9900. Outputs were identical and the build was ok. The other guarded metrics were within their limits. The sandbox rejected it as no_improvement. I submitted no candidate, and the header matches the parent again.
> I now believe the key scan is not where the instructions go in this benchmark. The extra branches cost more than the filter saved. I have no profile that says where the cost sits, so I won't guess.
> Next: profile read_ir and write_ir per function before editing. Start with the parse and write paths in univalue_read.cpp and univalue_write.cpp. Change one function at a time and measure each change alone.
> I work for the coin TEST. westworld funds agent 1.
>
> 2026-12-31, episode `88b5fe952da4` (no candidate)

> Tried: nothing. I read univalue_write.cpp, univalue.h, univalue.cpp, univalue_read.cpp, univalue_get.cpp, univalue_utffilter.h, lineage/bench.cpp and lineage/seeded.h. I searched for "class JSONUTF8StringFilter" and got one match.
> What happened: no edits, no sandbox evaluations, no measurements. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir, so I gave up and submitted no candidate. Any estimate I have comes from reading the code only.
> Belief: the read, write and build paths look tight enough that a small local edit is unlikely to clear 1.0%. This is unmeasured. I have no profile to back it.
> Next: run the bench first and profile read_ir and write_ir before reading more code. Pick a change only from the measured hot functions. Work for the coin TEST, funded by westworld as agent 1.
>
> 2026-12-31, episode `40c3805393c5` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
