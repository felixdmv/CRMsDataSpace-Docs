# CRMsDataSpace — WP6 Deliverables & Technical Documentation

Repositorio dedicado a la documentación técnica y entregables de **Work Package 6 (WP6: Artificial Intelligence Tools)** del proyecto europeo **CRMsDataSpace** (Grant Agreement 101216677, Universidad de Burgos / GICAP).

## Repositorios Relacionados del Ecosistema

| Repositorio | URL / Rama Activa | Propósito |
| :--- | :--- | :--- |
| **Chatbot WARM (Integración SATEC)** | `https://github.com/equiporocketBU/chatbot.git` (rama **`ubu`**; `satec` intacta en `ae9136d`) | Microservicio FastAPI, NLU WARM, vocabulario compartido `visor-warm/vocabularios/warm-lists.json`, emulador/conector SolrCloud 9.10, runner GPU (`run_visor_warm_gpu.py`) y scripts de evaluación. |
| **Referencia Local / SoftwareX (Part I)** | `https://github.com/felixdmv/CRMsDataSpace-SoftwareX.git` (rama **`main`**) | Arquitectura de referencia local, batería 372 unidades (100 single-turn, 77 compound Boolean, 156 DST, 25 OOD) y scripts de evaluación HPC originales. |
| **Documentación y Entregables (este repo)** | `https://github.com/felixdmv/CRMsDataSpace-Docs.git` (rama **`main`**) | Entregable `D6.1` actualizado (Part I + Part II SATEC), extracto Markdown legible para agentes, hojas de ruta e informes históricos. |

## Contenido de Este Repositorio

- `deliverables/D6.1 Fine-tuned large language models.docx`: Entregable oficial WP6 finalizado (**63 páginas**, **22 tablas**, **19 figuras**, fecha de entrega prorrogada `31.12.2026`) con separación **Part I (Local Reference)** y **Part II (SATEC WARM Integration + Benchmark A100 v2 de 440 unidades NLU/DST/Robustez y 25 casos NLG)**, diagramas de despliegue y comunicación (Figs. 2-8 y 2-9), capturas reales del visor `visor-warm` (Figs. 2-10 a 2-14) y gráficas del benchmark HPC a 300 DPI (Figs. 3-2, 3-3, 4-1 y 5-1).
- `deliverables/D6.1_text_extract.md`: Extracto completo en Markdown de `D6.1` para consulta rápida en terminal/clúster sin depender de Word.
- `deliverables/CRMsDataSpace Deliverable template.docx`: Plantilla oficial RFCS del proyecto.
- `ESTADO_SESION_INTEGRACION_WARM.md`: Estado técnico consolidado de la integración SATEC × UBU.
- `HOJA_DE_RUTA_INTEGRACION_SATEC.md`: Hoja de ruta completa de las fases de integración.
- `archive_reports/`: Informes comparativos históricos de arquitectura NLU y NLG.
- `benchmarks/warm_exhaustive_gpu_2026-12-03/`: Campaña baseline v1 en clúster HPC GPU (380 unidades NLU/DST + 25 NLG, NVIDIA A100-PCIE-40GB) previa a la optimización de decodificación JSON y prompt.
- `benchmarks/warm_exhaustive_gpu_2026-12-04_v2/`: **Campaña definitiva v2 en clúster HPC GPU (440 unidades NLU/DST + 25 NLG, NVIDIA A100-PCIE-40GB, `computo05`/`computo06`/`computo10`, JSON prefill + balanced-brace stopping, 0.0% fallback)**: incluye el nuevo **Bloque F** (60 consultas realistas con typos, paráfrasis geológica, lenguaje coloquial y cruces compuestos), informe (`warm_exhaustive_gpu_report.md`), 5 CSVs, 4 figuras a 300 DPI (`fig_warm_*_300dpi.png`), JSON consolidado (`warm_exhaustive_gpu_results.json`) y batería v2 (`test_battery_warm_exhaustive_en.json`).

## Estado del Bloque de Benchmarking HPC en D6.1 (COMPLETADO — v2)

El bloque previamente `[PENDING]` de `D6.1` (secciones **3.7**, **4.1 / 4.3** y **7.1 / 7.3**) queda **empíricamente cerrado** con la campaña **v2** (`benchmarks/warm_exhaustive_gpu_2026-12-04_v2/`), demostrando de forma concluyente la superioridad de los LLMs soberanos 7B–8B frente al baseline determinista de reglas (`mock`):
- **Global 440 unidades NLU/DST:** `Qwen 2.5 7B` (**95.8% F1 / 93.0% Exact Count / 98.3% DST / 2.32 s P50**), `Llama 3.1 8B` (**95.4% F1 / 91.4% Count / 100.0% JSON / 100.0% Seguridad OOD-Inyección / 2.52 s P50**), `Mistral 7B v0.2` (**93.4% F1 / 87.7% Count / 99.5% JSON**) vs `Mock` (**81.8% F1 / 74.5% Count**).
- **Bloque F (Robustez real: typos, paráfrasis geológica y coloquial, n=60):** `Llama 3.1 8B` (**92.6% F1 / 91.7% Count**), `Qwen 2.5 7B` (**88.3% / 81.7%**), `Mistral 7B v0.2` (**88.2% / 78.3%**, 100% en typos) frente al desplome de `Mock` (**38.1% F1 / 11.7% Count**, 0.0% en typos).
- **Bloque E (NLG Grounded, n=25):** **0.0% alucinaciones en los tres LLMs**, con `Llama 3.1 8B` en **96.0% PASS (24/25) / 98.5% Quality** y `Qwen 2.5 7B` en **76.0% PASS / 91.8% Quality** (100% en avisos de criterios no indexados).
