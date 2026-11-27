# Documentación de Contenedores y Docker — StudentBase

> **Proyecto:** StudentBase  
> **Archivos analizados:** `docker-compose.yml`, `backend/Dockerfile`, `backend/.dockerignore`  

---

## 1. Arquitectura de Contenedores (`docker-compose.yml`)

StudentBase utiliza **Docker Compose** para orquestar los tres servicios de infraestructura on-premise de forma aislada y reproducible:

| Servicio | Contenedor | Imagen / Build | Puerto Host → Contenedor | Función |
|---|---|---|---|---|
| `db` | `studentbase-db` | `pgvector/pgvector:pg15` | `127.0.0.1:5433` → `5432` | Base de datos PostgreSQL 15 con soporte nativo para vectores (`pgvector`) y `unaccent`. |
| `backend` | `studentbase-backend` | Build desde `./backend/Dockerfile` (`python:3.11-slim`) | `127.0.0.1:8000` → `8000` | API REST & SSE FastAPI, inferencia Random Forest (ML), autenticación WebAuthn y cliente RAG. |
| `tunnel` | `studentbase-tunnel` | `cloudflare/cloudflared:latest` | Comparte red de `backend` (`network_mode: "service:backend"`) | Túnel cifrado saliente hacia Cloudflare Edge para exponer la API sin abrir puertos del firewall/router. |

---

## 2. Detalle de Configuración

### 2.1 Persistencia y Healthchecks
- **Volumen persistente:** `postgres_data` montado en `/var/lib/postgresql/data` dentro de `studentbase-db`, garantizando que los datos académicos y vectores sobrevivan reinicios o recreaciones de contenedores.
- **Healthcheck de Base de Datos:** Ejecuta `pg_isready -U postgres -d student_base_db` cada 5 segundos (hasta 5 reintentos). El servicio `backend` declara `depends_on: db: condition: service_healthy` para evitar fallos de arranque por conexión temprana.
- **Healthcheck de Backend (`backend/Dockerfile`):** Ejecuta `curl -f http://localhost:8000/ || exit 1` cada 30 segundos.
- **Acceso a Ollama en el Host:** El servicio `backend` configura `extra_hosts: - "host.docker.internal:host-gateway"` y `OLLAMA_URL: http://host.docker.internal:11434`, permitiendo comunicarse desde dentro del contenedor Docker con el servicio Ollama ejecutándose en el host (aprovechando aceleración GPU local).

### 2.2 Variables de Entorno en `docker-compose.yml`
- `DATABASE_URL`: `postgresql+psycopg2://postgres:postgres@db:5432/student_base_db`
- `OLLAMA_URL`: `http://host.docker.internal:11434`
- `ALLOWED_ORIGINS`: Lista blanca de orígenes CORS permitidos (localhost, `studentbase.shop` y subdominios de Azure Static Web Apps).
- `API_KEY`, `JWT_SECRET_KEY`, `TUNNEL_TOKEN`: Inyectadas desde el archivo `.env` de la raíz.
- `ENABLE_DOCS`: Deshabilita Swagger/ReDoc por defecto en contenedor (`false`) para endurecimiento en producción.

---

## 3. Comandos de Operación Docker

```bash
# Levantar todos los servicios en segundo plano (construyendo backend si hay cambios)
docker-compose up -d --build

# Levantar solo la base de datos para desarrollo local de FastAPI
docker-compose up -d db

# Verificar estado y healthchecks de los contenedores
docker-compose ps

# Consultar logs en tiempo real del backend o túnel
docker-compose logs -f backend
docker-compose logs -f tunnel

# Detener servicios conservando los datos en el volumen postgres_data
docker-compose down

# Detener y eliminar volúmenes (reinicio limpio de base de datos)
docker-compose down -v
```
