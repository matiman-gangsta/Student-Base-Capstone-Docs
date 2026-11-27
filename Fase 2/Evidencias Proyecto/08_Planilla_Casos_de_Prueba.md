# Planilla de Casos de Prueba — StudentBase

> **Proyecto:** StudentBase  
> **Autor:** Matías Alberto Nazal Hornung  
> **Suite Automatizada:** `backend/test_main.py` (`pytest`), `.github/workflows/ci.yml` (`ruff`, `eslint`, `vite build`)  

---

## 1. Resumen de Estrategia y Estado de Ejecución

Las pruebas del sistema cubren las capas de **Seguridad y Autenticación**, **Lógica de Machine Learning y XAI**, **Persistencia y Búsqueda (`unaccent`)**, **Motor RAG Híbrido** y **Compilación/Linter de Frontend**.

| Verificación | Comando | Resultado Observado | Notas de Entorno |
|---|---|---|---|
| **Frontend Linter (ESLint)** | `npm run lint` (en `student-base-web/`) | **Aprobado (Exit 0)** | Ejecutado sobre el código actual sin advertencias ni errores. |
| **Frontend Build (Vite 7)** | `npm run build` (en `student-base-web/`) | **Aprobado (Exit 0)** | 232 módulos transformados; bundle generado en `dist/` en 2.79 s. |
| **Backend Pytest** | `.\.venv\Scripts\python.exe -m pytest backend/test_main.py -v` | **Aprobado (13 passed in 14.88s)** | Ejecutado localmente contra PostgreSQL 15 + `pgvector` en Docker (`127.0.0.1:5433`). |

---

## 2. Planilla Detallada de Casos de Prueba

| ID | Módulo | Caso de Prueba / Función (`test_main.py`) | Precondición | Datos de Entrada / Acción | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-01** | Seguridad / Auth | `test_unauthenticated_access_is_blocked` | Servidor FastAPI activo sin token ni `X-API-Key`. | `GET /students` y `GET /admin/dashboard-stats` sin credenciales. | Código `401 Unauthorized` y detalle `"Acceso no autorizado..."`. |
| **CP-02** | API Core | `test_app_initialization` | Aplicación FastAPI importada. | Verificación de metadatos `app.title` y `app.version`. | `title == "Student Base API"` y `version == "1.0.0"`. |
| **CP-03** | API Core | `test_health_check_response` | API levantada. | `GET /` | Código `200 OK` y campo `"status": "Online"`. |
| **CP-04** | Explicabilidad (XAI) | `test_calculate_risk_factors_xai` | Función `calculate_risk_factors`. | Estudiante con `attendance=45`, `math_score=35`, `db_score=30`, `entry_score=460`, `socioeconomic_level="E"`. | Lista contiene: `"Asistencia crítica"`, `"Reprobación en Matemáticas"`, `"Reprobación en Base de Datos"`, `"Puntaje de admisión bajo"` y `"Vulnerabilidad socioeconómica"`. |
| **CP-05** | Reglas Onboarding | `test_calculate_onboarding_risk_demographics` | Función `calculate_onboarding_risk`. | Caso A: `entry_score=450, socio="E"`. Caso B: `entry_score=700, socio="A"`. | Caso A retorna riesgo `>= 0.50`; Caso B retorna riesgo `<= 0.20`. |
| **CP-06** | Machine Learning | `test_predict_student_risk_bounds` | Modelo `student_risk_model.pkl` disponible. | Estudiante con `entry_score=550, math=60, prog=70, db=65, eng=80, attendance=85`. | Retorna `float` estrictamente acotado en `[0.0, 1.0]`. |
| **CP-07** | Gestión CRUD | `test_student_crud_lifecycle` | Header `X-API-Key` válido y BD PostgreSQL activa. | `POST /students` (`test-student-999`), `POST` duplicado, `GET /students/{id}`, `PUT /students/{id}` (`math_score=85, attendance=95`), `DELETE /students/{id}` y `GET` posterior. | Creación `200`, duplicado `400`, lectura `200`, actualización `200` reflejada, eliminación `200`, lectura post-borrado `404`. |
| **CP-08** | Analítica | `test_dashboard_stats_endpoint` | Autenticación válida y BD activa. | `GET /admin/dashboard-stats` | Código `200 OK`; JSON contiene `total_students`, `risk_distribution`, `averages`, `subjects`, `attendance_by_risk`. |
| **CP-09** | Analítica | `test_risk_map_endpoint` | Autenticación válida. | `GET /risk-map` | Código `200 OK` y respuesta de tipo `list`. |
| **CP-10** | Motor RAG | `test_rag_status_endpoint` | Autenticación válida. | `GET /rag/status` | Código `200 OK` con clave `"status"` (conectado u offline sin caer la API). |
| **CP-11** | Motor RAG (Entidades) | `test_rag_name_and_history_entity_resolution` | Alumno `Fernando Navarro` (`test-entity-01`) en BD. | Consulta directa `"como van los registros diarios de fernando navarro"` y seguimiento con historial `"Y sus registros diarios como van?"`. | Resuelve y retorna al alumno `test-entity-01` en ambos casos. |
| **CP-12** | Motor RAG (SQL Híbrido) | `test_rag_name_counting_aggregation` | 2 alumnos de prueba `"Matias"` en BD. | `_try_structured_intent_routing(db, "Cuantos alumnos llamados matias tenemos?", query_limit=4)` | `is_aggregate == True`, conteo exacto `>= 2` sin truncar por `query_limit=4`. |
| **CP-13** | Búsqueda `unaccent` | `test_accent_insensitive_search` | Alumno `"Matías González"` (`test-accent-01`) en BD. | `GET /students?search=` con `"matias"`, `"gonzalez"`, `"Matías"`, `"matias gonzalez"` y `"González, Matías"`. | Código `200 OK` y retorno de `test-accent-01` en las 5 variantes. |
| **CP-14** | Frontend Calidad | ESLint (`npm run lint`) | Node.js 20+ y `node_modules` instalados. | Ejecutar `npm run lint` en `student-base-web/`. | Finaliza con código `0` (sin errores de sintaxis ni reglas React Hooks). |
| **CP-15** | Frontend Empaquetado | Vite Build (`npm run build`) | Dependencias instaladas. | Ejecutar `npm run build` en `student-base-web/`. | Genera bundle de producción en `dist/` con código de salida `0`. |
| **CP-16** | Autenticación Passkeys | Flujo WebAuthn FIDO2 (Manual E2E) | Navegador compatible con WebAuthn y HTTPS/localhost. | Registro en `AuthModal` (`/api/v1/auth/register/options` + `verify`) e inicio de sesión en `LoginScreen` (`/api/v1/auth/login/options` + `verify`). | Emisión de JWT válido, acceso habilitado al Dashboard y listado de credencial en `/api/v1/auth/me`. |
