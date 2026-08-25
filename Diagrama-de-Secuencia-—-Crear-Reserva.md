# Diagrama de Secuencia: Crear Reserva

La funcionalidad más compleja implementada es **Crear Reserva**, porque integra:
validación de stock, construcción de una entidad con reglas (Builder), y notificación
desacoplada mediante un mecanismo intercambiable (Factory).

<img width="2400" height="1837" alt="secuencia_crear_reserva" src="https://github.com/user-attachments/assets/53dac703-e0a8-4f5a-b5ae-0d3ccf7cf787" />

## Paso a paso

1. El cliente hace `POST /api/reservas/crear/` con el JSON de la reserva.
2. `CrearReservaView` (APIView) valida el payload con `ReservaInputSerializer`.
3. La vista delega en `ReservaService.crear_reserva()`.
4. El servicio usa `ReservaBuilder` para construir la `Reserva`, validando disponibilidad
   de stock antes de permitir `.build()`.
5. Si la construcción es válida, se guarda (`reserva.save()`).
6. El servicio obtiene el notificador correcto vía `NotificadorFactory.crear()`
   (consola en DEV, email real en PROD según `ENV_TYPE`).
7. Se llama a `enviar_confirmacion()`.
8. La vista serializa la reserva con `ReservaOutputSerializer` y responde `201 Created`.

## Manejo de errores

| Escenario | Código HTTP | Origen |
|---|---|---|
| Payload inválido o incompleto | 400 | `ReservaInputSerializer` |
| Producto o usuario inexistente | 404 | `get_object_or_404` en la vista |
| Producto sin stock disponible | 409 | `ValueError` lanzado en `ReservaBuilder.build()` |