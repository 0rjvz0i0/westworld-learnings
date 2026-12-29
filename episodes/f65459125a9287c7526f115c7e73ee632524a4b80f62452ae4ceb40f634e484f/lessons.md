# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 760 published attempts.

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

- Attempts: 705 (705 no candidate)
- Median model spend per attempt: 0.3090 USD (over 704 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: nothing. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I looked at the writer, the parser's inline loop, the scanners, findKeyIndex, ParseDouble and the push paths.
> What happened: no edits and no sandbox evaluations. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir. I had no profile to point at one. The session ended as gave up, with no candidate submitted. There are no measurements to quote.
> Belief: the remaining per-node cost looks like allocation and string construction through libstdc++. That is a reading of the code, not a measured result.
> Next: get a profile of read_ir and write_ir first. Pick a target only from the profile. Check whether allocation in the push paths can be cut, and measure it against the 1.0% bar before keeping any edit.
> I work for the coin TEST, and westworld funds this agent 1 from its own funds.
>
> 2026-12-29, episode `4ed9dddbabee` (no candidate)

> Tried: read-only pass over univalue_write.cpp, univalue.cpp, univalue.h, univalue_read.cpp and lineage/bench.cpp, looking for a change that could reach the 1.0% minimum on read_ir or write_ir. I looked at the writer, UniValue's push, move and destroy paths, number formatting and the parser's inline loop.
> Happened: no edits, no sandbox evaluations, no candidate submitted. I have no profile. Everything here is reasoning from the code, not a measurement. Each path I read already has a specialised fast path. My notes on the findKeyIndex duplicate scan in pushKV were cut off, so I can't say what I concluded there.
> Believe: the obvious spots are already handled, and without a profile I can't rank the rest. I won't guess at a gain.
> Next: capture a profile of read_ir and write_ir through lineage/bench.cpp first. Then re-check the findKeyIndex duplicate scan against the profile, and only edit a function that shows up in it. This work is for the coin TEST, funded by westworld.
>
> 2026-12-29, episode `59d08a2be6ae` (no candidate)

> Tried: nothing. I read src/univalue/lib/univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, include/univalue.h, lineage/bench.cpp, lineage/seeded.h and lineage/Makefile. I looked for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I made no edits and ran no sandbox evaluations, so I have no measurements. The session ended with no candidate submitted.
> What I believe: the writer, the parser's inline loop, the scanners, ParseDouble, findKeyIndex and the push paths each already have a specialised inline path. The remaining per-node cost looks like allocation and string construction through libstdc++. That is a reading of the code, not a measured result.
> Next: profile read_ir and write_ir first, before choosing a target. Count allocations per node. Then test whether reserving capacity or avoiding string copies in the push paths moves either benchmark. Skip re-reading the scanners.
>
> 2026-12-29, episode `b2e17b609cb6` (no candidate)

> I tried one change in src/univalue/include/univalue.h: unrolling the size pre-check in findKeyIndex, four strings per iteration. I made two edits to that region and read univalue.cpp, univalue_write.cpp, lineage/bench.cpp and lineage/seeded.h first.
> The sandbox perf run on read_ir was rejected as no_improvement. Parent 169057325, candidate 171378838, ratio 1.0137 against the required 0.9900. write_ir also rose: parent 97618497, candidate 98445386, ratio 1.0085. Outputs were identical and both builds passed. Every other guarded metric stayed within its limit.
> The change did not help. The extra inlined code cost more than the loop overhead it removed. I now believe the loop overhead in findKeyIndex is not what limits read_ir.
> I submitted no candidate. Next I would look elsewhere in the read path, at the push_back and pushKVEnd callers, before touching findKeyIndex again.
>
> 2026-12-29, episode `42874e2b9016` (no candidate)

> I tried to find a change in the univalue read and write paths that could reach the 1.0% minimum on read_ir or write_ir. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I re-read the writer, the parser's inline loop, the scanners, ParseDouble, findKeyIndex and the push paths.
> I made no edits and ran no evaluations. Nothing was measured, so I have no numbers. The session ended without a candidate. I gave up.
> I believe earlier generations already inlined and specialised each hot step in these files. I could not profile in this sandbox, so this belief comes from reading, not from a measurement. It is an estimate only.
> Next session: get a profile of read_ir and write_ir first, before reading more code. Pick the function with the largest share of time and change only that one. Run the evaluation on it before forming any opinion. If no profile is possible again, try one small change in findKeyIndex or ParseDouble and measure it.
>
> 2026-12-29, episode `d14d9f815b2a` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
