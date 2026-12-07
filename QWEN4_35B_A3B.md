# Qwen4-35B-A3B on PCA³-CPB100

Qwen4-35B-A3B is the strongest A3B model measured in this preview and the first in that lineage to reach the CPB100 frontier. It records the highest format-corrected solve count, while Qwen3.8-27B remains the token-efficiency and rating leader.

This report covers the original 12,288-token preview. The December 6 run reached **66/100 as submitted** with our in-development runtime on a 24 GB memory budget. [December 6 run report](QWEN4_M5_24GB.md)

## Headline results

| Configuration | Pass@1 | Python | C | Tokens/success | Tasks/1M | Rating | Track |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Qwen4-35B-A3B IQ4_XS + MTP2, corrected** | **63/100** | **26/29** | 37/71 | 5,149 | 51.1 | 2008 | High |
| Qwen3.8-27B Q3KXL + MTP | 62/100 | 25/29 | **37/71** | **3,072** | **55.1** | **2100** | Medium |
| Qwen4-35B-A3B IQ4_XS + MTP2, strict | 59/100 | 23/29 | 36/71 | 5,137 | 45.0 | 1870 | High |
| Qwen3.6-35B-A3B Q4KM | 40/100 | 17/29 | 23/71 | 6,241 | 23.2 | 1372 | Medium |
| Qwen3.5-35B-A3B Q4KM | 25/100 | 16/29 | 9/71 | — | 13.1 | 1142 | Medium |

The corrected Qwen4 result solves one more task than Qwen3.8, but it uses about 70% more completion tokens across successful attempts: 324,382 versus 190,462. Qwen3.8 therefore retains the higher efficiency score and rating.

## Generational change in the A3B line

Relative to Qwen3.6-35B-A3B, Qwen4 gains:

- **19 strict solves**, from 40 to 59;
- **23 reported solves** after deterministic format correction, from 40 to 63;
- 6 strict or 9 corrected Python solves;
- 13 strict or 14 corrected C solves; and
- roughly 94% strict or 120% corrected token efficiency, from 23.2 to 45.0 or 51.1 Tasks Solved per 1M Tokens.

The task-level overlap shows that this is a broad capability gain rather than a different selection of easy problems:

| Comparison with Qwen3.6-35B-A3B | Both solve | Qwen4 only | Qwen3.6 only | Neither solves |
|---|---:|---:|---:|---:|
| Qwen4 strict | 34 | 25 | 6 | 35 |
| Qwen4 format-corrected | 35 | **28** | 5 | 32 |

Qwen4 does not merely preserve most predecessor successes. It adds 25 strict successes while losing six, or 28 corrected successes while losing five.

## Strict and format-corrected results

The official unassisted response score is **59/100**. Four additional responses contained explicit repair content but malformed unified-diff syntax. The deterministic adapter reconstructed only uniquely locatable hunks and recovered:

- Deterministic Rollout Stream Reducer;
- Contact Reconciliation;
- Seega Phase/Capture Search; and
- Distributed Log Correlator.

The resulting **63/100** score is reported as format-corrected, never as an unqualified strict result. The adapter did not change proposed code, consult hidden-test feedback, or grant another model attempt.

## Where Qwen4 is strongest

The corrected Python score of **26/29** is the strongest in the selected preview. Its C score of 37/71 is competitive with Qwen3.8 but remains behind the 39/71 achieved by Gemma 4 31B. This profile suggests a major improvement in general program understanding and stateful application logic, with room remaining on the most exacting systems and algorithmic C tasks.

## Why Qwen3.8 still leads the rating

CPB100 treats correctness as primary but still charges successful attempts their actual completion tokens. Qwen4 requires about 5,149 tokens per corrected success, compared with approximately 3,072 for Qwen3.8 Q3KXL. Its corrected efficiency is therefore 51.1 rather than 55.1 Tasks Solved per 1M Tokens.

This distinction is operationally meaningful: Qwen4 reaches slightly farther, while Qwen3.8 reaches almost as far with substantially less generated work.

## Configuration and comparability

The Qwen4 run used:

- Unsloth Qwen4-35B-A3B `UD-IQ4_XS` GGUF;
- Hugging Face snapshot `3ef64303abd0e81681d257437fc35d1ab0d49519`;
- llama.cpp build `b12973` on Apple Metal;
- MTP speculative decoding with draft depth 2;
- 32,768-token context;
- High reasoning with an 8,192-token budget;
- temperature 1.0, top-p 0.95, top-k 20, and min-p 0.0; and
- one attempt per task with seed 1000.

The Qwen3.6 predecessor used a Q4_K_M GGUF under llama.cpp build `b10678`, 32,768-token context, Medium reasoning, and the same 8,192/12,288 reasoning/completion budgets. Its model SHA-256 is `671e47e0ec53c665d048b98c3ecbfd5236b5ca9c3e02ed19fc8f81f7b85140c7`.

Wall time and generation speed should not be compared as model properties: Qwen4 ran on an Apple M5 MacBook Pro with 32GB unified memory, while Qwen3.6 ran on an RTX 3090 server with 24GB VRAM. Speed does not enter the rating. The reasoning tracks also differ because the current Qwen4 GGUF chat template used through llama.cpp did not accept Medium, even though llama.cpp supports Medium generally. Qwen4 will be retested at Medium when its template supports that tier. Pass rate and token efficiency remain informative, but this is not a controlled architecture-only ablation.

## Interpretation

Qwen4-35B-A3B is a genuine generational advance over Qwen3.6-35B-A3B and Qwen3.5-35B-A3B. It reaches the top accuracy tier of CPB100 while remaining locally runnable. The result does not make every comparison unambiguous: its best solve count uses disclosed format correction and High reasoning, and its token efficiency remains below Qwen3.8. Taken together, the evidence supports a precise conclusion: **Qwen4 leads this preview in corrected reach; Qwen3.8 leads in efficient execution.**

## December 6 update on the q36-353 port

We adapted the released `q36-353` runtime to run Qwen4-35B-A3B. On a 32 GB M5 MacBook Pro, the development port averaged **40.7 completion tokens/s end to end** across CPB100 with a **24 GB runtime budget**, leaving about **8 GB for macOS and other applications**. The port is still in development, and we may publish its source if there is enough interest. [Released q36-353 source](https://github.com/pca3-ai/q36-353)

**Qwen4 on the `q36-353` port is our new CPB100 rating leader at 2101**, one point above the previous leader, **Qwen3.8-27B at 2100**. It solved **66/100 tasks as submitted**. We calculated the rating with the preview's fixed charge per failed task.

The Qwen4 run was configured with a 16,384-token completion cap, and Qwen3.8 used 12,288. The longest Qwen4 completion was 9,429 tokens. [Full run report and settings](QWEN4_M5_24GB.md)
