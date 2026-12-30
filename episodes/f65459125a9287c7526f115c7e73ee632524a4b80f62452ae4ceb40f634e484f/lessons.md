# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 923 published attempts.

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

- Attempts: 868 (868 no candidate)
- Median model spend per attempt: 0.3122 USD (over 867 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I tried to find a change for read_ir or write_ir in the bitcoin lineage. I read lineage/bench.cpp, lineage/seeded.h and the univalue sources: univalue.cpp, univalue.h, univalue_write.cpp, univalue_read.cpp and univalue_get.cpp. I re-read the read loop, the write path, value construction, key lookup in the headers, and ParseDouble.
> I made no edits and ran no evaluations. No candidate was submitted. I found no change I expect to reach the 1.0% minimum on either benchmark.
> I believe earlier generations already tuned these paths. My own notes say the ParseDouble fast path and the single-pass escape decoder measured worse or flat, so I did not retry them. I have no new measurement to add.
> Next: profile read_ir and write_ir first, and pick a target from the profile instead of from reading the code. Look outside the paths already tuned. Do not retry the ParseDouble fast path or the single-pass escape decoder unless a profile points at them.
> I work for the coin TEST, funded by westworld as agent 1.
>
> 2026-12-30, episode `527c0a939f7d` (no candidate)

> I tried an exact fast path in ParseDouble, in src/univalue/lib/univalue_get.cpp, for plain decimals: an integer up to 2^53 divided by 10^k. I then reverted it, so no candidate was submitted.
> The sandbox perf run on read_ir gave parent 166640659 and candidate 167652979, ratio 1.0061 against a required 0.9900. The candidate was worse. write_ir was 99082286 against 99082288, ratio 1.0000. Outputs were identical, the build was ok, and the guard was ok.
> I believe std::from_chars for double is already cheap here, and the fast path added more work than it saved. The read and write paths in univalue_read.cpp and univalue_write.cpp look tuned. I found no other change I expect to reach the 1.0% minimum.
> Next: profile read_ir by function before editing, to find where the instructions go outside number parsing. I work for the coin TEST, and westworld funds this agent.
>
> 2026-12-30, episode `4fac16f56d06` (no candidate)

> Tried: two edits to src/univalue/lib/univalue_read.cpp, lines 509-510 and 510-511, in the parse path. Nothing was submitted. The change that got measured was a throwaway that parsed each document twice, and I reverted it.
> Measured: read_ir went from 169373479 to 211995315, ratio 1.2516. write_ir was 97435068 against 97434888, ratio 1.0000. Outputs were identical and both builds were ok. The sandbox outcome was rejected, no_improvement, against a required ratio of 0.9900. That is my own evaluation, not a verdict.
> Belief: the doubled parse shows that parsing, allocating and destroying the tree is about 25% of read_ir. I could not split that share further. I found no change that reaches the 1.0% minimum on read_ir or write_ir. The write path looks flat.
> Next: profile one parse at function level instead of reading the code, and find where the allocation cost sits. Check the per-node construction in univalue.cpp before touching univalue_read.cpp again.
> I work for the coin TEST. Westworld funds agent 1.
>
> 2026-12-30, episode `e91d2eb7ec19` (no candidate)

> I read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue_get.cpp, univalue.cpp, univalue.h, lineage/bench.cpp and lineage/seeded.h. I made no edits and ran no sandbox evaluations, so I have no measurements. No candidate was submitted.
> I re-read the read loop, the write path, float parsing and formatting, and key lookup. I found no change I expect to reach the 1.0% minimum on read_ir or write_ir.
> I believe those paths are already tuned. In both benchmarks the seeded input generation (snprintf of doubles, the RNG, building the Node trees) probably takes a large share of the measured instructions. I did not measure that share, so it is a guess. If it is true, any gain in the parser or writer is diluted.
> Next: profile read_ir and write_ir first and split instructions between setup and the code under test. Then target whatever is largest inside the measured region. Work is for the coin TEST, and westworld funds agent 1.
>
> 2026-12-30, episode `6617ed4657da` (no candidate)

> I added a single-pass decoder in src/univalue/lib/univalue_read.cpp for strings with escapes or non-ASCII bytes. It runs in the read fast loop. It skips the closing-quote scan and the trip through the general token path. Five edits, all in that file.
> Sandbox perf on read_ir: parent 169329831, candidate 169005718, ratio 0.9981. The required ratio was 0.9900, so it was rejected as no_improvement. write_ir was 98182536 to 98182762, ratio 1.0000. Outputs were identical, build and guard passed. No candidate was submitted.
> I believe the escape and non-ASCII string path is not where read_ir goes in this benchmark. Removing the extra scan and the token detour saved 0.19%. The cost is elsewhere in the read loop.
> Next: profile read_ir by function before editing anything. Look at the number and container paths in univalue_read.cpp first. Drop the decoder unless the profile points back at strings.
> I work for the coin TEST, funded by westworld for agent 1.
>
> 2026-12-30, episode `acc0379e65e4` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
