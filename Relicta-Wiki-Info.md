# Implementación del Patrón Creacional

## Módulo: Gestión de Reservas (Relicta / ColeccionArte)

### Problema

El flujo de **crear una reserva** (apartado de una pieza de edición limitada mediante
el pago de un anticipo) mezclaba en un solo lugar: la validación de datos del request,
las reglas de negocio (disponibilidad de stock, campos obligatorios) y el envío de la
notificación al comprador. Esto violaba SOLID (la vista tenía más de una razón para
cambiar) y dificultaba las pruebas, ya que no se podía construir ni validar una
`Reserva` sin pasar por Django y sin enviar un correo real.

### Solución Arquitectónica

Se dividió el flujo en 3 capas, cada una con una única responsabilidad:

- **Capa de Interfaz — `CrearReservaView`** (`reservas/views.py`)
  Vista basada en clase (CBV). Su única función es leer los parámetros del
  `request.POST`, invocar a `ReservaService.crear_reserva()` y traducir el resultado
  (o el `ValueError`) a una respuesta `JsonResponse`. No contiene lógica de negocio.

- **Capa de Aplicación — `ReservaService`** (`reservas/services.py`)
  Orquesta el caso de uso: pide al `ReservaBuilder` que construya y valide la reserva,
  la persiste con `.save()` y delega la notificación al objeto devuelto por
  `NotificadorFactory`. El notificador se inyecta por constructor
  (Inyección de Dependencias), lo que permite reemplazarlo fácilmente en tests.

- **Capa de Dominio — Patrones Creacionales**
  - **Builder** — `ReservaBuilder` (`reservas/domain/reserva_builder.py`): construye
    la `Reserva` paso a paso mediante una interfaz fluida
    (`.para_usuario().para_producto().con_fecha_limite().con_anticipo().build()`).
    En `build()` valida que existan usuario, producto, fecha y anticipo, y verifica
    disponibilidad de stock con `producto.validar_stock(1)` antes de crear el objeto.
    Si alguna validación falla, lanza `ValueError` — la reserva nunca queda en un
    estado inválido.
  - **Factory** — `NotificadorFactory` (`reservas/infra/notificador_factory.py`):
    decide en tiempo de ejecución qué implementación de notificador entregar.
    Si la variable de entorno `ENV_TYPE=PROD`, devuelve `NotificadorEmailReal`
    (enviaría el correo por un proveedor real, ej. SendGrid). En cualquier otro caso
    (desarrollo/tests) devuelve `NotificadorConsola`, que solo imprime la
    confirmación. Ambas implementan la misma interfaz `NotificadorBase`, por lo que
    `ReservaService` no necesita saber cuál está usando.

### Diagrama de clases

```mermaid
classDiagram
    class CrearReservaView {
        +post(request)
    }
    class ReservaService {
        -notificador
        +crear_reserva(datos)
    }
    class ReservaBuilder {
        -usuario
        -producto
        -fecha_limite
        -monto_anticipo
        +para_usuario(u)
        +para_producto(p)
        +con_fecha_limite(f)
        +con_anticipo(m)
        +build()
    }
    class NotificadorFactory {
        +crear()$
    }
    class NotificadorBase {
        <<interface>>
        +enviar_confirmacion(reserva)
    }
    class NotificadorEmailReal
    class NotificadorConsola
    class Reserva

    CrearReservaView --> ReservaService : delega
    ReservaService --> ReservaBuilder : usa
    ReservaService --> NotificadorFactory : usa
    ReservaService --> Reserva : guarda
    ReservaBuilder --> Reserva : construye
    NotificadorFactory ..> NotificadorBase : crea
    NotificadorEmailReal --|> NotificadorBase
    NotificadorConsola --|> NotificadorBase
```

### Snippet clave

```python
# services.py
class ReservaService:
    def __init__(self, notificador=None):
        self.notificador = notificador or NotificadorFactory.crear()

    def crear_reserva(self, datos):
        reserva = (
            ReservaBuilder()
            .para_usuario(datos["usuario"])
            .para_producto(datos["producto"])
            .con_fecha_limite(datos["fecha_limite"])
            .con_anticipo(datos["monto_anticipo"])
            .build()
        )
        reserva.save()
        self.notificador.enviar_confirmacion(reserva)
        return reserva
```

### Decisiones de diseño

- **Por qué Builder y no el constructor de Django directamente:** una `Reserva`
  requiere varias validaciones cruzadas (stock, fecha, anticipo) antes de ser válida.
  El Builder centraliza esas reglas en un solo lugar y garantiza que nunca se cree
  un objeto en un estado inconsistente.
- **Por qué Factory para el notificador:** permite alternar entre un envío real de
  correo y una simulación en consola sin tocar el `ReservaService`, solo cambiando
  `ENV_TYPE`. Esto facilita pruebas locales y de CI sin depender de un proveedor
  externo de email.
- **Por qué Inyección de Dependencias en el Service:** al recibir el `notificador`
  como parámetro opcional del constructor, se puede inyectar un mock en los tests
  unitarios sin necesidad de variables de entorno.
