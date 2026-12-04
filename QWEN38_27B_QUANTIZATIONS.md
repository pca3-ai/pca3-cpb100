# Qwen3.8-27B quantization comparison

Qwen3.8-27B is the current PCA³-CPB100 token-efficiency leader. The winning configuration is `UD-Q3_K_XL`, not the larger Q4 quantization many users would expect. This page collects every completed Qwen3.8-27B quantization run and explains what the measurements do—and do not—establish.

## Primary comparison

Each row below uses one selected run per quantization. All use MTP speculative decoding and the Medium reasoning track.

| Quantization | Hardware | Pass@1 | Python | C | Speed | Wall/success | Tasks/1M | Rating |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **UD-Q3_K_XL** | RTX 3090 24GB | **62/100** | **25/29** | 37/71 | 86.4 tok/s | **75 s** | **55.1** | **2100** |
| Q4_K_M | RTX 3090 24GB | **62/100** | 23/29 | **39/71** | 72.5 tok/s | 92 s | **55.1** | **2100** |
| UD-IQ3_XXS | RTX 3090 24GB | 55/100 | 22/29 | 33/71 | 86.2 tok/s | 91 s | 41.9 | 1798 |
| UD-IQ3_S | RTX 3090 24GB | 53/100 | 23/29 | 30/71 | 83.8 tok/s | 96 s | 40.1 | 1757 |
| UD-Q4_K_XL | RTX 3090 24GB | 52/100 | 22/29 | 30/71 | 75.0 tok/s | 87 s | 39.8 | 1751 |
| UD-Q2_K_XL | RTX 4080 16GB | 51/100 | 20/29 | 31/71 | 92.5 tok/s | 101 s | 36.8 | 1682 |
| UD-IQ2_S | RTX 4080 16GB | 43/100 | 15/29 | 28/71 | 96.4 tok/s | 133 s | 27.1 | 1460 |
| UD-IQ2_XXS | RTX 4080 16GB | 16/100 | 9/29 | 7/71 | 98.6 tok/s | 395 s | 7.5 | 1014 |
| UD-IQ1_M | RTX 4080 16GB | 2/100 | 1/29 | 1/71 | **106.8 tok/s** | 3,693 s | 0.8 | 861 |

![Qwen3.8-27B quantization comparison](assets/qwen38-27b-quantizations.png)

Speed and wall time do not enter the rating. The 3090 runs used a 32K context configuration. The 4080 runs used a 65K context with Q4 KV cache so the model would fit in 16GB. Those runtime differences mean this is a deployment comparison, not a controlled quantization-only laboratory experiment.

## Why Q3KXL is the leaderboard representative

Q3KXL and Q4KM both solve 62 tasks. Q3KXL uses 190,462 completion tokens across successful attempts, compared with 190,940 for Q4KM. Their efficiency scores are 55.143 and 55.120 Tasks Solved per 1M Tokens respectively, which both round to 55.1 and rating 2100. Q3KXL also generated faster on the same RTX 3090 host: 86.4 versus 72.5 tok/s.

The difference is extremely small. Q3KXL represents Qwen3.8 on the best-per-model table because it is the measured efficiency winner, not because the data proves that every Q3KXL run will outperform every Q4 run.

## Repeatability and seed variance

The Q4 variants were run at three seeds:

| Quantization | Seed 1000 | Seed 2000 | Seed 3000 | Mean | Range |
|---|---:|---:|---:|---:|---:|
| Q4_K_M | **62** | 58 | 55 | 58.3 | 7 tasks |
| UD-Q4_K_XL | 52 | **60** | 57 | 56.3 | 8 tasks |

Q3KXL currently has only the seed-1000 result. Therefore its 62/100 should be read as the best observed run under the standard seed, not a settled estimate of its mean performance. A multi-seed Q3KXL run is the most useful next experiment for validating the ordering.

The lower-bit 4080 runs provide another repeatability signal:

- Q2KXL produced **51/100 in three same-seed reruns**.
- IQ2S produced 43/100 and 49/100 in two runs.

Q2KXL appears unusually stable in this setup, while IQ2S and both Q4 families show meaningful run-to-run variation.

## What the sweep shows

### Quantization quality is not monotonic

More bits do not guarantee a higher benchmark score. Q3KXL ties Q4KM and exceeds Q4KXL in the selected runs. IQ3XXS also scores above IQ3S. Quantization recipes distribute precision differently across tensors, so nominal bit rate alone is not an adequate quality ordering.

### Q2KXL is the practical 16GB result

Q2KXL reaches 51/100 at 92.5 tok/s on an RTX 4080 16GB. It loses capability relative to Q3KXL, but preserves far more than the smaller IQ2 variants and is the strongest measured Qwen3.8-27B configuration that fits this 16GB deployment setup.

### There is a sharp low-bit failure cliff

The progression from Q2KXL to IQ2S, IQ2XXS, and IQ1M is not gradual: 51, 43, 16, and 2 solved tasks. IQ1M is the fastest configuration in raw generation speed but has almost no usable repair capability. This is precisely why speed is reported separately from the capability rating.

### MTP improves deployment speed, not the score formula

All primary rows use the same Qwen3.8 MTP draft model. MTP changes wall time and throughput but does not directly enter Tasks/1M or Rating. It can still affect generated outputs through the speculative decoding path, so the presence and identity of the draft model remain part of the configuration.

## Exact model files

| Quantization | Main GGUF SHA-256 |
|---|---|
| UD-Q3_K_XL | `8c2a45ff85e7674ca185ec8eb6cdeab0e617ed9d8018caed0b64380eb2a67a5e` |
| Q4_K_M | `31629f53165ab6a7dad8c9847dcfd1fdf55829dac1e6e748f4a68581b0033d34` |
| UD-Q4_K_XL | `3f227079003add2511437e5b1e94812e363385225bf6a9b47b0054a72bc8b01e` |
| UD-IQ3_S | `d847e2c1e4aa276e4b7b8e9ad7628050e61e165d49ab995407bc36677a6f3864` |
| UD-IQ3_XXS | `c0b7c3038681ed2e3040456c1dd45f9858b6c2290bed172c70388a94874f3eee` |
| UD-Q2_K_XL | `fd4730dd8aad070517978752b63d530aeb1740d2283cab9fa24f1e404032ddb0` |
| UD-IQ2_S | `7897d2c5a5cee46aef50895141b2c8a0803c1185f3d03c4fda4cd137a7ad77fe` |
| UD-IQ2_XXS | `e792d8fb3142fe6d9171876d6da0f71f05a71028718debc72dbec93ff645e67d` |
| UD-IQ1_M | `1b5165a7149ea51e683c8eaf23372188ad9fc9d1a795386f7a1b558acf847dc6` |

Every primary run used `mtp-Qwen3.8-27B-Q4_0.gguf`, SHA-256 `50d9ce5a6da381bbcfb31061cf73df94a90e6faf8efeddee379a9cb8f1501c6e`.

## Interpretation

The current evidence supports three conclusions:

1. Q3KXL is the best observed Qwen3.8-27B configuration by a very small efficiency margin.
2. Q4KM remains statistically plausible as an equal or better choice because both Q4 families exhibit substantial seed variance and Q3KXL has not yet received a multi-seed run.
3. For 16GB GPUs, Q2KXL offers the strongest measured balance; more aggressive IQ2/IQ1 compression crosses a severe capability threshold.

The leaderboard therefore reports the measured Q3KXL result while preserving the full sweep and its uncertainty here.
