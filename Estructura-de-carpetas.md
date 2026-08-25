# Justificación de la Estructura de Carpetas

## Estructura general

relicta/ → Configuración del proyecto (settings, urls raíz, wsgi/asgi)

reservas/ → App de dominio: Reservas, Órdenes, Pagos, Productos

├── domain/ → Lógica pura de construcción de entidades (Builder)

├── infra/ → Dependencias externas e integraciones (Factory)

├── models.py → Entidades de dominio (persistencia + validaciones mínimas)

├── serializers.py → Contratos de entrada/salida de la API (DRF)

├── services.py → Orquestación de reglas de negocio (Service Layer)

├── views.py → Capa de presentación (APIView, sin lógica de negocio)

└── urls.py → Rutas propias de la app


## Por qué esta separación

- **`relicta/` vs. `reservas/`**: separamos la configuración del proyecto (Django settings) de la lógica de negocio (la app). Esto permite, a futuro, agregar más apps (`pagos/`, `usuarios/`) sin tocar la configuración central.

- **`domain/`**: aquí vive el `ReservaBuilder`. Esta capa no depende de Django ni de infraestructura externa — solo construye objetos válidos del dominio. Es la capa más estable y la más fácil de testear de forma aislada.

- **`infra/`**: aquí vive el `NotificadorFactory`. Agrupamos todo lo que representa una dependencia externa o intercambiable (notificaciones, pasarelas de pago, generadores de reportes). Si mañana cambiamos de SendGrid a otro proveedor, el cambio queda contenido en esta carpeta.

- **`services.py`**: es el único lugar donde se orquesta el flujo de negocio completo. Ninguna vista ni serializer contiene lógica — solo el service la conoce. Esto cumple el Principio de Responsabilidad Única (SRP): cada clase tiene una sola razón para cambiar.

- **`serializers.py` separado de `models.py`**: los serializers son el contrato de la API (lo que entra/sale por HTTP), mientras que los models representan el dominio persistido. Mantenerlos separados evita que cambios en la API obliguen a cambiar el modelo de datos, y viceversa.

- **`views.py` como capa delgada**: las views (`APIView`) solo hacen tres cosas: validar entrada con el serializer, llamar al service, y mapear el resultado (o la excepción) a un código HTTP. Nunca contienen cálculos, validaciones de inventario, ni reglas de negocio.