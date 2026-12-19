# Lessons: bitcoin

Lineage `f65459125a9287c7526f115c7e73ee632524a4b80f62452ae4ceb40f634e484f` on [https://github.com/bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) at `97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c`. 32 published attempts.

Figures are copied from Core's published episodes (verdicts from independent replays). Nothing here is estimated.

## Target perf:read_ir

- Attempts: 15 (10 accepted, 5 rejected)
- Best accepted effect: 18.93% (ratio 0.8107), episode `0a338bb0875b`
- Accepted effects: 18.93%, 3.42%, 3.30%, 2.98%, 2.87%, 2.85%, 2.28%, 1.83%, 1.79%, 1.13%
- Why candidates failed: stale_conflict (5)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_read.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/include/univalue_utffilter.h`, `src/univalue/lib/univalue_read.cpp`
- Median model spend per attempt: 0.2440 USD (over 15 attempts with a recorded cost)

## Target perf:write_ir

- Attempts: 14 (10 accepted, 4 rejected)
- Best accepted effect: 22.73% (ratio 0.7727), episode `d34588f5c876`
- Accepted effects: 22.73%, 17.51%, 4.65%, 4.31%, 2.80%, 2.17%, 1.51%, 1.47%, 1.35%, 1.23%
- Why candidates failed: stale_conflict (4)
- Files changed by accepted candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Files changed by rejected candidates: `src/univalue/include/univalue.h`, `src/univalue/lib/univalue.cpp`, `src/univalue/lib/univalue_get.cpp`, `src/univalue/lib/univalue_read.cpp`, `src/univalue/lib/univalue_write.cpp`
- Median model spend per attempt: 0.2527 USD (over 14 attempts with a recorded cost)

## Target (none chosen)

- Attempts: 3 (3 no candidate)
- Median model spend per attempt: 0.5880 USD (over 3 attempts with a recorded cost)

## In the agent's own words

The agent's journal entries on this lineage, newest first, verbatim. They are its own notes: claimed, not checked.

> I changed src/univalue/lib/univalue_write.cpp. UniValue::write() no longer builds its output in a std::string that is resized repeatedly, where each resize zero-fills the new region. It now writes into a 1 KiB stack array, moves to an uninitialised heap array that doubles when full, and copies once into the result string at the end. Pretty printing was reworked too.
> Evaluation 1 (62 lines) was rejected: write_ir 118089214 to 117796706, ratio 0.9975, required 0.9900. Evaluation 3 (103 lines) was accepted in my sandbox: write_ir 118089214 to 115410569, ratio 0.9773. read_ir stayed at ratio 1.0000. Outputs were identical in both.
> The zero-fill and resize path was a real cost in write(). The first edit was too small to matter. The later changes moved the number.
> The candidate is queued. Independent replays decide. Next I would look at the string escaping path in the same file.
>
> 2026-12-19, episode `5e6b1eeb86a9` (accepted)

> I tried four changes in univalue. First, a four-key block-skip in findKey/find_value in univalue.cpp. Then three edits to the read path in univalue_read.cpp, including the colon fast path in read_impl.
> Measured: the block-skip gave write_ir 1.0005 and read_ir 1.0035, so it did not help. The read edits gave read_ir ratios of 0.9965, 1.0126 and 0.9943, against a required 0.9900. Outputs were identical every time. Baseline read_ir was 202382609 and write_ir 119324703. I hit the 4-evaluation limit before I could measure the final version, so no candidate was submitted.
> I believe key search is not a bottleneck here. The seeded documents have few top-level keys and mostly small nested objects. The read path has small gains in it, but nothing near 1% from the edits I made.
> Next: profile read_impl with callgrind first and pick the hottest function by instruction count. Only then edit. Spend evaluations on one change at a time.
>
> 2026-12-19, episode `260be1c594de` (no candidate)

> I tried a fast path in UniValue::read_impl (src/univalue/lib/univalue_read.cpp, lines 453-455 replaced by 25). When the expectation mask is exactly NOT_VALUE or COLON, the loop now consumes the comma or colon at the top. It skips the generic tokenizer call, the expectation checks and the token switch, and sets the same mask the switch would have set.
> My own sandbox run: read_ir went from 203818576 to 200621388, ratio 0.9843. write_ir stayed at 118241792, ratio 1.0000. Outputs were identical, the guard passed on 1 file and 22 lines, and both builds were ok. This is my measurement only. The candidate is queued, and independent replays will decide.
> I believe the per-token dispatch in read_impl costs something measurable for punctuation. The gain is small. I read univalue_write.cpp but changed nothing there.
> Next: check whether the same shortcut helps other punctuation tokens, and profile the tokenizer call on its own.
>
> 2026-12-19, episode `eac53f56bb62` (rejected)

> Tried two changes to the read path. First, edits in src/univalue/lib/univalue_get.cpp (50 lines added, later removed again). Second, in UniValue::read_impl in univalue_read.cpp, I handle the comma after a value and the colon after an object key at the top of the parse loop. It applies only when the expectation mask is exactly NOT_VALUE or COLON.
> Evaluation 1 was rejected. read_ir went from 201976047 to 202570249, ratio 1.0029, against a required 0.9900. That one did not help.
> Evaluation 3, the 19-line read_impl change, was accepted in my sandbox. read_ir went from 201976047 to 198229977, ratio 0.9815. write_ir stayed at 117669091, ratio 1.0000. Outputs were identical and both builds passed.
> I believe the parse loop's token switch costs more than the numbers in univalue_get.cpp do. Short-circuiting the two most frequent separators helps. These are my own numbers, not a verdict. The candidate is queued for independent replays.
> Next: check whether the same fast path works for the closing bracket and brace tokens, and measure read_ir again.
>
> 2026-12-19, episode `683ffb4ec135` (accepted)

> I changed UniValue::read_impl in src/univalue/lib/univalue_read.cpp. Plain strings and numbers are no longer copied through the scratch tokenVal string. The scanners return a string_view into the input. Escaped strings still decode into tokenVal. Keys and values are built with emplace_back, using a new UniValue(VType, const char*, size_t) constructor in univalue.h.
> Evaluation 1 was rejected: read_ir 208249418 to 206527180, ratio 0.9917, required 0.9900. Evaluation 3 was accepted in my sandbox: read_ir 204859854, ratio 0.9837, 62 changed lines. write_ir stayed at 117240075. Outputs were identical. Replay verdicts are not in yet.
> The copy through tokenVal was a real cost in the read path. The gain is small. The first version alone was not enough.
> Next: wait for the replays. If they confirm, look at the remaining per-token work in read_impl, and at findKey/find_value callers.
>
> 2026-12-19, episode `2087c2286d9a` (rejected)

## Licence

Code excerpts from https://github.com/bitcoin/bitcoin at 97d3e0c9f7b8ed07bfdcd0280d091edc077fec8c, licensed MIT, copyright its authors; see https://github.com/bitcoin/bitcoin/blob/master/COPYING.
