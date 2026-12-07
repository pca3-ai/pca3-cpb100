# PCA³-CPB100 selected results

Status: partial results preview, 2026-12-04.

The December 6 report covers a Qwen4 run on a 24 GB runtime budget with a 16,384-token completion cap. [December 6 run report](QWEN4_M5_24GB.md)

| Configuration | Reported Pass@1 | Strict Pass@1 | Python | C | Speed | Wall/success | Tasks/1M | Rating | Track | Hardware |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Qwen3.8-27B Q3KXL + MTP | 62/100 | 62/100 | 25/29 | 37/71 | **86.4 tok/s** | **75 s** | **55.1** | **2100** | Medium | RTX 3090 24GB |
| Qwen4-35B-A3B IQ4_XS + MTP2* | **63/100** | 59/100 | **26/29** | 37/71 | 40.2 tok/s | 258 s | 51.1 | 2008 | High | Apple M5 32GB |
| Gemma 4 31B Q4KM + MTP2 | 61/100 | 61/100 | 22/29 | **39/71** | 66.3 tok/s | 172 s | 45.6 | 1882 | Medium | RTX 3090 24GB |
| Bonsai 2.5 27B T2, M4 16GB* | 58/100 | 57/100 | 25/29 | 33/71 | — | 764 s | 44.2 | 1851 | Medium | Apple M4 16GB |
| Qwen3.6-27B Q4KXL | 53/100 | 53/100 | 25/29 | 28/71 | 39.3 tok/s | 370 s | 35.0 | 1640 | Medium | RTX 3090 24GB |
| GPT-OSS-120B UD-Q4KXL* | 46/100 | 0/100 | **26/29** | 20/71 | 10.1 tok/s | 298 s | 33.4 | 1604 | Medium | RTX 3090 24GB + offload |
| GPT-OSS-20B UD-Q4KXL* | 43/100 | 0/100 | 23/29 | 20/71 | **183.2 tok/s** | **35 s** | 28.8 | **1500** | Medium | RTX 3090 24GB |
| Gemma 4 12B Q4KM + MTP2 | 42/100 | 42/100 | 21/29 | 21/71 | 132.3 tok/s | 159 s | 23.9 | 1388 | Medium | RTX 3090 24GB |
| Qwen3.6-35B-A3B Q4KM | 40/100 | 40/100 | 17/29 | 23/71 | 137.9 tok/s | 138 s | 23.2 | 1372 | Medium | RTX 3090 24GB |

## Reading the table

- **Reported Pass@1** is the score used to calculate Tasks/1M and Rating.
- **Strict Pass@1** evaluates the model response exactly as emitted.
- The [rating scale](RATING.md) uses Qwen3.8-27B Q4KM + MTP at 55.120 Tasks/1M as its 2100 anchor. The Q3KXL + MTP run shown in the table scored 55.143 Tasks/1M. Both display as 55.1 Tasks/1M and a rating of 2100.
- An asterisk marks a format-corrected result. The deterministic adapter changes diff syntax only; it does not change the proposed program edits.
- Python and C columns follow the reported score.
- Speed and wall time are operational measurements from different hardware and runtimes. They are reported, but do not enter the rating. Equivalent outputs and token counts therefore retain the same rating across hardware; faster hardware delivers the same measured capability in less time. Hardware can still affect outputs indirectly through quantization, KV precision, kernels, sampling, offload, and speculative decoding.
- Qwen4 uses High reasoning because the current GGUF chat template used through llama.cpp did not accept Medium. llama.cpp supports Medium generally, and Qwen4 will be retested at that tier when its template supports it.

## Principal conclusions

Qwen3.8-27B Q3KXL + MTP leads this preview at **2100** and the token-efficiency metric at **55.1 Tasks Solved per 1M Tokens**. All 62 solves pass strict evaluation. Qwen4-35B-A3B IQ4_XS + MTP2 rates **2008** with format correction and **1870** as submitted. Its 59 strict solves become 63 reported solves after four deterministic format repairs.

Gemma 4 31B reaches nearly the same raw accuracy but consumes more tokens. Bonsai 2.5 demonstrates that a 27B-class model can reach 58/100 on a 16GB M4 Mac mini, although the measured runtime is much longer. GPT-OSS results depend on the disclosed format adapter: their unassisted responses consistently used malformed patch syntax, while the proposed old/new code was mechanically recoverable in the reported subset.

Qwen4 also represents a large generational gain over the similarly structured Qwen3.6-35B-A3B: 59/100 strict or 63/100 corrected versus 40/100. See [`QWEN4_35B_A3B.md`](QWEN4_35B_A3B.md) for the task-level and efficiency analysis.

Qwen3.8-27B Q3KXL is the observed efficiency leader despite being a lower-bit quantization than the Q4 variants. This result, the complete quantization sweep, and the substantial seed variance are analyzed in [`QWEN38_27B_QUANTIZATIONS.md`](QWEN38_27B_QUANTIZATIONS.md).

## Format-correction policy

The adapter may remove recognized non-diff wrappers and reconstruct a bare hunk header only when the supplied old-side text has exactly one location in the buggy source. Ambiguous, context-free, incomplete, or semantically modified repairs remain failures. Corrected results retain the original response, proposed code, token usage, and timing.

