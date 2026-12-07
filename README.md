# PCA³-CPB100

PCA³-CPB100 compares local coding models on 100 code repairs. Each model gets one attempt per task. A patch must pass executable tests while preserving existing behavior and respecting explicit resource and representation constraints.

## From q36-353 to Qwen4 on a 24 GB budget

We adapted our released `q36-353` runtime to run Qwen4-35B-A3B. On a 32 GB M5 MacBook Pro, the development port averaged **40.7 completion tokens/s end to end** across CPB100 with a **24 GB runtime budget**, leaving about **8 GB for macOS and other apps**. It solved **66/100 as submitted** and scored **2101** with a 16,384-token completion cap. [Released q36-353 code](https://github.com/pca3-ai/q36-353) · [Qwen4 port and run report](QWEN4_M5_24GB.md)

## Qwen3.8-27B leads the 12,288-token preview at 2100

**Qwen3.8-27B Q3KXL + MTP** leads this preview with a **2100** rating and **62/100** tasks solved as submitted. The tested **Qwen4-35B-A3B IQ4_XS + MTP2** scores **2008** after diff-format correction and **1870** as submitted. Qwen3.8 ran at Medium reasoning and Qwen4 ran at High. The CPB100 rating rewards verified repairs per token and charges a fixed token cost for failed tasks. [Rating method](RATING.md) · [Qwen4 score breakdown](QWEN4_35B_A3B.md#headline-results)

**For CPB100-style systems work, Qwen3.8 is the stronger of these two tested configurations by rating and strict solves.** It solved **37/71** C tasks as submitted. Qwen4 solved **36/71** as submitted and reached **37/71** after format correction. Gemma 4 31B led the preview in C solves at **39/71**. [Full results](RESULTS.md)

## Results preview

![CPB100 rating ranks nine tested configurations. Qwen3.8-27B leads at 2100 with 62 strict solves. Qwen4 scores 2008 after format correction, with 59 strict and 63 reported solves.](assets/pca3-100-partial.png)

**Strict** counts patches that passed as submitted. **Reported** includes additional patches that passed after deterministic diff-format repair. The two GPT-OSS runs scored **zero** strict solves and **46** and **43** reported solves after format repair.

[Full results and hardware](RESULTS.md) · [Evaluation protocol](METHODOLOGY.md)

### What improved in Qwen4

Qwen4 solved **59/100** tasks as submitted, up from **40/100** for the tested Qwen3.6-35B-A3B configuration. It solved 25 tasks the earlier run missed. Qwen3.6 solved six that Qwen4 missed. Qwen4 ran at **High** reasoning on a 32 GB M5 MacBook Pro. Qwen3.6 ran at **Medium** on a 24 GB RTX 3090. [Qwen4 comparison and run settings](QWEN4_35B_A3B.md)

### Choosing a model to run locally

- **24 GB RTX 3090.** Qwen3.8-27B Q3KXL + MTP solved **62 tasks as submitted** and led this preview on token efficiency at **55.1 tasks per million tokens**. [Qwen3.8 quantization comparison](QWEN38_27B_QUANTIZATIONS.md)
- **16 GB M4 Mac mini.** The Bonsai 2.5 27B T2 run solved **57 tasks as submitted** and **58 after format correction**. It recorded about 13 minutes of wall time per reported success. [Full results and timing](RESULTS.md)

<details>
<summary>View all nine configurations and evaluation notes</summary>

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

</details>

## Model releases over time

![CPB100 ratings for 15 open-weight models by release date from June 2025 to December 2026. Dot area represents the size of the tested quantized weights. Qwen3.8-27B leads at 2100.](assets/pca3-cpb100-release-timeline.png)

The quadratic fit summarizes these runs and is sensitive to which early releases are included.

## What the benchmark measures

The benchmark applies the PCA³ principles of **Performance-Conscious, Architecture-Aware, and AI-Aligned** engineering. It grew out of evaluation work undertaken while writing *The AI Forge*, available from [PCA³ Press](https://pca3press.com/) and [Amazon](https://www.amazon.com/dp/B0FBRV74G8).

- Constraint-aware reasoning about time, memory, capacity, representation, and bounded work.
- Architectural understanding across interfaces, state transitions, ownership, caches, transactions, and rollback.
- Root-cause diagnosis rather than symptom-level edits.
- Algorithmic and systems competence across parsing, search, streaming, numeric kernels, packed data, and stateful logic.
- Change precision: modifying what is necessary while preserving what is already correct.
- Executable delivery as a mechanically applicable patch that passes the complete contract.
- Token efficiency under a fixed one-attempt protocol.

## Published files

- [`QWEN4_M5_24GB.md`](QWEN4_M5_24GB.md) covers the December 6 run, memory budget, and rerun timings.
- [`RESULTS.md`](RESULTS.md): selected leaderboard with operational metrics and disclosure notes.
- [`QWEN4_35B_A3B.md`](QWEN4_35B_A3B.md): focused analysis of Qwen4, its A3B predecessors, and the Qwen3.8 efficiency frontier.
- [`QWEN38_27B_QUANTIZATIONS.md`](QWEN38_27B_QUANTIZATIONS.md): all completed Qwen3.8-27B quantizations, repeat runs, checksums, and interpretation.
- [`METHODOLOGY.md`](METHODOLOGY.md): benchmark design, protocol, evaluation, and limitations.
- [`RATING.md`](RATING.md): Tasks Solved per 1M Tokens and rating calculation.
- [`results/pca3-100-partial.json`](results/pca3-100-partial.json): machine-readable preview results.

## Why the test suite is private

**The CPB100 test suite is private.** We have no plans to publish its tasks or hidden tests. Keeping them private reduces the chance that models encounter the evaluation material during training or tuning.

The runner and raw model responses are kept internally. The published results are backed by internal run records.

