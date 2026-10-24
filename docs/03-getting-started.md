# 3. Cómo levantar el proyecto

Guía paso a paso para ejecutar el sistema completo en local.

## Requisitos previos

| Requisito | Detalle |
|---|---|
| **SDKMAN** | El repo trae `.sdkmanrc` con `java=17.0.18-zulu` y `maven=3.9.13`. Con `sdkman_auto_env` activo, entrar al directorio ya activa las versiones. Ver <https://sdkman.io/> |
| **Java 17** | Obligatorio. El proyecto compila con `source/target = 17`. |
| **Maven 3.9.13** | O usar el wrapper incluido: `./mvnw`. |
| **Docker + Docker Compose** | Para las dos bases de datos PostgreSQL. |
| **Acceso al Nexus privado** ⚠️ | El parent `com.kernotec:core-boot-3:develop` y las libs `core-*` solo existen en `https://registry.kernotec.com`. **Sin credenciales, el build falla.** Configúralo en `~/.m2/settings.xml`. |

### Configurar el Nexus privado (`~/.m2/settings.xml`)

```xml
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>TU_USUARIO</username>
      <password>TU_PASSWORD</password>
    </server>
  </servers>
  <mirrors>
    <mirror>
      <id>nexus-public</id>
      <name>KernoTec public</name>
      <url>https://registry.kernotec.com/repository/maven-public</url>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>
</settings>
```

> Si ya trabajas en otros proyectos KernoTec, probablemente lo tengas configurado.

## Paso 1 — Clonar e instalar dependencias

```bash
git clone git@github.com:KernoTec/kerno-schedule-api.git
cd kerno-schedule-api
mvn clean install
```

En Windows: `mvnw.cmd clean install`.

## Paso 2 — Levantar las bases de datos

Hay **dos** instancias de PostgreSQL independientes (app y auth), cada una con su
`docker-compose.yml`:

```bash
cd compose/database/app && docker-compose up -d && cd -
cd compose/database/auth && docker-compose up -d && cd -
```

| Base | Puerto | Nombre por defecto | Compose |
|---|---|---|---|
| App | `5540` → 5432 | `driver_schedule_db` | `compose/database/app/` |
| Auth | `5541` → 5432 | `driver_schedule_auth_db` | `compose/database/auth/` |

- Imagen: `debezium/postgres:12` (definida en `compose/database/*/.env` → `POSTGRESQL_IMAGE`).
- Password: `compose/database/*/.env` → `POSTGRES_PASSWORD`.
- El script `init-user-db.sh` crea el usuario/BD reales al inicializar.
- ⚠️ **La red `compose-net` debe existir** (es `external: true`):

  ```bash
  docker network create compose-net
  ```

> Las migraciones Liquibase corren **automáticamente** al arrancar cada aplicación.

## Paso 3 — Crear y cargar el archivo de entorno

```bash
cp local.env.example local.env
# editar local.env con tus valores reales
```

**Carga manual** (no hay mecanismo automático en el repo):

```bash
set -a
source local.env
set +a
```

En IntelliJ puedes asignarlo a la run configuration: *Run → Edit Configurations →
Environment variables from file* → selecciona `local.env`.

> Si no cargas nada, **la app arranca igual**: todos los `${VAR:default}` tienen valores
> por defecto en los `application.yml` (pero apuntarán a credenciales/puertos por defecto
> que quizá no coincidan con tu entorno).
>
> Lista completa de variables: [04-environment-variables.md](04-environment-variables.md).

## Paso 4 — Arrancar las aplicaciones

**Orden recomendado: primero auth, luego service.**

### Opción A — IntelliJ IDEA

1. Abrir el proyecto raíz (los módulos se importan como proyecto Maven).
2. Ejecutar en este orden:
   - `DriverScheduleAuthApplication` (puerto `7800`)
   - `DriverScheduleServiceApplication` (puerto `7801`)

### Opción B — Terminal (dos sesiones)

```bash
# Terminal 1 — Auth
mvn -pl driver-schedule-auth spring-boot:run

# Terminal 2 — API principal
mvn -pl driver-schedule-service spring-boot:run
```

### Opción C — JARs

```bash
mvn clean package
java -jar driver-schedule-auth/target/driver-schedule-auth.jar
java -jar driver-schedule-service/target/driver-schedule-service.jar
```

### Perfiles Maven

El perfil activo se inyecta en `spring.profiles.active` desde Maven (`@spring.profiles.active@`):

| Perfil | Activo por defecto | Comando |
|---|---|---|
| `dev` | ✅ sí | `mvn ... ` (default) |
| `prod` | ❌ no | `mvn -Pprod ... ` |

> Nota: la variable `SPRING_PROFILES_ACTIVE` de `local.env` **no tiene efecto** si
> Maven ya inyectó el perfil vía `-P` / perfil por defecto; el valor del POM tiene
> prioridad en esta configuración. Usa `-Pprod` para producción.

## Paso 5 — Verificar que todo funciona

| Check | URL / comando | Esperado |
|---|---|---|
| Auth vivo | <http://localhost:7800/driver-schedule-auth/swagger-ui.html> | Swagger UI carga |
| OIDC discovery | <http://localhost:7800/.well-known/openid-configuration> | JSON con los endpoints |
| Service vivo | <http://localhost:7801/driver-schedule-service/swagger-ui.html> | Swagger UI carga |
| API operativa | `curl http://localhost:7801/api/driver-schedule/trips` | `401 Unauthorized` sin token (¡eso confirma que la seguridad está activa!) |
| Actuator | <http://localhost:7801/actuator/health> | `{"status":"UP"}` |
| WebSocket | `ws://localhost:7801/ws-driver-schedule` | Handshake STOMP aceptado |
| DBs | `docker ps` | 2 contenedores `Up` |

### Obtener un token para probar la API

El arranque crea un usuario **`admin`** en el realm **`driver-schedule-auth`** con la
contraseña de `OAUTH2_ADMIN_PASSWORD` (`DataInitializer.java`). Los clients seed son
**`booking-web`** y **`booking-app`**.

```bash
# 1. Login (grant_type=password soportado por el auth)
curl -X POST http://localhost:7800/realms/driver-schedule-auth/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "client_id=booking-web" \
  -d "username=admin" \
  -d "password=<OAUTH2_ADMIN_PASSWORD>"

# 2. Usarlo contra la API principal
curl http://localhost:7801/api/driver-schedule/trips \
  -H "Authorization: Bearer <access_token>"
```

> Grants disponibles además de `password`: `refresh_token` y token exchange
> (`driver-schedule-auth/.../security/grants/`).

## Troubleshooting

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Non-resolvable parent POM ... core-boot-3` | Sin acceso al Nexus privado. | Configurar `~/.m2/settings.xml` (ver [Requisitos previos](#requisitos-previos)). |
| `Connection refused localhost:5540/5541` | BD no levantada. | `docker ps` → si no está, `docker-compose up -d` en la carpeta correspondiente. |
| `network compose-net declared as external, but could not be found` | Falta la red Docker. | `docker network create compose-net`. |
| `401 Unauthorized` en todos los endpoints | Auth no está corriendo, o token expirado/vacio. | Arrancar `driver-schedule-auth` primero; pedir un token nuevo. |
| El service arranca pero ignora mis variables | `local.env` no cargado. | `set -a; source local.env; set +a` antes de arrancar, o asignarlo en la run config. |
| Puerto `7800`/`7801` ocupado | Proceso anterior. | `lsof -i :7801` y matarlo, o cambiar `SERVER_PORT_APP`/`SERVER_PORT_AUTH`. |
| Liquibase falla al arrancar | Cambios manuales en el esquema o changelog conflictivo. | Resetear el volumen: `docker-compose down -v && docker-compose up -d` (⚠️ borra datos locales). |
| Build falla solo en un módulo | Target cacheado. | `mvn clean install` en la raíz. |
| Firebase `project-id` inválido en logs | Credenciales de ejemplo. | Completar `FIREBASE_*` reales o ignorar si no pruebas notificaciones. |

## Scripts auxiliares

| Script | Uso |
|---|---|
| `./build.sh <version>` | Cambia la versión del proyecto (`mvn versions:set`), compila y revierte. Ej: `./build.sh 1.2.0`. |
| `./mvnw` | Wrapper de Maven (no requiere Maven instalado). |

## Estructura mínima para correr en local

```bash
kerno-schedule-api/
├── local.env                  # creado por ti (gitignored)
├── compose/database/app/      # BD app    :5540
├── compose/database/auth/     # BD auth   :5541
├── driver-schedule-auth/      # App 1     :7800  ← arrancar primero
└── driver-schedule-service/   # App 2     :7801
```
