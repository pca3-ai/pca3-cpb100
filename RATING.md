# PCA³-CPB100 token-efficiency rating

## Tasks Solved per 1M Tokens

For a fixed benchmark and reasoning track, define:

- `S`: solved tasks;
- `F`: failed tasks;
- `T_success`: total completion tokens from successful attempts;
- `B`: maximum completion-token budget, 12,288; and
- `k`: failure-cost multiplier, 2.

The efficiency score is:

```text
E = 1,000,000 × S / (T_success + k × B × F)
```

`E` is reported as **Tasks Solved per 1M Tokens**. Each failed task therefore costs exactly 24,576 tokens. Charging a fixed failure cost prevents a model that fails immediately from receiving an efficiency advantage over one that makes a substantial but unsuccessful attempt.

The 2× multiplier was selected because 1× allowed materially less accurate models to outrank models solving substantially more tasks, while 3× produced nearly the same ordering as 2× and moved the measure closer to plain Pass@1.

## Rating transformation

The current fixed references are:

- GPT-OSS-20B UD-Q4KXL, format-corrected: `E = 28.817`, rating 1500;
- Qwen3.8-27B Q4KM + MTP: `E = 55.120`, rating 2100; and
- hypothetical 100/100 at approximately 3,080 completion tokens per success: `E = 324.709`, rating 2650.

At or below the Qwen reference:

```text
R = 1500 + 600 × (E - 28.817) / (55.120 - 28.817)
```

Above it:

```text
R = 2100 + 550 × (E - 55.120) / (324.709 - 55.120)
```

The transformation is monotonic and does not change the efficiency ordering. It is a descriptive benchmark rating, not a chess expected-score model or a statistical confidence estimate.

## Interpretation

Compare ratings only when the task set, attempt count, completion budget, prompt, correction policy, and reasoning track are disclosed. Speed does not enter the rating because hardware and inference software can change it dramatically without changing the generated solution. Equivalent outputs and token counts retain the same rating across different hardware. Faster hardware does not increase the capability rating by itself; it provides the same measured level of coding intelligence with lower latency. If hardware constraints require a different quantization, KV-cache format, offload strategy, runtime, or sampling path, the generated outputs may change and the resulting configuration must be measured separately.

