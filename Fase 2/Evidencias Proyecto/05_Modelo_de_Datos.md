# Modelo de Datos — StudentBase

> **Proyecto:** StudentBase  
> **Motor:** PostgreSQL 15 (`pgvector/pgvector:pg15`)  
> **Extensiones activas:** `pgvector` (búsqueda vectorial) y `unaccent` (búsqueda insensible a tildes)  
> **ORM:** SQLAlchemy (`backend/models.py`)  

---

## 1. Diagrama Entidad-Relación

```mermaid
erDiagram
    students ||--o{ academic_history : "registra asignaturas"
    students ||--o{ daily_activity_logs : "registra actividad diaria"
    students ||--|| student_embeddings : "posee vector semántico (768d)"
    users ||--o{ passkey_credentials : "posee credenciales FIDO2"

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
        int math_score
        int prog_score
        int db_score
        int eng_score
        int attendance
    }

    student_embeddings {
        varchar student_id PK,FK
        varchar summary_text
        vector_768 embedding
    }

    academic_history {
        int id PK
        varchar student_id FK
        varchar subject_name
        varchar semester_period
        float final_grade
        int attendance_percentage
        varchar status
        int credits
        int semester_number
    }

    daily_activity_logs {
        int id PK
        varchar student_id FK
        date log_date
        int lms_logins
        int campus_wifi_minutes
        int late_submissions
    }

    users {
        varchar id PK
        varchar email UK
        varchar display_name
        datetime created_at
        boolean is_active
    }

    passkey_credentials {
        int id PK
        varchar user_id FK
        varchar credential_id UK
        varchar public_key
        int sign_count
        varchar device_name
        varchar transports
        varchar aaguid
        datetime created_at
        datetime last_used_at
    }

    auth_challenges {
        int id PK
        varchar challenge UK
        varchar email
        varchar user_id
        varchar challenge_type
        datetime expires_at
    }
```

---

## 2. Diccionario de Tablas (Verificado en `backend/models.py`)

### 2.1 `students`
Almacena la ficha principal del estudiante, sus puntajes actuales por área y su score de riesgo predicho.

| Columna | Tipo SQLAlchemy | Restricciones | Descripción |
|---|---|---|---|
| `student_id` | `String` | `PRIMARY KEY, INDEX` | Identificador único o RUT del estudiante. |
| `first_name` | `String` | — | Nombre del estudiante. |
| `last_name` | `String` | — | Apellido del estudiante. |
| `email` | `String` | — | Correo institucional. |
| `enrollment_date` | `Date` | `default=date.today` | Fecha de matrícula. |
| `socioeconomic_level` | `String` | — | Tramo socioeconómico (`A`, `B`, `C`, `D`, `E`). |
| `entry_score` | `Integer` | — | Puntaje de admisión (PAES/PSU). |
| `current_status` | `String` | `default="Active"` | Estado académico (`Active`, `Dropout`, `Graduated`). |
| `predicted_risk_score` | `Float` | — | Probabilidad de deserción (`0.0` a `1.0`). |
| `math_score` | `Integer` | `default=0` | Promedio en Matemáticas (`0`–`100`). |
| `prog_score` | `Integer` | `default=0` | Promedio en Programación (`0`–`100`). |
| `db_score` | `Integer` | `default=0` | Promedio en Base de Datos (`0`–`100`). |
| `eng_score` | `Integer` | `default=0` | Promedio en Inglés (`0`–`100`). |
| `attendance` | `Integer` | `default=0` | Porcentaje de asistencia general (`0`–`100`). |

### 2.2 `student_embeddings`
Almacena la representación vectorial semántica de cada alumno para el motor RAG.

| Columna | Tipo SQLAlchemy | Restricciones | Descripción |
|---|---|---|---|
| `student_id` | `String` | `PRIMARY KEY, FK -> students.student_id (CASCADE)` | Referencia al estudiante. |
| `summary_text` | `String` | `NOT NULL` | Resumen textual estructurado del perfil del alumno. |
| `embedding` | `Vector(768)` | `NOT NULL` | Vector denso generado por `nomic-embed-text-v2-moe` (índice HNSW con `vector_cosine_ops`). |

### 2.3 `academic_history`
Historial semestral de asignaturas cursadas por estudiante.

| Columna | Tipo SQLAlchemy | Restricciones | Descripción |
|---|---|---|---|
| `id` | `Integer` | `PRIMARY KEY, INDEX` | Identificador autoincremental. |
| `student_id` | `String` | `FK -> students.student_id (CASCADE), INDEX` | Estudiante asociado. |
| `subject_name` | `String` | — | Nombre de la asignatura. |
| `semester_period` | `String` | — | Período académico (ej. `2025-1`). |
| `final_grade` | `Float` | — | Nota final obtenida. |
| `attendance_percentage` | `Integer` | — | Asistencia en la asignatura. |
| `status` | `String` | — | Estado (`Aprobado` / `Reprobado`). |
| `credits` | `Integer` | — | Créditos de la asignatura. |
| `semester_number` | `Integer` | — | Número de semestre curricular. |

### 2.4 `daily_activity_logs`
Bitácora de actividad conductual diaria en campus y plataforma LMS.

| Columna | Tipo SQLAlchemy | Restricciones | Descripción |
|---|---|---|---|
| `id` | `Integer` | `PRIMARY KEY, INDEX` | Identificador autoincremental. |
| `student_id` | `String` | `FK -> students.student_id (CASCADE), INDEX` | Estudiante asociado. |
| `log_date` | `Date` | — | Fecha del registro. |
| `lms_logins` | `Integer` | — | Cantidad de ingresos diarios al LMS. |
| `campus_wifi_minutes` | `Integer` | — | Minutos de conexión al WiFi del campus. |
| `late_submissions` | `Integer` | — | Entregas atrasadas registradas en el día. |

### 2.5 Tablas de Autenticación FIDO2 / WebAuthn (`users`, `passkey_credentials`, `auth_challenges`)
- **`users`**: Usuarios administradores/coordinadores (`id` UUID PK, `email` UK, `display_name`, `created_at`, `is_active`).
- **`passkey_credentials`**: Llaves públicas WebAuthn vinculadas a un usuario (`id` PK, `user_id` FK CASCADE, `credential_id` UK, `public_key`, `sign_count`, `device_name`, `transports`, `aaguid`, `created_at`, `last_used_at`).
- **`auth_challenges`**: Desafíos criptográficos temporales para ceremonias de registro y autenticación (`id` PK, `challenge` UK, `email`, `user_id`, `challenge_type`, `expires_at`).
