# Diagramas UML — Casos de Uso — StudentBase

> **Proyecto:** StudentBase  
> **Autor:** Matías Alberto Nazal Hornung  
> **Alcance:** Diagramas de Casos de Uso UML y especificación de actores y flujos principales.  

---

## 1. Actores del Sistema

| Actor | Tipo | Descripción |
|---|---|---|
| **Coordinador Académico / Docente** | Actor Primario (Humano) | Usuario autenticado que consulta métricas, gestiona expedientes de estudiantes, analiza factores de riesgo XAI y utiliza el Copilot IA. |
| **Autenticador FIDO2 / WebAuthn** | Actor Secundario (Sistema Externo) | Dispositivo biométrico o llave de seguridad del usuario (Windows Hello, Touch ID, llave física) que firma desafíos criptográficos. |
| **Servidor Ollama Local** | Actor Secundario (Sistema Externo) | Motor de inferencia local que genera embeddings (`nomic-embed-text-v2-moe`) y respuestas generativas en streaming para el Copilot RAG. |

---

## 2. Diagrama General de Casos de Uso

```mermaid
flowchart LR
    COORD(["👤 Coordinador Académico / Docente"])
    WEBAUTHN(["🔐 Autenticador FIDO2 / Passkey"])
    OLLAMA(["🤖 Servidor Ollama Local"])

    subgraph SB["Sistema StudentBase"]
        direction TB
        CU01["CU-01: Registrarse e Iniciar Sesión con Passkey"]
        CU02["CU-02: Gestionar Passkeys y Cerrar Sesión"]
        CU03["CU-03: Consultar Dashboard Analítico Institucional"]
        CU04["CU-04: Buscar y Filtrar Estudiantes"]
        CU05["CU-05: Visualizar Ficha de Estudiante y Factores XAI"]
        CU06["CU-06: Crear, Editar y Eliminar Estudiante (CRUD)"]
        CU07["CU-07: Cargar Estudiantes Masivamente desde Excel"]
        CU08["CU-08: Recalcular Riesgo de Deserción (ML)"]
        CU09["CU-09: Consultar Copilot IA (RAG Híbrido con Streaming)"]
        CU10["CU-10: Sincronizar Embeddings y Administrar Modelos LLM"]
    end

    COORD --> CU01
    COORD --> CU02
    COORD --> CU03
    COORD --> CU04
    COORD --> CU05
    COORD --> CU06
    COORD --> CU07
    COORD --> CU08
    COORD --> CU09
    COORD --> CU10

    CU01 --- WEBAUTHN
    CU06 -.->|"include: recalcula riesgo"| CU08
    CU07 -.->|"include: recalcula riesgo"| CU08
    CU09 --- OLLAMA
    CU10 --- OLLAMA
```

---

## 3. Especificación de Casos de Uso

| ID | Caso de Uso | Actor(es) | Precondición | Flujo Principal Resumido | Postcondición |
|---|---|---|---|---|---|
| **CU-01** | **Registrarse e Iniciar Sesión con Passkey** | Coordinador, Autenticador FIDO2 | Navegador compatible con WebAuthn. | 1. El usuario solicita opciones (`/api/v1/auth/register/options` o `/login/options`). 2. El backend genera un `AuthChallenge` temporal. 3. El autenticador firma el desafío. 4. El backend verifica la firma y emite un JWT. | Sesión iniciada con token JWT válido. |
| **CU-02** | **Gestionar Passkeys y Cerrar Sesión** | Coordinador | Sesión autenticada. | El usuario consulta sus credenciales (`/api/v1/auth/me`), revoca una llave (`DELETE /api/v1/auth/passkeys/{id}`) o cierra sesión limpiando el token local. | Credencial revocada o sesión cerrada. |
| **CU-03** | **Consultar Dashboard Analítico Institucional** | Coordinador | Sesión autenticada. | El frontend consulta `GET /admin/dashboard-stats` y renderiza matrícula total, distribución de riesgo (Crítico, Alto, Medio, Bajo), promedios por materia y correlación asistencia vs. riesgo. | Métricas institucionales visualizadas. |
| **CU-04** | **Buscar y Filtrar Estudiantes** | Coordinador | Sesión autenticada. | El usuario ingresa texto (con o sin tildes); el sistema ejecuta `GET /students?search=...` usando `unaccent` en PostgreSQL y normalización en frontend. | Lista filtrada mostrada en pantalla. |
| **CU-05** | **Visualizar Ficha de Estudiante y Factores XAI** | Coordinador | Existencia del estudiante. | El usuario selecciona un alumno; se invoca `GET /students/{id}` mostrando notas, asistencia, semáforo de riesgo y causas XAI (`calculate_risk_factors`). | Ficha técnica y causas de riesgo visibles. |
| **CU-06** | **Crear, Editar y Eliminar Estudiante (CRUD)** | Coordinador | Sesión autenticada. | El usuario completa `StudentModal` (`POST /students`, `PUT /students/{id}`) o elimina (`DELETE /students/{id}`). El backend recalcula el riesgo ML y encola actualización de embedding. | Registro actualizado en BD y vector RAG en cola. |
| **CU-07** | **Cargar Estudiantes Masivamente desde Excel** | Coordinador | Archivo `.xlsx` válido. | El usuario sube la planilla vía `POST /upload-students`. El backend valida filas, inserta/actualiza registros, calcula riesgo ML y programa `background_sync_rag_embeddings`. | Lote de alumnos importado sin bloquear la UI. |
| **CU-08** | **Recalcular Riesgo de Deserción (ML)** | Coordinador / Sistema | Modelo `student_risk_model.pkl` cargado. | El modelo Random Forest evalúa las 7 features numéricas (`socio_numeric`, `entry_score`, 4 notas y `attendance`) vía `predict_student_risk` o masivamente en `POST /admin/recalculate-risks`. | Probabilidad `predicted_risk_score` actualizada (`0.0`–`1.0`). |
| **CU-09** | **Consultar Copilot IA (RAG Híbrido)** | Coordinador, Ollama | Ollama activo (opcional para rama SQL). | El usuario envía una pregunta (`POST /rag/stream`). El enrutador decide entre consulta SQL determinista o búsqueda vectorial coseno en `pgvector`, transmitiendo tokens por SSE y citas navegables. | Respuesta generada en streaming con fuentes. |
| **CU-10** | **Sincronizar Embeddings y Administrar Modelos** | Coordinador, Ollama | Ollama activo. | El usuario consulta `/rag/status`, sincroniza vectores (`POST /rag/sync`) o descarga un modelo de memoria RAM/VRAM (`POST /rag/unload-model`). | Vectores sincronizados o memoria liberada. |
