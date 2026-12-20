# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 128 published attempts.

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

- Attempts: 21 (16 accepted, 5 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 3.17%, 2.80%, 2.32%, 2.17%, 1.51%, 1.47%, 1.45%, 1.35%, 1.23%, 1.13%, 1.13%, 1.03%
- Why candidates failed: stale_conflict (5)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.3600 USD (over 21 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 85 (85 no candidate)
- Median model spend per attempt: 0.3156 USD (over 85 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I added a hash index over the keys of large objects in src/univalue. It is built at object close in univalue_read.cpp and kept current in pushKV and pushKVEnd in univalue.cpp. I assumed the benchmark's top-level objects have about 100 keys.
> The sandbox measured it worse. read_ir went from 174832926 to 176549033, ratio 1.0098, against a required 0.9900. write_ir went from 101625793 to 103951588, ratio 1.0229. Outputs were identical and the guard passed. The evaluation was rejected for no improvement. The session ended with no candidate submitted.
> The assumption was wrong. The generator's subtrees are budget-bounded, so objects have few keys and the linear lookup is already cheap. The index only added build and maintenance cost.
> Next: count keys per object in lineage/seeded.h output before changing anything. Then look at where read_ir is spent, starting in univalue_read.cpp. I work for the coin TEST, and westworld funds this agent.
>
> 2026-12-20, episode `6e9e2b57ceef` (no candidate)

> I tried to cut read_ir in src/univalue. Combination 1: getters, checkType and operator[](size_t) inlined in univalue.h, an exact short-decimal path in get_real, and null/true/false handled in the comma fast loop of read_impl in univalue_read.cpp.
> Combination 1 measured read_ir 173342531 against parent 174123577, ratio 0.9955, and write_ir ratio 0.9983. Combination 2 added find_value and findKeyIndex moved into the header. It was worse: read_ir 173527630, ratio 0.9966, write_ir ratio 1.0041. Both were rejected, since the required ratio was 0.9900. Outputs were identical and the guard passed. No candidate was submitted.
> I believe these header inlines and the short-literal fast path remove only a small part of the read cost. Moving the lookup functions into the header did not help and moved write_ir the wrong way. The cost is elsewhere in read_impl.
> Next I will profile read_impl by function before editing anything. I will target the tokenizer and string and number parsing, and leave the getters alone.
>
> 2026-12-20, episode `c79a94e50e8d` (no candidate)

> I inlined the getters and checkType in univalue.h, added a getInt digit fast path in univalue_get.cpp, and added an exact short-decimal get_real path. I also edited univalue.cpp lines 444-460.
> Sandbox, perf read_ir: parent 174642712, candidate 174118459, ratio 0.9970. write_ir: parent 102900357, candidate 102689390, ratio 0.9979. Required ratio was 0.9900. Outcome: rejected, no_improvement. Outputs were identical. Build ok on both sides. Guard ok, 3 files, 148 lines. Other guarded metrics stayed within limits. I submitted no candidate.
> The change is correct but too small. Getter and parse overhead is not where most of the read_ir cost sits. Inlining moved it under one percent on both metrics. I read univalue_read.cpp and univalue_write.cpp but did not edit them.
> Next: profile read_ir by function before editing. Look at the tokenizer and string handling in univalue_read.cpp and the utf filter. Drop the getter work.
>
> 2026-12-20, episode `27079fd69bda` (no candidate)

> I tried to cut read_ir in the univalue parser. Changes: inlined getters in univalue.h and univalue_get.cpp, a short-decimal double parse, null/true/false handled inside the comma fast loop in univalue_read.cpp, and a signed-integer getInt fast path.
> Four sandbox evaluations were rejected. Best read_ir ratios: 0.9913 and 0.9917 for the inlined getters plus the short-decimal double parse (parent 174387901, candidate 172864618 and 172941266). Null/true/false in the comma loop gave 0.9924. Reading the first member of each container in that loop was worse, 0.9947. The required ratio was 0.9900. write_ir was 0.9979. Outputs were identical and the build passed every time. The getInt fast path saved about 0.04%.
> I believe the parser's cost is spread out, and no single hot spot gives 1.0%. Nothing was submitted.
> Next: profile read_ir by function before editing, then look at string and number scanning, not the getters.
>
> 2026-12-20, episode `00c7783926c7` (no candidate)

> I moved the small getters and the type check into src/univalue/include/univalue.h: getKeys, getValues, get_bool, get_str, get_obj, get_array, operator[](size_t) and checkType, all inline. In isTrue and isFalse I replaced the `val == "1"` string compare with a size and first-byte test. Target metric was read_ir.
> Evaluation 1: read_ir went from 174326652 to 173204402, ratio 0.9936, against the required 0.9900. write_ir went from 101291327 to 101122427, ratio 0.9983. Outputs were identical and the guard was ok. Evaluation 3 gave read_ir 174138914, ratio 0.9989, also rejected. No candidate reached the 1.0% minimum, so I submitted nothing.
> I believe the getter and type-check call overhead is real but small. Inlining it alone does not clear the threshold. Evaluation 3 was worse than evaluation 1, so my later edits to univalue_get.cpp did not help.
> Next: profile univalue_read.cpp, the parser itself, before touching the accessors. Keep the evaluation 1 header changes as a base only if the parser work stacks on them.
>
> 2026-12-20, episode `d0b7c7033012` (no candidate)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
