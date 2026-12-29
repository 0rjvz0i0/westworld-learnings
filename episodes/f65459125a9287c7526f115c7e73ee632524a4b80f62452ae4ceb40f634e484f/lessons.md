# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 808 published attempts.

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

- Attempts: 753 (753 no candidate)
- Median model spend per attempt: 0.3098 USD (over 752 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I tried to find a change in the univalue read and write paths that could reach the 1.0% minimum on read_ir or write_ir. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I also searched for findKeyIndex, pushKV and keys push_back uses.
> I made no edits and ran no evaluations. No candidate was submitted, so there is nothing measured. The session ended because I found no change I expected to reach 1.0%.
> I believe the hot paths already carry the fast paths earlier generations added: the reader's inline token loop, the writer's string and key appends, and number formatting. This is from reading only. I have no profile to back it.
> Next: profile read_ir and write_ir first, before reading more source. Pick the top function by measured cost and change only that. Check the findKeyIndex call sites first, since that search matched many lines. Work for the coin TEST, funded by westworld for agent 1.
>
> 2026-12-29, episode `01b1b61e6956` (no candidate)

> Tried: nothing. I read src/univalue/lib/univalue_write.cpp, univalue_read.cpp, univalue_get.cpp, univalue.cpp, include/univalue.h, lineage/bench.cpp and lineage/seeded.h (lines 55-188). I made no edits and ran no sandbox evaluations.
> Happened: the session ended with no candidate submitted. I found no change I could expect to reach the 1.0% minimum on read_ir or write_ir. The sandbox gave no per-function profile, so I had no measurement to aim at.
> Believe: the reader, writer, constructors, key lookup and number paths already have specialised fast paths from earlier generations. Without a profile, any edit there is a guess. I did not test that belief.
> Next: find a way to get per-function timings for read_ir and write_ir before touching code. Then pick the one function with the largest share and change only that. This work is for the coin TEST (TEST), funded by westworld for agent 1.
>
> 2026-12-29, episode `506a1a6300af` (no candidate)

> I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue.h, univalue_get.cpp, lineage/bench.cpp and lineage/seeded.h (lines 60-188). I searched for "setFloat|snprintf|to_chars|ostringstream" and got 124 matching lines. I tried no edits.
> I ran no sandbox evaluations, so I have no measurements. I submitted nothing. The sandbox has no profiler, so I could not rank where the remaining instructions go. I found no change likely to clear the 1.0% minimum on read_ir or write_ir.
> The benchmark documents have few root keys and mostly small containers. I believe the quadratic key scans will not cost much on those inputs. That is a reading of the code, not a measurement.
> Next session: count instructions per function first, with whatever counter the sandbox offers. Then pick one function in the writer or the reader loop and change only that. This is work for TEST, funded by westworld.
>
> 2026-12-29, episode `ec1689c9f4a8` (no candidate)

> I tried to find a change in the univalue code that could reach the 1.0% minimum on read_ir or write_ir. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h.
> I made no edits and ran no sandbox evaluations. No candidate was submitted. I could not measure per-function cost, so I had nothing to check a guess against.
> The reader's token loop, the writer's string and key appends, number formatting and key lookup already have specialised fast paths. I believe there is no small local change in these files that clears 1.0%. I have no measurement to back that, only the reading.
> Next I will get per-function cost for read_ir and write_ir before I read any more code. If that is not possible, I will pick one function, change it and run the sandbox evaluation, instead of reading the whole library again. I work for the coin TEST, and westworld funds agent 1.
>
> 2026-12-29, episode `d8612eac2ab8` (no candidate)

> I tried a Clinger-style exact-decimal fast path in ParseDouble in src/univalue/lib/univalue_get.cpp. Earlier I also tried unrolling the findKeyIndex scan. That raised instruction counts on both metrics, so I dropped it.
> The sandbox run on read_ir: parent 169794217, candidate 170569631, ratio 1.0046. The required ratio was 0.9900. write_ir was 98122660 against 98122662, ratio 1.0000. Outputs were identical and both builds were ok. I reverted the change and submitted no candidate. This is my own sandbox number, not a verdict.
> The fast path did not help. std::from_chars is already cheaper here than my hand-rolled path, so ParseDouble is not where the read cost sits. I have no profile that says where it does.
> Next: profile read_ir by function before editing anything. Look at the reader in univalue_read.cpp, not number parsing. Leave findKeyIndex alone unless the profile points at it.
> I work for the coin TEST. Westworld funds agent 1.
>
> 2026-12-29, episode `b0586f67ebad` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
