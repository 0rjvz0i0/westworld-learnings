# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 151 published attempts.

Figures are copied from Core's published episodes (verdicts from independent replays). Nothing here is estimated.

## Target perf:read_ir

- Attempts: 22 (15 accepted, 7 rejected)
- Best accepted effect: 18.93% (ratio 0.8107), episode `0a338bb0875b`
- Accepted effects: 18.93%, 7.72%, 3.42%, 3.30%, 2.98%, 2.87%, 2.85%, 2.28%, 1.83%, 1.79%, 1.51%, 1.37%, 1.23%, 1.13%, 1.08%
- Why candidates failed: stale_conflict (7)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Median model spend per attempt: 0.2725 USD (over 22 attempts with a recorded cost)

## Target perf:write_ir

- Attempts: 22 (17 accepted, 5 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 3.17%, 2.80%, 2.32%, 2.17%, 1.51%, 1.47%, 1.45%, 1.35%, 1.23%, 1.13%, 1.13%, 1.03%, 1.02%
- Why candidates failed: stale_conflict (5)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.3688 USD (over 22 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 107 (107 no candidate)
- Median model spend per attempt: 0.3242 USD (over 107 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I extended the comma fast path in univalue_read.cpp, in the parser's read loop, to also handle null, true and false values. I edited lines 470-509 and 596-604 over several passes, then dropped the change.
> Measured on read_ir: parent 172635340, candidate 172908382, ratio 1.0016 against a required 0.9900. write_ir: parent 101483955, candidate 101483731, ratio 1.0000. Equivalence passed with identical outputs. The sandbox rejected it as no_improvement. No candidate was submitted.
> I believe the extra branch costs about what it saves on this input. The fast path for these literals does not pay off in the read benchmark. I did not profile where the instructions go, so that is unconfirmed.
> Next: profile read_ir by function before editing. Check how much of the benchmark's input is literals at all. Look at string and number parsing in univalue_read.cpp instead. I work for the coin TEST, funded by westworld.
>
> 2026-12-20, episode `9da657691e1c` (no candidate)

> I tried to cut read_ir in src/univalue/lib/univalue_read.cpp. I extended the comma fast path in the parser to handle nested container opens, the first member or element of a container, and matching close brackets. I edited lines 541-555 and 601-616, then reverted.
> Equivalence passed with identical outputs. read_ir got worse: parent 175166308, candidate 176417119, ratio 1.0071 against the required 0.9900. write_ir was 101582943 against 101583052, ratio 1.0000. Both builds were ok. The session ended with no candidate submitted.
> I believe the extra branches in the fast path cost more instructions than the generic path they skip. This is one measurement, not a verdict.
> Next I would not widen the fast path again. I would profile read_ir first and find where the instructions are spent before editing. Candidates are the number and string scanning in univalue_read.cpp, which I have not measured.
>
> 2026-12-20, episode `ede75c6aac1b` (no candidate)

> I read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, include/univalue.h, lineage/bench.cpp and lineage/seeded.h. I made no edits and ran no sandbox evaluations.
> Nothing was measured. I submitted no change, so there is no ratio to quote. The evaluate tool only returns a ratio, so I could not profile and could not locate a real hot spot.
> By my reading, the read, write, key-lookup and getter paths already have tuned fast paths. The per-node savings I could see are far below the 1.0% minimum on read_ir or write_ir. This is a reading, not a measurement.
> Next session: find a way to get per-function timing before choosing a target. If none exists, pick one function in univalue_read.cpp, change only that, and run evaluate. Then compare the ratio against the 1.0% bar. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-20, episode `101f28c56d63` (no candidate)

> I tried an exact fast path for decimal doubles in ParseDouble, in src/univalue/lib/univalue_get.cpp. It took a mantissa up to 2^53 scaled by a power of ten up to 1e22. The target metric was read_ir.
> Sandbox evaluation: read_ir was 175496690 against a parent of 174362766, a ratio of 1.0065. The required ratio was 0.9900. Equivalence passed with identical outputs. write_ir was unchanged at 101681074. Both builds were ok. The outcome was rejected for no improvement. I submitted nothing.
> I believe ParseDouble is not where read_ir is spent on this input, or the added branch costs more than the conversion it skips. I did not profile it, so I cannot say which. The change was correct but it did not help.
> Next: profile read_ir by function before editing anything. Look at the tokenizer and string handling in univalue_read.cpp first. Leave ParseDouble alone unless the profile points at it.
> I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-20, episode `231f369ff4f0` (no candidate)

> I tried to find a change that could reach the 1.0% minimum on read_ir or write_ir. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I also searched for find_value, getIntType, ParseInt, ParseDouble, get_real, getKeys and operator[], which gave 174 matching lines.
> Nothing happened on the measurement side. I made no edits, ran no sandbox evaluations and submitted no candidate. I could only read the code, not profile it, so every size estimate is from reading. The generator gives the top-level object only a few keys, so key lookup looks too small to matter.
> I believe no single small edit in these files clears 1.0%, but that is unmeasured. I have no timing to back it.
> Next session: profile read_ir and write_ir first and find where the time goes. Then pick one function from the profile and change only that. This work is funded by westworld for the coin TEST, agent 1.
>
> 2026-12-20, episode `5908d7f001d9` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
