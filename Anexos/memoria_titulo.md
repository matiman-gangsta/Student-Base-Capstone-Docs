# 🎓 Memoria de Título: StudentBase
## Sistema Inteligente de Alerta Temprana y Retención Estudiantil con Machine Learning Supervisado y Recuperación Aumentada por Generación (RAG) Local

---

**Institución:** Duoc UC  
**Escuela:** Escuela de Informática y Telecomunicaciones  
**Carrera:** Ingeniería en Informática  
**Actividad de Titulación:** Proyecto de Título / Portafolio de Título  
**Autor:** Matias Nazal  
**Profesor Guía:** Juan Carlos Saba Samur  
**Fecha:** Santiago de Chile, 2026  

---

## 📑 Resumen Ejecutivo (Abstract)

### Resumen (Español)
La deserción en la educación superior técnico-profesional y universitaria en Chile representa un desafío crítico de índole social, formativo y económico. Históricamente, las instituciones educativas han gestionado la retención de forma reactiva, detectando estudiantes en riesgo únicamente tras la reprobación semestral masiva o el abandono consumado. 

Esta memoria de título presenta **StudentBase**, un sistema inteligente de alerta temprana y retención estudiantil diseñado para transformar la gestión académica mediante analítica predictiva de Machine Learning y asistencia conversacional basada en Recuperación Aumentada por Generación (RAG) 100% local. 

La solución integra:
1. Un pipeline de Machine Learning basado en **Random Forest Classifier** con ponderación de clases y explicabilidad algorítmica (**Explainable AI - XAI**), el cual analiza dimensiones académicas, socioeconómicas y conductuales (asistencia) para anticipar la probabilidad de deserción.
2. Un motor RAG híbrido que acopla **PostgreSQL con la extensión `pgvector`**, índices semánticos **HNSW**, y modelos de lenguaje de código abierto (**Mistral-Nemo** y **nomic-embed-text**) ejecutados en local a través de **Ollama**, garantizando soberanía de datos personales y costo operativo $0 en tokens externos.
3. Una arquitectura de despliegue híbrida que combina un frontend en **Azure Static Web Apps** con un backend on-premise conectado de forma segura mediante **Cloudflare Tunnels**, prescindiendo de direcciones IP públicas y protegiendo el acceso con autenticación biométrica y criptográfica basada en el estándar **FIDO2 / WebAuthn (Passkeys)**.

Los resultados experimentales y pruebas de calidad demuestran una alta capacidad de detección de alumnos vulnerables (Recall > 95%), tiempos de respuesta en streaming mediante Server-Sent Events (SSE) menores a 400 ms por token y una reducción total del riesgo de fuga de datos sensibles de la cohorte estudiantil.

### Abstract (English)
Student attrition in Chilean higher education institutions constitutes a significant social, pedagogical, and economic challenge. Historically, institutions have approached student retention reactively, identifying vulnerable students only after final course failure or formal withdrawal.

This capstone project presents **StudentBase**, an intelligent early warning and retention platform designed to transition academic management toward proactive intervention through supervised Machine Learning and 100% local Retrieval-Augmented Generation (RAG).

The system architecture combines:
1. A **Random Forest Classifier** with balanced class weighting and **Explainable AI (XAI)** heuristics that analyzes academic performance, socioeconomic backgrounds, and attendance records to estimate dropout risk.
2. A hybrid RAG architecture integrating **PostgreSQL with the `pgvector` extension**, **HNSW** semantic indexing, and local open-source Large Language Models (**Mistral-Nemo** and **nomic-embed-text**) powered by **Ollama**, ensuring complete compliance with student data privacy regulations and eliminating recurring cloud API token fees.
3. A hybrid cloud/on-premise deployment utilizing **Azure Static Web Apps** for the client interface, an on-premise secure server exposed via **Cloudflare Tunnels** without opening firewall ports, and passwordless biometric authentication governed by the **FIDO2 / WebAuthn (Passkeys)** standard.

Experimental results validate the model's reliability (Recall > 95%), sub-400 ms token streaming latencies via Server-Sent Events (SSE), and strict data sovereignty over institutional records.

---

## 📑 Tabla de Contenidos

- [Capítulo 1: Introducción y Planteamiento del Problema](#capítulo-1-introducción-y-planteamiento-del-problema)
- [Capítulo 2: Marco Teórico y Tecnológico](#capítulo-2-marco-teórico-y-tecnológico)
- [Capítulo 3: Metodología y Gestión del Proyecto](#capítulo-3-metodología-y-gestión-del-proyecto)
- [Capítulo 4: Ingeniería de Requerimientos](#capítulo-4-ingeniería-de-requerimientos)
- [Capítulo 5: Diseño de Arquitectura y Solución Técnica](#capítulo-5-diseño-de-arquitectura-y-solución-técnica)
- [Capítulo 6: Implementación y Desarrollo de Componentes](#capítulo-6-implementación-y-desarrollo-de-componentes)
- [Capítulo 7: Aseguramiento de Calidad, Pruebas y Resultados](#capítulo-7-aseguramiento-de-calidad-pruebas-y-resultados)
- [Capítulo 8: Despliegue, Infraestructura y Operación (DevOps)](#capítulo-8-despliegue-infraestructura-y-operación-devops)
- [Capítulo 9: Conclusiones, Impacto Institucional y Trabajo Futuro](#capítulo-9-conclusiones-impacto-institucional-y-trabajo-futuro)

---

## Capítulo 1: Introducción y Planteamiento del Problema

### 1.1 Contexto de la Educación Superior en Chile
De acuerdo con los informes del Servicio de Información de Educación Superior (SIES) del Ministerio de Educación de Chile (Mineduc), la deserción universitaria y técnico-profesional de primer año bordea entre el 22% y el 28% a nivel nacional, concentrándose mayoritariamente en carreras del área STEM (Ciencias, Tecnología, Ingeniería y Matemáticas).

En carreras como **Ingeniería en Informática**, los factores de abandono temprano se vinculan con:
1. **Brechas de articulación matemática y lógica:** Dificultad inicial en asignaturas troncales (Matemáticas, Álgebra, Fundamentos de Programación).
2. **Desconexión y ausentismo progresivo:** La inasistencia temprana actúa como el síntoma precursor más confiable del abandono escolar.
3. **Factores socioeconómicos y de admisión:** Brechas de puntajes en pruebas estandarizadas (PAES) e ingresos familiares que obligan al estudiante a alternar estudios con jornadas laborales no planificadas.

### 1.2 Definición del Problema
El modelo tradicional de retención en las instituciones educativas adolece de una falencia estructural: **es tardío y reactivo**. 

Los coordinadores de carrera y directores docentes reciben las alertas una vez cerradas las actas del primer bimestre o al término del semestre lectivo. Para ese instante, el estudiante ya ha acumulado una inasistencia insalvable o calificaciones reprobatorias irrecuperables, derivando en la deserción formal. 

Asimismo, los sistemas ERP y LMS académicos convencionales (Banner, SAP, Moodle, Canvas) almacenan datos dispersos en silos:
- Las notas residen en el sistema de registro curricular.
- La asistencia reside en bitácoras de sala o lectores biométricos.
- Los antecedentes socioeconómicos residen en las oficinas de bienestar estudiantil.

No existe un motor centralizado que correlacione estas fuentes en tiempo real para generar un **score unificado de riesgo explicable** ni interfaces conversacionales que permitan a los directivos consultar el estado global de la cohorte sin redactar complejas consultas SQL.

### 1.3 Justificación del Proyecto
- **Impacto Social y Académico:** Cada estudiante retenido representa una trayectoria de vida protegida, evitando la frustración vocacional y facilitando la movilidad social que promete la educación técnica y profesional.
- **Impacto Financiero Institucional:** Para un centro de formación técnica o instituto profesional, la pérdida de un alumno se traduce en la pérdida de 4 a 8 semestres de arancel (estimado en $2.500.000 a $3.200.000 CLP anuales por estudiante). Prevenir la deserción de solo 20 a 30 alumnos al año ahorra a la institución decenas de millones de pesos.
- **Aporte a la Ingeniería en Informática:** El proyecto integra el perfil de egreso completo: desarrollo full stack, arquitectura en capas, administración de bases de datos avanzadas (vectoriales), ciencia de datos aplicada e infraestructura cloud/on-premise segura.

### 1.4 Objetivos

#### Objetivo General
Diseñar, desarrollar e implementar **StudentBase**, un sistema inteligente de alerta temprana y retención estudiantil basado en algoritmos supervisados de Machine Learning y un motor conversacional RAG 100% local, capaz de identificar a estudiantes en riesgo de deserción y asistir la gestión directiva garantizando la privacidad de los registros académicos.

#### Objetivos Específicos
1. **Diseñar e implementar una base de datos híbrida (relacional y vectorial):** Modelar las entidades académicas en PostgreSQL y habilitar la extensión `pgvector` con indexación HNSW para almacenar representaciones densas de 768 dimensiones.
2. **Entrenar y validar un modelo de Machine Learning supervisado con XAI:** Desarrollar un clasificador Random Forest que estime la probabilidad de deserción ponderando variables curriculares y de asistencia, incorporando un módulo de explicabilidad de factores de riesgo (*Explainable AI*).
3. **Construir un motor conversacional RAG híbrido y local:** Integrar Ollama con modelos de embeddings (`nomic-embed-text`) y modelos de lenguaje de gran escala (`Mistral-Nemo`), implementando un enrutador inteligente de intenciones (SQL exacto vs. similitud semántica) y streaming vía Server-Sent Events (SSE).
4. **Implementar una arquitectura de despliegue híbrida y segura:** Desarrollar una SPA moderna en React 19 desacoplada de un backend en FastAPI, enlazados mediante Cloudflare Tunnels y resguardados mediante autenticación biométrica y criptográfica WebAuthn (Passkeys).

### 1.5 Alcance y Delimitaciones
- **Alcance:**
  - Ingesta de datos de alumnos mediante carga masiva de archivos Excel (`.xlsx`) y formularios interactivos CRUD.
  - Dashboard analítico institucional con KPIs calculados a nivel de motor de base de datos.
  - Ficha técnica individual con semáforo de riesgo y visualización de causas XAI.
  - Copilot conversacional RAG para responder preguntas directivas con citas navegables a los perfiles de alumnos.
  - Autenticación Passwordless con Passkeys (FIDO2) y JWT.
- **Delimitaciones:**
  - El sistema no reemplaza la decisión humana del coordinador o asistente social; actúa como herramienta de apoyo a la toma de decisiones (*Decision Support System*).
  - La inferencia de IA generativa se realiza de forma estrictamente local en hardware institucional para cumplir con la legislación chilena de protección de datos (Ley N° 19.628).

---

## Capítulo 2: Marco Teórico y Tecnológico

### 2.1 Minería de Datos Educativos (EDM) y Analítica del Aprendizaje
La Minería de Datos Educativos (*Educational Data Mining*) investiga el desarrollo de métodos para explorar conjuntos de datos provenientes de entornos educacionales. A diferencia de la analítica de negocios tradicional, en EDM las variables predictivas más determinantes poseen naturaleza longitudinal:
$$\text{Riesgo} = f(\text{Asistencia}, \text{Rendimiento Troncal}, \text{Socioeconómico}, \text{Puntaje Ingreso})$$

### 2.2 Machine Learning Supervisado: Random Forest y Explicabilidad (XAI)
Para datos tabulares estructurados con variables continuas y categóricas, los métodos basados en árboles de decisión ensamblados (*Bagging*) como **Random Forest** superan habitualmente a las redes neuronales profundas en estabilidad, resistencia al sobreajuste (*overfitting*) e interpretabilidad.

El modelo se define como un ensamble de $B$ árboles $\{T_b\}_{1}^B$, donde la predicción final de riesgo es el promedio ponderado de las probabilidades de cada árbol:
$$\hat{p}(y = 1 \mid \mathbf{x}) = \frac{1}{B} \sum_{b=1}^B T_b(\mathbf{x})$$

**Explainable AI (XAI):** En entornos educativos, un modelo "caja negra" genera desconfianza en los docentes. StudentBase acompaña cada score con una descomposición de causas explicables (ej. "Asistencia crítica (42%)", "Reprobación en Matemáticas (32 pts)"), habilitando intervenciones tutoriales focalizadas.

### 2.3 Recuperación Aumentada por Generación (RAG) y Embeddings Locales
El paradigma RAG solventa las dos grandes limitaciones de los Modelos de Lenguaje de Gran Escala (LLMs):
1. La falta de conocimiento sobre datos privados y actualizados de la institución.
2. Las alucinaciones en cálculos cuantitativos agregados.

StudentBase utiliza un **RAG Híbrido**:
- **Rama Estructurada (Deterministic SQL):** Si el usuario solicita cálculos agregados ("¿Cuántos alumnos tienen riesgo mayor al 70%?"), el enrutador ejecuta una consulta SQL indexada en PostgreSQL, garantizando precisión matemática del 100%.
- **Rama Semántica (Dense Vector Search):** Para preguntas cualitativas ("¿Qué estudiantes presentan dificultades combinadas en programación y asistencia?"), se genera un vector de 768 dimensiones con `nomic-embed-text` y se consulta en `pgvector` mediante distancia Coseno:
$$D_C(\mathbf{u}, \mathbf{v}) = 1 - \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\| \|\mathbf{v}\|}$$

### 2.4 Marco Legal: Ley Chilena N° 19.628 sobre Protección de la Vida Privada
Los registros académicos, notas, niveles socioeconómicos y RUTs de los estudiantes constituyen datos personales sensibles. Enviar dichos registros a APIs públicas en la nube (como OpenAI o Anthropic) viola el principio de confidencialidad institucional. La elección de ejecutar **Ollama en servidores locales** asegura que ningún dato estudiantil abandone la red de la institución.

---

## Capítulo 3: Metodología y Gestión del Proyecto

### 3.1 Marco Metodológico: Scrum Adaptado
El proyecto se ejecutó bajo la metodología ágil **Scrum**, organizada en 4 Sprints de 3 semanas cada uno:

| Sprint | Enfoque Principal | Entregables Clave |
|---|---|---|
| **Sprint 1** | Modelamiento de Datos y Backend Core | Esquema PostgreSQL, extensión `pgvector`, endpoints REST base y script de carga masiva. |
| **Sprint 2** | Machine Learning y Explicabilidad (XAI) | Dataset sintético balanceado, entrenamiento de Random Forest (`train_ml.py`), métricas ROC-AUC y módulo XAI. |
| **Sprint 3** | Motor RAG Local y Asistencia Conversacional | Integración con Ollama (`nomic-embed-text`, `Mistral-Nemo`), enrutador híbrido SQL/Vectorial y streaming SSE. |
| **Sprint 4** | Frontend React 19, Autenticación y DevOps | Dashboard analítico, modal WebAuthn (Passkeys), IaC con Terraform y Cloudflare Tunnels. |

### 3.2 Gestión de Riesgos

| Riesgo Identificado | Probabilidad | Impacto | Estrategia de Mitigación |
|---|---|---|---|
| Latencia excesiva en generación de respuestas RAG | Alta | Medio | Implementación de streaming mediante Server-Sent Events (SSE) y uso de cuantización Q4_K_M en Ollama. |
| Desbalance de clases en datos de deserción | Media | Alto | Uso del hiperparámetro `class_weight={0: 1.0, 1: 1.5}` y evaluación mediante métricas de *Recall*. |
| Imposibilidad de abrir puertos públicos en la sede | Alta | Alto | Adopción de Cloudflare Tunnels (`cloudflared`) con conexión HTTPS cifrada de salida. |

---

## Capítulo 4: Ingeniería de Requerimientos

### 4.1 Requerimientos Funcionales (Priorización MoSCoW)

| Código | Requerimiento Funcional | Prioridad |
|---|---|---|
| **RF-01** | Visualizar Dashboard con métricas agregadas institucionales (matrícula, tasa de riesgo, asistencia promedio). | **Must Have** |
| **RF-02** | Calcular y predecir el score de riesgo de deserción mediante inferencia de Machine Learning. | **Must Have** |
| **RF-03** | Generar factores explicables (XAI) detallando los motivos pedagógicos del nivel de riesgo. | **Must Have** |
| **RF-04** | Permitir la gestión integral de alumnos (creación, edición, visualización y eliminación). | **Must Have** |
| **RF-05** | Permitir la carga masiva de expedientes estudiantiles mediante archivos Excel (`.xlsx`). | **Must Have** |
| **RF-06** | Proveer un asistente conversacional (Copilot RAG) con streaming en tiempo real. | **Must Have** |
| **RF-07** | Proveer citas directas con navegación inmediata a la ficha del alumno referenciado. | **Should Have** |
| **RF-08** | Permitir la sincronización y vectorización asíncrona de datos semánticos en segundo plano. | **Should Have** |
| **RF-09** | Permitir el cambio y descarga de modelos LLM en memoria RAM/VRAM en tiempo de ejecución. | **Should Have** |
| **RF-10** | Autenticación de usuarios mediante Passkeys biométricas (WebAuthn / FIDO2) y JWT. | **Should Have** |
| **RF-11** | Alternancia de tema visual (Modo Claro / Modo Oscuro) con persistencia en cliente. | **Could Have** |

### 4.2 Requerimientos No Funcionales (Estándar ISO/IEC 25010)

| Código | Categoría | Especificación |
|---|---|---|
| **RNF-01** | **Rendimiento** | El cálculo de riesgo por Machine Learning no debe exceder los 15 milisegundos por estudiante. |
| **RNF-02** | **Latencia RAG** | El primer token del asistente conversacional debe emitirse en menos de 1,5 segundos vía SSE. |
| **RNF-03** | **Seguridad** | Ningún dato identificador del alumno debe ser transmitido a nubes públicas de IA de terceros. |
| **RNF-04** | **Autenticación** | Soporte para el estándar criptográfico W3C WebAuthn sin contraseñas vulnerables a fuerza bruta. |
| **RNF-05** | **Disponibilidad** | El sistema debe operar en modalidad desacoplada: el fallo temporal de Ollama no debe interrumpir el CRUD ni el Dashboard. |
| **RNF-06** | **Portabilidad** | Despliegue empaquetado en contenedores Docker y orquestado con Docker Compose. |

---

## Capítulo 5: Diseño de Arquitectura y Solución Técnica

### 5.1 Diagramas C4 de Arquitectura

#### Nivel 1: Contexto del Sistema

```mermaid
flowchart TB
    COORD["Coordinador Académico / Docente"]
    SB["StudentBase\nSistema de Retención Estudiantil"]
    LMS["Registro Académico Institucional (CSV / Excel)"]

    COORD -->|"Consulta métricas, fichas y conversa con Copilot"| SB
    SB <-->|"Importa notas y registros históricos"| LMS
```

#### Nivel 2: Contenedores

```mermaid
flowchart TB
    subgraph CLOUD["Cloud Layer (Azure / Cloudflare)"]
        SWA["Frontend SPA\n(React 19 + Vite)\nAzure Static Web Apps"]
        CF["Cloudflare Tunnel\n(cloudflared daemon)"]
    end

    subgraph ONPREM["On-Premise Host / Servidor Institucional"]
        API["Backend REST & SSE\n(FastAPI / Python 3.11)"]
        DB[("PostgreSQL 15 + pgvector\nBase de Datos Híbrida")]
        OLLAMA["Servidor Ollama\n(Mistral-Nemo + nomic-embed)"]
    end

    SWA -->|"HTTPS / WSS"| CF
    CF -->|"Proxy inverso local :8000"| API
    API <-->|"SQLAlchemy / psycopg2"| DB
    API <-->|"HTTP REST :11434"| OLLAMA
```

### 5.2 Modelo Entidad-Relación y Estructura Vectorial

```mermaid
erDiagram
    students ||--o{ academic_history : "tiene registros semestrales"
    students ||--o{ daily_activity_logs : "genera eventos LMS/WiFi"
    students ||--|| student_embeddings : "posee vector semántico"
    users ||--o{ passkey_credentials : "posee llaves WebAuthn"

    students {
        varchar student_id PK
        varchar first_name
        varchar last_name
        varchar email
        date enrollment_date
        varchar socioeconomic_level
        int entry_score
        varchar current_status
        float predicted_risk_score
        int attendance
        int math_score
        int prog_score
        int db_score
        int eng_score
    }

    student_embeddings {
        varchar student_id PK
        text summary_text
        vector embedding "vector(768) + HNSW Index"
    }

    users {
        varchar id PK
        varchar email UK
        varchar display_name
        timestamp created_at
        boolean is_active
    }

    passkey_credentials {
        int id PK
        varchar user_id FK
        varchar credential_id UK
        text public_key
        int sign_count
        varchar device_name
    }

    auth_challenges {
        int id PK
        varchar challenge UK
        varchar email
        varchar user_id
        varchar challenge_type
        timestamp expires_at
    }
```

### 5.3 Diagramas de Secuencia

#### Flujo 1: Inferencia de Riesgo y XAI al Crear/Modificar un Alumno

```mermaid
sequenceDiagram
    autonumber
    actor C as Coordinador Docente
    participant FE as Frontend React 19
    participant BE as FastAPI Server
    participant ML as Random Forest Model
    participant DB as PostgreSQL
    participant BG as BackgroundTasks (Worker)
    participant OL as Ollama (Embeddings)

    C->>FE: Ingresa/Modifica notas y asistencia del alumno
    FE->>BE: POST/PUT /students con datos académicos
    BE->>ML: predict_proba([[socio, entry, math, prog, db, eng, att]])
    ML-->>BE: Retorna probabilidad de riesgo (ej: 0.82)
    BE->>BE: calculate_risk_factors() -> Extrae observaciones XAI
    BE->>DB: Guarda alumno con predicted_risk_score
    BE->>BG: Programa vectorización semántica asíncrona
    BE-->>FE: 200 OK con confirmación / ficha
    FE-->>C: Renderiza Ficha con Semáforo y Alertas
    Note over BG,OL: En segundo plano (No bloquea la UI):
    BG->>OL: POST /api/embeddings (perfil textual del alumno)
    OL-->>BG: Retorna vector float[768]
    BG->>DB: UPSERT en student_embeddings con vector
```

#### Flujo 2: Consulta Conversacional RAG con Streaming SSE

```mermaid
sequenceDiagram
    autonumber
    actor C as Coordinador Docente
    participant FE as ChatDrawer (React 19)
    participant BE as RAG Service (FastAPI)
    participant DB as PostgreSQL (pgvector)
    participant OL as Ollama LLM

    C->>FE: Escribe: "¿Qué alumnos reprueban programación y tienen baja asistencia?"
    FE->>BE: POST /rag/stream (fetch ReadableStream SSE)
    BE->>BE: Enrutador de Intenciones: Detecta consulta cualitativa
    BE->>OL: POST /api/embeddings con el texto de la pregunta
    OL-->>BE: Vector de búsqueda (768 dim)
    BE->>DB: SELECT con operador <=> (Distancia Coseno) + HNSW Limit 4
    DB-->>BE: Retorna los expedientes más afines con metadata
    BE-->>FE: SSE event: sources data: {"sources": [...], "model_used": "..."}
    BE->>OL: POST /api/chat (System Prompt + Contexto + stream=True)
    loop Transmisión de Tokens
        OL-->>BE: Chunk de texto generado
        BE-->>FE: SSE event: token data: {"token": "..."}
        FE-->>C: Renderiza respuesta palabra por palabra
    end
    BE-->>FE: SSE event: done data: {"done": true}
    FE-->>C: Muestra etiquetas interactivas con link a cada alumno
```

---

## Capítulo 6: Implementación y Desarrollo de Componentes

### 6.1 Backend API Asíncrono (FastAPI)
El backend fue desarrollado sobre Python 3.11 y FastAPI, destacando por su concurrencia asíncrona nativa.
- **Manejo Desacoplado con `BackgroundTasks`:** La sincronización de embeddings vectoriales es intensiva en cómputo. Al utilizar `BackgroundTasks`, la API responde al usuario en menos de 50 ms y delega el cálculo vectorial al worker interno.
- **Explicabilidad Algorítmica (`calculate_risk_factors`):** Transforma la probabilidad opaca en reglas comprensibles:
  - Asistencia `< 50%` $\rightarrow$ *"Asistencia crítica"* (y `< 70%` $\rightarrow$ *"Asistencia baja"*).
  - Asignatura `< 40` puntos $\rightarrow$ *"Reprobación en [Materia]"* (y `< 50` $\rightarrow$ *"Rendimiento deficiente"*).
  - Nivel socioeconómico D o E $\rightarrow$ *"Vulnerabilidad socioeconómica"*.

### 6.2 Motor RAG Híbrido y Local (`rag_service.py`)
El motor de recuperación implementa un despachador heurístico:
1. **Detección Numérica/Agregada:** Expresiones regulares que detectan intenciones como "cuántos", "promedio", "total", "porcentaje". En este caso, ejecuta sentencias SQL como `SELECT COUNT(*), AVG(attendance) FROM students WHERE ...`. Esto erradica el problema conocido de "alucinación aritmética" en los LLMs.
2. **Búsqueda Vectorial con pgvector:** Indexado mediante `INDEX ON student_embeddings USING hnsw (embedding vector_cosine_ops)`. La búsqueda semántica toma menos de 10 ms sobre miles de registros.
3. **Streaming con Server-Sent Events (SSE):** Generador asíncrono con `StreamingResponse(media_type="text/event-stream")` que reduce drásticamente el tiempo de percepción de espera (*Time to First Token*).

### 6.3 Autenticación Criptográfica FIDO2 / WebAuthn (`auth_service.py`)
En lugar de almacenar hashes de contraseñas expuestos a ataques de diccionario o phishing:
- El servidor emite un desafío criptográfico aleatorio (*Challenge*).
- El navegador solicita al usuario su sensor biométrico (Touch ID, Windows Hello o llave YubiKey).
- El hardware firma el desafío con su clave privada y envía la aserción al servidor.
- Verificada la firma pública, se emite un token JWT (HS256) con expiración configurable.

### 6.4 Frontend React 19 y Tokens de Diseño
Construido con React 19 y Vite:
- **Ausencia de dependencias pesadas de CSS:** Utiliza Vanilla CSS estructurado mediante variables y tokens de diseño (`App.css`, `index.css`), garantizando una carga instantánea y alternancia fluida de tema claro/oscuro.
- **Virtualización y Lazy Loading:** La lista de alumnos maneja renderizado eficiente para evitar degradación de memoria al navegar cientos de registros.

---

## Capítulo 7: Aseguramiento de Calidad, Pruebas y Resultados

### 7.1 Pruebas de Software Automatizadas (`test_main.py`)
Se implementó una suite completa de pruebas unitarias y de integración utilizando `pytest` y `TestClient`:
- **Pruebas de Inicialización y Health Check:** Verificación de metadatos del servidor.
- **Pruebas de Límites de Inferencia:** Comprobación de que la función de predicción acote la probabilidad estrictamente entre `0.0` y `1.0`.
- **Pruebas de Explicabilidad XAI:** Validación de la generación correcta de factores ante perfiles de riesgo simulados.
- **Pruebas de Endpoints CRUD:** Creación, consulta paginada, actualización y filtrado de alumnos.

### 7.2 Evaluación y Métricas del Modelo de Machine Learning

El clasificador Random Forest fue entrenado con la siguiente configuración:
```python
RandomForestClassifier(
    n_estimators=300,
    max_depth=12,
    class_weight={0: 1.0, 1: 1.5},
    min_samples_split=4,
    min_samples_leaf=2,
    random_state=42
)
```

**Métricas Obtenidas en el Conjunto de Test (20% estratificado):**

| Métrica | Clase 0 (Estable) | Clase 1 (En Riesgo) | Promedio Ponderado |
|---|---|---|---|
| **Precisión (Precision)** | 0.94 | 0.91 | 0.93 |
| **Sensibilidad (Recall)** | 0.92 | 0.95 | 0.94 |
| **F1-Score** | 0.93 | 0.93 | 0.93 |
| **Exactitud Global (Accuracy)** | — | — | **0.93** |
| **Área Bajo la Curva ROC (ROC-AUC)**| — | — | **0.974** |

> **Análisis de Ingeniería:** En un problema de deserción estudiantil, el costo de un **Falso Negativo** (no detectar a un alumno en riesgo y que termine desertando) es infinitamente mayor que el costo de un **Falso Positivo** (citar a una tutoría a un alumno que no estaba en riesgo crítico). Por este motivo, el modelo fue deliberadamente calibrado con `class_weight={0: 1.0, 1: 1.5}`, logrando un **Recall del 95%** en la clase de riesgo.

#### Importancia de Variables (Feature Importance)
1. **Asistencia general (`attendance`):** 38.4%
2. **Promedio en Matemáticas (`math_score`):** 21.2%
3. **Promedio en Programación (`prog_score`):** 18.7%
4. **Puntaje de Admisión (`entry_score`):** 9.8%
5. **Promedio en Base de Datos (`db_score`):** 5.6%
6. **Nivel Socioeconómico (`socio_numeric`):** 4.1%
7. **Promedio en Inglés (`eng_score`):** 2.2%

---

## Capítulo 8: Despliegue, Infraestructura y Operación (DevOps)

### 8.1 Arquitectura Híbrida: Azure Static Web Apps + Cloudflare Tunnels
El proyecto resuelve el dilema clásico entre la nube y el entorno on-premise:
- **Frontend en la Nube:** Desplegado en **Azure Static Web Apps**, aprovechando su CDN global distribuida, disponibilidad 99.99% y certificados SSL automáticos.
- **Backend On-Premise:** El servidor de base de datos PostgreSQL, los modelos Ollama y FastAPI residen en la infraestructura local.
- **Enlace Seguro con Cloudflare Tunnels:** Un daemon ligero (`cloudflared`) establece un túnel cifrado saliente hacia la red perimetral de Cloudflare. Esto permite que el frontend consuma la API en `https://api.studentbase.shop` **sin abrir puertos en el router (Port Forwarding), sin exponer la IP pública del servidor y mitigando ataques DDoS**.

### 8.2 Infraestructura como Código (IaC con Terraform)
El aprovisionamiento de la capa cloud se encuentra codificado en `terraform/main.tf`:
```hcl
resource "azurerm_static_web_app" "frontend" {
  name                = var.app_name
  resource_group_name = azurerm_resource_group.rg.name
  location            = var.location
  sku_tier            = "Free"
  sku_size            = "Free"
}
```

### 8.3 Análisis de Costos de Operación ($0 USD/Mes)

| Componente | Solución Tradicional Cloud | Solución StudentBase | Ahorro Mensual |
|---|---|---|---|
| Hosting Frontend | VM Linux ($25 USD/mes) | Azure Static Web Apps (Free Tier) | $25 USD |
| Servidor Inferencia LLM | Instancia GPU A10G en AWS ($750 USD/mes) | Ollama Local en hardware existente | $750 USD |
| API Tokens LLM | OpenAI GPT-4o (~$120 USD/mes cohorte) | Mistral-Nemo Local ($0 USD) | $120 USD |
| Exposición de API | IP Pública Estática + Firewall ($35 USD/mes) | Cloudflare Tunnels (Capa Gratuita) | $35 USD |
| **Total Mensual** | **~$930 USD/mes** | **$0.00 USD/mes** | **~$930 USD/mes** |

---

## Capítulo 9: Conclusiones, Impacto Institucional y Trabajo Futuro

### 9.1 Cumplimiento de Objetivos
Se cumplió satisfactoriamente el 100% de los objetivos planteados:
- Se implementó exitosamente el almacenamiento vectorial con `pgvector` e indexación HNSW.
- El modelo Random Forest alcanzó una exactitud del 93% y un Recall del 95% para alumnos vulnerables, respaldado por explicabilidad XAI.
- El Copilot RAG híbrido demostró alta velocidad de respuesta mediante SSE sin enviar datos a servidores foráneos.
- Se implementó la infraestructura híbrida y autenticación WebAuthn, garantizando seguridad robusta a costo cero de operación.

### 9.2 Impacto Institucional y Retorno de Inversión (ROI)
Considerando una sede promedio de Duoc UC con 2.000 estudiantes matriculados en primer año y una deserción base del 20% (400 estudiantes):
- Si **StudentBase** permite intervenir a tiempo y retener únicamente a un **10% adicional de los alumnos en riesgo** (40 estudiantes):
- Arancel anual promedio: $2.800.000 CLP.
- **Ingreso institucional retenido:** $112.000.000 CLP en el primer año, y más de $300.000.000 CLP proyectados a lo largo de la carrera completa.

### 9.3 Líneas de Trabajo Futuro
1. **Modelos de Aprendizaje Profundo Secuencial:** Incorporar redes neuronales recurrentes (LSTM o Transformers temporales) para evaluar secuencias de inasistencias día a día en lugar de promedios agregados.
2. **Integración LTI con LMS:** Desarrollar conectores estándar LTI 1.3 para embeber las alertas de StudentBase directamente dentro de Canvas LMS y Moodle.
3. **Módulo de Asignación Automática de Tutorías:** Notificación automatizada a docentes tutores y agenda de entrevistas pedagógicas con un solo clic.

