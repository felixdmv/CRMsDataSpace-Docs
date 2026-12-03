# Hoja de Ruta Extensa: Integración Chatbot LLM con el Ecosistema WARM de SATEC
**Proyecto:** CRMsDataSpace (European Critical Raw Materials Data Space)  
**Institución:** Universidad de Burgos (UBU / Grupo GICAP)  
**Partner Tecnológico:** SATEC  
**Repositorio Principal:** `https://github.com/equiporocketBU/chatbot.git` (Rama: `ubu`)  
**Fecha de Creación:** 20 de Noviembre de 2026  
**Estado:** 100% COMPLETADO Y VERIFICADO (Fases 1, 2, 3, 4, 5 y 6 superadas con éxito)  

---

## 1. Visión General y Objetivos Estratégicos

El objetivo de esta integración es adaptar el motor conversacional con modelos de lenguaje (LLM) desarrollado por la **UBU** para que interactúe de forma nativa con el modelo ontológico **WARM** y la infraestructura de indexación espacial **Apache SolrCloud** desarrollada por **SATEC**.

### Principios Rectores:
1. **Desacoplamiento Limpio:** La UBU proporcionará un microservicio independiente en Python (**FastAPI**), preparado para ejecutarse tanto en local (VSCode sin Docker) como en contenedor Docker para producción.
2. **Adopción del Estándar WARM:** Se descarta el modelo sintético simplificado inicial y se adopta en su totalidad la taxonomía formal de SATEC dividida en 3 entidades (`industrial_waste`, `borehole`, `borehole_interval`).
3. **Internacionalización (First-Class English):** Al ser un proyecto europeo, el sistema tendrá como idioma preferente y prioritario el **Inglés**, manteniendo compatibilidad nativa con **Español** y preparando la arquitectura para soportar otros idiomas europeos (Polaco, Rumano, Francés, Alemán).
4. **Respuesta Estructurada GIS:** Toda respuesta del chatbot entregará una respuesta conversacional enriquecida junto con metadatos estructurados (filtros Solr, identificadores y geometrías WKT/GeoJSON) para que el frontend de SATEC resalte directamente los elementos en su mapa.
5. **Independencia Hardware:** Capacidad de operar en modo ligero/mock en local, modo API en la nube (Gemini, Claude, OpenAI) o modo servidor GPU dedicado (vLLM / Ollama con Llama-3.1-8B / Mistral).

---

## 2. Matriz de Responsabilidades y Alcance

| Componente | Responsable | Estado / Alcance |
| :--- | :---: | :--- |
| **Definición Ontológica WARM** | SATEC | Entregado (`RELACIONES.md`, `README.md`) |
| **Configset y Esquema Solr** | SATEC | Entregado (`configset/conf/`, sufijos dinámicos `*_s`, `*_geom`, etc.) |
| **Datos Sintéticos de Prueba** | SATEC | Entregado (`warm-forms-docs.json`, 714 documentos) |
| **Formularios de Registro Web** | SATEC | Entregado (`formularios/` HTML independientes) |
| **Frontend Portal Web / Mapa Global** | SATEC | En desarrollo por SATEC (consumirá nuestra API REST) |
| **Frontend Workbench Local de Pruebas** | UBU | Adaptado con visor de polígonos WKT (`chatbot/code/static/`) ✅ |
| **Motor NLU & Extracción de Slots WARM** | UBU | Implementado y verificado (`nlu_pipeline.py`, `agent.py`) ✅ |
| **Prompt Engineering Few-Shot Multiidioma** | UBU | Implementado (Inglés 60% + Español 40%) ✅ |
| **Traductor de Consultas a Solr (`QueryBuilder`)** | UBU | Soporte total de las 20 consultas SolrCloud (`mock_api.py`) ✅ |
| **Microservicio REST FastAPI (`/api/chat`)** | UBU | Operativo y documentado en Swagger (`api.py`) ✅ |
| **Empaquetado Docker y Docker-Compose** | UBU + SATEC | `Dockerfile` y `docker-compose.yml` listos ✅ |
| **Infraestructura de Inferencia Producción** | SATEC | Especificación técnica definida en `README_SATEC.md` ✅ |

---

## 3. Plan de Trabajo Detallado (Checklist por Fases)

### Fase 1: Preparación del Entorno Local y Capa de Datos en VSCode (Día 1) — COMPLETADA ✅
*Objetivo: Trabajar 100% en local desde VSCode sin requerir Docker ni clúster Solr para el ciclo de desarrollo ágil.*

- [x] **1.1. Estructuración del Repositorio Git**
  - [x] Verificar estado en `chatbot` y situarse en la rama de trabajo `ubu`.
  - [x] Crear subcarpeta `chatbot/code/data/warm/` para alojar los datos de SATEC sin depender de rutas externas.
  - [x] Copiar `Integracion/warm-forms-script-txt/warm-forms-enviar/data/solr/warm-forms-docs.json` a `chatbot/code/data/warm/`.
- [x] **1.2. Refactorización del Emulador de Datos (`mock_api.py`)**
  - [x] Adaptar la función `load_dataset()` para que cargue los 714 documentos de `warm-forms-docs.json`.
  - [x] Implementar indexación en memoria por tipos de documento:
    - [x] `industrial_waste` (20 registros)
    - [x] `borehole` (75 registros)
    - [x] `borehole_interval` (619 registros)
  - [x] Crear índices de búsqueda rápida por clave foránea (`industrial_waste_id_s` y `borehole_id_s`).
- [x] **1.3. Emulación de Consultas Solr en Memoria**
  - [x] Crear un evaluador de filtros `fq` en Python que soporte:
    - [x] Coincidencia exacta de strings (`*_s`, `country_s:ES`, `waste_type_s:dump`).
    - [x] Pertenencia a listas múltiples (`*_ss`, `waste_treatment_ss:chemicalTreatment`).
    - [x] Rangos numéricos (`borehole_count_int:[4 TO *]`, `recovery_pct_d:[* TO 70]`, `top_depth_m_d:[20 TO *]`).
    - [x] Rangos de fechas (`restoration_date_dt:[2010-01-01T00:00:00Z TO NOW]`).
    - [x] Búsqueda de texto en campos analizados (`_text_` y `lithology_description_txt`).
    - [x] Joins relacionales (`{!join from=industrial_waste_id_s to=industrial_waste_id_s}`).
    - [x] Consultas espaciales con Haversine (`{!geofilt sfield=centroid_p pt=37.70,-6.58 d=30}`).
    - [x] Intersecciones geométricas espaciales (`POINT` en `POLYGON`, cajas `ENVELOPE` en `POLYGON`).
- [x] **1.4. Conector Híbrido Solr Real / Fallback**
  - [x] Mantener `query_solr_cloud()`: si hay un Solr real corriendo en `localhost:8983`, consultar vía HTTP; si no está disponible, conmutar transparentemente al emulador local en memoria.
  - [x] Test unitario automático (`chatbot/code/test_warm_solr_mock.py`) validando las 20 consultas de `CONSULTAS.md` con 100% de éxito.

---

### Fase 2: Rediseño del Pipeline NLU y Taxonomía WARM (Días 2 y 3) — COMPLETADA ✅
*Objetivo: Que el LLM comprenda el modelo conceptual WARM y genere parámetros de búsqueda exactos tanto en inglés como en español.*

- [x] **2.1. Definición del Esquema de Salida Estructurada (JSON Schema)**
  - [x] Crear el esquema JSON Schema / Pydantic que represente las intenciones de búsqueda sobre WARM:
    - [x] Target Entity: `industrial_waste` | `borehole` | `borehole_interval` | `cross_entity`
    - [x] Filtros geográficos: `countries` (`ES`, `PL`, `RO`), `regions`, `municipalities`, radio de proximidad (`geofilt`), polígono WKT.
    - [x] Filtros de residuo: `waste_types` (`dump`, `tailings`), `restoration_status` (`restored`, `underRestoration`, `notRestored`), tratamientos, volumen/área.
    - [x] Filtros de sondeo: rango de profundidad (`total_depth_min_m`), número de estaciones, métodos utilizados.
    - [x] Filtros de intervalo: rango de profundidad (`top_depth_min_m`, `bottom_depth_max_m`), recuperación mínima/máxima (`recovery_pct_max`), litología (`coal`, `shale`, `pyritic`, `sandstone`).
- [x] **2.2. Taxonomía y Diccionarios de Normalización (`Normalizer`)**
  - [x] Mapeo de términos geológicos y mineros (sinónimos ES <-> EN).
  - [x] Mapeo de códigos de país (España -> `ES`, Poland -> `PL`, Romania -> `RO`).
  - [x] Mapeo de códigos INSPIRE/WARM (escombrera -> `dump`, balsa de lodos -> `tailings`).
- [x] **2.3. Prompt Engineering Few-Shot de Alto Rendimiento**
  - [x] Diseñar el prompt del sistema con la descripción del modelo WARM.
  - [x] **Incorporación de Batería de Ejemplos en Inglés (60% del prompt)**:
    - [x] *"Show all unrestored dumps in Spain with more than 3 boreholes"*
    - [x] *"Find borehole intervals deeper than 15 meters with core recovery below 60%"*
    - [x] *"List boreholes containing coal or pyritic shale within 20 km of Mieres"*
    - [x] *"Which industrial waste sites have chemical treatment in Poland?"*
  - [x] **Incorporación de Batería de Ejemplos en Español (40% del prompt)**:
    - [x] *"Muéstrame escombreras sin restaurar en Asturias"*
    - [x] *"Sondeos con profundidad mayor a 25 metros en Riotinto"*
    - [x] *"Intervalos con baja recuperación de testigo y restos de carbón"*
- [x] **2.4. Constructor de Consultas Solr (`QueryBuilder`)**
  - [x] Traducir el objeto estructurado NLU a parámetros de URL Solr (`q`, `fq`, `sort`, `fl`, `facet`).
  - [x] Asegurar los sufijos estrictos exigidos por SATEC (`*_s`, `*_ss`, `*_txt`, `*_int`, `*_d`, `*_p`, `*_geom`).
  - [x] Soporte de operadores de Join para consultas cruzadas (p. ej., intervalos en residuos de Polonia).
- [x] **2.5. Gestión de Diálogo y Estado (Dialogue State Tracking - DST)**
  - [x] Permitir refinamiento contextual en varias vueltas (`new_search`, `refine`, `expand`, `remove`, `reset`).
  - [x] Comandos de reseteo (*"start over"*, *"clear filters"*, *"nueva búsqueda"*).
  - [x] Validación integral con batería de pruebas automatizada (`chatbot/code/test_warm_nlu_battery.py`) superada con 100% de éxito en inglés y español.

---

### Fase 3: Desarrollo del Microservicio FastAPI (`chatbot/code/api.py`) (Día 4) — ¡COMPLETADA! ✅
*Objetivo: Exponer el servicio independiente en Python solicitado formalmente por SATEC.*

- [x] **3.1. Estructura de la Aplicación FastAPI**
  - [x] Configurar FastAPI con middleware CORS abierto para permitir peticiones desde el frontend de SATEC o desde puertos locales.
  - [x] Definir modelos de datos con Pydantic (`ChatMessage`, `ChatRequest`, `ChatResponse`).
- [x] **3.2. Implementación de Endpoints REST**
  - [x] `POST /api/chat`:
    - [x] Entrada: `{ "message": str, "history": list, "model": str, "current_filters": dict }`
    - [x] Procesamiento: Orquestador NLU WARM + Inferencia Solr/Mock + Formateador de resultados GIS + Rastreo de estado conversacional (DST).
    - [x] Salida: JSON enriquecido con `reply`, `intent`, `target_entity`, `dialogue_action`, `filters`, `solr_query`, `num_found`, `total_dataset`, `results` (con centroides y geometrías WKT), `facets`, `active_map_filters` y `history`.
  - [x] `GET /api/sites`:
    - [x] Devuelve el catálogo filtrable de residuos mineros y sondeos para precarga cartográfica en el mapa de SATEC (soporta parámetros `doc_type`, `country`, `limit`).
  - [x] `GET /api/health`:
    - [x] Estado operativo del servicio (`healthy`), recuento de 714 documentos por tipología, modo Solr (`standalone_mock_mode` o `connected`), estado VRAM GPU y catálogo de proveedores LLM.
  - [x] `GET /api/taxonomy`:
    - [x] Catálogo canónico de entidades WARM, códigos de países, tipos de residuos, estados de restauración y tratamientos para desplegar menús y chips en la interfaz de SATEC.
- [x] **3.3. Documentación Swagger Interactiva & Verificación**
  - [x] Esquemas OpenAPI 3.0 validados en `/docs` y `/redoc`.
  - [x] Suite de pruebas automatizada `chatbot/code/test_fastapi_endpoints.py` superada con **100% de éxito**:
    - Salud del microservicio (714 documentos: 20 residuos, 75 sondeos, 619 intervalos).
    - Taxonomía y tipos canónicos WARM.
    - Precarga de sitios (20 residuos globales, 14 en España, 75 sondeos con coordenadas).
    - Chat conversacional en inglés ("Show waste dumps in Spain" -> 3 dumps).
    - Chat conversacional en español con condiciones complejas ("Muestra escombreras en España con al menos 4 sondeos" -> 2 dumps).
    - Conversación multi-turno con refinamiento ("List waste sites in Spain" -> "Only those that are restored" -> 2 residuos restaurados preservando contexto).

---

### Fase 4: Workbench Local y Validación Visual en VSCode (Día 5) — ¡COMPLETADA! ✅
*Objetivo: Disponer de un entorno visual propio en VSCode para probar la experiencia completa sin esperar al portal de SATEC.*

- [x] **4.1. Adaptación de la Interfaz Web Local (`chatbot/code/static/`)**
  - [x] Actualizar el visor Leaflet existente para representar:
    - [x] Polígonos WKT de residuos (`extension_geom` con renderizado dinámico en verde esmeralda y encuadre `fitBounds`).
    - [x] Puntos de sondeos (`location_p` y `location`).
    - [x] Tooltips y popups con información técnica de WARM (tipos de instalación, recuento de sondeos, estado de restauración, volúmenes).
  - [x] Conexión nativa del panel de chat contra los nuevos endpoints de FastAPI (`/api/chat`, `/api/sites`, `/api/health`, `/api/model_status`).
  - [x] Servicio estático de archivos web y montaje en FastAPI (`/` sirve el Workbench directamente).
- [x] **4.2. Batería de Pruebas de Calidad (Test Battery)**
  - [x] Creado y ejecutado el script automatizado `chatbot/code/test_warm_integration.py` con **50 consultas de prueba**:
    - [x] 25 consultas complejas en inglés.
    - [x] 25 consultas complejas en español.
  - [x] **100.0% de éxito (50/50 PASSED)**:
    - Validación de slots (`Precision` y `Recall` al 100% en entidades, países, estados de restauración y rangos de sondeos).
    - Cero errores de sintaxis Solr o campos desconocidos (`unknown field`).
    - Coherencia lingüística estricta entre la consulta y la respuesta generada.
- [x] **4.3. Alineación del Widget de Filtros Manuales con el Modelo WARM (SATEC)**
  - [x] Sustitución de los filtros prototipo heredados por las 4 dimensiones canónicas de SATEC WARM:
    - [x] **Entidad / Instalación WARM (`doc_type`):** 3 tipologías canónicas (`industrial_waste` -> *"Industrial Waste"*, `borehole` -> *"Exploratory Borehole"*, `borehole_interval` -> *"Borehole Interval"*).
    - [x] **Países WARM (`country`):** Multiselección de estados miembros (`ES` -> *"Spain (ES)"*, `PL` -> *"Poland (PL)"*, `RO` -> *"Romania (RO)"*).
    - [x] **Tipos de Residuos (`waste_type`):** Opciones canónicas WARM (`dump`, `tailingsImpoundment`, `tailingsPond`, `spoilBank`, `dryStackTailings`, `fill`, `waste`).
    - [x] **Estados de Restauración (`restoration_status`):** Estados oficiales WARM (`underRestoration`, `partiallyRestored`, `fullyRestored` / `restored`, `notRestored` / `abandoned`, `restorationPlanned`).
  - [x] **Sincronización Bidireccional NLU ↔ Filtros Manuales:**
    - [x] Cuando el usuario pregunta en lenguaje natural (ej. *"industrial wastes under restoration"*), el NLU extrae `target_entity` y `restoration_status`, activando automáticamente los selectores correspondientes en la barra lateral con resaltado en ámbar y contador de filtros activos.
    - [x] Presentación desacoplada: El usuario ve etiquetas humanas legibles (*"Industrial Waste"*, *"Under Restoration"*), mientras el backend opera con los códigos estándar (`industrial_waste`, `underRestoration`).
    - [x] Reordenación de dimensiones por prioridad y actualización dinámica de colores en la leyenda del mapa.

---

### Fase 5: Contenedorización y Preparación del Entorno SATEC (Día 6) — ¡COMPLETADA! ✅
*Objetivo: Entregar el paquete listo para ser añadido al `docker-compose.yml` de SATEC.*

- [x] **5.1. Creación del `Dockerfile` para el Chatbot (`chatbot/Dockerfile`)**
  - [x] Imagen base ligera `python:3.11-slim` optimizada con dependencias mínimas en `chatbot/requirements.txt` (`fastapi`, `uvicorn`, `requests`, `pydantic`, `python-dotenv`).
  - [x] Variables de entorno estándar preconfiguradas:
    - `SOLR_URL`: por defecto `http://solr1:8983/solr/warm_forms` en red interna Docker.
    - `FALLBACK_TO_MOCK`: `true`.
    - `PORT`: `8080`.
  - [x] Healthcheck nativo por `curl` al endpoint `/api/health`.
- [x] **5.2. Actualización del `docker-compose.yml` de SATEC y Raíz**
  - [x] Incorporado el servicio `chatbot` dentro de `Integracion/warm-forms-script-txt/warm-forms-enviar/docker-compose.yml`.
  - [x] Creado el orquestador global `docker-compose.yml` en la raíz del repositorio, permitiendo desplegar la pila completa (ZooKeeper, 2 nodos SolrCloud 9.10 y el Chatbot FastAPI) mediante un único comando `docker compose up -d`.
- [x] **5.3. Guía de Puesta en Marcha Conjunta (`chatbot/README_SATEC.md`)**
  - [x] Documentación técnica completa elaborada para el equipo de desarrollo de SATEC detallando contratos JSON REST, mapeo de campos WARM, despliegue en contenedor, modo local sin Docker y recomendaciones de hardware GPU para inferencia LLM (vLLM / Ollama con Qwen 2.5 7B y Llama 3.1 8B).

---

### Fase 6: Entrega, Git y Comunicación con SATEC (Día 7) — ¡COMPLETADA! ✅
*Objetivo: Publicar los resultados en el repositorio compartido y consensuar los siguientes pasos con SATEC.*

- [x] **6.1. Control de Versiones en Git**
  - [x] Revisado `git status` y `.gitignore` (árbol de trabajo limpio sin temporales).
  - [x] Commits descriptivos en la rama `ubu`:
    - `5b320bf`: `feat(warm-integration): complete WARM ontology integration, SolrCloud engine, FastAPI microservice, and 50-query battery`
    - `69fbcd7`: `merge: resolve conflicts prioritizing WARM ontology pipeline`
  - [x] Rama `ubu` consolidada y sincronizada con el repositorio compartido `https://github.com/equiporocketBU/chatbot.git`.
- [x] **6.2. Documento de Contrato de Interfaz y Respuesta para SATEC**
  - [x] Creado [chatbot/README_SATEC.md](file:///C:/Users/felix/OneDrive%20-%20Universidad%20de%20Burgos/Documentos/CRMsDataSpace/chatbot/README_SATEC.md) con la guía de arquitectura, endpoints REST (`POST /api/chat`, `GET /api/sites`, `GET /api/taxonomy`, `GET /api/health`), OpenAPI Swagger, despliegue con Docker y en local sin Docker.
  - [x] Creado [Integracion/RESPUESTA_Y_CONTRATO_TECNICO_SATEC.md](file:///C:/Users/felix/OneDrive%20-%20Universidad%20de%20Burgos/Documentos/CRMsDataSpace/Integracion/RESPUESTA_Y_CONTRATO_TECNICO_SATEC.md) con la propuesta técnica, especificación de contratos JSON, requisitos de hardware y propuesta de reunión técnica de 30 minutos.

---

## 4. Especificación Técnica de Requisitos Hardware para Inferencia LLM

Para responder a las necesidades futuras de la empresa (SATEC) cuando los modelos deban ejecutarse en sus propios servidores o nube, se definen los siguientes 3 escenarios de despliegue:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        OPCIONES DE DESPLIEGUE                          │
├──────────────────┬──────────────────────┬──────────────────────────────┤
│ Opción A: Cloud  │ Opción B: GPU Dedicada│ Opción C: CPU Quantized      │
│ (Recomendado dev)│ (Producción privada) │ (Contenedor económico)       │
├──────────────────┼──────────────────────┼──────────────────────────────┤
│ • Gemini 1.5 /   │ • Llama-3.1-8B-Inst. │ • Llama-3.1-8B (Q4_K_M GGUF) │
│   GPT-4o API     │ • Mistral-7B-v0.3    │ • Ollama / llama.cpp         │
│ • RAM: 4 GB      │ • GPU: 1x RTX 3090 / │ • RAM: 16-32 GB              │
│ • CPU: 2 vCPU    │   RTX 4090 / A10 / L4│ • CPU: 8-16 vCPU             │
│ • VRAM: 0 GB     │ • VRAM: 16 GB - 24 GB│ • VRAM: 0 GB                 │
│ • Latencia: ~1s  │ • Latencia: <0.5s    │ • Latencia: 2s - 5s          │
└──────────────────┴──────────────────────┴──────────────────────────────┘
```

### Recomendación para la UBU y SATEC:
1. **Durante el desarrollo conjunto actual:**
   - La UBU utiliza su **clúster institucional** (con A100s) para la evaluación de modelos y calibración de prompts, y APIs Cloud (o modo Mock de 0 latencia) para el desarrollo diario en VSCode.
2. **Para la infraestructura final de SATEC:**
   - Si SATEC cuenta con infraestructura Kubernetes con nodos GPU, desplegar **vLLM** con un modelo de 8B parámetros (Llama 3.1 8B Instruct en formato AWQ/GPTQ) requiere una única tarjeta GPU de 16 GB (como NVIDIA L4 o RTX 4000 Ada).
   - Si no disponen de GPU en el clúster, la opción más sólida y coste-efectiva es conectar el contenedor FastAPI mediante API Key a un modelo fundacional en la nube (ej. Azure OpenAI o Google Cloud Vertex AI) respetando la privacidad de datos.

---

## 5. Estimación Realista de Tiempos (¿Es viable en 1 semana?)

### Veredicto: **SÍ, 100% VIABLE EN 1 SEMANA (5 a 7 días hábiles)**

#### Factores que lo hacen posible:
1. **Aceleración con Agentes de IA:** Tareas rutinarias como la escritura de esquemas Pydantic, convertidores de consultas Solr y generación de baterías de tests se reducen de días a horas.
2. **Base Preexistente de la UBU:** No empezamos de cero; el orquestador (`agent.py`), el diálogo (`nlu_pipeline.py`) y el visor Leaflet ya existen y funcionan.
3. **Calidad del Paquete de SATEC:** SATEC ha entregado un archivo JSON de 714 documentos ya aplanados y 20 consultas resueltas en [CONSULTAS.md](file:///C:/Users/felix/OneDrive%20-%20Universidad%20de%20Burgos/Documentos/CRMsDataSpace/Integracion/warm-forms-script-txt/warm-forms-enviar/CONSULTAS.md). Esto elimina toda la incertidumbre sobre cómo estructurar las queries.

#### Calendario Objetivo (Sprint de 7 Días):
- **Día 1:** Datos WARM locales en `mock_api.py` + tests de emulación de las 20 consultas.
- **Día 2:** Esquema NLU WARM + Normalizadores + Batería Few-Shot bilingüe (Inglés prioritario).
- **Día 3:** QueryBuilder Solr con operadores avanzados (`{!join}`, rangos y geoespacial) + DST conversacional.
- **Día 4:** Desarrollo del servicio REST FastAPI (`api.py`) con formato de respuesta estructurado GIS.
- **Día 5:** Conexión del frontend workbench local en VSCode + Test battery automatizada de 50 casos.
- **Día 6:** Creación de `Dockerfile` + actualización de `docker-compose.yml` + documentación técnica.
- **Día 7:** Commit/push en rama `ubu`, control de calidad final y entrega formal a SATEC.

---

## 6. Registro de Decisiones y Dudas Abiertas para SATEC

*Esta sección se irá actualizando a medida que avancemos en la integración:*

- [x] **Decisión 1:** No depender de Docker en local para el desarrollo diario; usar emulador en memoria con conmutación dinámica a Solr.
- [x] **Decisión 2:** Adoptar el inglés como lengua técnica primordial del NLU/Few-Shot sin perder soporte completo en español.
- [ ] **Punto de consulta para SATEC 1:** ¿El visor de mapas de su portal web preferirá recibir las geometrías en formato **WKT nativo de Solr** (ej. `POLYGON((...))`) o prefieren que el microservicio FastAPI las transforme directamente a **GeoJSON estándar**?
- [ ] **Punto de consulta para SATEC 2:** ¿Tienen previsto que el usuario final pueda guardar o editar nuevos datos desde el chat, o en esta fase el chat es estrictamente de **consulta, filtrado, análisis y exploración**?
- [ ] **Punto de consulta para SATEC 3:** ¿Qué proveedor de LLM o qué infraestructura tienen prevista ellos para el despliegue en su entorno de Kubernetes? (¿GPU dedicada con vLLM/Ollama o API Cloud gestionada?).
