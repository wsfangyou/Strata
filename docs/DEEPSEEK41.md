# DeepSeek V4.1-Flash

Strata no longer runs DeepSeek V4.1-Flash. Version 0.2.13 was the last one that set it up and started it.
Model files you already downloaded stay where they are. When you try to start one, Strata names the folder and its size, so you can delete it if you no longer need it.
To run a model now, run `strata launch` (or open the app) and choose one of the Qwen models: [MODELS.md](MODELS.md) lists them.

### Community engine variant: prompt-grouped routing (G=32, mode 0)

[`variants/deepseek-v4.1-g32-mode0`](../variants/deepseek-v4.1-g32-mode0/README.md) packages an experimental
community variant of this `strata-dsv41` engine. It adds prompt-only token-group routing
(`DS4_PROMPT_GROUP_TOKENS=32`, `DS4_PROMPT_GROUP_MODE=0`, paired with `--experts 3`) and the optional prompt
CPU-lane offload (`DS4_PROMPT_CPU_ROWS`). Decode keeps the native per-token route; on the test machine an
883-token prompt dropped from ~11.7 s upstream to ~4.3–5.1 s. It is a speed/quality trade-off and not enabled
by default. The directory contains the patch, the prebuilt Windows binary, the reference config, benchmarks
and quality probes.
