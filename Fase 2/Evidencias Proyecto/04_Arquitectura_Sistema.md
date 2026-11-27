# Arquitectura del Sistema — StudentBase

> **Proyecto:** StudentBase  
> **Autor:** Matías Alberto Nazal Hornung  
> **Institución:** Duoc UC — Ingeniería en Informática  

---

## 1. Visión General de la Arquitectura

**StudentBase** implementa una **arquitectura desacoplada en capas con despliegue híbrido (Cloud + On-Premise)** diseñada para combinar disponibilidad web global con soberanía total sobre los datos académicos sensibles y ejecución local de Inteligencia Artificial.

---

## 2. Diagramas de Arquitectura (Modelo C4)

### 2.1 Nivel 1: Contexto del Sistema

```mermaid
flowchart TB
    COORD["Coordinador Académico / Docente"]
    SB["StudentBase\nSistema de Alerta Temprana y Retención Estudiantil"]
    XLSX["Planillas Institucionales (.xlsx / CSV)"]
    AUTH["Autenticador Biométrico / FIDO2\n(Windows Hello / Touch ID / Passkey)"]

    COORD -->|"Gestiona alumnos, revisa KPIs y consulta Copilot IA"| SB
    COORD <-->|"Verifica identidad sin contraseñas"| AUTH
    XLSX -->|"Carga masiva de estudiantes"| SB
```

### 2.2 Nivel 2: Contenedores y Despliegue Híbrido

```mermaid
flowchart TB
    subgraph CLOUD["Capa Cloud (Azure & Cloudflare Edge)"]
        GH["GitHub Actions\n(CI/CD Build & Deploy)"] -->|"Despliega SPA"| SWA["Azure Static Web Apps\nReact 19 + Vite (CDN + SSL)"]
        TUN["Cloudflare Edge\n(api.studentbase.shop)"]
    end

    subgraph ONPREM["Capa On-Premise (Docker Compose & Host Local)"]
        CFD["cloudflared\n(Contenedor studentbase-tunnel)"] -->|"Proxy inverso :8000"| API["Backend FastAPI :8000\n(Contenedor studentbase-backend)"]
        API <-->|"SQLAlchemy / psycopg2 :5432"| DB[("PostgreSQL 15 + pgvector\n(Contenedor studentbase-db)")]
        API <-->|"HTTP REST :11434"| OLLAMA["Servidor Ollama Local\n(nomic-embed-text-v2-moe + LLM)"]
    end

    SWA -->|"HTTPS REST / SSE"| TUN
    TUN -->|"Túnel cifrado saliente"| CFD
```

---

## 3. Componentes por Capa

### 3.1 Capa de Presentación (`student-base-web/`)
- **Tecnología:** React 19 + Vite 7 + Vanilla CSS con tokens de diseño (Tema Claro / Oscuro persistido en `localStorage`).
- **Componentes principales:**
  - `LoginScreen.jsx` y `AuthModal.jsx`: Registro e inicio de sesión mediante Passkeys (`@simplewebauthn/browser`).
  - `Dashboard.jsx`: Visualización de KPIs institucionales, distribución de riesgo y rendimiento por asignatura.
  - `StudentList.jsx` y `StudentDetail.jsx`: Lista con carga incremental, búsqueda insensible a tildes (`text.js`), semáforo de riesgo y factores XAI (`StatBar.jsx`).
  - `StudentModal.jsx`: Alta y edición de estudiantes.
  - `ChatDrawer.jsx`: Copilot IA con streaming SSE (`useRagChat.js`), selector de modelos y citas navegables.

### 3.2 Capa de Aplicación y Seguridad (`backend/`)
- **Framework:** FastAPI sobre Python 3.11 (`main.py`).
- **Seguridad (`auth_service.py` y `main.py`):**
  - Autenticación FIDO2/WebAuthn (Passkeys) con emisión de JWT (`HS256`, expiración configurable).
  - Control de acceso unificado *Fail-Closed* (`require_auth`) que exige JWT válido o cabecera `X-API-Key`.
  - Cabeceras HTTP de endurecimiento (*Hardening*: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, etc.) y `SimpleRateLimiter` (`20 req/min` en rutas RAG, `40 req/min` en escrituras).
- **Tareas en Segundo Plano (`BackgroundTasks`):** Vectorización semántica asíncrona (`background_upsert_student_embedding`, `background_sync_rag_embeddings`) para no bloquear las respuestas HTTP.

### 3.3 Capa de Machine Learning y XAI (`train_ml.py`, `main.py`)

```mermaid
flowchart LR
    DATA["Datos Académicos\n(7 Features Numéricas)"] --> RF["RandomForestClassifier\n(student_risk_model.pkl)"]
    RF --> SCORE["predicted_risk_score\n(0.0 - 1.0)"]
    DATA --> XAI["calculate_risk_factors()\nExplicabilidad XAI"]
    XAI --> ALERTS["Alertas Legibles\n(Asistencia, Notas, Socioeconómico)"]
```

- Modelo `RandomForestClassifier` serializado en `backend/student_risk_model.pkl`.
- Reglas de explicabilidad (`calculate_risk_factors`) que traducen las 7 variables numéricas en alertas legibles por docentes.

### 3.4 Motor RAG Híbrido (`rag_service.py`)

```mermaid
flowchart TB
    Q["Consulta del Usuario\n(POST /rag/stream)"] --> ROUTER{"Enrutador Híbrido\n(rag_service.py)"}
    ROUTER -->|"Conteos / Promedios"| SQL["Consulta SQL Determinista\n(PostgreSQL)"]
    ROUTER -->|"Consulta Cualitativa"| EMB["Ollama Embeddings\n(nomic-embed-text-v2-moe)"]
    EMB --> VEC["Búsqueda Coseno HNSW\n(pgvector 768d)"]
    SQL --> LLM["Ollama LLM Local\n(Streaming SSE)"]
    VEC --> LLM
```
- **Enrutamiento Híbrido:** Consultas cuantitativas/agregadas se resuelven mediante SQL determinista sobre PostgreSQL; consultas cualitativas se resuelven mediante similitud coseno en `pgvector` (`vector(768)` con índice HNSW) + generación en streaming SSE vía Ollama.

---

## 4. Infraestructura como Código y CI/CD
- **IaC (`terraform/main.tf`):** Aprovisionamiento declarativo de `azurerm_resource_group` y `azurerm_static_web_app` (Tier `Free`) en Azure.
- **CI/CD (`.github/workflows/`):**
  - `ci.yml`: Ejecuta ESLint + Vite Build (Frontend) y Ruff + Pytest contra `pgvector/pgvector:pg15` (Backend) en cada push/PR a `main` y `development`.
  - `azure-static-web-apps.yml`: Despliegue automático del frontend a Azure Static Web Apps.
