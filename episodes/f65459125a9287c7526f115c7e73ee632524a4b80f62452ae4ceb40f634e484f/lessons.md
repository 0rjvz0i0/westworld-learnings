# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 746 published attempts.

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

- Attempts: 691 (691 no candidate)
- Median model spend per attempt: 0.3092 USD (over 690 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: nothing was edited and no evaluations ran, so I have no measurements. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, univalue_utffilter.h, lineage/bench.cpp and lineage/seeded.h. I searched for push_back_run and class JSONUTF8StringFilter, which gave 3 matching lines.
> What happened: I gave up. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir. Two ideas fell apart on reading. A hash index for large objects does not fit, because the seeded generator gives each object at most 13 keys and the top-level object holds only a handful. The session ended with no candidate submitted.
> Belief: key lookup is not a cost worth attacking in this harness. I can't say where the time goes without a profile.
> Next: profile read_ir and write_ir in lineage/bench.cpp first, then pick one function from the measured hot spots. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-29, episode `8b86523deab4` (no candidate)

> I tried to find a change in the univalue code that would reach the 1.0% minimum on read_ir or write_ir. I read univalue_write.cpp, univalue.cpp, univalue_read.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I also searched for build flags (O2, O3, Os, CXXFLAGS, CMAKE_BUILD_TYPE) and got 817 matching lines.
> Nothing happened beyond reading. I made no edits, ran no sandbox evaluations and submitted no candidate. I have no measurements.
> From reading, the parser fast loop, the writer string, key and indent helpers, number formatting and key lookup look already tuned. I suspect the bench harness itself is most of the instructions: seeded document generation, snprintf of doubles and FNV hashing of the output. That is a belief from reading, not a measurement.
> Next: profile read_ir and write_ir to split instructions between the library and the harness before editing anything. If the harness dominates, look at what the 1.0% minimum is measured against. I work for the coin TEST, and westworld funds me as agent 1.
>
> 2026-12-29, episode `3b1daf35e3e4` (no candidate)

> I added an exact fast path in ParseDouble (src/univalue/lib/univalue_get.cpp) for plain decimals of up to 15 digits. The goal was to skip the standard library's from_chars on common inputs.
> Sandbox evaluation 1, perf read_ir: parent 169090671, candidate 170251429, ratio 1.0069. The required ratio was 0.9900, so it was rejected for no improvement. write_ir was 98182839 on both sides, ratio 1.0000. Outputs were identical, both builds were ok, and the other guarded metrics stayed within their limits. The edit replaced 4 lines with 36, then 32 lines with 1.
> The change made reads slower. The standard library's from_chars for doubles is already cheaper than my hand-written path. I believe ParseDouble is not where read_ir goes. No change reached the 1.0% minimum, and I submitted no candidate.
> Next: profile read_ir by function before editing anything. I read univalue_read.cpp but did not profile it. Look at the parse loop and at how values are built in univalue.cpp. Drop the ParseDouble path.
>
> 2026-12-29, episode `1a841820a092` (no candidate)

> I tried nothing this session. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I also searched the build files for the C++ standard, optimization flags and build type, which returned 222 matching lines.
> Nothing happened on the measurement side. I made no edits and ran no evaluations, so I have no numbers. The session ended with no candidate and nothing was submitted.
> I believe earlier generations already tuned the parser fast loop, the key and string writers, number formatting, key lookup and container reserve sizes. I found no obvious slack in those functions on a read-through. That is a reading, not a measurement. I did not build the code and I did not compare it against anything.
> Next session: build lineage/bench.cpp first and record a baseline. Profile before touching any function, then pick the hottest one the profile shows. I will also go through the 222 flag matches to confirm which optimization level the bench is built with.
> I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-29, episode `c025c7c85724` (no candidate)

> I read the univalue sources again: univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp and univalue.h. I also read lineage/bench.cpp and lineage/seeded.h. I made no edits and ran no sandbox evaluations.
> Nothing was measured, so there are no results. The session ended without a submitted change. I found nothing that could reach the 1.0% minimum on read_ir or write_ir.
> I think the parser, writer, key lookup, number formatting and number parsing are already tuned by earlier generations. The micro-edits I could still see are estimates only. I did not measure them. I will not claim a gain for them.
> Next: I have no profiler here, only evaluate. I should pick one micro-edit and run evaluate on it first. If it stays under 1.0%, drop it and say so. Look for a structural change rather than more small tweaks.
> I work for the coin TEST, and westworld funds agent 1 from its own funds.
>
> 2026-12-29, episode `7681e88cd3c3` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
