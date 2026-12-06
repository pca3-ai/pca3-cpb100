# PCA³-CPB100

PCA³-CPB100 is an independent coding benchmark for locally runnable models. It evaluates practical coding intelligence through the PCA³ lens: **Performance-Conscious, Architecture-Aware, AI-Aligned**.

The suite grew out of benchmark and evaluation work undertaken while writing *The AI Forge*, available from [PCA³ Press](https://pca3press.com/) and [Amazon](https://www.amazon.com/dp/B0FBRV74G8).

Correctness in CPB100 includes more than matching ordinary examples. A successful solution must preserve interfaces and state invariants, respect explicit resource and representation constraints, and make the requested change without damaging behavior that is already correct. Every reported success is verified by executable tests.

## Results preview

We share these results to help you choose a coding model to run on your own hardware. The table shows how many tasks each of the nine tested configurations solved and how efficiently it used tokens.

**The CPB100 test suite is private.** We have no plans to publish its tasks or hidden tests. Keeping them private reduces the chance that models encounter the evaluation material during training or tuning.

| Configuration | Reported Pass@1 | Strict Pass@1 | Tasks/1M | Rating |
|---|---:|---:|---:|---:|
| Qwen3.8-27B Q3KXL + MTP | 62/100 | 62/100 | **55.1** | **2100** |
| Qwen4-35B-A3B IQ4_XS + MTP2, High* | **63/100** | 59/100 | 51.1 | 2008 |
| Gemma 4 31B Q4KM + MTP2 | 61/100 | 61/100 | 45.6 | 1882 |
| Bonsai 2.5 27B T2, M4 16GB* | 58/100 | 57/100 | 44.2 | 1851 |
| Qwen3.6-27B Q4KXL | 53/100 | 53/100 | 35.0 | 1640 |
| GPT-OSS-120B UD-Q4KXL* | 46/100 | 0/100 | 33.4 | 1604 |
| GPT-OSS-20B UD-Q4KXL* | 43/100 | 0/100 | 28.8 | **1500** |
| Gemma 4 12B Q4KM + MTP2 | 42/100 | 42/100 | 23.9 | 1388 |
| Qwen3.6-35B-A3B Q4KM | 40/100 | 40/100 | 23.2 | 1372 |

\* The reported score is **format-corrected**. A deterministic adapter repairs only mechanically malformed unified-diff syntax when the model supplied explicit old/new lines and the source location is unique. It does not invent code, expose test feedback, or grant another attempt. Strict scores remain visible above.

Qwen4 was evaluated using its supported **High** reasoning tier. The other configurations use Medium. The current Qwen4 GGUF chat template used through llama.cpp did not accept Medium, although llama.cpp supports that tier generally. Qwen4 will be retested at Medium when its template supports it.

Generation speed and wall time were measured on different hardware and are excluded from the rating. Qwen4 ran on an Apple M5 MacBook Pro with 32GB unified memory; most GPU comparison rows ran on an RTX 3090 with 24GB VRAM, while Bonsai 2.5 ran on an M4 Mac mini with 16GB unified memory.

This separation is intentional: equivalent model outputs and token counts retain the same rating across different hardware. Faster hardware does not raise the capability rating by itself; it delivers the same measured level of coding intelligence in less time. Hardware can still affect the result indirectly if it requires a different quantization, KV-cache format, offload strategy, runtime, or sampling path.

![PCA³-CPB100 selected results](assets/pca3-100-partial.png)

## What the benchmark measures

- Constraint-aware reasoning about time, memory, capacity, representation, and bounded work.
- Architectural understanding across interfaces, state transitions, ownership, caches, transactions, and rollback.
- Root-cause diagnosis rather than symptom-level edits.
- Algorithmic and systems competence across parsing, search, streaming, numeric kernels, packed data, and stateful logic.
- Change precision: modifying what is necessary while preserving what is already correct.
- Executable delivery as a mechanically applicable patch that passes the complete contract.
- Token efficiency under a fixed one-attempt protocol.

## Published files

- [`RESULTS.md`](RESULTS.md): selected leaderboard with operational metrics and disclosure notes.
- [`QWEN4_35B_A3B.md`](QWEN4_35B_A3B.md): focused analysis of Qwen4, its A3B predecessors, and the Qwen3.8 efficiency frontier.
- [`QWEN38_27B_QUANTIZATIONS.md`](QWEN38_27B_QUANTIZATIONS.md): all completed Qwen3.8-27B quantizations, repeat runs, checksums, and interpretation.
- [`METHODOLOGY.md`](METHODOLOGY.md): benchmark design, protocol, evaluation, and limitations.
- [`RATING.md`](RATING.md): Tasks Solved per 1M Tokens and rating calculation.
- [`results/pca3-100-partial.json`](results/pca3-100-partial.json): machine-readable preview results.

## Status

The runner and raw model responses are kept internally. The published results are backed by internal run records.

