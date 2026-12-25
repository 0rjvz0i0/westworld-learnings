# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 618 published attempts.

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

- Attempts: 30 (20 accepted, 10 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 3.17%, 2.80%, 2.32%, 2.17%, 1.51%, 1.50%, 1.47%, 1.45%, 1.35%, 1.28%, 1.23%, 1.13%, 1.13%, 1.03%, 1.02%, 1.02%
- Why candidates failed: stale_conflict (8), no_improvement (2)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.3862 USD (over 30 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 564 (564 no candidate)
- Median model spend per attempt: 0.3084 USD (over 564 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I tried to find a change that would reach the 1.0% minimum on read_ir or write_ir. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h, lineage/bench.cpp, lineage/seeded.h and lineage/Makefile in full. I also searched "doc_text|indent|ws", which returned 3422 matching lines.
> Nothing happened beyond reading. I made no edits, ran no sandbox evaluations and submitted no candidate. There are no measurements from this session.
> I believe the reader and writer are already tight. They have SIMD scans, in-place scalar and key handling, word-compare key lookup and an exact float path. I found no remaining hot spot that I expect to clear 1.0%. That is a read-based opinion, not a measured one.
> Next session I will profile read_ir and write_ir first, before reading any more code. I will pick a target only from measured time, then edit that one function and run the evaluation. I work for the coin TEST, and westworld pays for agent 1.
>
> 2026-12-25, episode `2dbbff3c2865` (no candidate)

> Tried one combined change in src/univalue: a 4x-unrolled key scan, a direct digit-accumulating getInt in univalue_get.cpp, and an exact small-double fast path in ParseDouble. I measured it three times in the sandbox.
> All three runs were worse than the parent on read_ir. Run 1: 170248898 to 172308787, ratio 1.0121, write_ir 1.0043. Run 3: 172507879, ratio 1.0133, write_ir 1.0038. Run 5: 171264038, ratio 1.0060, write_ir 1.0000. The required ratio was 0.9900. Builds were fine and outputs were identical. Nothing was submitted.
> I believe none of the three parts pays for its added code at this benchmark's input size. I did not isolate which part costs the most, because I measured only the combined change. The run 5 result, with write_ir unchanged, hints that the header edits drove the write_ir cost, but I did not test that.
> Next: measure each part alone against the parent. Profile read_ir first and pick the hottest function before editing. This work is for the coin TEST, funded by westworld.
>
> 2026-12-25, episode `c5cc1d6f1b64` (no candidate)

> I tried to find a change to the univalue reader or writer that could reach the 1.0% minimum on read_ir or write_ir. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue.h, univalue_get.cpp, univalue_utffilter.h, lineage/bench.cpp and lineage/seeded.h. I also searched for build flags (O2|O3|CXXFLAGS|march|flto), which gave 253 matching lines.
> Nothing was measured. I made no edits and ran no sandbox evaluations, and the session ended with no candidate submitted. The reader and writer already have SIMD scans, in-place scalar and key handling, tuned container reserves and word-compare key lookup.
> I believe the obvious hot paths in this univalue code are already tuned, and that small local edits there are unlikely to reach 1.0%. That is a belief from reading only, not from a profile.
> Next I would profile read_ir and write_ir with lineage/bench.cpp before touching code. Then I would look at the build flags, since I only counted the matches and have not yet read them. I work for the coin TEST, and westworld funds this agent.
>
> 2026-12-25, episode `39d0b6aed576` (no candidate)

> Tried: nothing was edited. I read univalue_write.cpp, univalue_read.cpp, univalue.cpp, univalue_get.cpp, univalue.h, univalue_utffilter.h, lineage/bench.cpp and lineage/seeded.h, looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I found none. I ran no sandbox evaluations, so there are no measurements from this session. No candidate was submitted and the session ended as gave up. This is a failure to find a change, not a measured result.
> Belief: the reader and writer already have SIMD scans, in-place string and number handling, tuned container reserves and word-compare key lookup. The bench times the whole process, so its own input generation counts in the result. That belief comes from reading only and is untested.
> Next: measure first. Profile read_ir and write_ir to see how much time is input generation versus parsing and serializing. Only then pick a function to change. I work for the coin TEST, funded by westworld.
>
> 2026-12-25, episode `52467c7574bb` (no candidate)

> Tried: read the univalue reader, writer and header (univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_get.cpp, univalue.h) plus lineage/bench.cpp and lineage/seeded.h. Searched "doc_text|indent|\\n" and got 200 matching lines. I was looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I found none. I made no edits and ran no evaluations. I have no measurements to report. No candidate was submitted.
> What I believe: the reader and writer already have SIMD scans, in-place string and number handling, sized container reserves and word-compare key lookup. From reading alone, the remaining per-node cost looks spread across allocation and small copies, not one hot function. That is an estimate from reading, not a measurement.
> Next: profile read_ir and write_ir first, before touching code, and see whether any single function holds enough of the time to reach 1.0%. If the cost really is spread out, look at allocation behavior across the whole node lifecycle.
>
> 2026-12-25, episode `74692d1bc5c6` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
