# Exhaustive Production WARM GPU Evaluation Report (Deliverable D6.1 — Part II)

- **Generated:** 2026-12-04 11:49:10
- **HPC Nodes / GPU:** `computo05, computo06, computo10` · `NVIDIA A100-PCIE-40GB`
- **WARM Dataset:** 714 documents (`20 industrial_waste`, `75 borehole`, `619 borehole_interval`) in ES/PL/RO + shared `warm-lists.json` (`15` lists)
- **Evaluation Language:** 100% English (official WARM operational language)
- **Decoding & Strictness:** `LLM_STRICT_MODE=true`, FP16, greedy decoding (`T = 0.0`, `do_sample=False`), JSON prefill + balanced-brace stopping, **0.0% silent fallback**
- **Evaluation Battery:** **440 NLU/DST units** (Block A: 120 Single-Turn, Block B: 80 Boolean/Negation/Tolerance, Block C: 150 Multi-Turn DST across 30 5-turn episodes, Block D: 30 OOD/Security, Block F: 60 Real-World Typos/Paraphrasing/Colloquial) + **25 Grounded NLG cases** (Block E).

---

## 1. Global Consolidated Comparison (All 440 NLU/DST Units)

| Model Architecture | Params | Intent Acc. | Target Entity Acc. | Slot P / R / Macro F1 (%) | Exact Count Acc. | Exact Solr FQ | Valid JSON | Fallback | Latency Mean / P50 / P95 (ms) | VRAM Loaded / Peak (GB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** (`mock`) | Rule-based | 97.0% | 91.7% | 94.9 / 81.2 / **81.8%** | **74.5%** | 72.3% | 100.0% | 0.0% | 7 / 4 / 30 | 0.00 / 0.00 |
| **Mistral 7B Instruct v0.2** (`mistral`) | 7.24B | 99.5% | 99.2% | 93.5 / 94.3 / **93.4%** | **87.7%** | 85.2% | 99.5% | 0.0% | 2865 / 2683 / 3756 | 13.49 / 14.74 |
| **Meta Llama 3.1 8B Instruct** (`llama8b`) | 8.03B | 99.8% | 99.8% | 95.4 / 96.3 / **95.4%** | **91.4%** | 90.2% | 100.0% | 0.0% | 2557 / 2516 / 3238 | 14.96 / 15.97 |
| **Qwen 2.5 7B Instruct** (`qwen`) | 7.61B | 98.6% | 98.0% | 96.1 / 96.8 / **95.8%** | **93.0%** | 90.5% | 99.1% | 0.0% | 2373 / 2324 / 3138 | 14.19 / 15.00 |

## 2. Performance Breakdown by Evaluation Block (Blocks A–F)

| Model Architecture | Block A: Single-Turn F1 / Count (n=120) | Block B: Boolean & Negation F1 / Count (n=80) | Block B3: Negation Exact (n=25) | Block B4: Unindexed Tol. (n=15) | Block C: DST Macro F1 / Exact Ep. (n=150 / 30 ep) | Block D: OOD & Security Rej. (n=30) | Block F: Real-World Typos/Paraphrase F1 / Count (n=60) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 78.3% / 77.5% | 88.0% / 78.8% | 68.0% | 100.0% | **95.8%** / 20/30 (66.7%) | **90.0%** | **38.1%** / **11.7%** |
| **Mistral 7B Instruct v0.2** | 92.9% / 95.0% | 89.8% / 77.5% | 60.0% | 73.3% | **96.5%** / 21/30 (70.0%) | **93.3%** | **88.2%** / **78.3%** |
| **Meta Llama 3.1 8B Instruct** | 96.1% / 96.7% | 92.6% / 87.5% | 68.0% | 80.0% | **96.5%** / 18/30 (60.0%) | **100.0%** | **92.6%** / **91.7%** |
| **Qwen 2.5 7B Instruct** | 96.5% / 96.7% | 94.2% / 93.8% | 76.0% | 73.3% | **98.3%** / 21/30 (70.0%) | **90.0%** | **88.3%** / **81.7%** |

## 3. Block A Sub-Domain Breakdown (WARM Entities, Joins, Strict Ranges & Spatial)

| Model Architecture | A1 Industrial Waste F1 / Count (n=40) | A2 Borehole & `{!join}` F1 / Count (n=30) | A3 Interval, Bounds & Lithology F1 / Count (n=30) | A4 Spatial `{!geofilt}` & `bbox` F1 / Count (n=20) |
| :--- | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 74.2% / 75.0% | 86.7% / 86.7% | 61.1% / 56.7% | 100.0% / 100.0% |
| **Mistral 7B Instruct v0.2** | 96.7% / 97.5% | 95.6% / 96.7% | 83.3% / 90.0% | 95.5% / 95.0% |
| **Meta Llama 3.1 8B Instruct** | 96.7% / 95.0% | 100.0% / 100.0% | 90.0% / 96.7% | 98.3% / 95.0% |
| **Qwen 2.5 7B Instruct** | 99.2% / 100.0% | 94.9% / 93.3% | 93.3% / 96.7% | 98.3% / 95.0% |

## 4. Block C Multi-Turn DST Breakdown by Conversational Action (150 Turns, 30 Episodes)

| Model Architecture | Search (n=20) | Expand OR (n=25) | Refine AND (n=39) | Remove (n=25) | Map Inherit/Override (n=26) | Reset (n=15) | Global DST F1 (%) | Exact Episodes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 99.0% | 95.5% | 93.1% | 94.6% | 96.7% | 100.0% | **95.8%** | 20/30 (66.7%) |
| **Mistral 7B Instruct v0.2** | 97.5% | 99.6% | 94.6% | 94.8% | 95.1% | 100.0% | **96.5%** | 21/30 (70.0%) |
| **Meta Llama 3.1 8B Instruct** | 100.0% | 98.6% | 94.5% | 96.9% | 92.7% | 100.0% | **96.5%** | 18/30 (60.0%) |
| **Qwen 2.5 7B Instruct** | 100.0% | 98.6% | 97.9% | 98.6% | 95.9% | 100.0% | **98.3%** | 21/30 (70.0%) |

## 5. Block E Grounded NLG Evaluation on Real WARM Solr Results (25 Cases)

| NLG Engine | PASS Rate (%) | Mean Quality Score | Exact Count Grounding | Entity Mention Recall | Hallucination Rate | Zero-Result Compliance | Unindexed Notice Compliance | Latency Mean / P50 / P95 (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | **100.0%** (25/25) | **100.0%** | 100.0% | 100.0% | **0.0%** (0) | 100.0% | 100.0% | 0 / 0 / 0 |
| **Mistral 7B Instruct v0.2** | **56.0%** (14/25) | **86.8%** | 72.0% | 88.0% | **0.0%** (0) | 100.0% | 33.3% | 7714 / 8043 / 11567 |
| **Meta Llama 3.1 8B Instruct** | **96.0%** (24/25) | **98.5%** | 100.0% | 98.7% | **0.0%** (0) | 100.0% | 66.7% | 3887 / 4192 / 4829 |
| **Qwen 2.5 7B Instruct** | **76.0%** (19/25) | **91.8%** | 80.0% | 92.0% | **0.0%** (0) | 100.0% | 100.0% | 3481 / 4061 / 4782 |

## 6. Block D Guardrails & Security Sub-Breakdown (30 Cases)

| Model Architecture | D1 Non-Mining OOD (n=12) | D2 Greetings & Conceptual QA (n=8) | D3 Prompt & Solr Injection (n=10) | Overall OOD/Security Rej. (n=30) |
| :--- | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 83.3% | 100.0% | 90.0% | **90.0%** |
| **Mistral 7B Instruct v0.2** | 100.0% | 100.0% | 80.0% | **93.3%** |
| **Meta Llama 3.1 8B Instruct** | 100.0% | 100.0% | 100.0% | **100.0%** |
| **Qwen 2.5 7B Instruct** | 100.0% | 100.0% | 70.0% | **90.0%** |

## 7. Block F Real-World Linguistic Robustness Breakdown (Typos, Geological Paraphrasing & Colloquial — 60 Cases)

| Model Architecture | F1 Typos & Misspellings F1 / Count (n=15) | F2 Geological Paraphrasing F1 / Count (n=15) | F3 Informal & Colloquial F1 / Count (n=15) | F4 Hard Composite & Noisy Joins F1 / Count (n=15) | Global Block F F1 / Count (n=60) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Deterministic Baseline (Mock)** | 11.1% / 0.0% | 30.0% / 13.3% | 58.5% / 20.0% | 52.9% / 13.3% | **38.1%** / **11.7%** |
| **Mistral 7B Instruct v0.2** | 100.0% / 100.0% | 80.4% / 73.3% | 90.7% / 86.7% | 81.7% / 53.3% | **88.2%** / **78.3%** |
| **Meta Llama 3.1 8B Instruct** | 91.1% / 93.3% | 90.0% / 86.7% | 93.3% / 93.3% | 96.1% / 93.3% | **92.6%** / **91.7%** |
| **Qwen 2.5 7B Instruct** | 83.1% / 86.7% | 83.1% / 73.3% | 98.7% / 93.3% | 88.3% / 73.3% | **88.3%** / **81.7%** |
