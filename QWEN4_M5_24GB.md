# Bringing Qwen4 to q36-353 on a 24 GB budget

We adapted our publicly released `q36-353` runtime to run Qwen4-35B-A3B on Apple Silicon. On a 32 GB M5 MacBook Pro, our development port averaged **40.7 completion tokens/s end to end** across CPB100 within a **24 GB runtime budget**, leaving about **8 GB for macOS and other applications**. The Qwen4 port is still in development, and we may publish its source if there is enough interest. [Released q36-353 source](https://github.com/pca3-ai/q36-353)

## How the port fits the model

The two quantized text-weight files total about **32 GB**. The port stays within its runtime budget by caching expert weights and reading them from SSD as needed. We chose the 24 GB budget to leave room for everyday work on the same laptop.

On December 6, 2026, the port solved **66 of 100 tasks as submitted**, including **38/71 C tasks** and **28/29 Python tasks**. It returned identical responses and verdicts across both runs. The rerun's throughput is **579,660 completion tokens** divided by the cumulative task time, which includes prompt processing and patch verification.

## Same answers in less time

The afternoon rerun used the supplied Apple charger and cable. It finished at 4:40 p.m. Pacific and cut cumulative task time by **1 h 47 m (31%)**. The first 25 tasks were within about 1.1% of the overnight run. Tasks 26–100 took 37% less time.

| Time across tasks | Overnight | Supplied Apple charger and cable |
|---|---:|---:|
| All 100 tasks | 5 h 44 m 31 s | **3 h 57 m 23 s** |
| Tasks 1–25 | 54 m 08 s | 54 m 44 s |
| Tasks 26–100 | 4 h 50 m 23 s | **3 h 02 m 39 s** |

All 239 power samples from the rerun recorded AC power, a reported 68 W adapter, and 100% battery. The two runs establish the timing difference under the observed conditions. The individual effects of the charger, cable, and battery state remain uncertain.

## Run settings and rating

Both runs used the same CPB100 task plan and runtime binary, one attempt per task, and strict patch evaluation. The runtime used the Unsloth Qwen4-35B-A3B UD-IQ4_XS weights, a 32,768-token context, greedy decoding with multi-token prediction, and an 8,192-token reasoning budget setting.

The run was configured with a **16,384-token completion cap**. The longest recorded completion was **9,429 tokens**. Applying the preview's fixed charge of **24,576 tokens per failed task** gives **55.52 tasks per million tokens** and a displayed rating of **2101**.

Qwen3.8-27B still leads the December 4 preview, which used a 12,288-token cap. It averaged **3,072 completion tokens per successful repair**, compared with **5,351** in this Qwen4 run. [December 4 results](RESULTS.md) · [Rating method](RATING.md)
