# Arquitectura

## Estado actual: monolito distribuido

> ⚠️ **Esto es deuda técnica consciente y está pendiente de refactorizar.**

El sistema se **despliega y compila como una sola unidad**, pero está *pensado* como si
fueran microservicios: cada dominio (`person`, `resource`, `notification`, `report`...)
vive en su módulo Maven con controllers, entidades y servicios propios.

### Qué lo hace un "monolito distribuido" aquí

| Señal | Evidencia en el repo |
|---|---|
| **Compilación acoplada** | `driver-schedule-service` depende de `common`, `person`, `notification`, `socket`, `report` y `resource` a través de dependencias Maven `compile` normales. Todo se empaqueta en **un solo JAR**. |
| **Dominios cruzados** | El módulo `person` depende de `user-api` y `socket`; `notification` depende de `person`; hay referencias directas entre entidades de módulos distintos en tiempo de compilación. |
| **Modelo distribuido sin serlo** | Hay **dos apps** (`service` y `auth`) y **dos bases de datos** separadas, comunicándose por HTTP y compartiendo el secreto JWT — como si fueran servicios independientes, pero sin los mecanismos propios de un sistema distribuido (resiliencia, contratos versionados, observabilidad distribuida). |
| **Spring Modulith declarado pero inactivo** | Existe `spring-modulith-starter-test` y `ArchitectureTests`, pero `modules.verify()` está **comentado**: no hay ninguna barrera que impida el acoplamiento. |
| **Un solo artefacto desplegable** | No hay `Dockerfile`, ni despliegues independientes por módulo, ni pipelines por servicio. |

### Consecuencias prácticas

- No se puede desplegar un módulo sin desplegar todos.
- Cambios en `person` o `resource` obligan a recompilar y redesplegar toda la API.
- La base de datos está compartida por todos los dominios de `driver-schedule-service`
  (mismo esquema `public`, mismas tablas).
- No hay contratos de integración versionados entre módulos: son llamadas Java directas.

### Plan de refactorización (pendiente — hacer a futuro)

**Situación**: existe el plan, **no se ha ejecutado**. Esto es lo que queda por hacer.

```mermaid
timeline
    title Historia de la arquitectura
    Passado : Arquitectura por módulos Maven + Spring Modulith añadido
    Actual : Monolito distribuido, test de arquitectura deshabilitado
    Futuro : Refactorizar hacia módulos desacoplados
```

Líneas de trabajo sugeridas (orden lógico):

1. **Activar la barrera de arquitectura** — descomentar `modules.verify()` en
   `driver-schedule-service/src/test/java/com/kernotec/driverschedule/service/ArchitectureTests.java`
   y hacer que pase. Esto fija el punto de partida real del acoplamiento.
2. **Romper dependencias cruzadas de dominio** — eliminar que `person` dependa de
   `user-api`/`socket` directamente, introduciendo contratos o eventos internos.
3. **Definir límites de módulo reales** — usar `package-info.java` / `@ApplicationModule`
   de Spring Modulith para declarar qué módulos existen y qué pueden exponer.
4. **Desacoplar la base de datos** — asignar esquemas (o bases) por dominio, o al menos
   aislar las tablas por módulo.
5. **Evaluar extracción a servicios** — decidir qué dominios (`auth` ya está separado)
   justifican un despliegue independiente y cuáles se quedan juntos.
6. **Añadir CI/CD** — hoy no hay pipeline; sin él, cualquier refactorización no tiene
   red de seguridad.

> 📌 **Registro**: este plan está documentado pero **no ejecutado**. Cualquier persona
> que lea esto debe asumir que el código sigue siendo un monolito distribuido hasta que
> se complete la refactorización.

---

## Estructura de un módulo (`driver-schedule-service`)

Patrón en capas con un ligero matiz CQRS (comandos separados de las queries):

```mermaid
graph TD
    subgraph "driver-schedule-service"
        REST["rest/controller<br/>(26 controllers, 47 endpoints)"]
        CMD["rest/command + command/<br/>(comandos CQRS vía core-command)"]
        MAP["rest/mapper (MapStruct)<br/>rest/dto"]
        JPA["jpa/entity + jpa/repository<br/>jpa/criteria + jpa/specification"]
        APP["command/request|schedule|trip<br/>(lógica de aplicación)"]
        AUTHZ["authorize/annotation<br/>(@CanCreateRequest, @CanCancelSchedule…)"]
        BUCKET["common/bucket<br/>(LimitRateFilter, BucketService)"]
        SOCK["socket/*SocketHandler<br/>+ socket/*SocketTopic"]
        NOTIF["notification/*PushNotification"]
        RPT["common/service (Voucher…)"]
    end

    REST --> CMD
    REST --> MAP
    CMD --> APP
    APP --> JPA
    APP --> AUTHZ
    APP --> NOTIF
    APP --> SOCK
    REST -.-> BUCKET
    REST --> RPT
```

| Paquete | Responsabilidad |
|---|---|
| `rest/controller` | Exposición HTTP. Sin lógica de negocio. |
| `rest/command` | Comandos REST (reciben request, orquestan). |
| `rest/dto`, `rest/mapper` | Contratos de entrada/salida (MapStruct). |
| `command/*` | Lógica de aplicación (uso de `core-command`). |
| `jpa/*` | Persistencia: entidades, repositorios, specifications, criteria. |
| `authorize/annotation` | Permisos declarativos por método (`@CanReschedule`, `@CanEmergencyTrip`...). |
| `common/bucket` | Rate limiting (Bucket4j + Caffeine). |
| `common/config` | `WebSecurityConfigApp`, `JwtDecoderConfig`, `OpenApi3Config`, `AsyncConfig`. |
| `socket/*` | Handlers y topics STOMP por entidad. |
| `notification/*` | Construcción de payloads de push. |
| `exception/` | Excepciones de dominio. |

---

## Flujos transversales

### 1. Autenticación (JWT)

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as driver-schedule-service (:7801)
    participant A as driver-schedule-auth (:7800)

    C->>A: POST /realms/{realm}/protocol/openid-connect/token
    A-->>C: access_token + refresh_token (JWT firmado)
    C->>S: GET /api/driver-schedule/trips<br/>Authorization: Bearer
    S->>S: JwtDecoderConfig valida firma/issuer (OAUTH2_JWT_SECRET)
    S->>S: authorize/annotation evalúa permiso
    S-->>C: 200 / 401 / 403
    Note over S,A: driver-schedule-service también llama<br/>a auth vía user-api (WebClient, MS_AUTH_*)
```

- **Emisor**: `driver-schedule-auth` (OIDC propio, NO Keycloak).
- **Validador**: `driver-schedule-service` (`spring-boot-starter-oauth2-resource-server`).
- Ambos comparten `OAUTH2_JWT_SECRET`.

### 2. Tiempo real (WebSocket / STOMP)

```mermaid
graph LR
    C[Cliente WS] -->|ws://host:7801/ws-driver-schedule| B[WebSocketBroker<br/>driver-schedule-socket]
    B --> H1[TripSocketHandler]
    B --> H2[ScheduleTransportationSocketHandler]
    B --> H3[TransportationRequestSocketHandler]
    B --> H4[TripEmergencySocketHandler]
    B --> H5[PersonSocketHandler / VehicleSocketHandler / LocationSocketHandler]

    style B fill:#e3f2fd,stroke:#1565c0
```

| Prefijo | Uso |
|---|---|
| `/topic` | Broadcast (todos los suscritos). |
| `/app` | Mensajes de cliente hacia el servidor. |
| `/queue` | Cola privada. |
| `/user` | Destino por usuario. |
| Endpoint | `/ws-driver-schedule` |

### 3. Notificaciones push (FCM)

```mermaid
graph TD
    EV[Evento de dominio<br/>nueva solicitud / asignación / emergencia] --> P["notification/*PushNotification<br/>(service)"]
    P --> ORC[NotificationOrchestrator<br/>driver-schedule-notification]
    ORC --> F1[AllDriversStrategy]
    ORC --> F2[AllSchedulersStrategy]
    ORC --> F3[SomeUsersStrategy]
    ORC --> F4[OnlyUserStrategy]
    ORC --> F5[AllApplicantsStrategy]
    F1 & F2 & F3 & F4 & F5 --> H[FirebaseHandler<br/>FirebaseMessaging]
    H --> FCM[(Firebase Cloud Messaging)]
    FCM --> M[Dispositivo móvil / web]
    ORC --> LOG[NotificationLog + PersonNotification]
```

### 4. Reportes

```mermaid
graph LR
    R[POST /api/driver-schedule/reports/...] --> RS[ReportService<br/>driver-schedule-report]
    RS --> PDF[JasperReports<br/>PDF]
    RS --> XLS[Apache POI<br/>Excel]
    PDF --> JRXML["MyReports/*.jrxml<br/>(9 plantillas)"]
    PDF --> V[Voucher PDF<br/>solicitud / programación]
```

### 5. Rate limiting

```mermaid
graph TD
    REQ[Petición entrante] --> F["Filter<br/>LimitRateFilter / ThrottlingFilter"]
    F --> BS["BucketService / RateLimitService"]
    BS --> CA["Caffeine Cache<br/>(bucket por cliente, 60 min)"]
    CA --> B4["Bucket4j<br/>token bucket"]
    B4 -->|tiene tokens| OK[Pasa al controller]
    B4 -->|sin tokens| RC[429 Too Many Requests]
```

Hay **dos** implementaciones paralelas: una en `driver-schedule-service` y otra
independiente en `driver-schedule-auth`.

---

## Modelo de datos

Fuente de verdad: changelogs de **Liquibase** (Hibernate solo valida, `ddl-auto: validate`).

- `driver-schedule-service/src/main/resources/db/changelog/db.changelog-master.xml` (~63 changelogs + seeds).
- `driver-schedule-auth/src/main/resources/db/changelog/db.changelog-master.xml` (realms, clients, roles, scopes).

### Diagramas ER

| Diagrama | Archivo |
|---|---|
| Personas | [`driver-schedule-service/docs/person.png`](../driver-schedule-service/docs/person.png) |
| Motivos | [`driver-schedule-service/docs/reason.png`](../driver-schedule-service/docs/reason.png) |
| Programación de transporte | [`driver-schedule-service/docs/schedule-transportation.png`](../driver-schedule-service/docs/schedule-transportation.png) |
| Solicitud de transporte | [`driver-schedule-service/docs/transportation-request.png`](../driver-schedule-service/docs/transportation-request.png) |
| Viajes | [`driver-schedule-service/docs/trip.png`](../driver-schedule-service/docs/trip.png) |

(Fuentes editables `.excalidraw` en el mismo directorio.)

---

## Mapa de despliegue

```mermaid
graph TB
    subgraph "Clientes"
        WEB[Frontend web]
        MOB[App móvil]
    end

    subgraph "Máquina local / servidor"
        AUTH["driver-schedule-auth<br/>:7800<br/>JWT + OIDC"]
        SVC["driver-schedule-service<br/>:7801<br/>API operativa"]
        DB1[("PostgreSQL auth<br/>:5541")]
        DB2[("PostgreSQL app<br/>:5540")]
    end

    subgraph "Externo"
        FCM[(Firebase FCM)]
        NEXUS[(Nexus kernotec<br/>build time)]
    end

    WEB -->|HTTPS| SVC
    WEB -->|"login, CORS"| AUTH
    MOB -->|push| FCM
    SVC -->|validar JWT| AUTH
    SVC -->|"user-api (WebClient)"| AUTH
    SVC -->|"Liquibase + JPA"| DB2
    AUTH -->|"Liquibase + JPA"| DB1
    SVC -->|notificaciones| FCM
    MOB <-->|"WebSocket /ws-driver-schedule"| SVC
    NEXUS -.->|"core-boot-3, core-*"| BUILD

    style SVC fill:#e8f5e9,stroke:#2e7d32
    style AUTH fill:#e8f5e9,stroke:#2e7d32
```

---

## Resumen de deuda técnica

| # | Ímpago | Impacto |
|---|---|---|
| 1 | **Refactorización del monolito distribuido** | Alto — mantenibilidad y despliegues independientes. **Pendiente, debe hacerse a futuro.** |
| 2 | Sin CI/CD | Alto — sin red de seguridad para ningún cambio. |
| 3 | `modules.verify()` comentado | Medio — sin barrera de arquitectura efectiva. |
| 4 | 37 tests unitarios / ~800 clases | Medio — cobertura mínima. |
| 5 | Typo `OATH2_JWT_REFRESH_TOKEN_SECURE` | Bajo — variable de entorno ignorada. |
| 6 | `local.env` sin carga automatizada | Bajo — fricción al levantar en local. |
