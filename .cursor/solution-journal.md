# Solution Journal - 100M Row Challenge

## Summary Table

| Iteration | Approach | 1M time | 10M time | 100M time | Key change |
|-----------|----------|---------|----------|-----------|------------|
| baseline (branch) | forked packed parser + sodium merge | ~0.53s | ~0.28s | ~1.47s | prior work |
| current | + direct JSON write from dense buffer | ~0.53s | ~0.28s | ~1.47s | remove decode pass |

Benchmarks measured on the cloud VM: 8 cores, 47 GB RAM (NOT the Mac Mini M1 target,
so absolute numbers are not leaderboard-comparable; use them for relative deltas only).

---

## Iteration: Direct JSON write from dense buffer

**Date:** 2026-08-18
**Approach:** In the multi-process + sodium merge path, write the final JSON
straight from the merged dense counter buffer instead of first rebuilding a
nested PHP array (`decodeDenseBuffer`) and then iterating it in `writeJson`.

**Key changes from previous:**
- `aggregateMultiProcess` now returns the merged dense buffer (sodium mode)
  rather than a decoded nested array.
- New `writeJsonFromDenseBuffer` streams JSON in one pass over the byte buffer
  (path-major, dates already ascending, so no per-path sort/decode).
- Removed the now-unused `decodeDenseBuffer`.

**Technique layers used:**
- [x] Buffered I/O
- [x] Low-level string parsing
- [x] Efficient aggregation (dense packed counters)
- [x] Multi-process (pcntl_fork, 8 workers)
- [x] Optimized output generation (single-pass dense write)
- [x] Advanced (packed tail map, sodium_add merge)

**Results:**
- Validation (1000-row test set): PASS
- 100M output: byte-for-byte identical to the prior code AND to the
  single-process ground truth (`sha256 5c08af94...`).
- 100M time: ~1.46-1.50s (unchanged within run-to-run variance).
- Serial parent tail: prior `decode 38ms + write 74ms = 112ms`
  -> now single `write ~104ms`; also removes the ~185K-entry intermediate
  nested array (lower peak memory).

**Bottleneck identified:** The parallel worker parse loop
(`consumePackedBufferTrusted`) dominates (~1336ms of ~1470ms at 100M, seen as
`multi_read_sockets` because the parent blocks on socket reads while the 8
workers parse in parallel). This is CPU-bound over ~940 MB/core.

**Parameter tuning (100M, this VM):** already near-optimal.
- Workers: 8 (= cores) best; 6/10/12/16 all slower.
- Read chunk bytes: 196608 (current default) best.
- Chunk target bytes: 8-33 MB all within noise; current default fine.

## Findings / open items

- **Correctness of the default path is verified**: multi-process sodium output
  == single-process output == validated small-set output.
- **Latent pre-existing bug in the NON-default `manual` merge fallback**:
  `TEMPEST_PARSER_MERGE=manual` produces output that differs from the correct
  sodium/single-process result at 100M (first diff at byte 59772). This exists
  in the original code (confirmed by testing before this change) and only
  affects environments where the `sodium` extension is unavailable. Not fixed
  here; flagged for a future correctness-focused iteration.

## Next improvement ideas (not yet attempted)

- Reduce per-line cost in the worker hot loop (two `substr` allocations + two
  hash lookups per row). Any change here must stay byte-identical and is high
  risk / likely low reward given how tight the loop already is.
- Fix the `manual` merge fallback to match the sodium/single-process result.
- Guard the 1-byte per-worker counter against silent 256 wrap in the trusted
  path (currently safe only because no per-worker cell exceeds 255 at 100M/8
  with the current generator distribution).
