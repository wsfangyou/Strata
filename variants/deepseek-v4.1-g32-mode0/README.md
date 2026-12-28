# Strata Variant — DeepSeek-V4.1 prompt-grouped routing (G=32, mode 0)

This directory packages a community **engine variant for `strata-dsv41`** on top of upstream
[Strata](https://github.com/Niko1221/Strata) **v0.2.44** (commit `464a7bde8`, engine 0.1.96).

It is a variant of the existing DeepSeek-V4.1 engine, not a separate model family or engine: it keeps
the upstream `dsv41` architecture and adds prompt-only token-group expert routing
(`DS4_PROMPT_GROUP_TOKENS=32`, `DS4_PROMPT_GROUP_MODE=0` with `--experts 3`) plus the optional prompt
CPU-lane offload. Decode keeps the native per-token route.

## What changed

| Change | Env / flag | Where |
|---|---|---|
| Prompt-only token-group routing (`mode 0`: each group of 32 prompt tokens picks one shared top-k from summed biased gate scores; every token keeps its own normalized unbiased gate weights) | `DS4_PROMPT_GROUP_TOKENS=32`, `DS4_PROMPT_GROUP_MODE=0` | `engine/src/dsv41/ds4_kernels.cu`, `ds4_kernels.cuh`, `ds4_model.cu` |
| Prompt CPU-lane offload for low-row experts (optional; the G=32 config sets it to `0`) | `DS4_PROMPT_CPU_ROWS=N` | `ds4_model.cu`, `moe_add_rows` in `ds4_kernels.cu/.cuh` |
| `mode 1` = sum of unbiased scores; `mode 2` = middle token's normal biased top-k | `DS4_PROMPT_GROUP_MODE=1/2` | `route_group_kernel` |

Grouped routing is enabled only in the prompt flow when `T > 1` and the layer is not an MTP/DSpark draft
layer. Decode still uses the original per-token `route()` path.

## Layout

```
variants/deepseek-v4.1-g32-mode0/
  README.md                                      This file
  BENCHMARKS.md                                  Measurements and quality probes
  configs/strata-dsv41-p288-group-g32-mode0.json Example serving config (edit paths before use)
  patches/dsv41-g32-mode0.patch                  Clean patch against upstream 464a7bde8
  bin/strata-dsv41-grp2.exe                      Prebuilt Windows x64 CUDA engine (MSVC 2022 + CUDA 13.0)
  SHA256SUMS.txt                                 SHA-256 of the prebuilt binary
```

The variant's source edits are applied in the normal engine tree:
`engine/src/dsv41/ds4_kernels.cu`, `engine/src/dsv41/ds4_kernels.cuh`, `engine/src/dsv41/ds4_model.cu`.

## Measured results

Machine: Xeon E5-2673 v3 (12c/24t AVX2), 256 GB DDR4, 2× RTX 2080 Ti 22 GB (PCIe 3.0 x16), CUDA 13.0.
Model: `DeepSeek-V4.1-Flash-1214-GSQ-RCO-Q2_K-Fast`, 384→288 pruned expert profile, 128K context,
`--experts 3`, DSpark drafter on.

| Configuration | 883-token prefill | Decode |
|---|---:|---:|
| Upstream baseline (approx.) | 11.65–11.76 s (~75 tok/s) | — |
| Prompt CPU-lane offload, `DS4_PROMPT_CPU_ROWS=2` | 8.10–8.33 s (~106–109 tok/s) | — |
| **G=32 / mode 0 (this variant)** | **4.26–5.08 s (~196–207 tok/s)** | ~20–26 tok/s |

Quality checks on G=32/mode 0 (small samples; this route is aggressive and experimental):

- Standard 4 probes: chicken/rabbit (23/12), palindrome code, Paris, 17×23=391 — **4/4**.
- Custom 6-question quiz (logic, modular arithmetic, Python defaults, instruction following, long-context
  extraction/sum): **6/6**.
- Hard AIME 2025 subset at `max_tokens=5000`: 4 correct (I-P2=588, I-P6=504, I-P7=821, II-P10=907),
  1 wrong (I-P15: 884 vs 735), 1 truncated while reasoning (I-P14). See `BENCHMARKS.md`.

G=128/mode 0 was also tested: prefill was only ~5–10% faster, but both long-context probes failed
(degenerate repetition / no answer), so it was rejected. G=32/mode 0 is the smallest useful aggressive
group size found so far.

## Use

### Option A: copy the variant into an upstream checkout

Checkout upstream `464a7bde8`, copy the three modified engine files from this branch over the matching files,
or apply the patch:

```bash
git clone https://github.com/wsfangyou/Strata.git
cd Strata
git checkout deepseek-v4.1-g32-mode0
git apply variants/deepseek-v4.1-g32-mode0/patches/dsv41-g32-mode0.patch
```

Then build `strata-dsv41` for your platform using the upstream build instructions.

### Option B: run the prebuilt Windows binary

1. Edit `variants/deepseek-v4.1-g32-mode0/configs/strata-dsv41-p288-group-g32-mode0.json` so `exe`,
   `--model`, `--mmproj`, `dsv41_expert_profile`, `dsv41_dspark`, `tokenizer`, `cwd` and `log` point to
   your machine.
2. Confirm the env block:

```json
"env": {
  "DS4_SPLIT": "32,8",
  "DS4_PROMPT_CPU_ROWS": "0",
  "DS4_PROMPT_GROUP_TOKENS": "32",
  "DS4_PROMPT_GROUP_MODE": "0"
}
```

3. Start the terminal server from the repository root (example):

```powershell
python terminal/strata.py serve --config variants/deepseek-v4.1-g32-mode0/configs/strata-dsv41-p288-group-g32-mode0.json --port 8081
```

Verify the binary:

```powershell
Get-FileHash variants\deepseek-v4.1-g32-mode0\bin\strata-dsv41-grp2.exe -Algorithm SHA256
# must match variants\deepseek-v4.1-g32-mode0\SHA256SUMS.txt
```

## Limitations / notes

- **Experimental routing**: forcing 32 adjacent tokens to share the same top-3 experts changes the
  model's prompt computation and can degrade hard reasoning, long-context recall, or code correctness. It is
  a speed/quality trade-off, not a lossless optimization.
- The prebuilt binary is a Windows x64 + CUDA 13.0 build from the test machine; build from source for
  Linux/AMD/Metal or other CUDA architectures.
- Config paths are examples from the test machine; no model weights, expert profiles, or DSpark weights are
  hosted in this repository.
- Upstream Strata is MIT licensed; this is an unofficial community variant and is not endorsed by the
  Strata maintainers.