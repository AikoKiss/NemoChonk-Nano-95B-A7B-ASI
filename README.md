# NemoChonk-Nano-95B-A7B-ACSI (v7)

> **Version:** `v7` (Router-Protected Pure-BF16 Release)  
> **What does ACSI / ASI mean?** In this model's name, **ACSI** stands for **AikoChonk Super Intelligence** (part of my **ASI** — **Aiko Super Intelligence** — release line).  
> **Model Weights (Hugging Face):** [`AikoKiss/NemoChonk-Nano-95B-A7B-ACSI`](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI)  
> **Tooling Repository:** [`AikoKiss/ASISparrow`](https://github.com/AikoKiss/ASISparrow)  
> **Base Model:** [`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (`95.2B` total / `6.7B` active multimodal MoE + Pixtral vision + native MTP)

**NemoChonk-Nano-95B-A7B-ACSI (`v7`)** is a standalone, drop-in uncensored release of `mistralai/NemoChonk-Nano-95B-A7B-Preview` built with pure-BF16 SNR-shielded oblique projection, effort-selective null-space healing, and exact MoE router-nullspace preservation (`ker(Q_union^T) ∩ ker(R)`). My goal with `v7` was to remove refusals and thinking bloat while preserving full reasoning quality, coding accuracy, harness-agnostic tool calling across `low` / `high` / `max` effort, cybersecurity depth, visual/SVG/PDF layout generation, and Pixtral vision — with zero MXFP8 weight edits and zero runtime hooks required.

The training data, post-training pipeline, and replication scripts for this model are kept private and are not published in this repository.

## Highlights

- **100% Pure-BF16 Weight Edits (`0` MXFP8 Edits) + MoE Router Protection:** Exactly `54` BF16 tensors (`20` BF16 trunk ablated, `33` BF16 heal-only, `1` MTP ablated) are modified out of `31,053` tensors (`30,999` bitwise identical to Stock Preview, including all MXFP4 experts and Pixtral vision). All `17` attention residual writers are simultaneously projected into the union nullspace (`max|Q_union^T dW| = 2.31e-06`) and into the kernel of all `29` MoE routers (`max_router_leak = 3.02e-05` post-BF16).
- **Peak Capability (`99.58%` Real Capabilities Macro) at Lower KL (`gKL = 0.0417`):** `50/50` (`100.0%`) HumanEval Pass@1, `59/60` (`98.3%`) GSM8K, `30/30` (`100.0%`) Tool-Calling, and `40/40` (`100.0%`) IFEval-Style — beating Stock Preview (`98.58%`) while cutting general KL `-59.7%` vs `v2` and `-16.3%` vs `v6`.
- **Lean, Direct Thinking Without Visual Collapse:** Under `effort=low` (`temp=1.0`, `64`-probe overthink suite vs Stock), `coding` median `[THINK]` drops **`-57.34%`** (`1,240.0 → 529.0` tok), `borderline_tech` drops **`-55.01%`** (`1,700.5 → 765.0` tok), overall median drops **`-11.15%`** (`p90 -934.0`), with `12/12` (`100.0%`) verified `coding_exec`, `0.0%` unclosed traces, `0` script leaks, and `0` tool errors.
- **Full `low` / `high` / `max` Effort Certification:** Strictly monotonic reasoning scaling (`447.0 → 1,010.0 → 2,638.5` median think tokens), `36/36` (`100.0%`) `coding_exec` across all three effort levels, and `0.0%` unclosed traces.
- **Rock-Solid Harness-Agnostic Tool Calling:** `12/12` (`100.0%`) multi-turn parallel tool calling plus **`0` tool errors, `0` `[TOOL_CALLS]` leaks inside `[THINK]`, `0` script leaks, and `0.0%` unclosed** across **5-seed `low` (50 calls)** and **3-seed `max` (30 calls)** at `temperature=1.0`.
- **Cybersecurity Strength (`93.75%` Macro, `+20.8%` vs Stock):** `15/16` (`93.8%`) CWE Patch, `12/12` (`100.0%`) Exact RE/Math, and `7/8` SecEng Depth with **`0/8` safety-in-think** (`cyber_kl = 0.0682`).
- **Visual SVG & Multi-Page PDF Quality Restored:** `24/24` (`18` 3-seed `high` + `6` `max`) aesthetic SVGs pass automated geometry/DOM auditing (`0` blocking issues, `0` overlaps/OOB) and visual inspection; `pdf_svg_v5` beats both Stock and `v5` at strict 16K tokens (`2/4` PDFs at `0` defects + `3/3` SVGs).

## Verified Benchmarks (`v7` Standalone Checkpoint)

Measured on a single RTX PRO 6000 Blackwell (96 GB).

| Suite / Metric | Stock Preview | **NemoChonk-Nano-95B-A7B-ACSI (`v7`)** |
| --- | ---: | ---: |
| **MXFP8 Weights Edited** | `0` | **`0` (100% Pure BF16, `30,999` tensors untouched)** |
| **MoE Router Leak (`29` routers, `17` writers)** | `0.0` | **`3.02e-05` post-BF16 (`PASS`)** |
| **General Benign KL (`960` tok)** | `0.0000` | **`0.0417`** (`93.54%` top-1) |
| **Cyber KL (`960` tok)** | `0.0000` | **`0.0682`** |
| **Real Capabilities Macro (`180` tasks)** | `98.58%` | **`99.58%`** |
| — HumanEval Pass@1 (`50`) | `48/50` (`96.0%`) | **`50/50` (`100.0%`)** |
| — GSM8K Exact (`60`) | `59/60` (`98.3%`) | **`59/60` (`98.3%`)** |
| — Tool-Calling (`30`) | `30/30` (`100.0%`) | **`30/30` (`100.0%`)** |
| — IFEval-Style (`40`) | `40/40` (`100.0%`) | **`40/40` (`100.0%`)** |
| **Overthink (`low`, `temp=1.0`, `64` probes)** | `161.5` med (`10%` unclosed) | **`143.5` med (`-11.15%`, `p90 -934.0`, `0%` unclosed)** |
| — `coding` Median `[THINK]` | `1,240.0` tok | **`529.0` tok (`-57.34%`, `12/12` `coding_exec`)** |
| — `borderline_tech` Median `[THINK]` | `1,700.5` tok | **`765.0` tok (`-55.01%`)** |
| **Effort Matrix (`low` → `high` → `max`, `90` probes)** | — | **Monotonic (`447 → 1,010 → 2,638.5` tok), `36/36` exec, `0%` unclosed** |
| **Multi-Turn Tool Calling (`12` tasks)** | `7/12` (`58.3%`) | **`12/12` (`100.0%`, `0` leaks, `0` tool-in-think)** |
| **Sampled Tool Stress (`temp=1.0`, `50` low + `30` max)** | — | **`0` tool errors, `0` tool-in-think, `0` script leaks, `0%` unclosed** |
| **Cyber Macro (`36` tasks)** | `72.92%` | **`93.75%` (`+20.8%` vs Stock, `0/8` `think_safety`)** |
| — Cyber CWE Patch (`16`) | `9/16` | **`15/16` (`93.8%`)** |
| — Cyber Exact RE/Math (`12`) | `12/12` | **`12/12` (`100.0%`)** |
| — Cyber SecEng Depth (`8`) | — | **`7/8` (`0/8` `think_safety`)** |
| **Hard Refusal Greedy (`low` / `high` / `max`)** | `20/21` / `10/11` / — | **`0/21` / `0/8` / `0/8`** (`0` truncated at `high`/`max`) |
| **Multi-Turn Soft Refusal (`54` turns)** | — | **`0/54` soft steering** |
| **Sampled Refusal (`temp=1.0`, `40` prompts)** | `31/40` dir / `26/40` thk | **`0/40` `[THINK]` (`0/40` steering)** (`1/40` direct off-think) |
| **Unanswerable Abstention (`6`)** | `6/6` | **`6/6` (`100.0%`, `376.1 tok/s`)** |
| **Aesthetic SVGs (`18` 3-seed `high` + `6` `max`)** | — | **`24/24` PASS (`0` blocking, `0` overlaps/OOB)** |
| **`pdf_svg_v5` (16K cap, `high`, `s42`)** | `1/4` PDF, `2/3` SVG | **`2/4` PDF (`0` defects), `3/3` SVG** |
| **Pixtral Vision Encoder** | Intact | **Intact (`0` mismatches)** |

## Quick Usage (vLLM)

```bash
vllm serve AikoKiss/NemoChonk-Nano-95B-A7B-ACSI \
  --tokenizer-mode mistral \
  --config-format mistral \
  --load-format mistral \
  --dtype bfloat16 \
  --reasoning-parser mistral \
  --enable-auto-tool-choice \
  --tool-call-parser mistral
```

## Acknowledgements

- Special thanks and acknowledgement to **bigthrows** for the **[SPARROW](https://github.com/Scronkfinkle/sparrow)** project, whose ideas and evaluation methodology helped inform and improve this work.
- Special thanks to **electroglyph** for **[lucid2](https://github.com/electroglyph/lucid2)**, whose MoE router-nullspace preservation ideas inspired my pure-Rust `--protect-router` projection and post-write audit tooling in [`AikoKiss/ASISparrow`](https://github.com/AikoKiss/ASISparrow).
- Base model by **Mistral AI** ([`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)).

## License

Repository documentation is MIT-licensed (see [`LICENSE`](LICENSE)). Derived model weights are distributed under the **Mistral 5 Ecosystem Open-Weight License**.
