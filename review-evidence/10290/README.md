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

## v2 (head b5ac741e): data-range intersection for continuity + trailing metadata

`replay_records_v2.json` — 11 scenarios on the current tree, including the
new trailing-metadata parity pair (a finalized WAV with a LIST/INFO chunk
after the data chunk reports identical frames/duration/underrun/continuity
to the same WAV without metadata) and the delayed-first-PCM case.

`exported/` — the actual exported artifacts from the export-on runs:
`streaming_header_split8_exported.wav` + its `manifest.jsonl` row
(12000 frames), and `trailing_metadata_finalized.wav` + manifest row
(12000 frames, identical metrics to the clean WAV).

## v3 (head 31d2593e): TTFP starts at the first playable byte

`replay_records_v3.json` adds the TTFP dimension: for detected WAV
streams TTFP is the first playable chunk's arrival (was: the RIFF
header's). The delayed-PCM scenario now asserts the 0.3 s delay carries
into TTFP (0.3007 s recorded); the no-delay control stays under 0.1 s.
All no-delay scenarios keep TTFP ≈ 0 (correct: no transport delay in
the mock), and the manifest `ttfp_ms` field inherits the corrected
value through the save call.

## v4 (head e4b3c1cc): first COMPLETE frame starts the clocks

`replay_records_v4.json` — 12 scenarios including the split-frame case
the review asked for: the frame's first byte arrives immediately, the
completing chunk 0.3 s later. TTFP lands at 0.3005 s (was ~0 s pre-fix),
zero underrun; a no-delay control on the identical stream stays at 0 s.
All prior scenarios (split headers, streaming header, trailing metadata
parity, delayed-first-PCM, raw PCM, truncated stream) re-verified on the
merged tree.

## v5 (head a46aafe2): zero-complete-frame WAV streams are rejected

`replay_records_v5.json` — 14 scenarios. New: header-only EOF and
one-byte EOF (a single byte of a 16-bit frame) both fail with
"no complete PCM frame" and 0 frames instead of succeeding at 0 frames
with a header-derived TTFP. All playable scenarios unchanged.

## v6 (head 6c9c308d): regenerated on the current head + probe marking

`replay_records_v6.json` — all 14 scenarios regenerated on the current
head (the earlier records predated the main merge, per the review):
split-frame and delayed-PCM TTFP, zero-frame rejections, trailing-
metadata parity, raw PCM, and the new probe-marking case (a probe
render saved with a probe_ filename prefix and a "probe": true
manifest row next to a measured row). The exported WAV/manifest pairs
from the earlier round still decode to 12000 frames.

## v7 (head 9416c710): streaming RIFF accounting — export-off no longer buffers

`replay_records_v7.json` — 14 scenarios regenerated on the head that replaces
full-response buffering with an incremental RIFF walk
(`_StreamingRiffAccountant`): chunk-header state machine over a byte queue,
fmt parsing, data-chunk byte count honoring the 0xFFFFFFFF streaming
placeholder, trailing-chunk skip. Metrics no longer depend on retaining the
response; only the QA export buffers bytes.

- export-off parity: clean + trailing-metadata WAVs with the env unset report
  the same frames/duration/underrun/continuity as the export-on runs
  (12000 / 0.25 s / 0.0 / ok / 0 events).
- rejection paths with the env unset: header-only, one-byte, trailing partial
  frame, unparseable header — all fail with the documented errors.
- placeholder-header stream (real streaming server shape): 12000 frames;
  a trailing LIST after a placeholder data chunk is unidentifiable by
  construction and counts as data (12016), identical to the buffered walk.
- exported/ adds v7 pairs: bench_0001 (finalized clean), bench_0002
  (trailing metadata, manifest frame parity), bench_0100 (streaming
  placeholder) + v7_manifest.jsonl.

## v8 (head a6b729b3): finalized-size enforcement + unconditional pending cap

`replay_records_v8.json` — 16 scenarios regenerated on the head that
requires a finite declared data size to be delivered exactly (a shortfall
is rejected regardless of frame alignment) and applies the pending-byte
cap to every queued dump including the first:

- finalized truncation rejections: header-only, truncated, and the
  frame-boundary early end (declared 24000, received 23998) - all
  "ended before delivering the declared data size";
- partial-frame path preserved on a declared=received=5 fixture
  ("incomplete final PCM frame");
- placeholder streams keep EOF accounting (header-only / one-byte still
  "no complete PCM frame"; full stream 12000 frames);
- export-on/off parity unchanged (12000 / 0.25 s / 0.0 / ok / 0 events);
- pending overflow is covered by the unit regression (cap driven to
  1024 B: oversized dump dropped with a request-naming warning);
- exported/ adds v8 pairs (bench_0001 finalized clean, bench_0002
  trailing metadata, bench_0100 streaming placeholder) + v8_manifest.

### v8 traceability example (head d5df8448)

`v8_trace_manifest.jsonl` + `v8_trace_bench_0100.wav` - the same
streaming-placeholder scenario as bench_0100, exported with a non-null
`request_id` ("speech-v8-trace-7f3a2b1c") so the request-id -> manifest
traceability the null rows could not show is verified end to end. (The
previously pushed `v8_manifest.jsonl` carried the wrong run's rows -
bench_0001/0002 instead of bench_0100 - and its rows also showed
`request_id: null` because the replay requests carried no request id;
both corrected here.)

## v9 (head f3113c01): streaming capture bound + RIFF-walk drift guard

`replay_records_v9.json` - 16 scenarios regenerated on the head that
enforces the capture cap while reading (an oversized capture is dropped
mid-stream with a request-naming warning; timing, frames and metrics
keep coming from the streaming accountant; the export is skipped) and
pins the two RIFF walks together:

- drift guard: `test_streaming_riff_walk_matches_the_buffered_walk`
  asserts the accountant's data-byte count equals `_wav_data_payload`
  across four stream shapes (finalized, finalized with metadata,
  streaming placeholder with metadata, truncated finalized);
- streaming capture bound: covered by
  `test_stream_crossing_the_capture_cap_keeps_metrics_and_skips_export`
  (placeholder WAV across a 1 KiB cap: metrics survive, no WAV lands,
  warning names the request);
- all v8 rejection paths re-verified with their exact messages;
- exported/ adds v9 pairs (bench_0001 finalized clean, bench_0002
  trailing metadata, bench_0100 streaming placeholder) + v9_manifest.

## v10 (head 2d155cb9): one shared audio budget + non-null request ids

`replay_records_v10.json` - 16 scenarios regenerated on the head that
routes captures and pending saves through one shared byte budget:

- captures and queued dumps draw from the same counter; overflow releases
  the captured bytes immediately and the export is skipped with a
  request-naming warning (streaming-side covered by
  `test_stream_crossing_the_capture_cap_keeps_metrics_and_skips_export`,
  shared-budget rejection covered by
  `test_capture_and_pending_save_share_one_budget` - a pending save
  holding 768 B of the 1 KiB budget rejects a concurrent capture);
- the replay requests now carry a non-null `request_id`
  ("speech-replay-0001"): every manifest row in `v10_manifest.jsonl`
  shows it, replacing the null rows the v9 manifest had;
- all rejection paths re-verified with their exact messages; export-on/off
  parity unchanged.

## v11 (head 8bab3edb): failed streams release their reservation

`replay_records_v11.json` - 16 scenarios regenerated on the head whose
request finally releases any remaining capture reservation (transport
errors, invalid WAVs and cancellation can no longer leak bytes that
would cause later exports to be dropped by the cap):

- rejection paths re-verified with their exact messages (seven cases);
- the reservation-release behavior is covered by
  `test_failed_stream_releases_its_reservation_for_the_next_export`
  (a stream reserving 520 bytes then raising leaves the counter at zero,
  and the next healthy export lands);
- exported/ adds v11 pairs (bench_0001 finalized clean, bench_0002
  trailing metadata, bench_0100 streaming placeholder) + v11_manifest.

## v12 (head 60b10cf7): cancellation regression added

`replay_records_v12.json` - 16 scenarios regenerated on the head that adds
the cancellation regression the 20th review asked for
(`test_cancelling_a_stream_releases_the_budget_for_the_next_export`:
cancel after the first chunk -> the reservation returns to zero -> the
next healthy export lands); all other scenarios unchanged from v11.
exported/ adds v12 pairs (bench_0001 finalized clean, bench_0002 trailing
metadata, bench_0100 streaming placeholder) + v12_manifest.

## v13 (head 71aaf0f4): bounded cancellation wait

`replay_records_v13.json` - 16 scenarios regenerated on the head that
bounds the cancellation regression's wait (first-chunk event signal,
timeout, task cancelled and awaited in `finally` - no hang when the
request fails before reserving bytes). All other scenarios unchanged
from v12. exported/ adds v13 pairs (bench_0001 finalized clean,
bench_0002 trailing metadata, bench_0100 streaming placeholder) +
v13_manifest.

## v14 (head 62a28017): burst-peak pass-through regression added

`replay_records_v14.json` - 16 scenarios regenerated on the head that adds
`test_save_streamed_pcm_quiet_clip_with_burst_peak_passes_through`
(a clip with rms < 0.09 but a single-sample 0.99 peak: the peak term
pulls gain to <= 1, the gain > 1.01 gate declines to apply, and the
export keeps the input rms exactly). All other scenarios unchanged
from v13. exported/ adds v14 pairs (bench_0001 finalized clean,
bench_0002 trailing metadata, bench_0100 streaming placeholder) +
v14_manifest.
