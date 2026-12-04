# PCA³-CPB100 methodology

## Purpose

PCA³-CPB100 measures practical coding intelligence in locally runnable models through three inseparable concerns:

- **Performance-Conscious:** explicit requirements for time, memory, capacity, data movement, and bounded work are part of correctness.
- **Architecture-Aware:** interfaces, ownership, state transitions, data layouts, caches, rollback behavior, and cross-function invariants must be preserved.
- **AI-Aligned:** the model must remain faithful to the requested change and the existing program's intent, modifying what is necessary while preserving what is correct.

The benchmark asks which local model can make a correct change while respecting the architecture and performance contract of unfamiliar software.

## Composition

CPB100 contains 100 deterministic single-file command-line programs: 29 Python tasks and 71 C tasks. The problems cover bounded-memory structures, incremental algorithms, packed data, transactional state, caches and invalidation, streaming, quantized arithmetic, search, parsing, scheduling, and resource accounting.

Code repair is the controlled test instrument. Beginning with an existing implementation prevents the model from freely replacing the architecture with an easier design. The model must locate the violated invariant and repair the implementation within its stated constraints.

## Evaluation protocol

Each task supplies:

1. a specification;
2. visible examples or tests; and
3. a complete buggy program.

The model receives one attempt and returns a minimal unified diff. It receives no hidden-test feedback and has no interactive revision opportunity. The patch is applied and the resulting program is evaluated against visible and hidden cases.

The preview runs use:

- one attempt per task;
- seed 1000;
- a maximum of 12,288 completion tokens;
- a nominal 8,192-token reasoning budget where supported;
- deterministic executable verification; and
- the same fixed 100-task plan.

Reasoning tier, sampling, quantization, runtime, speculative decoding, context configuration, and hardware remain part of the configuration identity. Qwen4 is explicitly labeled High because its serving template did not accept Medium.

## Primary and secondary metrics

**Pass@1** is the primary capability measurement. Python and C results are reported separately.

**Tasks Solved per 1M Tokens** combines verified correctness with completion-token efficiency. The rating is a monotonic presentation of that value. Generation speed and wall time remain separate because they depend strongly on hardware, runtime, quantization, tensor placement, cache configuration, and speculative decoding.

## Format-corrected results

Strict evaluation applies the response exactly as emitted. A separately labeled format-corrected result may be produced by a deterministic adapter when the model supplied explicit old/new code but malformed the unified-diff wrapper.

The adapter may reconstruct a hunk only when the old-side lines have exactly one location in the supplied buggy source. It never invents code, changes the proposed edit, consults hidden-test feedback, or grants another attempt. Both strict and corrected scores are disclosed in the preview.

## Limitations

- One attempt per task leaves sampling variance in individual scores and ordering.
- Token counts are model-tokenizer dependent.
- Hardware speed should not be interpreted as model capability.
- Different reasoning tracks are labeled and should not be treated as identical inference conditions.
- This preview does not yet publish the corpus, hidden evaluation cases, runner, raw responses, model checksums, or complete reproduction package.

