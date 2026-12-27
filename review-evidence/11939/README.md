# PR #11939 evidence: cap-on vs cap-off audio pairs

Evidence for the VoxCPM2 patch-cap claim that the default-on bound
(`text_tokens * 6 + 10` patches, `VLLM_OMNI_SPEECH_PATCH_CAP`) does not alter
legitimate renders.

## Setup

Two temporary `vllm serve` instances were started on 2026-12-27 with identical
configuration, differing only in `VLLM_OMNI_SPEECH_PATCH_CAP`:

| server | device | port | `VLLM_OMNI_SPEECH_PATCH_CAP` |
|---|---|---:|---:|
| cap-on | NPU 3 | 1290 | `1` |
| cap-off | NPU 4 | 1291 | `0` |

- Model: `/mnt/share/weight/VoxCPM2` (`--dtype bfloat16 --max-num-seqs 8`).
- Runtime: deployment runtime tree `/vllm-workspace/vllm-omni` at `fde5f4361`,
  which carries the same patch-cap implementation as PR head `b39430bc2`
  (`max_audio_patches = len(token_ids) * 6 + 10`, env gate
  `VLLM_OMNI_SPEECH_PATCH_CAP`).
- Shared env: `VLLM_OMNI_SPEECH_INITIAL_BURST=2`, `VLLM_OMNI_SPEECH_CFG_VALUE=3.0`,
  `VLLM_OMNI_SPEECH_STOP_VOTE_THRESHOLD=1`, `VLLM_OMNI_SPEECH_SOFT_LIMIT=1`,
  `VLLM_OMNI_SPEECH_STEPDIAG=1`, `VLLM_OMNI_SPEECH_EDGE_PAD=1`,
  `VLLM_OMNI_SPEECH_VAE_WARM_START=1`, `VLLM_OMNI_SPEECH_TEXT_NORMALIZE=1`,
  `VLLM_OMNI_SPEECH_ANCHOR_POOL=/cache/script/voice_pool_v13`,
  `VLLM_OMNI_SPEECH_DEFAULT_REF_TEXT=上海是科技中心。`
- Requests: serial `POST /v1/audio/speech`, `response_format="wav"`,
  `stream=false`, `max_new_tokens=200`, explicit `seed` as listed; the same
  request sequence was sent to both servers.

## Result: 9/9 pairs byte-identical

| request | exact text | seed | cap-on dur (s) | cap-off dur (s) | RMS | SHA-256 match |
|---|---|---:|---:|---:|---:|---|
| healthy_1 | 今天天气真好，一起去吃饭。 | 0 | 2.24 | 2.24 | 0.0900 | yes |
| healthy_2 | 今天天气真好，一起去吃饭。 | 1 | 2.72 | 2.72 | 0.1094 | yes |
| healthy_3 | 上海是科技中心。 | 0 | 2.08 | 2.08 | 0.1638 | yes |
| runaway_0 | 45今天天气真好，一起去吃饭。4 | 0 | 4.16 | 4.16 | 0.0973 | yes |
| runaway_1 | 45今天天气真好，一起去吃饭。4 | 1 | 4.16 | 4.16 | 0.1109 | yes |
| runaway_2 | 45今天天气真好，一起去吃饭。4 | 2 | 3.04 | 3.04 | 0.1926 | yes |
| runaway_3 | 45今天天气真好，一起去吃饭。4 | 3 | 4.32 | 4.32 | 0.0952 | yes |
| runaway_4 | 45今天天气真好，一起去吃饭。4 | 4 | 4.32 | 4.32 | 0.0900 | yes |
| runaway_5 | 45今天天气真好，一起去吃饭。4 | 5 | 3.04 | 3.04 | 0.1571 | yes |

`metrics.json` records the full SHA-256 digests, frame counts and RMS values;
the WAV files are under `cap_on/` and `cap_off/`.

## Notes

- All 9 renders completed below the patch bound on both servers; neither server
  log contains a `BADCASE_LENGTH_CAP` warning for this request set. The
  digit-padded prompts are the same prompts that have hit the cap in deployment
  logs under concurrent batched decode; under this serial run they produced
  legitimate renders, and the cap changed nothing.
- No cap-firing (truncated-vs-runaway) pair was captured in this run. The bound
  formula, env gate, preprocess wiring and three enforcement sites are covered
  by `tests/model_executor/models/voxcpm2/test_patch_cap.py` and the
  `BADCASE_LENGTH_CAP` warnings recorded in deployment logs.
