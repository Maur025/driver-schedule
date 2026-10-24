# 1. Estado actual del proyecto

## Propósito

**kerno-schedule-api** es la API backend de un sistema de **gestión y agendamiento de
transporte**. Coordina el ciclo completo de una necesidad de transporte:

- una **persona** solicita ser transportada (**solicitud de transporte**),
- un planificador la convierte en una **programación de transporte** (fecha, ruta,
  vehículo y conductor asignados),
- de la programación nacen **viajes** que el conductor ejecuta,
- durante el viaje pueden ocurrir **emergencias** que deben gestionarse,
- en paralelo se envían **notificaciones push** y se generan **reportes/vouchers**,
- y todo queda auditado en **logs de entidad** con sus respectivos **estados**.

La API se expone bajo el prefijo global **`/api/driver-schedule`** y publica
documentación OpenAPI/Swagger por cada aplicación.

## Estado general

| Aspecto | Estado actual |
|---|---|
| Rama activa | `develop` |
| Último commit | 11/06/2026 — *feat: update voucher util dependency* |
| Compilación | Maven multi-módulo, Java 17 |
| Aplicaciones desplegables | 2 (`driver-schedule-service`, `driver-schedule-auth`) |
| Módulos Maven | 10 |
| Controllers REST | 47 |
| Tests | 37 tests unitarios en un solo módulo; sin tests de integración |
| CI/CD | **No hay** (sin GitHub Actions, Jenkinsfile ni Dockerfile) |
| Migraciones de BD | Liquibase, activo en ambas aplicaciones |
| Documentación | Este directorio `docs/` + README raíz + diagramas ER PNG |

> **Advertencia de arquitectura**: el sistema es actualmente un **monolito
> distribuido**. Está pendiente una refactorización para desacoplar los módulos.
> Ver [architecture.md](architecture.md#estado-actual-monolito-distribuido).

## Las dos aplicaciones

El proyecto compila en **dos aplicaciones Spring Boot independientes** que se ejecutan
en paralelo y se comunican por HTTP:

| Aplicación | Main class | Puerto | Responsabilidad |
|---|---|---|---|
| `driver-schedule-service` | `com.kernotec.driverschedule.service.DriverScheduleServiceApplication` | `7801` | API operativa: todo el dominio de scheduling. |
| `driver-schedule-auth` | `com.kernotec.driverscheduleauth.DriverScheduleAuthApplication` | `7800` | Servidor de autenticación propio (OIDC + JWT). |

`driver-schedule-service` **depende de** `driver-schedule-auth` para validar tokens y
gestionar usuarios; si auth no está levantado, la API principal no puede autenticar
peticiones.

## Módulos Maven

```
driver-schedule (pom raíz)
├── driver-schedule-bom            Solo BOM: centraliza versiones de dependencias.
├── driver-schedule-common         Base compartida: respuestas REST/HATEOAS/WebSocket,
│                                  seguridad, auditoría, CSV, excepciones.
├── driver-schedule-user-api       Cliente HTTP (WebClient) hacia el módulo auth para
│                                  crear/actualizar usuarios.
├── driver-schedule-socket         Infraestructura WebSocket/STOMP (broker, interceptores).
├── driver-schedule-person         Dominio "persona": Person, Contact, PersonType, etc.
├── driver-schedule-resource       Dominio "recurso/catálogo": Vehicle, Location, Reason,
│                                  Observation, etc.
├── driver-schedule-notification   Notificaciones push (Firebase FCM) y sus campañas/logs.
├── driver-schedule-report         Exportación de reportes: PDF (JasperReports) y Excel (POI).
├── driver-schedule-service        ⭐ API principal: scheduling (requests, schedules, trips,
│                                  emergencies) + composición de todos los módulos.
└── driver-schedule-auth           Servidor de autenticación: realms, users, roles, JWT.
```

### Dependencias entre módulos

```mermaid
graph TD
    service[driver-schedule-service<br/>API principal]
    auth[driver-schedule-auth<br/>Auth server]
    notification[notification]
    person[person]
    resource[resource]
    report[report]
    userapi[user-api]
    socket[socket]
    common[common]
    bom[bom]

    service --> common
    service --> person
    service --> notification
    service --> socket
    service --> report
    service --> resource

    notification --> common
    notification --> person
    person --> common
    person --> userapi
    person --> socket
    resource --> common
    resource --> socket
    report --> common
    userapi --> common
    socket --> common

    classDef app fill:#e8f5e9,stroke:#2e7d32
    classDef lib fill:#e3f2fd,stroke:#1565c0
    class service,auth app
    class common,socket,person,resource,notification,report,userapi,bom lib
```

`driver-schedule-auth` **no aparece en el grafo de dependencias porque no tiene ninguna**:
es la única aplicación autosuficiente (no depende de ningún otro módulo del proyecto).

## Dominio principal: el ciclo de vida

Todo el dominio de scheduling vive en `driver-schedule-service`, paquete
`com.kernotec.driverschedule.service.scheduling`.

```mermaid
stateDiagram-v2
    [*] --> TransportationRequest: persona solicita transporte
    TransportationRequest --> TransportationRequestState: aceptada / rechazada / cancelada
    TransportationRequest --> ScheduleTransportation: planificador programa
    ScheduleTransportation --> ScheduleTransportationState: programada / cancelada / reprogramada / finalizada
    ScheduleTransportation --> TripAssignment: asigna conductor + vehículo
    TripAssignment --> Trip: comienza el viaje
    Trip --> TripState: en curso / finalizado
    Trip --> TripEmergency: incidente reportado
    TripEmergency --> TripEmergencyState: atendida / rechazada
    Trip --> [*]: viaje finalizado
```

### Entidades de dominio clave

| Entidad | Módulo | Rol |
|---|---|---|
| `TransportationRequest` | service | Solicitud de transporte de una o varias personas. |
| `ScheduleTransportation` | service | Programación: fecha, origen/destino, vehículo y conductor. |
| `TripAssignment` | service | Asignación concreta de conductor/vehículo a una programación. |
| `Trip` | service | Ejecución real de un trayecto. |
| `TripEmergency` | service | Emergencia reportada durante un viaje. |
| `Person` | person | Persona (solicitante, conductor, planificador). |
| `Vehicle` / `Location` | resource | Catálogos de recursos. |
| `Reason` / `Observation` | resource | Catálogos motivos y observaciones. |
| `Notification*` | notification | Configuración, campañas y logs de notificaciones. |

Cada entidad de ciclo de vida tiene su tabla de **estados** y sus tablas de **motivos**
(`CancelReason`, `RejectReason`, `RescheduleReason`, `EmergencyReason`...), todas
sembradas por Liquibase.

> Los diagramas ER completos están en
> [`driver-schedule-service/docs/`](../driver-schedule-service/docs/).

## Superficie API

Prefijo global: **`/api/driver-schedule`**
(definido en `driver-schedule-common/src/main/java/com/kernotec/driverschedule/common/rest/ApiSpec.java`).

### `driver-schedule-service` (26 controllers)

| Recurso | Rutas principales |
|---|---|
| Solicitudes | `GET/POST /transportation-requests`, `POST /transportation-requests/filter`, `POST /{id}/rejected`, `POST /{id}/cancelled`, `GET /{id}/voucher` |
| Programaciones | `GET /schedule-transportations`, `POST /schedule-transportations/search`, `GET /{id}`, `PATCH /{id}/rescheduled`, `POST /{id}/cancelled`, `POST /{id}/assignments`, `POST /{id}/finalized`, `GET /{id}/voucher` |
| Viajes | `GET/POST /trips`, `POST /trips/search`, `PATCH /trips/{id}`, `POST /trips/{id}/finalized`, `POST /trips/{id}/emergency-reported`, `GET /trips/current` |
| Ciclo de vida | `/trip-assignments`, `/trip-logs`, `/trip-observations`, `/trip-states`, `/trip-emergencies`, `/trip-emergency-logs`, `/trip-emergency-states` |
| Catálogos de motivos | `/cancel-reasons`, `/reschedule-reasons`, `/reject-reasons`, `/emergency-reasons`, `/emergency-responses`, `/emergency-response-types`, `/emergency-reject-reasons` |
| Auditoría | `/schedule-transportation-logs`, `/schedule-transportation-states`, `/transportation-request-logs`, `/transportation-request-states`, `/request-coords` |
| Reportes | `POST /reports/transportation-requests/report` (PDF), `POST /reports/transportation-requests/report/excel`, `POST /reports/schedule-transportation/report` |
| Disponibilidad | `AvailabilityPersonController`, `AvailabilityVehicleController` |

### `driver-schedule-person` (5 controllers)

`/persons`, `/contacts`, `/contact-categories`, `/person-types`, `/label-types`

### `driver-schedule-resource` (8 controllers)

`/vehicles`, `/vehicle-types`, `/locations`, `/place-categories`, `/reasons`,
`/reason-types`, `/observations`, `/observation-types`

### `driver-schedule-notification` (2 controllers)

`/notification-configurations`, `/person-notifications`

### `driver-schedule-auth` (6 controllers)

Base `/realms`:

- `GET /.well-known/openid-configuration`
- `GET /realms/{realm}/protocol/openid-connect/*` (endpoints OIDC: jwks, token, userinfo)
- `/realms/{realm}/users`, `/roles`, `/account`

### Documentación interactiva

| App | Swagger UI |
|---|---|
| Service | <http://localhost:7801/driver-schedule-service/swagger-ui.html> |
| Auth | <http://localhost:7800/driver-schedule-auth/swagger-ui.html> |

## Calidad y deuda técnica

### Tests

Solo existe `src/test` en `driver-schedule-service` (4 clases, 37 tests):

| Archivo | Tipo |
|---|---|
| `ArchitectureTests.java` | Test de arquitectura Spring Modulith — **la verificación `modules.verify()` está comentada**, por lo que no valida nada hoy. |
| `VoucherCommonServiceTest.java` | Unitario (JUnit 5 + Mockito), 28 tests. |
| `CodeGeneratorUtilTest.java` | Unitario, 5 tests. |
| `ZonedDateTimeUtilTest.java` | Unitario, 3 tests. |

No hay tests de integración, tests E2E, ni tests en los demás 9 módulos.

### Pendientes conocidos

1. **Refactorización del monolito distribuido** — planificada, **no ejecutada**. Debe
   hacerse a futuro. Detalles en [architecture.md](architecture.md#estado-actual-monolito-distribuido).
2. **CI/CD ausente** — no hay pipeline de build/test/despliegue en el repo.
3. **Test de arquitectura deshabilitado** — `modules.verify()` comentado.
4. **Cobertura de tests muy baja** — 4 clases sobre ~800 archivos Java.
5. **Typo en variable de entorno** — `driver-schedule-auth/src/main/resources/application.yml:96`
   lee `OATH2_JWT_REFRESH_TOKEN_SECURE` en lugar de `OAUTH2_JWT_REFRESH_TOKEN_SECURE`.
   Documentado en [04-environment-variables.md](04-environment-variables.md#observaciones).
6. **`local.env` sin carga automatizada** — no hay script ni plugin que lo importe;
   hay que cargarlo manualmente (ver [03-getting-started.md](03-getting-started.md)).
