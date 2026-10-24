# Documentación — kerno-schedule-api

Este directorio contiene la documentación completa del proyecto. Está pensada para que
cualquier persona pueda entender, levantar y configurar el sistema sin necesidad de
explicaciones previas.

## Qué es el proyecto

API en Java/Spring Boot para **gestionar y agendar transporte**: personas, vehículos,
solicitudes de transporte, programaciones, viajes, emergencias, notificaciones push y
reportes.

> **Arquitectura actual**: es un **monolito distribuido**. El código está dividido en
> módulos Maven y compilan como un solo artefacto desplegable, pero los módulos están
> fuertemente acoplados entre sí (dependencias cruzadas de dominio a dominio), lo que
> hace difícil extraerlos de forma independiente. Existe el plan de refactorizarlo a
> una arquitectura desacoplada; **eso está pendiente y debe hacerse a futuro**.
> Ver [architecture.md](architecture.md#estado-actual-monolito-distribuido).

## Mapa de la documentación

| Documento | Cuándo leerlo |
|---|---|
| [01-overview.md](01-overview.md) | Quiero entender **qué hace** el proyecto, su estado actual y sus módulos. |
| [02-technologies.md](02-technologies.md) | Quiero saber **con qué está hecho**, versiones exactas y para qué sirve cada tecnología aquí. |
| [03-getting-started.md](03-getting-started.md) | Quiero **levantar el proyecto** en local desde cero. |
| [04-environment-variables.md](04-environment-variables.md) | Necesito el **significado de cada variable de entorno**. |
| [architecture.md](architecture.md) | Quiero profundizar en la **estructura interna**, los flujos y la deuda técnica. |

## Orden recomendado para alguien nuevo

1. [01-overview.md](01-overview.md) — contexto y estado actual.
2. [02-technologies.md](02-technologies.md) — stack y versiones.
3. [03-getting-started.md](03-getting-started.md) — levantarlo en local.
4. [04-environment-variables.md](04-environment-variables.md) — configuración.
5. [architecture.md](architecture.md) — detalles de diseño.

## Diagramas de base de datos

Los diagramas ER (entidad-relación) viven fuera de este directorio, en
[`driver-schedule-service/docs/`](../driver-schedule-service/docs/):

- [person.png](../driver-schedule-service/docs/person.png)
- [reason.png](../driver-schedule-service/docs/reason.png)
- [schedule-transportation.png](../driver-schedule-service/docs/schedule-transportation.png)
- [transportation-request.png](../driver-schedule-service/docs/transportation-request.png)
- [trip.png](../driver-schedule-service/docs/trip.png)
