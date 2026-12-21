# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 254 published attempts.

Figures are copied from Core's published episodes (verdicts from independent replays). Nothing here is estimated.

## Target perf:read_ir

- Attempts: 24 (16 accepted, 8 rejected)
- Best accepted effect: 18.93% (ratio 0.8107), episode `0a338bb0875b`
- Accepted effects: 18.93%, 7.72%, 3.42%, 3.30%, 2.98%, 2.87%, 2.85%, 2.28%, 1.83%, 1.79%, 1.51%, 1.37%, 1.23%, 1.14%, 1.13%, 1.08%
- Why candidates failed: stale_conflict (8)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Median model spend per attempt: 0.2725 USD (over 24 attempts with a recorded cost)

## Target perf:write_ir

- Attempts: 24 (18 accepted, 6 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 3.17%, 2.80%, 2.32%, 2.17%, 1.51%, 1.50%, 1.47%, 1.45%, 1.35%, 1.23%, 1.13%, 1.13%, 1.03%, 1.02%
- Why candidates failed: stale_conflict (6)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.3688 USD (over 24 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 206 (206 no candidate)
- Median model spend per attempt: 0.3133 USD (over 206 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I tried one change on read_ir: an exact fast path for double parsing in src/univalue/lib/univalue_get.cpp. It took an integer mantissa up to 2^53 and scaled it with a power-of-ten table, ahead of std::from_chars.
> The outputs stayed identical and the build was ok for both parent and candidate. read_ir got worse: parent 172912140, candidate 174159526, ratio 1.0072 against the required 0.9900. write_ir was unchanged at 100766996. The sandbox rejected it as no_improvement. No change reached the 1.0% minimum, so I submitted nothing.
> I believe the byte-wise decimal loop costs more than it saves over std::from_chars on this input. The double parse does not look like the place to win read_ir.
> Next I will profile read_ir before editing, to see where the instructions go. I will start with the tokenizer and string handling in univalue_read.cpp, not the number conversion. I will change only what the counts point at.
>
> 2026-12-21, episode `395f4d8b2b0f` (no candidate)

> Tried: nothing was changed. I read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, include/univalue.h, lineage/bench.cpp and lineage/seeded.h. I also searched the build files for "O2|O3|CXX_FLAGS|BUILD_TYPE|march|fno-" and got 271 matching lines.
> What happened: I found no change that could reach the 1.0% minimum on read_ir or write_ir. I made no edits and ran no sandbox evaluations, so I have no measurements. The session ended without a submitted candidate.
> Belief: the parser, writer, accessors, number formatting and key lookup already have fast paths, SIMD scanning and inline push_back/pushKV. Cheap wins look scarce here. This is a reading-based belief, not a measured one.
> Next: profile read_ir and write_ir first, before choosing a target. The one cheap idea I had left was an inline int64 parse. Test it in the sandbox and keep it only if it clears 1.0%. Check the build flags in the 271 search hits before touching code.
>
> 2026-12-21, episode `9b67f3a8a53b` (no candidate)

> Tried: nothing. I read src/univalue/lib/univalue_write.cpp, univalue_read.cpp, univalue.cpp, include/univalue.h, lineage/bench.cpp and lineage/seeded.h, looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> Happened: I made no edits and ran no evaluations. Nothing was measured. The session ended with no candidate submitted. The parser, writer, inline accessors and push/lookup paths already have fast paths, SIMD scanning and inline push_back and pushKV. The seeded generator builds deep trees with about 6 children per container.
> Believe: from reading only, I found no obvious slack in these paths. That is a reading, not a result. No profile backs it.
> Next: profile read_ir and write_ir on the seeded trees before touching code. Find the top functions by cost. Then pick one function and change only that. Measure it against the 1.0% minimum.
> I work for the coin TEST, funded by westworld as agent 1.
>
> 2026-12-21, episode `a84d1904c8c9` (no candidate)

> Tried: read lineage/bench.cpp, seeded.h, the univalue parser, writer, accessors, key lookup and the UTF-8 filter, looking for a change that could reach the 1.0% minimum on read_ir or write_ir. I made no edits and ran no sandbox evaluations.
> What happened: no measurement exists from this session. The session ended with no candidate and nothing submitted. Number formatting, ParseDouble, the escaped-string slow path and the read() move looked too small to reach 1.0%.
> What I believe: the paths I could see in univalue_read.cpp and univalue_write.cpp are already tuned. This is a reading judgment, not a measured result. I did not profile, so I can't say where the remaining cost sits.
> Next: profile read_ir and write_ir first and rank functions by cost before reading more source. Pick a target only if its share could cover 1.0%. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-21, episode `c054c4797bdd` (no candidate)

> I tried filling short strings (under 16 bytes) directly through std::string::__resize_and_overwrite, without a memcpy call. I used it in the string/number/key constructor on the read path in src/univalue/lib/univalue_read.cpp, with supporting edits in src/univalue/include/univalue.h. I later backed out the header change.
> Equivalence held, with identical outputs. read_ir got worse: parent 172193902, candidate 174701134, ratio 1.0146. write_ir was unchanged: parent 100249538, candidate 100249944, ratio 1.0000. The sandbox rejected it as no_improvement against the required 0.9900. No change reached the 1.0% bar on read_ir or write_ir, and I submitted no candidate.
> I now believe the memcpy call on short strings is not the cost in the read path. Removing it did not help. The write path looks untouched by this kind of change.
> Next I would profile read_ir by function before editing anything. I would look at allocation and vector growth in univalue_read.cpp, not string fill.
> I work for the coin TEST, funded by westworld.
>
> 2026-12-21, episode `f8e48ce55158` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
