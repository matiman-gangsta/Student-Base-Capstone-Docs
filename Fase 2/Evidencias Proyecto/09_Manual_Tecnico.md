# Manual Técnico — StudentBase

> **Proyecto:** StudentBase — Sistema Inteligente de Alerta Temprana y Retención Estudiantil  
> **Autor:** Matías Alberto Nazal Hornung  
> **Institución:** Duoc UC — Sede San Carlos de Apoquindo · Ingeniería en Informática  

---

## 1. Requerimientos de Hardware y Software

### 1.1 Requerimientos de Hardware

| Componente | Mínimo (Sin LLM local pesado) | Recomendado (Con Ollama LLM + Embeddings locales) |
|---|---|---|
| **Procesador (CPU)** | 4 núcleos x86_64 (Intel i5 / Ryzen 5) | 8 núcleos o superior |
| **Memoria RAM** | 8 GB | 16 GB o 32 GB |
| **GPU (Aceleración IA)** | Opcional (ejecución en CPU) | GPU dedicada NVIDIA con 8 GB+ VRAM (ej. RTX 3060/4060+) |
| **Almacenamiento** | 10 GB libres (SSD) | 25 GB+ libres en SSD NVMe (para imágenes Docker y modelos Ollama) |
| **Red** | Conexión a Internet para despliegue Azure / Cloudflare Tunnel | Banda ancha estable para túnel saliente HTTPS |

### 1.2 Requerimientos de Software

| Capa | Software Requerido | Versión Verificada |
|---|---|---|
| **Sistema Operativo** | Windows 10/11 (con WSL2) o Linux (Ubuntu 22.04+) | Windows 11 / Ubuntu Linux |
| **Contenedores** | Docker Desktop / Docker Engine + Docker Compose | Docker Compose v2+ |
| **Backend** | Python + `pip` | Python 3.11 (compatible 3.10+) |
| **Frontend** | Node.js + `npm` | Node.js 20.x (compatible 18+) |
| **Base de Datos** | Imagen `pgvector/pgvector:pg15` | PostgreSQL 15 + `pgvector` + `unaccent` |
| **IA Local** | Ollama | Última versión estable (`localhost:11434`) |
| **IaC y Túnel (Opcional Prod)** | Terraform `>= 1.5.0`, Azure CLI, `cloudflared` | Terraform 1.5+, `cloudflared` |

---

## 2. Instalación del Sistema

### 2.1 Clonación y Variables de Entorno
1. Clonar el repositorio y ubicarse en la raíz del proyecto:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd "Student base"
   ```
2. Crear el archivo `.env` en la raíz a partir de `.env.example` configurando al menos:
   - `API_KEY`: clave secreta para integraciones de sistema.
   - `JWT_SECRET_KEY`: clave secreta para firma de tokens JWT (`HS256`).
   - `ENABLE_DOCS`: `true` en desarrollo (`false` en producción).
   - `TUNNEL_TOKEN`: token de Cloudflare Tunnel (solo si se despliega el servicio `tunnel`).

### 2.2 Opción A: Instalación Completa con Docker Compose (Recomendada para Operación)
```bash
# Construir e iniciar PostgreSQL + pgvector (puerto 5433) y Backend FastAPI (puerto 8000)
docker-compose up -d --build
```
Si solo se requiere la base de datos en Docker para desarrollo local:
```bash
docker-compose up -d db
```

### 2.3 Opción B: Instalación Manual de Backend y Frontend (Desarrollo)
1. **Backend (`backend/`):**
   ```powershell
   cd backend
   python -m venv ..\.venv
   ..\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   python cargar_datos.py        # Crea tablas, extensiones y carga dataset inicial
   uvicorn main:app --reload --port 8000
   ```
2. **Frontend (`student-base-web/`):**
   ```bash
   cd student-base-web
   npm install
   npm run dev                   # Disponible en http://localhost:5173
   ```

### 2.4 Instalación de Modelos de IA Local (Ollama)
Con Ollama en ejecución en el puerto `11434`:
```bash
ollama pull nomic-embed-text-v2-moe   # Modelo de embeddings (768 dimensiones)
ollama pull mistral-nemo              # Modelo generativo recomendado para Copilot RAG
```

### 2.5 Despliegue de Infraestructura Cloud (Terraform)
```bash
cd terraform
az login
terraform init
terraform apply
```

---

## 3. Actualización del Sistema

### 3.1 Actualización de Código y Dependencias
1. Obtener los últimos cambios del repositorio:
   ```bash
   git pull origin main
   ```
2. **Si se utiliza Docker Compose:** reconstruir la imagen del backend y recrear contenedores sin perder datos del volumen `postgres_data`:
   ```bash
   docker-compose up -d --build
   ```
3. **Si se ejecuta en entorno local:**
   ```bash
   # Backend
   pip install -r backend/requirements.txt

   # Frontend
   cd student-base-web && npm install && npm run build
   ```

### 3.2 Actualización de Modelo ML y Vectores RAG
- Para reentrenar el modelo Random Forest (`backend/student_risk_model.pkl`) con nuevos datos históricos:
  ```bash
  cd backend
  python train_ml.py
  ```
- Para recalcular riesgos en base de datos y sincronizar embeddings vectoriales tras cambios masivos:
  - Ejecutar `POST /admin/recalculate-risks` (requiere autenticación).
  - Ejecutar `POST /rag/sync` o presionar **"Sync"** en el Copilot IA.

### 3.3 Actualización de Modelos Ollama
```bash
ollama pull nomic-embed-text-v2-moe
ollama pull mistral-nemo
```

---

## 4. Desinstalación del Sistema

### 4.1 Detención y Eliminación de Contenedores y Volúmenes
1. Detener contenedores conservando la base de datos:
   ```bash
   docker-compose down
   ```
2. **Eliminación completa** incluyendo el volumen persistente `postgres_data` y las imágenes locales construidas:
   ```bash
   docker-compose down -v --rmi local
   ```

### 4.2 Eliminación de Entornos Locales y Modelos IA
- Eliminar entornos virtuales y dependencias locales: borrar las carpetas `.venv/` y `student-base-web/node_modules/`.
- Eliminar modelos descargados en Ollama (opcional):
  ```bash
  ollama rm mistral-nemo
  ollama rm nomic-embed-text-v2-moe
  ```
- Eliminar infraestructura en Azure (si se aprovisionó con Terraform):
  ```bash
  cd terraform
  terraform destroy
  ```

---

## 5. Operación del Sistema

### 5.1 Verificación de Salud y Arranque Diario
1. Verificar que los servicios Docker estén saludables (`healthy`):
   ```bash
   docker-compose ps
   ```
2. Comprobar disponibilidad de la API (`GET http://127.0.0.1:8000/` $\rightarrow$ `{"status": "Online"}`) y estado de Ollama (`GET /rag/status`).

### 5.2 Flujo Operativo para Usuarios (Coordinadores)
1. **Autenticación Passkey (WebAuthn):** Al ingresar a la aplicación web, registrar o autenticar el dispositivo mediante biometría/PIN (`LoginScreen` / `AuthModal`). El sistema emite un token JWT almacenado en sesión.
2. **Monitoreo en Dashboard:** Consultar KPIs institucionales, distribución de riesgo (Crítico `≥70%`, Alto `40–69%`, Medio `15–39%`, Bajo `<15%`) y promedios por asignatura.
3. **Gestión e Ingesta de Alumnos:**
   - Buscar estudiantes por nombre, apellido o RUT (búsqueda insensible a tildes vía `unaccent`).
   - Revisar ficha individual con semáforo de alerta y causas explicables (XAI).
   - Crear/editar alumnos manualmente o importar planillas `.xlsx` masivas.
4. **Uso del Copilot IA (RAG):**
   - Abrir el panel lateral **Copilot IA**, sincronizar vectores si hay registros nuevos y realizar consultas estadísticas (enrutadas a SQL) o cualitativas (enrutadas a `pgvector`).
   - Utilizar el botón de descarga de modelo (`/rag/unload-model`) si se requiere liberar RAM/VRAM del servidor local.

### 5.3 Respaldo y Logs
- **Logs en tiempo real:** `docker-compose logs -f backend` y `docker-compose logs -f db`.
- **Respaldo de Base de Datos PostgreSQL:**
  ```bash
  docker exec -t studentbase-db pg_dump -U postgres student_base_db > backup_studentbase.sql
  ```
