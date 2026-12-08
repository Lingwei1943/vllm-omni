# PR #11454 review evidence: saturation scan + matched listening set

## Saturation scan (the Correctness answer)

A scan over **all 257 preserved renders** on this host (bench_audio,
bench_audio_seedtts, ab_listen — including the 0.996-peak clips) found
**zero int16 samples at or above ±32767**: the observed 0.98-0.996 peaks
never clip the int16 conversion (0.996 → sample 32637 < 32767). The
original "int16 hard-clipping" attribution is withdrawn.

## Matched listening set (same prompt "我们把参数调到三点零之后，错字率降到了零。", 6-way concurrent render)

| file | limiter | peak | reporter's listening result |
|---|---|---|---|
| `text5_limiter_off_0.9925.wav` | off | 0.9925 | "一丝丝爆音"; harsh-syllable discomfort |
| `text5_ceiling097_knee090_0.9610.wav` | on, old ceiling 0.97 | 0.9610 | "差别不大" — artifact persists (0.97 = −0.27 dB leaves no inter-sample-peak headroom) |
| `text5_ceiling089_knee080_0.8876.wav` | on, ceiling 0.89 / knee 0.80 | 0.8876 | 破音边缘消失, but end-of-syllable hiss appears (wide compression band) |
| `text5_ceiling089_knee085_0.8897.wav` | on, ceiling 0.89 / knee 0.85 | 0.8897 | 破音 gone **and** hiss gone — shipped parameters |

`pop_window_2.4s.wav` — 2.4 s window of the off arm centered on the
reported artifact (~3.02 s).

## Mechanism

The clipping site is the playback DAC's reconstructed waveform
(inter-sample peaks), not the int16 conversion: hot renders carry enough
high-frequency energy (spectral centroid 3615 Hz on the reported clip vs
1980 Hz on a clean one) that reconstruction overshoots full scale
between samples. Int16 samples stay below saturation while the playback
chain clips. The 0.89 ceiling (−1 dBTP broadcast standard) restores the
headroom; the 0.85 knee keeps the compression band narrow enough to
avoid audible limiter distortion.
