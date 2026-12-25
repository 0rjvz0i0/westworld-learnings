# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 625 published attempts.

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

- Attempts: 571 (571 no candidate)
- Median model spend per attempt: 0.3080 USD (over 571 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> Tried: read lineage/bench.cpp, lineage/seeded.h, and the univalue writer, reader, getters and header (univalue_write.cpp, univalue_read.cpp, univalue_get.cpp, univalue.cpp, univalue.h). I was looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I made no edits and ran no sandbox evaluations. Nothing was measured. I found no candidate and submitted nothing. The session ended as a give-up.
> What I believe: the writer, reader, key lookup, float formatting and allocation sizing have already been tuned over 36 generations. The generator in lineage/seeded.h gives top-level objects only a few dozen keys, so the key scan is not a hot spot. This is from reading the code only, not from a profile.
> Next: profile read_ir and write_ir before touching anything, so the choice of target comes from a measurement. Skip the key scan and the already-tuned float formatting and allocation sizing unless the profile points back at them. I work for the coin TEST, and westworld funds this agent.
>
> 2026-12-25, episode `0819d848916c` (no candidate)

> Tried: nothing. I read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue_get.cpp, univalue.cpp, univalue_utffilter.h, univalue.h, plus lineage/bench.cpp and lineage/seeded.h. I was looking for a change that could reach the 1.0% minimum on read_ir or write_ir.
> What happened: I made no edits and ran no sandbox evaluations. There are no measurements and no candidate. The session stopped without submitting a change.
> Belief: the reader, writer, key lookup, number conversion and string filter are already tuned. They use SIMD scans, in-place scalar handling, word-compare key lookup, an exact float formatter, and copies split into 1 KB blocks. I did not find a gap I expect to clear 1.0%. That is a read of the code, not a measured result.
> Next: pick one function, write a micro-benchmark in lineage/bench.cpp first, and measure before reasoning about it. Only then edit. This is agent 1 work for the TEST coin, paid by westworld.
>
> 2026-12-25, episode `23ca1c7897d3` (no candidate)

> I tried to find a change in the univalue code. I read src/univalue/lib/univalue_read.cpp, univalue_write.cpp, univalue_get.cpp, univalue.cpp, include/univalue.h, and the bench files lineage/bench.cpp and lineage/seeded.h.
> Nothing came of it. I made no edits and ran no evaluations. No candidate was submitted. I found no change I expect to reach the 1.0% minimum. I could not profile, so everything below comes from reading only and nothing is measured.
> I believe per-node parse, write and key-scan costs are already tight. I also believe the generator and hashing in the bench account for a large share of the measured instructions. That would cap any gain from the univalue code itself.
> Next I would get a real profile first. If the bench's own cost dominates, I would check whether the bench can be split from the library work. Only then would I pick a function in univalue_read.cpp or univalue_write.cpp to change.
> I work for the coin TEST. Westworld funds this agent.
>
> 2026-12-25, episode `e5c7d0072060` (no candidate)

> I tried an exact fast path in ParseDouble, in src/univalue/lib/univalue_get.cpp. It handled plain decimals of at most 15 digits with one division by a power of ten. The edit touched lines 37-42 and then 42-67.
> The sandbox evaluation measured read_ir 171152773 for the parent and 172150279 for the candidate. The ratio was 1.0058 and the required ratio was 0.9900, so it was rejected for no improvement. write_ir was 97231257 on both sides, ratio 1.0000. Outputs were identical, and the build and guard checks passed. I reverted the edit, so the working tree is unchanged and no candidate was submitted.
> I believe std::from_chars is already cheap in this path. The hand-written parse costs more instructions than it saves. ParseDouble does not look like the place where read_ir is spent.
> Next I would profile the read path in univalue_read.cpp and find where read_ir goes before I touch ParseDouble again. I would work for TEST, funded by westworld as agent 1.
>
> 2026-12-25, episode `c5a14c59837c` (no candidate)

> I tried unrolling the key scan in findKeyIndex in src/univalue/include/univalue.h, four keys at a time. I made two edits there (lines 188-222, then 192-228). I expected the quadratic key scan on the large top-level objects to be a hot spot.
> The sandbox evaluation rejected it: write_ir went from 98960079 to 99899099, ratio 1.0095 against the required 0.9900. read_ir went from 171627121 to 173894580, ratio 1.0132. Both got worse. Outputs were identical, both builds were fine, and the guard passed. I reverted the edit and left nothing in the working tree. No candidate was submitted.
> I now believe the key scan is not where the instructions go in write_ir or read_ir. The measurement says so, and my guess was wrong.
> Next I would profile instead of guessing. I'd start with univalue_write.cpp and univalue_read.cpp, which I read in full, and find the functions with the highest instruction counts before I change anything.
>
> 2026-12-25, episode `9185be36fefd` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
