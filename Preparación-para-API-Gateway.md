# Visión de Escalabilidad: Preparación para API Gateway

El sistema está diseñado para poder colocarse detrás de un API Gateway sin
necesidad de refactorización mayor, por las siguientes razones:

## 1. Contrato HTTP explícito y estandarizado
Cada endpoint expone entrada/salida definidas por Serializers (no por objetos
internos de Django). Un Gateway puede enrutar, transformar o versionar estas
rutas sin conocer el modelo de datos interno.

## 2. Códigos de estado HTTP semánticamente correctos
El uso correcto de 201/400/404/409 permite que un Gateway (o cualquier cliente,
incluido un frontend distinto) tome decisiones de reintento, cacheo o manejo de
errores basándose únicamente en el protocolo HTTP estándar, sin lógica adicional.

## 3. Desacoplamiento vía Service Layer
Como toda la lógica de negocio vive en `services.py` y no en las vistas, sería
posible exponer el mismo `ReservaService` a través de otro protocolo (por ejemplo,
un consumidor de eventos o gRPC) sin duplicar reglas de negocio — el Gateway
o la vía de entrada cambia, el núcleo de negocio no.

## 4. Cada app de Django es un candidato natural a microservicio
La separación en apps (`reservas/`, y futuras como `pagos/`, `usuarios/`) sigue
las fronteras de dominio identificadas en el diagrama de clases original
(módulo Ventas vs. módulo Logística/Inventario). Si el sistema creciera, cada
app podría extraerse a un servicio independiente, y el Gateway se encargaría de
enrutar `/api/reservas/*`, `/api/pagos/*`, etc. hacia el servicio correspondiente.

## 5. Independencia de infraestructura externa
Gracias al patrón Factory (`NotificadorFactory`), las integraciones externas
están aisladas en `infra/`. Un Gateway o balanceador puede enrutar tráfico sin
preocuparse por qué proveedor de notificaciones o pagos está activo detrás —
esa decisión ya está encapsulada y es intercambiable vía variables de entorno
(`ENV_TYPE`).