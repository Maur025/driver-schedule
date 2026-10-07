# kerno-schedule-api

API en Java/Spring Boot para la **gestión y agendamiento de transporte**: personas,
vehículos, solicitudes de transporte, programaciones, viajes, emergencias, notificaciones
push y reportes.

> **Arquitectura actual**: es un **monolito distribuido** — el código está dividido en
> módulos Maven pero compila como un solo artefacto acoplado. Existe el plan de
> refactorizarlo hacia una arquitectura desacoplada; **está pendiente y debe hacerse a
> futuro**. Detalles en [docs/architecture.md](docs/architecture.md#estado-actual-monolito-distribuido).

## 📚 Documentación

La documentación completa está en **[`docs/`](docs/README.md)**:

| Documento | Contenido |
|---|---|
| [Estado actual](docs/01-overview.md) | Qué hace el proyecto, módulos, dominio, endpoints y calidad. |
| [Tecnologías y versiones](docs/02-technologies.md) | Stack completo con versiones exactas, propósito de cada tecnología y enlaces oficiales. |
| [Cómo levantar el proyecto](docs/03-getting-started.md) | Guía paso a paso desde cero, incluyendo troubleshooting. |
| [Variables de entorno](docs/04-environment-variables.md) | Todas las variables: propósito, default, obligatoriedad y dónde se consumen. |
| [Arquitectura](docs/architecture.md) | Estructura interna, flujos (auth, WebSocket, FCM, reportes) y deuda técnica. |

## Stack resumido

Java 17 · Maven · Spring Boot 3.1.2 · Spring Modulith · PostgreSQL 12 · Liquibase ·
OAuth2/JWT · WebSocket (STOMP) · Firebase FCM · JasperReports · springdoc-openapi

## Quickstart

```bash
# 1. Prerrequisitos: SDKMAN (java 17 / maven 3.9), Docker y acceso a registry.kernotec.com
git clone git@github.com:KernoTec/kerno-schedule-api.git
cd kerno-schedule-api

# 2. Compilar
mvn clean install

# 3. Levantar las 2 bases de datos (puertos 5540 y 5541)
docker network create compose-net   # red external, solo la primera vez
cd compose/database/app  && docker-compose up -d && cd -
cd compose/database/auth && docker-compose up -d && cd -

# 4. Variables de entorno
cp local.env.example local.env
set -a && source local.env && set +a

# 5. Arrancar (primero auth, luego service)
#    Opción terminal:
mvn -pl driver-schedule-auth spring-boot:run        # :7800
mvn -pl driver-schedule-service spring-boot:run     # :7801
#    Opción IDE: ejecutar DriverScheduleAuthApplication y luego DriverScheduleServiceApplication
```

### URLs

| Servicio | URL |
|---|---|
| Swagger UI (service) | <http://localhost:7801/driver-schedule-service/swagger-ui.html> |
| Swagger UI (auth) | <http://localhost:7800/driver-schedule-auth/swagger-ui.html> |
| API base | `http://localhost:7801/api/driver-schedule/...` |
| OIDC discovery | <http://localhost:7800/.well-known/openid-configuration> |
| WebSocket | `ws://localhost:7801/ws-driver-schedule` |

> Guía completa y solución de problemas: [docs/03-getting-started.md](docs/03-getting-started.md).

## Estructura del proyecto

```text
kerno-schedule-api/
├── docs/                          ← documentación completa
├── compose/database/{app,auth}    ← 2 instancias PostgreSQL (5540 / 5541)
├── driver-schedule-bom            ← BOM: versiones de dependencias
├── driver-schedule-common         ← base compartida (REST/HATEOAS/WS)
├── driver-schedule-user-api       ← cliente HTTP hacia el auth
├── driver-schedule-socket         ← infraestructura WebSocket/STOMP
├── driver-schedule-person         ← dominio personas
├── driver-schedule-resource       ← dominio recursos (vehículos, ubicaciones, motivos)
├── driver-schedule-notification   ← notificaciones push (FCM)
├── driver-schedule-report         ← reportes PDF/Excel
├── driver-schedule-service        ← ⭐ API principal (:7801)
└── driver-schedule-auth           ← servidor de autenticación (:7800)
```

## Estructura de base de datos

### Person Entity

![Person Entity Diagram](driver-schedule-service/docs/person.png)

### Reason Entity

![Reason Entity Diagram](driver-schedule-service/docs/reason.png)

### Schedule Transportation Entity

![Schedule Transportation Entity Diagram](driver-schedule-service/docs/schedule-transportation.png)

### Transportation Request Entity

![Transportation Request Entity Diagram](driver-schedule-service/docs/transportation-request.png)

### Trip Entity

![Trip Entity Diagram](driver-schedule-service/docs/trip.png)
