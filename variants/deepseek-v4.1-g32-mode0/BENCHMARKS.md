# Benchmarks and quality probes (G=32, mode 0)

Test date: 2026-12-28. Machine: Xeon E5-2673 v3, 256 GB DDR4, 2× RTX 2080 Ti 22 GB, Windows, CUDA 13.0.
Engine: `strata-dsv41-grp2.exe` (this fork). Config: `strata-dsv41-p288-group-g32-mode0.json`.

## Prefill / decode

| Run | Prompt tokens | Completion | Time | Throughput |
|---|---:|---:|---:|---:|
| `_dsv41_bench.py` G=32/mode0 | 883 | 2 | 4.26–5.08 s | 174–198 tok/s (client) / 196–207 tok/s (engine) |
| Engine prompt log (G=32/mode0) | 883 | — | ~4.3–5.1 s | ~200 tok/s |
| Decode (engine) | 48 | 32 | — | ~20–26 tok/s |

Comparison from the same machine before the grouped route:

| Version | 883-token prefill |
|---|---:|
| Upstream official baseline | 11.65–11.76 s (~75 tok/s) |
| Prompt CPU-lane offload, `DS4_PROMPT_CPU_ROWS=2` | 8.10–8.33 s (~106–109 tok/s) |
| G=32 / mode 0 (this fork) | **4.26–5.08 s (~196–207 tok/s)** |
| G=128 / mode 0 (rejected) | 3.83–4.56 s (~193–230 tok/s), long-context quality collapse |

## Quality probes

### Standard 4 probes — 4/4 pass
- Chicken/rabbit: 23 chickens, 12 rabbits
- Python `is_palindrome`: correct
- Paris: 巴黎
- 17×23: 391

### Custom 6-question quiz — 6/6 pass
- Logic ordering: 丁丙甲乙
- Modular arithmetic: 23
- Python default-argument output: `[1, 2, 3] [1, 2, 3] [1, 2, 3]`
- Instruction following: 蓝鲸不是鱼，而是哺乳动物。
- Long-context extraction: 7391 / R7 / 416
- Long-context sum: 62

### AIME 2025 hard subset (max_tokens=5000) — 4 correct, 1 wrong, 1 truncated

| Problem | Answer | Model output | Result |
|---|---:|---:|---|
| 2025 AIME I P2 | 588 | 588 | correct |
| 2025 AIME I P6 | 504 | 504 | correct |
| 2025 AIME I P7 | 821 | 821 | correct |
| 2025 AIME II P10 | 907 | 907 | correct |
| 2025 AIME I P14 | 60 | truncated at 5000 tokens | incomplete |
| 2025 AIME I P15 | 735 | 884 | wrong |

Notes:
- At `max_tokens=3000`, AIME I P2/P6 were cut off mid-reasoning; 5000 was needed for their final answers.
- Long reasoning runs averaged ~16–20 tok/s.
- G=128/mode 0 passed the standard 4 probes but failed both long-context probes (978-token recall:
  repeated “the 3rd …”; 724-token sum: echoed the prompt/no answer), so G=32/mode 0 was restored.