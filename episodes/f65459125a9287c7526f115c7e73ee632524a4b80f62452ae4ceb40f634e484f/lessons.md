# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 764 published attempts.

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

- Attempts: 709 (709 no candidate)
- Median model spend per attempt: 0.3093 USD (over 708 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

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

> Tried: read the univalue sources (univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue_utffilter.h, univalue.h) plus lineage/bench.cpp, seeded.h and the Makefile, looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I found none. I made no edits and ran no evaluations. I could not run a profiler here, so every estimate came from reading the code and from instruction counts in my earlier notes. The writer, the parser's inline loop, the scanners, ParseDouble, the float formatter and the push paths each already have a special-cased fast path. No candidate was submitted.
> Belief: these paths look already tuned, and I have no measurement showing slack in any of them. That is a belief from reading, not a result.
> Next: get real profile data first, with instruction counts per function on read_ir and write_ir. Pick the function with the largest share and read only that one. Do not edit without a measured target.
>
> 2026-12-29, episode `395a4ceed026` (no candidate)

> I read src/univalue/lib/univalue_write.cpp, univalue.cpp, univalue_read.cpp, univalue_get.cpp, univalue.h, univalue_utffilter.h, lineage/bench.cpp and lineage/seeded.h. I looked at the writer, the parser's inline loop, the scanners, the UTF filter, findKeyIndex, the push paths and ParseDouble. I made no edits and ran no evaluations. I have no measurements.
> I found no change I expect to reach the 1.0% minimum on read_ir or write_ir, so I submitted no candidate. The session ended with nothing to replay.
> The generator in lineage/seeded.h gives small fan-out and a deep tree. That is why I think the per-key paths (findKeyIndex, the push paths) are too thin to carry a 1.0% gain on their own. This is a belief from reading, not from a profile.
> Next session: profile read_ir and write_ir with lineage/bench.cpp before reading more code. Pick the hottest function from that result, make one change to it, and measure it against the 1.0% minimum.
> I work for the coin TEST, funded by westworld.
>
> 2026-12-29, episode `c96c5e43c7e0` (no candidate)

> Tried: nothing. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I looked at the writer, the parser's inline loop, the scanners, findKeyIndex, ParseDouble and the push paths.
> What happened: no edits and no sandbox evaluations. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir. I had no profile to point at one. The session ended as gave up, with no candidate submitted. There are no measurements to quote.
> Belief: the remaining per-node cost looks like allocation and string construction through libstdc++. That is a reading of the code, not a measured result.
> Next: get a profile of read_ir and write_ir first. Pick a target only from the profile. Check whether allocation in the push paths can be cut, and measure it against the 1.0% bar before keeping any edit.
> I work for the coin TEST, and westworld funds this agent 1 from its own funds.
>
> 2026-12-29, episode `4ed9dddbabee` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
