# 2. Tecnologías y versiones

> Esta página **no enseña a usar** las tecnologías: explica qué hace cada una **dentro
> de este proyecto** y enlaza con su documentación oficial para quien necesite profundizar.

## Resumen del stack

| Tecnología | Versión | Propósito en este proyecto | Documentación oficial |
|---|---|---|---|
| Java | 17 (Zulu `17.0.18`) | Lenguaje y nivel de compilación (`maven.compiler.source/target`). | <https://docs.oracle.com/en/java/javase/17/> |
| Maven | 3.9.13 | Build multi-módulo; wrapper incluido (`mvnw`). | <https://maven.apache.org/guides/getting-started/> |
| Spring Boot | 3.1.2 | Framework base de las dos aplicaciones. | <https://docs.spring.io/spring-boot/3.1/index.html> |
| Spring Modulith | 1.0.5 | Estructuración lógica en módulos de aplicación + test de arquitectura. | <https://spring.io/projects/spring-modulith> |
| Spring Security + OAuth2 Resource Server | (vía Boot) | Protege `driver-schedule-service`: valida los JWT emitidos por el módulo auth. | <https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html> |
| Spring WebSocket (STOMP) | (vía Boot) | Tiempo real: estados de viajes/programaciones a los clientes. | <https://docs.spring.io/spring-framework/reference/web/websocket.html> |
| Spring HATEOAS | (vía Boot) | Enlaces HATEOAS en las respuestas REST del dominio. | <https://docs.spring.io/spring-hateoas/reference/> |
| Spring Actuator | (vía Boot) | Endpoints de salud/observabilidad. | <https://docs.spring.io/spring-boot/3.1/actuator/index.html> |
| PostgreSQL | 12 (imagen `debezium/postgres:12`) | Base de datos de las dos aplicaciones (dos instancias separadas). | <https://www.postgresql.org/docs/12/> |
| HikariCP | (vía Boot) | Pool de conexiones JDBC (pool máximo 50). | <https://github.com/brettwooldridge/HikariCP> |
| Liquibase | (vía Boot) | Migraciones y seeds de BD versionados en XML (`db.changelog-master.xml`). | <https://docs.liquibase.com/> |
| Hibernate / Spring Data JPA | (vía Boot) | ORM; `ddl-auto: validate` (el esquema lo define Liquibase, no Hibernate). | <https://docs.jboss.org/hibernate/orm/6.2/userguide/html_single/Hibernate_User_Guide.html> |
| springdoc-openapi | 2.2.0 | Genera el OpenAPI 3 y sirve Swagger UI por app. | <https://springdoc.org/> |
| Firebase Admin SDK | 9.8.0 | Envío de notificaciones push (FCM) a móviles/web. | <https://firebase.google.com/docs/admin/setup> |
| JasperReports | 6.21.5 | Generación de PDFs (vouchers de solicitud y programación). | <https://jasperreports.sourceforge.net/> |
| Apache POI | 5.4.1 | Generación de reportes Excel. | <https://poi.apache.org/> |
| OpenCSV | 5.3 | Escritura/parsing de CSV en reportes e importaciones. | <https://opencsv.sourceforge.net/> |
| Commons CSV | 1.8 | Manejo de CSV (complementa OpenCSV). | <https://commons.apache.org/proper/commons-csv/> |
| Caffeine | 3.2.4 | Caché en memoria de los buckets de rate limiting. | <https://github.com/ben-manes/caffeine> |
| Bucket4j | 8.18.0 (`bucket4j_jdk17-core`) | Rate limiting (limitación de peticiones) por token bucket. | <https://bucket4j.com/> |
| MapStruct | 1.5.5.Final | Mappers compile-time entre entidades y DTOs (component model `spring`). | <https://mapstruct.org/> |
| Lombok | 1.18.28 | Boilerplate (`@Getter`, `@Builder`, `@Slf4j`...). | <https://projectlombok.org/> |
| Nimbus JOSE + JWT | (vía Boot) | Firma/validación de JWT en el servidor de auth. | <https://connect2id.com/products/nimbus-jose-jwt> |
| logstash-logback-encoder | 8.0 | Logs en formato JSON estructurado (para colectores ELK/Loki). | <https://github.com/logstash/logstash-logback-encoder> |
| JUnit Jupiter | 5.9.3 | Framework de tests. | <https://junit.org/junit5/docs/current/user-guide/> |
| Mockito | (vía Boot) | Mocks en tests unitarios. | <https://site.mockito.org/> |
| Spring Modulith Starter Test | 1.0.5 | Test de arquitectura de módulos. | <https://docs.spring.io/spring-modulith/docs/1.0.5/reference/html/> |
| Docker Compose | - | Levanta las 2 instancias de PostgreSQL en local. | <https://docs.docker.com/compose/> |
| SDKMAN | - | Gestión de versiones local de Java y Maven (`.sdkmanrc`). | <https://sdkman.io/> |

## Dependencias internas (KernoTec)

El proyecto no depende solo de Spring: usa un **framework interno** publicado en el
repositorio privado de la empresa.

| Artefacto | Versión | Propósito en este proyecto |
|---|---|---|
| `com.kernotec:core-boot-3` | `develop` | **Parent POM** del proyecto. Aquí se definen las versiones de Spring Boot, Spring Cloud, Lombok, MapStruct, JUnit y los plugins de build. |
| `com.kernotec:core-jpa` | `develop` | Utilidades JPA propias, incluye el dialecto `com.kernotec.core.config.PGDialect`. |
| `com.kernotec:core-postgresql` | `develop` | Soporte PostgreSQL específico. |
| `com.kernotec:core-rest` | `develop` | Base de controladores REST y respuestas. |
| `com.kernotec:core-command` | `develop` | Patrón de comandos (CQRS ligero) usado en los `command/` de aplicación. |
| `com.kernotec:core-security` | `develop` | Seguridad compartida (autorización por anotaciones `@CanCreateRequest`...). |
| `com.kernotec:core-api` | `develop` | Contratos API compartidos. |
| `com.kernotec:core-test` | `develop` | Base `UnitTest` de la que heredan los tests unitarios. |
| `com.kernotec.driverschedule:driver-schedule-bom` | `0.0.1-SNAPSHOT` | BOM propio: centraliza las versiones de las libs de terceros (springdoc, POI, Jasper, Firebase, Caffeine, Bucket4j, Modulith). |

### Versions definidas en el parent interno

`core-boot-3` (no está en este repo; se resuelve desde el Nexus privado) fija:

| Propiedad | Valor |
|---|---|
| `spring-boot.version` | **3.1.2** |
| `spring-cloud.version` | 2022.0.4 |
| `keycloak.version` | 21.1.1 *(declarado pero **no usado** en este proyecto)* |
| `lombok.version` | 1.18.28 |
| `org.mapstruct.version` | 1.5.5.Final |
| `junit-jupiter.version` | 5.9.3 |
| `logback.version` | 1.4.4 |
| `slf4j.version` | 2.0.3 |
| `jacoco-maven-plugin` | 0.8.11 |
| `sonar-maven-plugin` | 3.10.0.2594 |

> ⚠️ **Importante**: para compilar necesitas acceso a `https://registry.kernotec.com`
> (ver [03-getting-started.md](03-getting-started.md#requisitos-previos)).

## Propósito de cada tecnología en este proyecto

### Spring Boot — base de las dos aplicaciones

Define el ciclo de vida, autoconfiguración y empaquetado de `driver-schedule-service`
(puerto 7801) y `driver-schedule-auth` (puerto 7800). Cada una tiene su propio
`application.yml`.

> <https://docs.spring.io/spring-boot/3.1/>

### Spring Modulith — estructura lógica y test de arquitectura

Aporta el concepto de "módulos de aplicación" y el test que verifica que los paquetes
no se referencien cruzadamente sin necesidad. **Hoy solo está declarado como dependencia
de test**: `ArchitectureTests.java` instancia `ApplicationModules` pero tiene
`modules.verify()` comentado, así que no valida nada en CI (y no hay CI).

> <https://spring.io/projects/spring-modulith>

### Spring Security + OAuth2 Resource Server — autenticación

`driver-schedule-service` no emite tokens: los **valida** contra la clave pública/secret
compartido con `driver-schedule-auth` (`JwtDecoderConfig`, `WebSecurityConfigApp`).
`driver-schedule-auth` en cambio es el que **emite** access/refresh tokens JWT y expone
los endpoints OIDC (`/.well-known/openid-configuration`, JWKS, token).

> <https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html>

### WebSocket (STOMP) — tiempo real

Los clientes reciben cambios de estado (nuevo viaje, emergencia, asignación) sin
refrescar. Broker embebido con endpoint `/ws-driver-schedule` y prefijos
`/topic`, `/app`, `/queue`, `/user`.

Implementación: `driver-schedule-socket/src/main/java/com/kernotec/driverschedule/socket/config/WebSocketBroker.java`
y los `*SocketHandler` de cada módulo.

> <https://docs.spring.io/spring-framework/reference/web/websocket.html>

### Firebase Cloud Messaging — notificaciones push

Envía notificaciones a las apps móviles/web cuando ocurren eventos (nueva solicitud,
asignación de conductor, emergencia...). Configuración en `FirebaseConfig` y
`FirebaseHandler` (`driver-schedule-notification`), con estrategias de segmentación
(*a todos los conductores*, *a algunos usuarios*, *solo al usuario afectado*...).

> <https://firebase.google.com/docs/cloud-messaging>

### Liquibase — esquema de base de datos

Única fuente de verdad del esquema. Hibernate está en `ddl-auto: validate`, así que el
esquema **solo** cambia vía changelogs XML en
`driver-schedule-service/src/main/resources/db/changelog/` y
`driver-schedule-auth/src/main/resources/db/changelog/`. Incluye seeds de catálogos
(motivos, estados, realms, roles).

> <https://docs.liquibase.com/>

### JasperReports + Apache POI — reportes

- **PDF (JasperReports)**: vouchers de solicitud y de programación. Las plantillas
  `.jrxml` están en `driver-schedule-service/src/main/resources/MyReports/` con fuentes
  e iconos propios. Código: `PdfExportCmd`, `VoucherTransportationRequestPdfExportCmd`,
  `VoucherScheduleTransportationPdfExportCmd`.
- **Excel (POI)**: exportaciones tabulares. Código: `ExcelExportCmd` en
  `driver-schedule-report`.

> <https://jasperreports.sourceforge.net/> · <https://poi.apache.org/>

### Bucket4j + Caffeine — rate limiting

`Bucket4j` implementa el algoritmo token bucket; `Caffeine` cachea los buckets por
cliente en memoria (expiran en 60 min por defecto). Hay dos configuraciones separadas:

- `driver-schedule-service`: `LimitRateFilter` + `BucketService` (props `bucket-4j-config`).
- `driver-schedule-auth`: `ThrottlingFilter` + `RateLimitService` (props `rate-limit-bucket-config`).

> <https://bucket4j.com/> · <https://github.com/ben-manes/caffeine>

### springdoc-openapi — documentación de la API

Genera el contrato OpenAPI 3 a partir de las anotaciones (`@Operation`, `@Tag` — 204
anotaciones en el código) y sirve Swagger UI por aplicación. Rutas en
`application.yml` bajo `springdoc:`.

> <https://springdoc.org/>

### MapStruct + Lombok — reducir boilerplate

- **MapStruct** genera mappers a tiempo de compilación (`-Amapstruct.defaultComponentModel=spring`,
  configurado en `.idea/compiler.xml`; 97 archivos `*Mapper`).
- **Lombok** elimina getters/setters/builders (511 archivos).

> <https://mapstruct.org/> · <https://projectlombok.org/>

### logstash-logback-encoder — logs estructurados

Serializa los logs en JSON para ingestionarlos en un colectores de logs centralizado.
Dependencia presente en `driver-schedule-service` y `driver-schedule-notification`.

> <https://github.com/logstash/logstash-logback-encoder>

### PostgreSQL + Docker Compose — datos en local

Dos instancias separadas (app y auth) levantadas con Docker Compose en los puertos
5540 y 5541, con imagen `debezium/postgres:12`.

> <https://www.postgresql.org/docs/> · <https://docs.docker.com/compose/>

## Versiones gestionadas en el BOM propio

`driver-schedule-bom/pom.xml` es el único sitio donde el proyecto fija versiones de
terceros:

```xml
<org.springdoc.version>2.2.0</org.springdoc.version>
<poi.version>5.4.1</poi.version>
<open-csv.version>5.3</open-csv.version>
<commons-csv.version>1.8</commons-csv.version>
<jasperreports.version>6.21.5</jasperreports.version>
<firebase.version>9.8.0</firebase.version>
<logstash-logback.version>8.0</logstash-logback.version>
<caffeine.version>3.2.4</caffeine.version>
<bucket4j_jdk17-core.version>8.18.0</bucket4j_jdk17-core.version>
<spring-modulith.version>1.0.5</spring-modulith.version>
```

## Tecnologías que NO se usan (a pesar de aparecer)

- **Keycloak**: `core-boot-3` declara `keycloak.version=21.1.1`, pero **no hay ninguna
  referencia a Keycloak** en el código. La autenticación es 100% propia
  (`driver-schedule-auth`). Ojo con asumir lo contrario al leer el parent.
- **Spring Cloud**: versionado en el parent pero sin uso directo aparente en este repo.
