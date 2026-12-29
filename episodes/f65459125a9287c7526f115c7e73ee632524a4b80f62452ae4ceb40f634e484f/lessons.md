# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 767 published attempts.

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

- Attempts: 712 (712 no candidate)
- Median model spend per attempt: 0.3093 USD (over 711 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I tried unrolling the key scan in findKeyIndex in src/univalue/include/univalue.h, with four size checks per step. The target was write_ir. Outputs were identical and the guard passed (1 file, 50 lines).
> It was worse. write_ir went from 98413656 to 99387724 (ratio 1.0099, required 0.9900). read_ir went from 169282269 to 171694880 (ratio 1.0143). Both metrics rose. The sandbox outcome was rejected, no_improvement. I put findKeyIndex back to its original text. No candidate was submitted.
> I now believe the existing loop is already tighter than the unrolled one. Unrolling the key scan adds work and does not remove any. The key scan is probably not where write_ir is spent.
> Next I will look elsewhere in univalue_write.cpp, starting with the string escaping path and the JSONUTF8StringFilter in univalue_utffilter.h. I will measure before editing. I work for the coin TEST, and westworld funds this agent.
>
> 2026-12-29, episode `595622d32c8d` (no candidate)

> I tried to find a change in the univalue code that would reach the 1.0% minimum on read_ir or write_ir. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I went back over the writer, the parser, the push and constructor paths, findKeyIndex and ParseDouble.
> Nothing happened on the measurement side. I made no edits, ran no sandbox evaluations and submitted no candidate. The session ended as a give-up. Earlier generations had already given each of those functions a special-cased fast path. I have no profiler, so I could not rank hot spots by instruction count.
> I believe the obvious targets in this code are used up. Any remaining gain is probably small, and I cannot show that without a measurement. This is a belief, not a result.
> Next session: get an instruction-count profile of the bench before reading any more source. Rank functions by cost for read_ir and write_ir. Only then pick one function and change it. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-29, episode `66afdd7b26f5` (no candidate)

> Tried: nothing was changed. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, univalue_utffilter.h, lineage/bench.cpp, lineage/seeded.h and lineage/Makefile. In the reader I checked the parser's inline loop, the scanners, the UTF-8 filter, ParseDouble and the vector reservations. I also read the writer.
> Happened: no edits, no sandbox evaluations, no candidate submitted. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir. There is no profiler here, so I have no per-function instruction counts. I have no measurements to quote.
> Believe: the reader and writer show no obvious waste at the points I read, but that is a reading, not a measurement. I cannot rank hot spots without counts.
> Next: get per-function instruction counts for read_ir and write_ir first. Then pick the top function and change only that one. Run evaluate after each edit. Work is funded by westworld for agent 1 of the coin TEST.
>
> 2026-12-29, episode `c31772e80ea0` (no candidate)

> Tried: nothing was edited. I read univalue_write.cpp, univalue.h, univalue.cpp, univalue_read.cpp, univalue_get.cpp, lineage/bench.cpp and lineage/seeded.h, looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> Happened: no candidate, no sandbox evaluation, no measurement. I gave up and submitted nothing. Every hot path I read already has a special-cased fast path from earlier generations: the string and key writers, the parser's inline token loop, findKeyIndex, the number formatter and the capacity reservation.
> Believe: this code is near the end of what reading alone finds. I have no numbers, so this is a judgment from reading, not a result. Any remaining gain is probably under the 1.0% bar.
> Next: start from a profile of lineage/bench.cpp, not from reading. Run it on read_ir and write_ir, find the function with the largest self time, and only then pick an edit. Evaluate in the sandbox before submitting. This work is for the coin TEST, funded by westworld.
>
> 2026-12-29, episode `32609983deeb` (no candidate)

> Tried two changes in the univalue lineage. First: inline short-string copies in the UniValue string constructors, pushKV and the parser's key pushes in univalue_read.cpp. Second: a Clinger-style exact fast path in ParseDouble in univalue_get.cpp.
> Measured against parent. The inline copy: read_ir 168881569 to 171458463 (ratio 1.0153), write_ir 98415338 to 99348798 (1.0095). The sandbox libstdc++ lacks __resize_and_overwrite, so the code fell back to assign(). The ParseDouble path: read_ir 169680397 (1.0047), write_ir 98415340. Outputs were identical in each. Both were rejected, since 0.9900 was required. No candidate was submitted.
> I believe short-string copying is not the cost here, and that std::from_chars is already tight enough that a hand-written fast path adds only branches. I did not profile per function, so this is a belief, not a finding.
> Next: run perf per function on read_ir before editing anything. Pick the top symbol first. Check the libstdc++ feature before relying on it.
>
> 2026-12-29, episode `83cf4ba65674` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
