# Estado Consolidado de la Sesión: Integración Visor WARM (SATEC) + Chatbot UBU

**Fecha:** 26 de Noviembre de 2026  
**Rama Git activa:** `ubu` en `https://github.com/equiporocketBU/chatbot.git` (en `chatbot/`) — **siempre trabajamos en `ubu`**; rama `satec` restaurada y mantenida intacta en el commit original de SATEC (`ae9136d`)  
**Último commit subido en `ubu`:** `33ff6b9` (*feat(gpu-visor): add GPU visor runner, strict LLM tracing, cleaner greeting, and A100 Qwen/Mistral 70-case benchmark*) sobre `4821e8b` y `ae9136d`  
**Estado General:** **INTEGRADO EN `ubu`, VALIDADO EN GPU A100 (QWEN 2.5 7B: 12/12 SATEC, 100% INTENT/ENTITY EN 70 CASOS) + DEMO EN VÍDEO VERIFICADA, `satec` RESTAURADA A `ae9136d`**

---

## 1. Resumen Ejecutivo de lo Realizado Hoy (26/11/2026)

1. **Integración de la rama `satec` con el visor cartográfico (`chatbot/visor-warm/`):**
   * Traída y desplegada en local la rama `satec` enviada por SATEC (visor Spring Boot + Leaflet `warm-map` en `:8090`, SolrCloud 9.10 con 2 réplicas en `:8983/:8984` y nuestro chatbot FastAPI en `:8080`).
   * Carpeta `visor-warm/` mantenida intacta; todos los cambios realizados exclusivamente en `chatbot/code/`.

2. **Resolución de las 13 observaciones de `visor-warm/INTEGRACION_CHATBOT_UBU.md`:**
   * **(#1) Vocabulario compartido `warm-lists.json` (`filter_registry.py`):** Carga automática desde `WARM_LISTS`, `/vocabularios/warm-lists.json` o `visor-warm/vocabularios/warm-lists.json`. Los 18 códigos de `wasteType` con expansión de la familia `tailings` (6 códigos), los 11 de `restorationStatus`, y reubicación de `pendingAssessment` a su campo real `inventory_inclusion_status_s`.
   * **(#2) Joins automáticos cross-entity (`nlu_pipeline.py`):** Filtros de residuo (`waste_type_s`, `restoration_status_s`, `inventory_inclusion_status_s`, etc.) aplicados sobre `borehole` o `borehole_interval` generan `{!join from=industrial_waste_id_s to=industrial_waste_id_s}doc_type_s:industrial_waste AND ...`.
   * **(#3) Guardia de litología (`llm_client.py`, `nlu_pipeline.py`):** Nunca se inyecta `lithology_keywords` (como `"tailings"`) cuando `target_entity == "industrial_waste"`.
   * **(#4 y #5) Interpolación real del System Prompt (`nlu_pipeline.py`, `agent.py`):** Corregido el literal `{GLOBAL_FILTER_REGISTRY.build_prompt_filter_spec()}` mediante `get_system_prompt()` con ejemplos *few-shot* reforzados (balsas de relaves, `pendingAssessment`, joins, herencia de filtros del mapa).
   * **(#6) Gestión estricta de HTTP 400 de Solr (`mock_api.py`):** Los errores `400` de sintaxis/esquema ya no caen silenciosamente al emulador; el fallback solo aplica si Solr no responde. El emulador iguala la semántica exacta de Solr.
   * **(#7) Proximidad espacial para intervalos (`nlu_pipeline.py`):** `{!geofilt}` usa `location_p` para `borehole` y `borehole_interval` (`centroid_p` para `industrial_waste`).
   * **(#8 y #11) Rangos numéricos estrictos (`llm_client.py`, `nlu_pipeline.py`):** Implementados `bottom_depth_max_m` (`bottom_depth_m_d:[* TO 5}`) y cota estricta `<` en `recovery_pct_max` (`recovery_pct_d:[* TO 70}`).
   * **(#9) Cifras reales del catálogo WARM (`agent.py`):** Eliminadas todas las referencias heredadas (*"100 instalaciones / 12 países"*); ahora se leen dinámicamente de Solr/dataset (**714 documentos**: 20 residuos, 75 sondeos, 619 intervalos en 3 países: ES, PL, RO).
   * **(#10) Contexto de filtros activos completo (`nlu_pipeline.py`, `agent.py`, `llm_client.py`):** Comprobación dinámica usando todas las claves activas de `GLOBAL_FILTER_REGISTRY`.
   * **(#12) Nuevos filtros WARM:** `inventory_inclusion_status`, `municipalities`, `total_depth_min_m`/`max_m`, `volume_m3_min`, `area_m2_min`, `restoration_date_from`, `methods_used`, `recovered_materials`, `restoration_types`, `geomorphological_settings` y `bbox`.
   * **(#13) Escapado Solr, salud degradada y extras API (`nlu_pipeline.py`, `api.py`):** Entrecomillado seguro en `fq` (ej. `municipality_s:"Minas de Riotinto"`), `/api/health` devuelve `"status": "degraded"` si `SOLR_URL` está configurado pero inaccesible, y campos opcionales `summary` / `suggestions` en `ChatResponse`.

3. **Herencia de filtros previos del mapa (Correo 2 de SATEC):**
   * Cuando el usuario selecciona filtros en el visor (`country`, `type`, `wasteType`, `restoration` — ya enviados por `UbuChatService.java` en `current_filters` — así como `municipality`/`municipalities` y `bbox` en `current_filters` / `map_filters` / `bbox`):
     * Se pasan explícitamente al LLM como `Active Map Filters: {...}`.
     * El `DialogueStateTracker` hereda automáticamente las dimensiones activas no sobrescritas por la consulta del usuario y añade aviso en la respuesta (`🗺️ Applying active map filter (...)`).
     * Si el usuario pide explícitamente otro país, sobrescribe el filtro; si dice *"show all..."*, *"reset"* o *"start over"*, limpia los filtros.

---

## 2. Verificación Completa (100% PASS)

### A. Baterías automatizadas (6/6 suites PASS)
| Test Suite | Cobertura | Resultado |
| :--- | :--- | :---: |
| `chatbot/code/test_satec_feedback_and_map_filters.py` | 11/11 preguntas de SATEC + 13 observaciones + 8 escenarios de herencia de filtros del mapa + HTTP 400 + `/api/health` degraded | **100% PASS** |
| `chatbot/code/test_warm_solr_mock.py` | 20 consultas de `CONSULTAS.md` | **20/20 PASS** |
| `chatbot/code/test_warm_nlu_battery.py` | NLU EN/ES, entidades WARM y DST multi-turno | **100% PASS** |
| `chatbot/code/test_fastapi_endpoints.py` | Endpoints REST FastAPI y OpenAPI | **100% PASS** |
| `chatbot/code/test_dynamic_filter_extension.py` | Extensibilidad dinámica y tolerancia a criterios no indexados | **100% PASS** |
| `chatbot/code/test_warm_integration.py` | Batería de 50 consultas (25 EN + 25 ES) | **50/50 PASS** |

### B. Validación en vivo (`warm-map :8090` → `chatbot :8080` → `SolrCloud 9.10 :8983`)
* `/api/health`: `healthy` · `solr.mode: connected` · `vocabulary.loaded: true` (15 listas en `/vocabularios/warm-lists.json`).
* Preguntas de SATEC en vivo contra SolrCloud real:
  * `Show tailings ponds in Spain` / `Muéstrame balsas de relaves en España` → **5**
  * `Show boreholes in tailings ponds` → **24**
  * `Show boreholes in waste dumps in Spain` → **13**
  * `Show sites pending assessment` → **4**
  * `Show borehole intervals near Mieres` → **124**
  * `Find borehole intervals with bottom depth less than 5 meters` → **85**
  * `Find borehole intervals deeper than 20 meters with recovery below 70%` → **26**
  * Filtro previo del mapa (`country=ES`) + `Show waste dumps` → **3** (hereda `ES` y aplica `wasteType=dump`).

---

## 3. Estado Actual al Cerrar Esta Sesión

* **Docker local:** Contenedores detenidos limpiamente (`docker compose --profile map down`). Los volúmenes de Solr (`warm-solr_solr1-data`, `warm-solr_solr2-data`, `warm-solr_zoo-data`) se conservan con los 714 documentos ya cargados (no hace falta repetir `setup.cmd` al volver a levantarlo).
* **Git / GitHub (`chatbot/`):** Rama `satec` limpia y sincronizada con `origin/satec` en commit `4821e8b`.

---

## 4. Guía Rápida para Continuar en el Clúster GPU por SSH

1. **Sincronizar código en el clúster:**
   ```bash
   git fetch origin
   git checkout satec
   git pull origin satec
   ```
   *(El vocabulario compartido `visor-warm/vocabularios/warm-lists.json` se detectará automáticamente sin configuración extra.)*

2. **Probar modelos grandes en GPU (Qwen 2.5 7B / Llama 3.1 8B / vLLM / Ollama GPU):**
   * Arrancar el entorno GPU (ej. `./code/run_gpu.sh 8081` o servidor OpenAI-compatible con `LLM_BASE_URL` y `LLM_MODEL=Qwen/Qwen2.5-7B-Instruct`).
   * Abrir túnel SSH en local hacia el puerto del servicio para probar en `localhost`.
   * Ejecutar la batería de 11 consultas de SATEC + escenarios de herencia de filtros del mapa contra el modelo grande (`openai-compatible` / `qwen` / `llama8b`) y comparar precisión y latencia frente a `qwen2.5:0.5b`.

3. **Para volver a levantar el visor completo en local (Windows):**
   ```powershell
   cd "C:\Users\felix\OneDrive - Universidad de Burgos\Documentos\CRMsDataSpace\chatbot\visor-warm\frontend"
   docker compose --profile map up -d
   ```
   *(Visor en http://localhost:8090, Chatbot en http://localhost:8080/docs, Solr en http://localhost:8983/solr.)*

4. **Puntos clave para la reunión de mañana con SATEC:**
   * Las 13 observaciones de `INTEGRACION_CHATBOT_UBU.md` y las 11 preguntas de prueba están al 100% (listo para que vuelvan a pasar su batería en `satec` commit `4821e8b`).
   * Los filtros previos del mapa (`type`, `country`, `wasteType`, `restoration`) ya funcionan sin cambiar el visor; si añaden `municipality` y `bbox` en `UbuChatService.currentFilters()`, el backend ya los soporta nativamente.
   * Comprobar con ellos en `WarmQueries.java` si una búsqueda `type=borehole&wasteType=dump` desde el mapa (Q4) aplica también el join en el visor cuando `ids` viene vacío.
