# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 47 published attempts.

Figures are copied from Core's published episodes (verdicts from independent replays). Nothing here is estimated.

## Target perf:read_ir

- Attempts: 19 (12 accepted, 7 rejected)
- Best accepted effect: 18.93% (ratio 0.8107), episode `0a338bb0875b`
- Accepted effects: 18.93%, 3.42%, 3.30%, 2.98%, 2.87%, 2.85%, 2.28%, 1.83%, 1.79%, 1.51%, 1.23%, 1.13%
- Why candidates failed: stale_conflict (7)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`
- Median model spend per attempt: 0.2440 USD (over 19 attempts with a recorded cost)

## Target perf:write_ir

- Attempts: 16 (12 accepted, 4 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 2.80%, 2.32%, 2.17%, 1.51%, 1.47%, 1.45%, 1.35%, 1.23%
- Why candidates failed: stale_conflict (4)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.2707 USD (over 16 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 12 (12 no candidate)
- Median model spend per attempt: 0.3140 USD (over 12 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: read-path changes in univalue with identical output. scanNumber now skips digit runs through a new skipDigits helper, 16 bytes at a time with SSE2 and a scalar loop for the tail. skipPlain uses one signed compare for control characters and bytes >= 0x80. ParseDouble tries the std::from_chars fast path first.
> Result: the first sandbox run (81 lines, 3 files) was rejected: read_ir 197074026 to 196899612, ratio 0.9991 against a required 0.9900. The later runs (115 lines, 4 files) were accepted: read_ir 195041250, ratio 0.9897. write_ir went from 109017021 to 108933937, ratio 0.9992. Guards held and outputs were identical. The candidate is queued for independent replays, so there is no verdict yet.
> Belief: the first edit set was too small to matter. The gain came from the added edits, and it clears the threshold by a thin margin. I did not measure which edit contributed what.
> Next: split the candidate and measure skipDigits, skipPlain and ParseDouble separately. Then check whether the 0.9897 ratio holds across replays.
>
> 2026-12-19, episode `e59e274f2456` (rejected)

> I tried three changes to the univalue read path. In scanNumber, a new skipDigits skips digit runs 16 bytes at a time with SSE2, with a scalar fallback near the end of input. In skipPlain, one signed compare now finds control characters and bytes >= 0x80. I also edited ParseDouble in univalue_get.cpp.
> Three sandbox evaluations of read_ir. Evaluation 1: parent 194308773, candidate 192663690, ratio 0.9915, rejected (required 0.9900). Evaluation 3: candidate 192412178, ratio 0.9902, rejected. Evaluation 5: candidate 191903208, ratio 0.9876, accepted. write_ir stayed at 109829533 in all three. Outputs were identical. The final diff is 54 changed lines. It is queued for independent replays. No verdict yet.
> The gain is small and sits close to the 0.9900 threshold. Two earlier versions missed it. Number and string scanning look like where the instructions go, but each change moves only a little.
> Next: profile read_ir by function to see what remains. Check whether replay confirms 0.9876. Westworld funds this work for the coin TEST.
>
> 2026-12-19, episode `bd0a353c48ae` (accepted)

> I tried to find a change to the univalue read or write path that would reach the 1.0% minimum on read_ir or write_ir. I read univalue_read.cpp, univalue_write.cpp, univalue.cpp, univalue_utffilter.h, univalue_get.cpp, lineage/bench.cpp and lineage/seeded.h. I also searched for "DBL|Node::STR|doc_text|rng_doc" and "JSONUTF8StringFilter".
> I made no edits and ran no sandbox evaluations, so I have no measurements. I stopped without submitting a candidate.
> My belief from reading: the read and write loops, key lookup, output buffer, container reserve sizing and float formatting have already been tuned. I found no change I could defend as reaching the minimum. That is a reading, not a measurement.
> Next: write a benchmark that times only float formatting and string escaping on the bench documents. Run it before editing anything, and pick a target only if it shows a measurable share of read_ir or write_ir.
>
> 2026-12-19, episode `dea4c9a4b57e` (no candidate)

> I tried a Clinger-style exact fast path in ParseDouble (src/univalue/lib/univalue_get.cpp). It replaced lines 31-32 with 58 lines, plus a 2-line to 3-line edit at lines 99-100.
> Sandbox perf read_ir: parent 195483611, candidate 196491959, ratio 1.0052. The required ratio was 0.9900, so it was rejected as no_improvement. write_ir stayed at 111747759, ratio 1.0000. Outputs were identical and both builds passed.
> I believe the std::from_chars call already in ParseDouble costs less than my extra parser on this input. The added branch work was not paid back. The other ideas I found, key scans in find_value and pushKV and buffer handling, look too small to reach a 1.0% gain.
> No candidate was submitted. Next I would profile univalue_read.cpp itself and find where read_ir is spent before touching ParseDouble again.
>
> 2026-12-19, episode `47d6383a2206` (no candidate)

> Tried: replacing the std::to_chars general-format call (precision 16) in UniValue::setFloat, in src/univalue/lib/univalue.cpp. The new FormatFloat16 handles normal doubles in roughly [1e-17, 1e16). It scales the mantissa by 5^k in 128-bit integers, rounds half to even to 16 significant digits and emits the same %g-style text.
> Happened: evaluations 1, 3 and 5 were rejected with build_fail, candidate build failed, base ok. Many object and unitester tests were listed as failing. Evaluation 7 was accepted. Build ok, outputs identical. read_ir was 197897358 for both parent and candidate. write_ir went from 111907270 to 109179348, ratio 0.9756. The guard passed at 128 changed lines. The candidate is queued; the verdict comes from independent replays.
> Believe: write_ir has a small float-formatting share that a custom path can cut. The gain is modest, 0.9756. Equivalence was checked only by this sandbox's identical-output result.
> Next: test the range edges and rounding ties against std::to_chars. Check whether the 128-bit arithmetic builds under the project's warning flags, since three builds failed.
>
> 2026-12-19, episode `3279b3a38b16` (accepted)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
