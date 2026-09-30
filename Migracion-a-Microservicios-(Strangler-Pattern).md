# Migración a Microservicios (Strangler Pattern)

## Módulo Estrangulado: Procesamiento de Pagos

---

## 1. Contexto y Motivación

El sistema Relicta es un monolito Django que gestiona reservas de piezas de colección. A medida que el sistema crece, el módulo de **Pagos** se identificó como el principal candidato para ser extraído, ya que su ejecución puede bloquear el hilo principal de Django cuando se realizan llamadas a pasarelas de pago externas (Stripe, Wompi, etc.), generando *timeouts* para otros usuarios.

El **Strangler Pattern** (Patrón del Estrangulador) permite migrar este módulo de forma incremental, sin interrumpir el sistema en producción: ambos servicios coexisten y Nginx enruta el tráfico según la URL.

---

## 2. Matriz de Decisión

Se evaluaron los módulos principales del sistema usando tres criterios:

| Módulo | Consumo CPU/Recursos | Frecuencia de Cambio | Acoplamiento con BD | **Decisión** |
|---|---|---|---|---|
| **Reservas** | Bajo | Bajo | **Alto** (FKs a Usuario y Producto) | Mantener en Django |
| **Autenticación / Admin** | Bajo | Bajo | **Alto** (AUTH_USER_MODEL central) | Mantener en Django |
| **Catálogo de Productos** | Bajo | Bajo | **Alto** (FK desde Reserva y Orden) | Mantener en Django |
| **Pagos** | **Alto** | **Alto** | **Bajo** (solo `orden_id` referencial) | ✅ **Estrangular → Flask** |

### Justificación de la elección

El módulo de Pagos fue seleccionado por las siguientes razones técnicas:

1. **Consumo de Recursos (Alto):** El procesamiento de pagos implica llamadas HTTP síncronas a pasarelas externas (Stripe, Wompi). Estas llamadas pueden tomar entre 1 y 10 segundos, bloqueando el *worker* de Gunicorn/Django durante ese tiempo e impactando a todos los usuarios del monolito.

2. **Frecuencia de Cambio (Alta):** La lógica de pagos evoluciona constantemente: nuevos métodos de pago, regulaciones financieras, validaciones antifraude, reintentos automáticos. Extraerlo permite actualizarlo de forma independiente sin afectar el ciclo de despliegue del monolito.

3. **Bajo Acoplamiento con la BD (Bajo):** El modelo `Pago` solo necesita el `orden_id` como referencia externa. No tiene JOINs complejos ni relaciones M2M con el resto del esquema Django. Esto lo hace fácilmente portable a una base de datos propia.

---

## 3. Separación Técnica Lograda

### 3.1 Diagrama de Arquitectura

```mermaid
graph TD
    Cliente["🌐 Cliente (HTTP)"]
    Nginx["⚙️ Nginx :80\n(Proxy Inverso)"]
    Django["🐍 Django :8000\n(Monolito Legacy)\n/api/v1/*"]
    Flask["🧪 Flask :5000\n(Microservicio)\n/api/v2/pagos/*"]
    DBDjango[("💾 SQLite\nDjango")]
    DBFlask[("💾 SQLite\nPagos")]

    Cliente --> Nginx
    Nginx -->|"/api/v1/* y resto"| Django
    Nginx -->|"/api/v2/pagos/*"| Flask
    Django --> DBDjango
    Flask --> DBFlask
```

### 3.2 Estrategia de Enrutamiento Nginx

Las rutas antiguas siguen llegando al monolito sin cambios. La nueva ruta `/api/v2/pagos/` es interceptada por Nginx y derivada al microservicio Flask:

```nginx
# nginx.conf
server {
    listen 80;

    # ── Microservicio Nuevo (estrangulado) ──
    location /api/v2/pagos/ {
        proxy_pass http://flask_pagos:5000;
    }

    # ── Monolito Legacy ──
    location / {
        proxy_pass http://django_web:8000;
    }
}
```

El cliente **nunca cambia su punto de entrada**: todo pasa por `http://localhost:80`. Nginx es transparente.

### 3.3 Base de Datos Desacoplada

| Aspecto | Monolito Django | Microservicio Flask |
|---|---|---|
| Base de datos | SQLite (Django ORM) | SQLite propio (Flask-SQLAlchemy) |
| Tabla `pagos` | Definida en `models.py` Django | Definida en `models.py` Flask |
| Referencia externa | — | `orden_id` (entero sin FK real) |
| Migraciones | `manage.py migrate` | `db.create_all()` al iniciar |

Este diseño implementa el principio de **base de datos por servicio**: cada servicio es dueño de sus datos y no comparte tablas con el otro.

---

## 4. Endpoints del Microservicio Flask

| Método | Ruta | Descripción | Códigos de respuesta |
|---|---|---|---|
| `GET` | `/health` | Health check | 200 |
| `POST` | `/api/v2/pagos/` | Crear nuevo pago | 201, 400, 409, 500 |
| `GET` | `/api/v2/pagos/<id>/` | Consultar pago por ID | 200, 404 |
| `GET` | `/api/v2/pagos/orden/<orden_id>/` | Consultar pago por orden | 200, 404 |
| `PATCH` | `/api/v2/pagos/<id>/aprobar/` | Aprobar pago pendiente | 200, 404, 409, 500 |

### Ejemplo de uso

```bash
# Crear un pago
curl -X POST http://localhost/api/v2/pagos/ \
  -H "Content-Type: application/json" \
  -d '{"orden_id": 1, "monto": 150000, "metodo": "tarjeta"}'

# Respuesta 201
{
  "data": {
    "id": 1,
    "orden_id": 1,
    "monto": 150000.0,
    "metodo": "tarjeta",
    "estado": "pendiente",
    "creado_en": "2026-09-30T18:00:00",
    "aprobado_en": null
  },
  "status": 201
}
```

---

## 5. Impacto Esperado en el Sistema

| Métrica | Antes (Monolito) | Después (Microservicio) |
|---|---|---|
| Tiempo de respuesta `/api/v1/` durante pico de pagos | Degradado (bloqueo del worker) | **Sin impacto** (aislado) |
| Despliegue de nueva lógica de pagos | Requiere redeploy del monolito completo | **Independiente** |
| Escalado horizontal del servicio de pagos | Escala todo el monolito | **Solo el contenedor Flask** |
| Tolerancia a fallos del servicio de pagos | Derribar el monolito completo | **Aislado, no afecta reservas** |

---

## 6. Estructura de Archivos Generados

```
ArqSoftware-Relicta/
├── microservicio_pagos/        ← Nuevo microservicio
│   ├── app.py                  ← API REST Flask (endpoints + manejo errores)
│   ├── models.py               ← Modelo Pago con Flask-SQLAlchemy
│   ├── requirements.txt        ← flask, flask-sqlalchemy, gunicorn
│   └── Dockerfile              ← Imagen Python 3.11-slim
│
├── nginx/
│   └── nginx.conf              ← Bifurcación de tráfico por URL
│
├── Dockerfile                  ← Contenedor del monolito Django
├── docker-compose.yml          ← Orquestación: Django + Flask + Nginx
└── .env.example                ← Variables de entorno documentadas
```

---

## 7. Cómo Levantar el Sistema

```bash
# 1. Configurar variables de entorno
cp .env.example .env

# 2. Construir y levantar todo
docker-compose up --build

# 3. Verificar salud de los servicios
curl http://localhost/nginx-health      # Nginx OK
curl http://localhost/api/v2/pagos/health  # Flask OK
curl http://localhost/admin/            # Django Admin OK
```

---

*Taller 02 — Arquitectura de Software 2026 | Prof. Nicolás Ramírez Vélez*
