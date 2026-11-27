# Metodología de Desarrollo Declarada y Justificada — StudentBase

> **Proyecto:** StudentBase  
> **Autor:** Matías Alberto Nazal Hornung  
> **Institución:** Duoc UC — Ingeniería en Informática  

---

## 1. Metodología Declarada

**Metodología utilizada:** **Desarrollo Iterativo Incremental (Trabajo Autónomo con Integración Continua)**.

**Nota explícita sobre Scrum:**  
Este proyecto fue desarrollado de forma **unipersonal (trabajo autónomo)** por un único estudiante. Por esta razón, **NO se utilizó Scrum** como marco de gestión, prescindiendo deliberadamente de roles propios de equipos multidisciplinarios (Scrum Master, Product Owner), ceremonias grupales (Daily Stand-ups, Sprint Planning, Sprint Reviews, Retrospectivas) y artefactos exclusivos de Scrum (Product Backlog formal, Sprint Backlog, Definition of Done de equipo).

---

## 2. Justificación de la Elección Metodológica

1. **Naturaleza unipersonal del equipo:** Scrum está diseñado para equipos de 3 a 9 personas donde la sincronización diaria y la distribución de carga entre roles requieren ceremonias formales. En un proyecto de un solo desarrollador, replicar ceremonias grupales genera sobrecarga burocrática sin aportar valor comunicacional.
2. **Acoplamiento con flujos de ingeniería modernos:** El Desarrollo Iterativo Incremental permite construir el sistema en **incrementos verticales funcionales** (primero base de datos y API base, luego ML/XAI, luego motor RAG local, luego arquitectura híbrida y finalmente seguridad WebAuthn/Passkeys), validando cada incremento con pruebas automatizadas y linters antes de integrarlo a la rama principal.
3. **Trazabilidad real mediante Git y CI/CD:** En reemplazo de tableros de Scrum, el control de avance, la calidad y la trazabilidad se respaldaron directamente en:
   - Ramas por funcionalidad/estabilización (`feature/cicd`, `feature/ai-rag`, `feat/hybrid-arquitecture`, `refactor/codebase-stabilization`).
   - Pull Requests hacia las ramas principales (`development` y `main`).
   - Pipeline automatizado de Integración Continua (`.github/workflows/ci.yml`) ejecutando ESLint + Vite Build en Frontend y Ruff + Pytest (con servicio PostgreSQL `pgvector`) en Backend.

---

## 3. Evidencia de Iteraciones Incrementales (Basado en Historial Git)

El desarrollo se estructuró en cinco incrementos técnicos verificables en el historial del repositorio:

| Incremento | Período Aprox. | Enfoque y Entregables Técnicos | Evidencia en Repositorio |
|---|---|---|---|
| **Iteración 1: Base de Datos, API Core y CI/CD** | Julio 2026 | Inicialización de FastAPI, React + Vite, `docker-compose.yml` con `pgvector/pgvector:pg15`, creación de tablas y pipeline CI inicial. | Commits iniciales y PR #1 (`feature/cicd`). |
| **Iteración 2: Machine Learning y RAG Híbrido** | Julio – Agosto 2026 | Entrenamiento de Random Forest (`train_ml.py`), módulo XAI, motor RAG con Ollama (`nomic-embed-text-v2-moe` + LLM local), enrutamiento híbrido SQL/Vectorial y configuración de Ruff en CI. | PR #3 (`feature/ai-rag`). |
| **Iteración 3: Arquitectura Híbrida Cloud/On-Premise** | Agosto 2026 | Configuración de Terraform (`terraform/main.tf`), despliegue de Frontend en Azure Static Web Apps y enlace seguro con Cloudflare Tunnels (`cloudflared`). | PR #5 y PR #7 (`feat/hybrid-arquitecture`). |
| **Iteración 4: Estabilización, Búsqueda Universal y Tests** | Agosto – Octubre 2026 | Correcciones de transacciones SQL, soporte universal insensible a tildes y mayúsculas (`unaccent`) en backend y frontend, aislamiento de pruebas en CI. | PR #8 (`refactor/codebase-stabilization`) y commits de octubre 2026. |
| **Iteración 5: Seguridad Avanzada (FIDO2 / WebAuthn)** | Octubre 2026 | Implementación de autenticación biométrica/criptográfica con Passkeys (`auth_service.py`, `usePasskeyAuth.js`), JWT, control de acceso *fail-closed* y rate limiting. | Commit `feat(auth): implement secure FIDO2 WebAuthn Passkeys authentication and API access control`. |

---

## 4. Criterios de Calidad Aplicados por Incremento

Cada incremento fue considerado completado únicamente al cumplir las siguientes verificaciones técnicas:
- **Frontend:** `npm run lint` (ESLint) y `npm run build` (Vite) sin errores.
- **Backend:** `ruff check . --select E9,F` sin errores críticos y ejecución exitosa de la suite `pytest` (`backend/test_main.py`) contra PostgreSQL + `pgvector`.
- **Documentación:** Actualización progresiva de los documentos técnicos en `docs/`, `backend/docs/` y `student-base-web/docs/`.
