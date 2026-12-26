# PR #11885 evidence: VoxCPM2 badcase guard minimal sample

Minimal evidence for the calibrated non-streaming badcase-guard thresholds in PR
#11885 (`0.64 s/char + 0.4 s` melodization, `0.10 s/char` severe truncation for
3+ CJK characters, full-clip `RMS < 0.004` runaway silence).

## Source

WAV files were captured on 2026-12-26 from the local VoxCPM2 deployment endpoint
(`POST /v1/audio/speech`, model `vox`, 48 kHz mono PCM16 WAV) with the exact
request texts and explicit seeds listed below. Verdicts in `metrics.json` were
produced by running the PR-head guard (`VoxCPM2Adapter.validate_nonstreaming_audio`
at head `13b1307ab`) over the decoded WAV samples.

## Samples

| file | exact text | seed | duration (s) | RMS | spoken CJK | guard verdict |
|---|---|---|---:|---:|---:|---|
| `healthy_chuangqian_seed0.wav` | 床前明月光 | 0 | 1.760 | 0.077081 | 5 | pass |
| `badcase_melodization_chuangqian_seed13.wav` | 床前明月光 | 13 | 6.400 | 0.029813 | 5 | reject: `melodization 1.28s/char > 0.64` |
| `badcase_melodization_chuangqian_seed23.wav` | 床前明月光 | 23 | 3.840 | 0.060301 | 5 | reject: `melodization 0.77s/char > 0.64` |
| `badcase_silence_chuangqian_seed11.wav` | 床前明月光 | 11 | 2.080 | 0.000055 | 5 | reject: `silence rms=0.0001 < 0.004` |
| `healthy_shanghai_default.wav` | 上海是科技中心。 | default | 1.760 | 0.064733 | 7 | pass |
| `healthy_nihao_default.wav` | 你好 | default | 0.320 | 0.040804 | 2 | pass |

Pairwise reading on the same text (`床前明月光`, 5 spoken CJK characters:
melodization bound `5 * 0.64 + 0.4 = 3.6 s`, truncation floor `5 * 0.10 = 0.5 s`,
silence floor `RMS < 0.004`):

- healthy (`seed=0`, 1.76 s, RMS 0.077) passes;
- melodization (`seed=13`, 6.40 s, RMS 0.030) is rejected by the length-ratio
  criterion;
- silence (`seed=11`, 2.08 s, RMS 0.000055) is rejected by the RMS criterion.

The minimal capture set contains no truncation sample; the truncation criterion
is covered by the synthetic unit test `test_severe_truncation_is_detected_and_retryable`.

`metrics.json` records the exact frame counts, sample rates, RMS values, spoken
CJK counts and guard verdicts for every file.

## 112-render replay distribution (calibration session record)

Recorded summary from the deployment calibration session (2026-10-23,
`notes_1020_1a_unified_npu.md`): 112 real archived deployment renders were
replayed through the guard; 112/112 were classified correctly - 4 badcase
renders were detected/rejected and 108 healthy renders passed (0 false
rejections). 70 of the replayed renders also triggered the deployment's
loudness normalization, a separate runtime step that is not part of this PR's
guard. The raw per-render archive from that calibration run was not retained;
only the aggregate distribution above was recorded.
