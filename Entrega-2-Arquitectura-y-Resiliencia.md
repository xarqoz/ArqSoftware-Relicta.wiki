# Entrega 2 — Arquitectura, Integración y Resiliencia

Evolución del ecosistema híbrido: microservicios, API Gateway, comunicación
asíncrona, integraciones externas e internacionalización.

## 1. Diagrama de la Nueva Arquitectura

```mermaid
graph TD
    subgraph AWS["☁️ AWS Academy — EC2"]
        subgraph Docker["🐳 Docker Compose"]
            Nginx["⚙️ Nginx<br/>API Gateway :80"]
            Django["🐍 Django<br/>Monolito :8000<br/>/ y /api/v1/"]
            Flask["🧪 Flask<br/>Microservicio Pagos :5000<br/>/api/v2/pagos/"]
            Redis[("🔴 Redis<br/>Message Broker")]
            Celery["⚙️ Celery Worker"]
            DBDjango[("💾 SQLite Django")]
            DBFlask[("💾 SQLite Pagos")]
        end
    end

    Cliente["🌐 Cliente"]
    Aliado["🤝 API Aliado"]
    Tercero["🔌 API Terceros<br/>(open.er-api.com)"]

    Cliente -->|HTTP :8080| Nginx
    Nginx -->|"/ y /api/v1/"| Django
    Nginx -->|"/api/v2/pagos/"| Flask
    Nginx -->|"/static/"| Django
    Django --> DBDjango
    Flask --> DBFlask
    Django -->|encola| Redis
    Redis -->|entrega| Celery
    Celery --> DBDjango
    Django -->|consume| Aliado
    Django -->|Adapter| Tercero
```

## 2. Servicios de Integración

| Servicio | Endpoint | Descripción |
|---|---|---|
| Servicio a Proveer | `GET /api/v1/info/` | JSON con métricas y metadatos del sistema (lo consume el aliado) |
| Servicio a Consumir | `GET /api/v1/aliado/` | Consume la API del equipo aliado y normaliza la respuesta |
| API Terceros (Adapter) | `GET /api/v1/conversion/` | Conversión de moneda vía Patrón Adapter |
| Tarea async (reporte) | `POST /api/v1/tareas/reporte/` | Encola un reporte en Celery |
| Tarea async (notif.) | `POST /api/v1/tareas/notificacion/` | Encola una notificación en Celery |

## 3. Patrón Adapter (Inversión de Dependencias)

El dominio depende de la **abstracción** `TasaCambioPort`, no de la API concreta:

```
TasaCambioPort (interfaz)  ◄─── Vista / Dominio
     ▲
     │ implementa
ExchangeRateApiAdapter ──► open.er-api.com   (traduce el formato externo)
StubTasaCambioAdapter  ──► tasas fijas        (fallback si la API falla)
```

**Beneficios:** cambiar de proveedor sin tocar el dominio, testear con el stub,
y resiliencia (si la API externa falla, degrada al fallback automáticamente).

## 4. Comunicación Asíncrona (Message Broker)

```
Usuario → Django (POST /api/v1/tareas/reporte/)
             │  .delay()  → responde 202 ACCEPTED de inmediato
             ▼
          Redis (broker) → Celery Worker → procesa en segundo plano
```

Evita bloquear el hilo de Django en procesos pesados (reportes, notificaciones).

## 5. Internacionalización (i18n)

- Bilingüe **Español / Inglés** con `gettext`.
- Sin texto quemado: toda la UI usa `{% trans %}` / `gettext`.
- Traducciones en `locale/<lang>/LC_MESSAGES/django.po` (+ `.mo`).
- Selector de idioma en la barra superior.

## 6. Frontend Interactivo

Dashboard en `/` con:
- Métricas animadas (contadores), diagrama de arquitectura visual.
- Paneles interactivos que invocan cada servicio vía fetch y muestran el JSON.
- Conversión de moneda en vivo, disparo de tareas async, toasts de estado.
- Tema oscuro con glassmorphism, animaciones de aparición y diseño responsive.

## 7. Despliegue en AWS Academy (EC2)

```bash
git clone <repo> && cd ArqSoftware-Relicta
cp .env.example .env
# Ajustar con la IP elástica:
#   DJANGO_CSRF_TRUSTED_ORIGINS=http://<IP_ELASTICA>:8080
docker compose up --build -d
```

Abrir el **puerto 8080** en el *Security Group* y acceder en `http://<IP_ELASTICA>:8080`.

---

*Arquitectura de Software 2026 · Entrega 2*
