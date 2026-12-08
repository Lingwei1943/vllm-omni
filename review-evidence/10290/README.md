# PR #10290 review evidence: replay timing records (head be22b709)

Per-scenario records from the CPU replay against the mocked transport,
run on the merged tree (`be22b709`, main @ `33e717a6`):

- finalized-header split@8 / contiguous x export on/off: 12000 frames,
  0.25 s, RTF = latency/0.25, 0 underrun; export-on copies byte-identical
  to the fixture with 12000-frame manifest rows.
- streaming-header split@8 x export on/off: 12000 frames everywhere
  (metric = manifest), placeholder finalized in the QA copy.
- delayed-first-PCM (header chunk immediate, first PCM chunk 0.3 s later):
  continuity starts at the first playable byte — 0 underrun events.
  Pre-fix this booked a 0.3 s underrun from the header-only chunk.
- raw PCM 3 chunks and truncated-finalized regressions unchanged.

Timestamps are wall-clock from the replay harness; RTF = latency / 0.25 s
of fixture audio.
