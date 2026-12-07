# Qwen4 solves 66/100 with a 24 GB runtime budget

On December 6, 2026, Qwen4-35B-A3B solved **66 of 100 CPB100 tasks as submitted** on a 32 GB M5 MacBook Pro. That is our highest reported strict solve count, with **38/71 C tasks** and **28/29 Python tasks** passing. An overnight run and an afternoon rerun returned identical responses and pass/fail verdicts on all 100 tasks. Both scored **2101** on the CPB100 scale.

## Leaving memory for everyday use

We set the runtime budget to **24 GB** on the 32 GB machine to leave about **8 GB for macOS and other applications**. That gives us a deployment setting closer to using a local model while working on the same laptop.

We adapted our publicly released `q36-353` runtime to support Qwen4. The Qwen4 port is still in development, and we may publish its source if there is enough interest. [Released q36-353 runtime](https://github.com/pca3-ai/q36-353)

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

The run was configured with a **16,384-token completion cap**. The longest recorded completion was **9,429 tokens**. Applying the preview's fixed charge of **24,576 tokens per failed task** gives **55.52 tasks per million tokens** and a displayed rating of **2101**. The [December 4 leaderboard](RESULTS.md) used a 12,288-token cap. [Rating method](RATING.md)
