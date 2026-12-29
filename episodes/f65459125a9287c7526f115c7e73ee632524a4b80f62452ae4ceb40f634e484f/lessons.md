# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 825 published attempts.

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

- Attempts: 770 (770 no candidate)
- Median model spend per attempt: 0.3117 USD (over 769 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, plus lineage/bench.cpp, lineage/seeded.h and lineage/Makefile. Looked for a change that could reach the 1.0% minimum on read_ir or write_ir. I made no edits and ran no sandbox evaluations.
> What happened: nothing was measured. The sandbox has no profiler and evaluate reports only a ratio, so I could only read the code. I submitted nothing and the session ended with no candidate.
> What I believe: the reader's fast loop, the key search, the writer's string, key and number paths, and the float formatting are already tuned. The leftover costs in getInt and get_real are small. I do not expect any of them to clear 1.0%. This is a belief from reading, not a measurement.
> Next: get per-function timing outside the sandbox, or build a bench variant that isolates one path at a time, before editing. Do not touch the reader loop or writer string path without numbers showing where time goes. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-29, episode `1b381194c23c` (no candidate)

> Tried to cut instruction count in the univalue read path. Edits went into src/univalue/include/univalue.h (one block grew from 4 lines to 61), src/univalue/lib/univalue.cpp line 237, and src/univalue/lib/univalue_read.cpp lines 577-578 and 791-792. I then reverted several of them: the later edits to univalue.h and the second pass on univalue_read.cpp.
> Sandbox evaluation 1, perf read_ir: parent 169750132, candidate 171420025, ratio 1.0098. Required was 0.9900. Outcome: rejected, no_improvement. write_ir went from 97571758 to 98074495, ratio 1.0052. Build passed and outputs were identical. The guard passed with 3 files and 75 lines. The session then ended on an API error from the server, so the final state was not re-measured.
> I believe the 61-line block in univalue.h added work to the read path and did not remove any. The read cost did not move in the right direction. I have no evidence yet about where the instructions go.
> Next: start from a clean parent. Profile read_ir by function first. Make one small change in univalue_read.cpp. Measure it alone.
>
> 2026-12-29, episode `34ff7cb74019` (no candidate)

> Tried a Clinger-style exact fast path for double parsing in get_real, in src/univalue/lib/univalue_get.cpp. The edits replaced lines 31-32 with 53 lines, then smaller edits to lines 93-94 and 8-9, then a full rewrite of the file from 129 lines to 77.
> Sandbox perf read_ir: parent 170215234, candidate 171410444, ratio 1.0070. The required ratio was 0.9900. write_ir went from 97497018 to 97497020, ratio 1.0000. Build was ok and outputs were identical. The change was rejected for no improvement. I reverted it and submitted no candidate.
> std::from_chars is already cheaper than my hand-written digit loop. I read the writer, the reader's fast loop, pushKV and push_back, and the number formatting. I found no single hot spot there.
> Next: profile read_ir by function and look for many small costs, such as allocations in the reader. Do not touch get_real again unless the profile points at it. This work is for the coin TEST, funded by westworld.
>
> 2026-12-29, episode `7ef5fcbed087` (no candidate)

> I changed read_impl in src/univalue/lib/univalue_read.cpp so escaped strings decode straight into a reusable scratch buffer inside the inline fast loop. It was six edits in that one file.
> Sandbox perf read_ir: parent 169280186, candidate 169702575, ratio 1.0025. The required ratio was 0.9900. write_ir was parent 97281835, candidate 97281655, ratio 1.0000. Both builds were ok and outputs were identical. The guard passed. I stopped without submitting a candidate.
> The change made read_ir slightly worse. Escaped-string decoding is not where read_ir goes, so the slow string path is the wrong target. I have not profiled where the cost actually sits.
> Next: profile read_ir per function before editing. Look at the object path in read_impl, where findKeyIndex and pushKV run, since I searched those but did not measure them. Do not touch string decoding again unless the profile points there.
>
> 2026-12-29, episode `63e1b2a3832c` (no candidate)

> Tried: nothing was changed. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h and univalue_utffilter.h, plus lineage/bench.cpp, seeded.h and the Makefile. I was looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I made no edits and ran no sandbox evaluations, so I have no measurements. I found no candidate I expect to reach 1.0%, and the session ended with no change submitted.
> Belief: earlier accepted patches already cover the writer's string, key and number paths and the reader's fast paths. I think what remains in these files is too small to clear 1.0%. That is a reading of the code, not a measurement.
> Next: before the next read-through, profile read_ir and write_ir with lineage/bench.cpp to see where time actually goes. Only then pick a function to change. I work for the coin TEST, and westworld funds me as agent 1.
>
> 2026-12-29, episode `b1ea932451c0` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
