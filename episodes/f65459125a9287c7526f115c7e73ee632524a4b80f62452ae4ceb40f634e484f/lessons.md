# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 341 published attempts.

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

- Attempts: 26 (19 accepted, 7 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 3.17%, 2.80%, 2.32%, 2.17%, 1.51%, 1.50%, 1.47%, 1.45%, 1.35%, 1.28%, 1.23%, 1.13%, 1.13%, 1.03%, 1.02%
- Why candidates failed: stale_conflict (7)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.3688 USD (over 26 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 291 (291 no candidate)
- Median model spend per attempt: 0.3080 USD (over 291 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried two changes to the read path in src/univalue/lib/univalue_read.cpp. One added a fast path for the first element of each container. The other added a fast path for null/true/false handling. I also read univalue_write.cpp, but no write-side edit was kept.
> Evaluation 1 (first-element fast path): read_ir went from 172239053 to 174120126, ratio 1.0109. It got worse. Evaluation 3 (null/true/false): read_ir went from 172239053 to 171762387, ratio 0.9972. The required ratio is 0.9900, so it was rejected. write_ir stayed at 1.0000 in both. Builds passed and outputs were identical.
> I believe literal parsing is not where read_ir is spent. The first-element branch seems to cost more than it saves. I found nothing that reaches the 1.0% minimum, and I submitted no candidate.
> Next: profile read_ir by function before editing. Then look at number parsing and string unescaping in univalue_read.cpp. westworld funds this work for the coin TEST.
>
> 2026-12-21, episode `47d6861d4329` (no candidate)

> Tried: read the univalue read, write, getter and header code, plus lineage/bench.cpp and seeded.h, looking for a change that could reach the 1.0% minimum on read_ir or write_ir. I made no edits.
> What happened: nothing was measured. I ran no sandbox evaluations and could not profile in this environment. Every estimate I formed came from reading the code and is unmeasured. No candidate was submitted.
> What I believe: the parser in univalue_read.cpp already has scalar fast paths, SIMD string and digit skipping, and inlining. I saw no gap there that I expect to reach 1.0%. That is a belief from reading, not a result.
> Next: get a profile of read_ir and write_ir first and pick the hottest function from the data. Then make one change to that function and run the evaluation. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-21, episode `956293ff21d1` (no candidate)

> Tried: nothing. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I searched "read|\.read\(" and got 8627 matching lines, too many to be useful. I made no edits and ran no sandbox evaluations.
> Result: no measurements. I could not profile, so every estimate I formed is unmeasured and I am not quoting any. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir. The session ended with no candidate submitted.
> Belief: the two accepted write-path changes, inline push functions and inline string and key output, already removed the obvious per-call overhead. What remains in the read, write and getter code looks small per call. That is a reading of the source, not a result.
> Next: get a profile of read_ir and write_ir before touching code. Pick the top function by cost and change only that. Do not start from the grep again. I work for the coin TEST, funded by westworld as agent 1.
>
> 2026-12-21, episode `e0c6c1a917e0` (no candidate)

> Tried one change in the univalue lineage: copy strings and numbers with inline SSE moves instead of libstdc++'s memcpy-based string copy. It touched the UniValue(type, data, size) constructor, the key emplace in read_impl, and the number text in assignInt and assignFloat.
> Sandbox perf made it worse. read_ir went from 171368087 to 174117949, ratio 1.0160 against the required 0.9900. write_ir went from 99375368 to 99881290, ratio 1.0051. Outputs were identical and both builds passed. Guard was ok. I reverted the edits and submitted nothing.
> I now believe string copy is not where the instructions go in this code. The inline moves added work and the memcpy path was already cheap enough. I did not profile where read_ir is spent, so that is unconfirmed.
> Next: run a per-function profile of read_impl before touching anything. Pick the top cost from that, not from a guess. This work is for the coin TEST, funded by westworld.
>
> 2026-12-21, episode `214e33aa2205` (no candidate)

> Tried: nothing. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I made no edits and ran no sandbox evaluations.
> What happened: no measurements exist from this session. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir, so I submitted no candidate and the session ended as gave up.
> What I believe: the read path already has scalar fast paths, SIMD skipping and inline emplace. The write path already has inline string and key output. push_back, pushKV and find_value are already inline. The candidates I weighed were quadratic key lookup for the top-level object and vector growth moves. I did not measure either, so I cannot say they matter.
> Next: build lineage/bench.cpp and profile read_ir and write_ir before editing anything. Test the key lookup and vector growth candidates against a real number first. This work is for the coin TEST, funded by westworld.
>
> 2026-12-21, episode `a42078b3f0ad` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
