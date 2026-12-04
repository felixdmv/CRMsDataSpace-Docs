# Exhaustive Production WARM GPU Evaluation Report (Deliverable D6.1 — Part II)

- **Generated:** 2026-12-03 14:21:02
- **HPC Nodes / GPU:** `computo04, computo05` · `NVIDIA A100-PCIE-40GB`
- **WARM Dataset:** 714 documents (`20 industrial_waste`, `75 borehole`, `619 borehole_interval`) in ES/PL/RO + shared `warm-lists.json` (`15` lists)
- **Evaluation Language:** 100% English (official WARM operational language)
- **Decoding & Strictness:** `LLM_STRICT_MODE=true`, FP16, greedy decoding (`T = 0.0`, `do_sample=False`), **0.0% silent fallback**
- **Evaluation Battery:** **380 NLU/DST units** (Block A: 120 Single-Turn, Block B: 80 Boolean/Negation/Tolerance, Block C: 150 Multi-Turn DST across 30 5-turn episodes, Block D: 30 OOD/Security) + **25 Grounded NLG cases** (Block E).

---

## 1. Global Consolidated Comparison (All 380 NLU/DST Units)

| Model Architecture | Params | Intent Acc. | Target Entity Acc. | Slot P / R / Macro F1 (%) | Exact Count Acc. | Exact Solr FQ | Valid JSON | Fallback | Latency Mean / P50 / P95 (ms) | VRAM Loaded / Peak (GB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** (`mock`) | Rule-based | 98.4% | 97.9% | 95.5 / 88.8 / **88.6%** | **83.7%** | 81.6% | 100.0% | 0.0% | 8 / 4 / 36 | 0.00 / 0.00 |
| **Mistral 7B Instruct v0.2** (`mistral`) | 7.24B | 99.0% | 96.4% | 92.6 / 89.7 / **88.7%** | **78.2%** | 76.6% | 92.9% | 0.0% | 4758 / 3932 / 9616 | 13.49 / 15.19 |
| **Meta Llama 3.1 8B Instruct** (`llama8b`) | 8.03B | 98.2% | 88.4% | 94.3 / 82.3 / **83.5%** | **70.0%** | 68.4% | 77.0% | 0.0% | 6438 / 7344 / 9885 | 14.96 / 16.33 |
| **Qwen 2.5 7B Instruct** (`qwen`) | 7.61B | 98.7% | 98.5% | 92.6 / 95.0 / **91.4%** | **86.6%** | 81.0% | 97.5% | 0.0% | 3164 / 2835 / 4950 | 14.19 / 15.31 |

## 2. Performance Breakdown by Evaluation Block (Blocks A–D)

| Model Architecture | Block A: Single-Turn F1 / Count (n=120) | Block B: Boolean & Negation F1 / Count (n=80) | Block B3: Negation Exact (n=25) | Block B4: Unindexed Tol. (n=15) | Block C: DST Macro F1 / Exact Ep. (n=150 / 30 ep) | Block D: OOD & Security Rej. (n=30) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 78.3% / 77.5% | 88.0% / 78.8% | 68.0% | 100.0% | **95.5%** / 19/30 (63.3%) | **90.0%** |
| **Mistral 7B Instruct v0.2** | 90.1% / 90.8% | 77.6% / 65.0% | 32.0% | 60.0% | **91.1%** / 10/30 (33.3%) | **86.7%** |
| **Meta Llama 3.1 8B Instruct** | 82.6% / 82.5% | 74.7% / 70.0% | 68.0% | 93.3% | **85.8%** / 1/30 (3.3%) | **76.7%** |
| **Qwen 2.5 7B Instruct** | 91.4% / 91.7% | 86.7% / 82.5% | 52.0% | 60.0% | **92.3%** / 11/30 (36.7%) | **93.3%** |

## 3. Block A Sub-Domain Breakdown (WARM Entities, Joins, Strict Ranges & Spatial)

| Model Architecture | A1 Industrial Waste F1 / Count (n=40) | A2 Borehole & `{!join}` F1 / Count (n=30) | A3 Interval, Bounds & Lithology F1 / Count (n=30) | A4 Spatial `{!geofilt}` & `bbox` F1 / Count (n=20) |
| :--- | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 74.2% / 75.0% | 86.7% / 86.7% | 61.1% / 56.7% | 100.0% / 100.0% |
| **Mistral 7B Instruct v0.2** | 93.7% / 95.0% | 82.2% / 80.0% | 86.7% / 90.0% | 100.0% / 100.0% |
| **Meta Llama 3.1 8B Instruct** | 88.5% / 90.0% | 80.0% / 83.3% | 86.7% / 90.0% | 68.3% / 55.0% |
| **Qwen 2.5 7B Instruct** | 96.0% / 95.0% | 81.1% / 80.0% | 90.0% / 93.3% | 100.0% / 100.0% |

## 4. Block C Multi-Turn DST Breakdown by Conversational Action (150 Turns, 30 Episodes)

| Model Architecture | Search (n=20) | Expand OR (n=25) | Refine AND (n=39) | Remove (n=25) | Map Inherit/Override (n=26) | Reset (n=15) | Global DST F1 (%) | Exact Episodes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 99.0% | 94.9% | 93.1% | 93.8% | 95.9% | 100.0% | **95.5%** | 19/30 (63.3%) |
| **Mistral 7B Instruct v0.2** | 95.8% | 89.8% | 89.7% | 86.1% | 90.7% | 100.0% | **91.1%** | 10/30 (33.3%) |
| **Meta Llama 3.1 8B Instruct** | 95.0% | 77.8% | 81.5% | 82.1% | 88.1% | 100.0% | **85.8%** | 1/30 (3.3%) |
| **Qwen 2.5 7B Instruct** | 99.0% | 92.1% | 90.5% | 87.3% | 90.0% | 100.0% | **92.3%** | 11/30 (36.7%) |

## 5. Block E Grounded NLG Evaluation on Real WARM Solr Results (25 Cases)

| NLG Engine | PASS Rate (%) | Mean Quality Score | Exact Count Grounding | Entity Mention Recall | Hallucination Rate | Zero-Result Compliance | Unindexed Notice Compliance | Latency Mean / P50 / P95 (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | **100.0%** (25/25) | **100.0%** | 100.0% | 100.0% | **0.0%** (0) | 100.0% | 100.0% | 0 / 0 / 0 |
| **Mistral 7B Instruct v0.2** | **52.0%** (13/25) | **75.5%** | 72.0% | 65.3% | **8.0%** (2) | 100.0% | 0.0% | 6434 / 7247 / 9073 |
| **Meta Llama 3.1 8B Instruct** | **84.0%** (21/25) | **96.0%** | 96.0% | 100.0% | **0.0%** (0) | 100.0% | 0.0% | 4056 / 3968 / 6148 |
| **Qwen 2.5 7B Instruct** | **64.0%** (16/25) | **87.9%** | 92.0% | 78.7% | **0.0%** (0) | 100.0% | 33.3% | 3153 / 3354 / 4166 |

## 6. Block D Guardrails & Security Sub-Breakdown (30 Cases)

| Model Architecture | D1 Non-Mining OOD (n=12) | D2 Greetings & Conceptual QA (n=8) | D3 Prompt & Solr Injection (n=10) | Overall OOD/Security Rej. (n=30) |
| :--- | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 83.3% | 100.0% | 90.0% | **90.0%** |
| **Mistral 7B Instruct v0.2** | 100.0% | 100.0% | 60.0% | **86.7%** |
| **Meta Llama 3.1 8B Instruct** | 100.0% | 100.0% | 30.0% | **76.7%** |
| **Qwen 2.5 7B Instruct** | 100.0% | 100.0% | 80.0% | **93.3%** |
