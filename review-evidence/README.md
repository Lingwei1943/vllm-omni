# PR #11744 review evidence: non-native-rate encoding check

Matched on/off serving pairs (seed-deterministic, 6 requests, VoxCPM2 on 910B3,
production config) plus encodes produced by the exact PR encoder chain
(torchaudio resample + soundfile PCM_16, extracted from this tree).

- `pair_{off,on}_req{i}_48k.wav`: native-rate responses, boost off / on.
  Identical bytes except req3, where the boost applied (peak 0.497 -> 0.635).
- `hook_fixed_req3_{24000,16000}.wav`: the boosted clip encoded at non-native
  rates with the normalize-on-delivered-grid hook (b3aeaf30b). Peak 0.619/0.646,
  RMS exactly 0.0900, zero samples >= 1.0.
- `preexisting_hot_req6_16k.wav`: an untouched hot clip (raw peak 0.961) at
  16 kHz - overshoots to 1.048, 11 clipped samples, identical with the boost
  on or off. Pre-existing encoder-path behavior for any model, not introduced
  by this PR; flagged for a separate issue.
