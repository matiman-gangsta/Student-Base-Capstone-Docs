# Documento de Inicio de Proyecto — StudentBase

> **Asignatura:** Capstone / Proyecto de Título  
> **Institución:** Duoc UC — Sede San Carlos de Apoquindo  
> **Carrera:** Ingeniería en Informática  
> **Autor:** Matías Alberto Nazal Hornung  
> **Fecha:** Octubre 2026  

---

## 1. Información General del Proyecto

| Campo | Detalle |
|---|---|
| **Nombre del Proyecto** | **StudentBase** — Sistema Inteligente de Alerta Temprana y Retención Estudiantil con Machine Learning y RAG Local |
| **Autor / Desarrollador** | Matías Alberto Nazal Hornung |
| **Áreas de Desempeño** | Ingeniería de Software y Arquitectura Cloud/Híbrida · Ciencia de Datos e IA Aplicada · Seguridad de la Información y DevOps |
| **Modalidad de Ejecución** | Desarrollo Individual / Trabajo Autónomo |
| **Repositorio** | `Student base` (Backend FastAPI + Frontend React 19 + Docker + Terraform) |

---

## 2. Planteamiento del Problema y Justificación

### 2.1 Problema
En las instituciones de educación superior en Chile, la deserción estudiantil temprana (primer y segundo año) responde a múltiples factores interrelacionados: reprobación en asignaturas troncales (Matemáticas, Programación, Base de Datos), ausentismo progresivo y vulnerabilidad socioeconómica. Sin embargo, los procesos actuales de seguimiento suelen ser **reactivos y tardíos**, detectando a los alumnos en riesgo recién al cierre de notas semestrales, cuando la deserción ya es difícil de revertir. Además, la información reside fragmentada entre registros académicos, asistencia y antecedentes socioeconómicos.

### 2.2 Visión del Producto (*Product Vision*)
Proveer a coordinadores académicos y docentes una plataforma unificada de **alerta temprana proactiva** que combine analítica predictiva explicable (XAI) con un asistente conversacional de Inteligencia Artificial **100% local**, permitiendo identificar estudiantes vulnerables en tiempo real y consultar la cohorte en lenguaje natural sin exponer datos personales sensibles a nubes públicas externas (cumplimiento con la Ley N° 19.628).

---

## 3. Objetivos del Proyecto

### 3.1 Objetivo General
Diseñar, desarrollar e implementar **StudentBase**, una plataforma web full-stack de alerta temprana y retención estudiantil basada en Machine Learning supervisado y Recuperación Aumentada por Generación (RAG) local, desplegada bajo una arquitectura híbrida segura y sin costos recurrentes de licencias o tokens de IA.

### 3.2 Objetivos Específicos
1. **Modelamiento de Datos Híbrido:** Implementar una base de datos relacional en PostgreSQL 15 con las extensiones `pgvector` (vectores de 768 dimensiones e índices HNSW) y `unaccent` (búsquedas insensibles a tildes y mayúsculas).
2. **Predicción y Explicabilidad (ML + XAI):** Entrenar un modelo supervisado `RandomForestClassifier` (`train_ml.py`) que estime la probabilidad de deserción y acompañarla de factores explicables (`calculate_risk_factors`) comprensibles para el docente.
3. **Motor RAG Híbrido Local:** Integrar Ollama (`nomic-embed-text-v2-moe` y modelos generativos como `mistral-nemo`) con enrutamiento híbrido (SQL determinista para conteos/agregaciones y búsqueda semántica coseno para consultas cualitativas) y streaming vía Server-Sent Events (SSE).
4. **Interfaz Moderna y Seguridad:** Construir un frontend en React 19 + Vite protegido mediante autenticación *passwordless* **FIDO2 / WebAuthn (Passkeys)** y tokens JWT, además de despliegue híbrido con Docker, Cloudflare Tunnels, Terraform y Azure Static Web Apps.

---

## 4. Alcance y Entregables

### 4.1 Dentro del Alcance
- **Dashboard Analítico Institucional:** KPIs en tiempo real, distribución de riesgo (Crítico, Alto, Medio, Bajo), correlación asistencia vs. riesgo y rendimiento por asignatura.
- **Gestión de Estudiantes (CRUD) y Carga Masiva:** Creación, edición, eliminación, búsqueda insensible a tildes (`unaccent`) y carga masiva desde archivos Excel (`.xlsx`) con vectorización asíncrona (`BackgroundTasks`).
- **Ficha Técnica con XAI:** Semáforo de riesgo y listado de factores críticos detectados.
- **Copilot IA (RAG):** Chat lateral con streaming SSE, selector/descarga de modelos Ollama y citas navegables a la ficha de cada alumno.
- **Autenticación y Control de Acceso:** Registro e inicio de sesión con Passkeys (WebAuthn), API Key de sistema y rate limiting.

### 4.2 Fuera del Alcance
- Integración directa vía LTI con LMS externos (Canvas/Moodle) en tiempo real.
- Envío automático de correos o notificaciones SMS a estudiantes.

---

## 5. Stack Tecnológico

| Capa | Tecnologías |
|---|---|
| **Frontend** | React 19, Vite 7, Vanilla CSS (Dark/Light mode), `@simplewebauthn/browser`, `react-markdown` |
| **Backend** | Python 3.11, FastAPI, Uvicorn, SQLAlchemy, Pydantic, `pyjwt`, `webauthn`, `openpyxl` |
| **Machine Learning** | `scikit-learn` (Random Forest), `joblib`, `pandas` |
| **Base de Datos** | PostgreSQL 15 + `pgvector` + `unaccent` |
| **IA Local (RAG)** | Ollama (`nomic-embed-text-v2-moe`, `mistral-nemo` / LLM local) |
| **Infraestructura & CI/CD** | Docker, Docker Compose, Cloudflare Tunnels (`cloudflared`), Terraform, Azure Static Web Apps, GitHub Actions |

---

## 6. Requerimientos No Funcionales Clave (Resumen)
- **Seguridad y Privacidad:** Inferencia de IA 100% local; autenticación FIDO2/WebAuthn + JWT; control de acceso *fail-closed* en todos los endpoints de negocio; cabeceras de seguridad HTTP (`X-Frame-Options`, `X-Content-Type-Options`, etc.) y rate limiting en rutas RAG (`20 req/min` por IP).
- **Rendimiento:** Respuestas RAG en streaming SSE para minimizar el tiempo al primer token; indexación vectorial HNSW en `pgvector`.
- **Disponibilidad Desacoplada:** La caída temporal de Ollama no interrumpe el CRUD, el Dashboard ni las predicciones ML.
- **Portabilidad:** Entorno contenerizado mediante `docker-compose.yml` y `backend/Dockerfile`.

---

## 7. Gestión de Riesgos Iniciales

| Riesgo | Impacto | Estrategia de Mitigación |
|---|---|---|
| Latencia en respuestas del LLM local | Medio | Streaming mediante SSE y opción de descargar modelos de RAM/VRAM (`/rag/unload-model`). |
| Exposición de datos sensibles a terceros | Alto | Ejecución 100% local de Ollama y PostgreSQL on-premise. |
| Restricciones de red / puertos cerrados | Alto | Uso de Cloudflare Tunnels (`cloudflared`) sin abrir puertos entrantes en el router. |
| Alucinación numérica en consultas estadísticas | Alto | Enrutador híbrido que deriva conteos y promedios a SQL determinista. |
