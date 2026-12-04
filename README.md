# CRMsDataSpace — WP6 Deliverables & Technical Documentation

Repositorio dedicado a la documentación técnica y entregables de **Work Package 6 (WP6: Artificial Intelligence Tools)** del proyecto europeo **CRMsDataSpace** (Grant Agreement 101216677, Universidad de Burgos / GICAP).

## Repositorios Relacionados del Ecosistema

| Repositorio | URL / Rama Activa | Propósito |
| :--- | :--- | :--- |
| **Chatbot WARM (Integración SATEC)** | `https://github.com/equiporocketBU/chatbot.git` (rama **`ubu`**; `satec` intacta en `ae9136d`) | Microservicio FastAPI, NLU WARM, vocabulario compartido `visor-warm/vocabularios/warm-lists.json`, emulador/conector SolrCloud 9.10, runner GPU (`run_visor_warm_gpu.py`) y scripts de evaluación. |
| **Referencia Local / SoftwareX (Part I)** | `https://github.com/felixdmv/CRMsDataSpace-SoftwareX.git` (rama **`main`**) | Arquitectura de referencia local, batería 372 unidades (100 single-turn, 77 compound Boolean, 156 DST, 25 OOD) y scripts de evaluación HPC originales. |
| **Documentación y Entregables (este repo)** | `https://github.com/felixdmv/CRMsDataSpace-Docs.git` (rama **`main`**) | Entregable `D6.1` actualizado (Part I + Part II SATEC), extracto Markdown legible para agentes, hojas de ruta e informes históricos. |

## Contenido de Este Repositorio

- `deliverables/D6.1 Fine-tuned large language models.docx`: Entregable oficial WP6 (54 páginas) con separación **Part I (Local Reference)** y **Part II (SATEC WARM Integration)**, diagramas de despliegue y comunicación (Figs. 2-8 y 2-9) y capturas reales del visor `visor-warm` (Figs. 2-10 a 2-14).
- `deliverables/D6.1_text_extract.md`: Extracto completo en Markdown de `D6.1` para consulta rápida en terminal/clúster sin depender de Word.
- `deliverables/CRMsDataSpace Deliverable template.docx`: Plantilla oficial RFCS del proyecto.
- `ESTADO_SESION_INTEGRACION_WARM.md`: Estado técnico consolidado de la integración SATEC × UBU.
- `HOJA_DE_RUTA_INTEGRACION_SATEC.md`: Hoja de ruta completa de las fases de integración.
- `archive_reports/`: Informes comparativos históricos de arquitectura NLU y NLG.
- `benchmarks/warm_exhaustive_gpu_2026-12-03/`: Primera campaña formal exhaustiva en clúster HPC GPU (NVIDIA A100-PCIE-40GB, `computo04`/`computo05`, `LLM_STRICT_MODE=true`, 0.0% fallback) sobre el esquema WARM de SATEC (714 documentos + `warm-lists.json`): informe (`warm_exhaustive_gpu_report.md`), 5 CSVs de métricas y desglose, 3 figuras a 300 DPI, JSON consolidado (`warm_exhaustive_gpu_results.json`) y batería de evaluación (`test_battery_warm_exhaustive_en.json`, 380 unidades NLU/DST + 25 casos NLG).

## Estado del Bloque de Benchmarking HPC en D6.1

Las secciones **3.7**, **4.1 / 4.3** y **7.1 / 7.3** de `D6.1` reservaban el **benchmark exhaustivo en clúster GPU (NVIDIA A100)** comparando **`qwen` (`Qwen/Qwen2.5-7B-Instruct`)**, **`mistral` (`mistralai/Mistral-7B-Instruct-v0.2`)**, **`llama8b` (`unsloth/Meta-Llama-3.1-8B-Instruct`)** y el baseline determinista **`mock`** directamente sobre el esquema WARM de SATEC. La primera ejecución completa (v1, 2026-12-03) está ya archivada en `benchmarks/warm_exhaustive_gpu_2026-12-03/` como línea base para optimización de prompts/pipeline y posterior actualización definitiva de `D6.1`.
