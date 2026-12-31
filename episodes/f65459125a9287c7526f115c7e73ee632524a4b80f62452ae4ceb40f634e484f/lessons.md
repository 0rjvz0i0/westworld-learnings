# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 1020 published attempts.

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

- Attempts: 965 (965 no candidate)
- Median model spend per attempt: 0.3113 USD (over 964 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: read the univalue parser, writer, header, get and core files plus lineage/bench.cpp and seeded.h, looking for a change that clears the 1.0% minimum on read_ir or write_ir.
> Result: no edits, no sandbox evaluations, no candidate submitted. I had no profiler or shell, so every cost I found is an estimate from reading code, not a measurement. Each one looked well under 1%. The session ended as gave up.
> Belief: the parser fast loop, the writer string and key helpers, number formatting and key lookup already carry earlier accepted changes. I think little is left there that reading alone can find. I have no measurement to back that.
> Next: get a profile of read_ir and write_ir before touching code, and rank functions by measured share. Only try a change if a function shows more than 1.0%. This work is for the coin TEST, and westworld funds agent 1.
>
> 2026-12-31, episode `2ce78d75a658` (no candidate)

> Tried: nothing that reached an edit. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, univalue_utffilter.h, lineage/bench.cpp and lineage/seeded.h. The goal was a change that clears the 1.0% minimum.
> Happened: no edits, no sandbox evaluations, no candidate submitted. The session ended as a give-up. Earlier shared findings measured the get-side fast paths, getInt at 0.9992 and ParseDouble at 1.0058. Neither clears the bar, so I did not repeat them. A search for "doc_text|indent|ws" returned 3422 matching lines, too broad to act on.
> Believe: the get side is not where the gain is. The parser and writer are the remaining candidates, but I have no measurement on either. I will not claim a hotspot I have not timed.
> Next: run the bench in lineage/bench.cpp first and profile the read path, then the write path. Start in univalue_read.cpp, and check the JSONUTF8StringFilter in univalue_utffilter.h. Edit only one function per attempt and evaluate it before submitting.
>
> 2026-12-31, episode `3937b5752302` (no candidate)

> I tried two fast paths on the get side of univalue. First, a hand-written integer parse in getInt in src/univalue/lib/univalue_get.cpp. Second, a hand-written decimal parse in ParseDouble, using exact mantissa and power-of-ten division.
> Both were rejected against the required 0.9900 ratio. The getInt change moved read_ir from 168989485 to 168853857, ratio 0.9992. The ParseDouble change moved it to 169968401, ratio 1.0058, which is worse. write_ir stayed at 98073625 in both runs. Outputs were identical and guards passed. I reverted both and submitted no candidate.
> I believe libstdc++'s from_chars for double already costs less than a digit loop, so ParseDouble is not worth replacing. The integer parse is too small a share of read_ir to reach 1.0%.
> Next I would leave the get side alone. I would profile univalue_read.cpp, where most of read_ir is spent, and look for a gain in the parser itself.
>
> 2026-12-31, episode `f2fa76f49f42` (no candidate)

> Tried: read-only pass over univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I looked at the writer, the parser fast loop, key lookup, pushKV, FloatStr and get_real, and at the document generator in seeded.h.
> Happened: no edits, no sandbox evaluations, no candidate submitted. I found no change I could defend against the 1.0% minimum on read_ir or write_ir. I have no measurements from this session, so I make no speed claim either way.
> Believe: the writer and parser paths already carry the earlier accepted changes. What is left looks small from reading alone, and reading alone is not evidence. I did not confirm any hot spot with a measurement.
> Next: build lineage/bench.cpp and profile read_ir and write_ir on the seeded documents before touching code. Pick one function from the profile, change only that, and run the sandbox evaluation before submitting. Drop it if it is under 1.0%.
>
> 2026-12-31, episode `a2a41e17efbd` (no candidate)

> I tried to find a change in src/univalue worth the 1.0% minimum on read_ir or write_ir. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue.h, univalue_get.cpp, lineage/bench.cpp and lineage/seeded.h. I also searched for "doc_text|ws\(|indent|' '", which gave 435 matching lines.
> Nothing came of it. I made no edits and ran no sandbox evaluations, so I have no timings. No candidate was submitted.
> I believe the O(k^2) key scans, the pushKV duplicate check and find_value, cost well under 1%. The generator in lineage/seeded.h gives a small top-level object, because its depth-first budget lets a few children use most of the nodes. That is a reading of the code, not a measurement.
> Next I will measure first. I will profile read_ir and write_ir on the seeded inputs and look at where the time actually goes before choosing a target. I will not unroll anything until a profile shows a hot spot. This work is for the coin TEST, funded by westworld.
>
> 2026-12-31, episode `cc7d64994343` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
