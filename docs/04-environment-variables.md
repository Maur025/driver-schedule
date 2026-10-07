# 4. Variables de entorno

Inventario completo de **todas** las variables que consume el sistema, cruzando tres
fuentes:

1. [`local.env.example`](../local.env.example) — plantilla a copiar en `local.env`.
2. [`driver-schedule-service/src/main/resources/application.yml`](../driver-schedule-service/src/main/resources/application.yml)
3. [`driver-schedule-auth/src/main/resources/application.yml`](../driver-schedule-auth/src/main/resources/application.yml)

> **Leyenda de "Obligatoria"**
> - **Sí** → sin ella, algo concreto no funciona en local (auth, BD, Firebase...).
> - **No** → tiene valor por defecto razonable; puedes omitirla.
>
> Todas usan la sintaxis `${VAR:default}` de Spring, así que **la app siempre arranca**;
> el riesgo de omitirlas es apuntar a credenciales o puertos incorrectos.

## Carga de variables

No hay ningún mecanismo automático en el repo (sin dotenv, sin `spring.config.import`,
sin script). Formas de cargar `local.env`:

```bash
# Terminal
set -a && source local.env && set +a
```

```text
# IntelliJ IDEA
Run → Edit Configurations → Environment variables from file → local.env
```

⚠️ `local.env` está en `.gitignore`: **nunca subirlo al repositorio**.

---

## Grupo 1 — Runtime general

Aplican a ambas aplicaciones.

| Variable | Obligatoria | Default | Ejemplo | Propósito | Consumida en |
|---|---|---|---|---|---|
| `LOGGING_LEVEL` | No | `WARN` (service) / `INFO` (auth) | `info` | Nivel del logger `root`. | ambos `application.yml` → `logging.level.root` |
| `SPRING_PROFILES_ACTIVE` | No | `dev` (perfil Maven por defecto) | `dev` | Perfil Spring activo. **Ver [nota](#observaciones)**: el valor real lo inyecta Maven vía `-P`. | ambos `application.yml` → `spring.profiles.active` |

---

## Grupo 2 — Aplicación principal (`driver-schedule-service`, puerto 7801)

| Variable | Obligatoria | Default | Ejemplo | Propósito | Consumida en |
|---|---|---|---|---|---|
| `SERVER_PORT_APP` | No | `7801` | `7801` | Puerto HTTP del service. | `driver-schedule-service/.../application.yml:3` |
| `APP_SERVER_URL` | No | `http://localhost:7801` | `http://localhost:7801` | URL pública que aparece en el OpenAPI/Swagger (`kernotec.servers`). | `application.yml:12` |
| `APP_TITLE` | No | `DRIVER SCHEDULE API` | `Driver Schedule API` | Título de la documentación OpenAPI. | `application.yml:8` |
| `APP_DESCRIPTION` | No | `Driver Schedule operational API` | `...` | Descripción OpenAPI. | `application.yml:9` |
| `APP_VERSION` | No | `local` | `1.2.0` | Versión mostrada en Swagger. | `application.yml:10` |
| `APP_SERVER_DESCRIPTION` | No | `API of Driver Schedule application` | `...` | Descripción del servidor en OpenAPI. | `application.yml:13` |
| `DB_HOST` | **Sí** | `localhost` | `localhost` | Host de la BD principal. | `application.yml:63` |
| `DB_PORT` | **Sí** (local) | `5432` | `5540` | Puerto de la BD principal. ⚠️ el default de Spring es `5432`, pero el compose expone **`5540`**. | `application.yml:63` |
| `DB_NAME` | **Sí** | `driver_schedule_db` | `driver_schedule_db` | Nombre de la BD principal. | `application.yml:63` |
| `DB_USERNAME` | **Sí** | `dbusr` | `postgres` | Usuario de la BD principal. | `application.yml:64` |
| `DB_PASSWORD` | **Sí** | `dbpass` | *(ver `compose/database/app/.env`)* | Password de la BD principal. | `application.yml:65` |
| `DB_SCHEMA` | No | `public` | `public` | Esquema JPA y de Liquibase. | `application.yml:33,44` |

---

## Grupo 3 — Servidor de autenticación (`driver-schedule-auth`, puerto 7800)

| Variable | Obligatoria | Default | Ejemplo | Propósito | Consumida en |
|---|---|---|---|---|---|
| `SERVER_PORT_AUTH` | No | `7800` | `7800` | Puerto HTTP del auth. | `driver-schedule-auth/.../application.yml:3` |
| `APP_SERVER_URL_AUTH` | **Sí** | `http://localhost:7800` | `http://localhost:7800` | URL base del auth. **También la usa el service** para validar tokens. | ambos `application.yml` |
| `APP_TITLE_AUTH` | No | `DRIVER SCHEDULE AUTH API` | `...` | Título OpenAPI del auth. | auth `application.yml:8` |
| `APP_DESCRIPTION_AUTH` | No | `Driver Schedule authentication API` | `...` | Descripción OpenAPI. | auth `application.yml:9` |
| `APP_VERSION_AUTH` | No | `local` | `1.2.0` | Versión en Swagger del auth. | auth `application.yml:10` |
| `APP_SERVER_DESCRIPTION_AUTH` | No | `API of Driver Schedule Auth` | `...` | Descripción del servidor. | auth `application.yml:13` |
| `APP_CORS_ALLOWED_ORIGINS_AUTH` | **Sí** (si hay frontend) | `http://localhost:4200` | `http://localhost:4200,http://localhost:3000` | Orígenes CORS permitidos (separados por coma). El default apunta al frontend Angular en dev. | auth `application.yml:14` |
| `DB_HOST_AUTH` | **Sí** | `localhost` | `localhost` | Host de la BD de auth. | auth `application.yml:63` |
| `DB_PORT_AUTH` | **Sí** (local) | `5541` | `5541` | Puerto de la BD de auth (compose). | auth `application.yml:63` |
| `DB_NAME_AUTH` | **Sí** | `driver_schedule_auth_db` | `driver_schedule_auth_db` | Nombre de la BD de auth. | auth `application.yml:63` |
| `DB_USERNAME_AUTH` | **Sí** | `dbusr` | `postgres` | Usuario BD auth. | auth `application.yml:64` |
| `DB_PASSWORD_AUTH` | **Sí** | `dbpass` | *(ver `compose/database/auth/.env`)* | Password BD auth. | auth `application.yml:65` |
| `DB_SCHEMA_AUTH` | No | `public` | `public` | Esquema JPA/Liquibase de auth. | auth `application.yml:33,44` |

---

## Grupo 4 — OAuth2 / JWT

| Variable | Obligatoria | Default | Ejemplo | Propósito | Consumida en |
|---|---|---|---|---|---|
| `OAUTH2_JWT_SECRET` | **Sí** | `secret-key` | *(≥32 chars)* | Clave para **firmar y validar** los JWT. Debe ser idéntica en ambas apps. Generar: `openssl rand -base64 32`. | ambos `application.yml` |
| `OAUTH2_JWT_ACCESS_TOKEN_EXP` | No | `1` | `30` | Duración numérica del access token. | auth `application.yml:92` |
| `OAUTH2_JWT_ACCESS_TOKEN_EXP_TYPE` | No | `hours` | `minutes` | Unidad de la duración (`minutes`, `hours`, `days`). | auth `application.yml:93` |
| `OAUTH2_JWT_REFRESH_TOKEN_EXP` | No | `7` | `7` | Duración numérica del refresh token. | auth `application.yml:94` |
| `OAUTH2_JWT_REFRESH_TOKEN_EXP_TYPE` | No | `days` | `days` | Unidad de la duración del refresh token. | auth `application.yml:95` |
| `OAUTH2_JWT_REFRESH_TOKEN_SECURE` | No | `dev` | `dev` / `prod` | Modo de seguridad de la cookie de refresh. ⚠️ **Ver [Observaciones](#observaciones)**: el auth lee el nombre con typo. | *(nominalmente)* `local.env.example:32` |
| `OAUTH2_ADMIN_PASSWORD` | **Sí** | `admin-pass` | *(fuerte)* | Password del usuario admin sembrado por Liquibase en auth. | auth `application.yml:97` |
| `OAUTH2_REALM` | No | `driver-schedule-auth` | `driver-schedule-auth` | Realm (dominio de usuarios) usado para construir el `issuer-uri`. | service `application.yml:103` |
| `OAUTH2_RESOURCE` | No | `driver-schedule` | `driver-schedule` | Identificador del recurso protegido. | service `application.yml:104` |
| `OAUTH2_ISSUER_URI` | No | `$(APP_SERVER_URL_AUTH)/realms/$(OAUTH2_REALM)` | *(derivada)* | Issuer JWT. Solo cámbiala si el auth está detrás de otro dominio. | service `application.yml:107` |
| `OAUTH2_JWT_AUDIENCE` | No | `driver.schedule.api` *(hardcodeado)* | `driver.schedule.api` | **Está en `local.env.example` pero el `application.yml` del auth no la lee**: el service tiene `audience` fijo. | `local.env.example:27` |

---

## Grupo 5 — Microservicio auth (cliente del service)

Desde `driver-schedule-service`, para **llamar** al módulo auth:

| Variable | Obligatoria | Default | Ejemplo | Propósito | Consumida en |
|---|---|---|---|---|---|
| `MS_AUTH_SCHEME` | No | `http` | `http` / `https` | Esquema (`http`/`https`) al contactar al auth. | service `application.yml:120` |
| `MS_AUTH_HOST` | No | `localhost` | `localhost` | Host del auth para llamadas server-to-server. | service `application.yml:121` |
| `MS_AUTH_PORT` | No | `443` | `7800` | Puerto del auth. ⚠️ el default `443` es para HTTPS; en local con `http` usa **`7800`**. | service `application.yml:122` |

---

## Grupo 6 — Firebase (notificaciones push)

Todas se consumen en `driver-schedule-service/src/main/resources/application.yml:125-138`
→ `firebase-config-props`, usadas por `FirebaseConfig` en `driver-schedule-notification`.

| Variable | Obligatoria | Default | Propósito |
|---|---|---|---|
| `FIREBASE_CONNECTION_TIMEOUT` | No | `5000` | Timeout de conexión a Firebase (ms). |
| `FIREBASE_READ_TIMEOUT` | No | `10000` | Timeout de lectura de respuesta (ms). |
| `FIREBASE_TYPE` | No | `service_account` | Tipo de credencial (siempre `service_account`). |
| `FIREBASE_PROJECT_ID` | **Sí** (si usas push) | `project-id` | ID del proyecto Firebase. |
| `FIREBASE_PRIVATE_KEY_ID` | **Sí** | `private-key-id` | ID de la clave privada. |
| `FIREBASE_PRIVATE_KEY` | **Sí** | `private-key` | Clave privada PEM (con `\n` reales). **Secreto.** |
| `FIREBASE_CLIENT_EMAIL` | **Sí** | `client-email` | Email de la cuenta de servicio. |
| `FIREBASE_CLIENT_ID` | No | `client-id` | ID del cliente. |
| `FIREBASE_AUTH_URI` | No | `https://accounts.google.com/o/oauth2/auth` | URI OAuth de auth. |
| `FIREBASE_TOKEN_URI` | No | `https://oauth2.googleapis.com/token` | URI de obtención de tokens. |
| `FIREBASE_AUTH_PROVIDER_X509_CERT_URL` | No | `https://www.googleapis.com/oauth2/v1/certs` | URL de certificados del provider. |
| `FIREBASE_CLIENT_X509_CERT_URL` | No | `client-x509-cert-url` | URL de certificados del cliente. |
| `FIREBASE_UNIVERSE` | No | `googleapis.com` | Universo de Google (`universe-domain`). |

> Si no configures Firebase real, la app arranca igual; fallarán **solo** los envíos de
> notificaciones push.

---

## Grupo 7 — Rate limiting

### 7a. API principal — `bucket-4j-config`

Service `application.yml:141-146` → `LimitRateFilter` / `BucketService`.

| Variable | Default | Propósito |
|---|---|---|
| `SERVICE_BUCKET_CAPACITY` | `50` | Capacidad máxima del bucket (ráfaga máxima de peticiones). |
| `SERVICE_BUCKET_REFILL_TOKENS` | `10` | Tokens añadidos por cada refill. |
| `SERVICE_BUCKET_REFILL_PERIOD` | `1` | Segundos entre refills. |
| `SERVICE_BUCKET_CACHE_EXPIRE` | `60` | Minutos de expiración del bucket en caché (Caffeine). |
| `SERVICE_BUCKET_CACHE_MAX_SIZE` | `10000` | Máximo de buckets en caché. |

### 7b. Auth — `rate-limit-bucket-config`

Auth `application.yml:100-105` → `ThrottlingFilter` / `RateLimitService`.

| Variable | Default | Propósito |
|---|---|---|
| `RATE_LIMIT_BUCKET_CAPACITY` | `50` | Capacidad del bucket de auth. |
| `RATE_LIMIT_BUCKET_REFILL_TOKENS` | `10` | Tokens por refill. |
| `RATE_LIMIT_BUCKET_REFILL_PERIOD` | `1` | Segundos entre refills. |
| `RATE_LIMIT_BUCKET_CACHE_EXPIRE` | `60` | Expiración del bucket en caché (min). |
| `RATE_LIMIT_BUCKET_CACHE_MAX_SIZE` | `10000` | Máximo de buckets en caché. |

---

## Grupo 8 — Base de datos Docker Compose (no son variables de la app)

Se usan **solo** por Docker Compose, en `compose/database/{app,auth}/.env`:

| Variable | Archivo | Valor por defecto | Propósito |
|---|---|---|---|
| `POSTGRESQL_IMAGE` | `.env` | `debezium/postgres:12` | Imagen del contenedor PostgreSQL. |
| `POSTGRES_PASSWORD` | `.env` | *(definido en el archivo)* | Password del superusuario `postgres` del contenedor. |

> `init-user-db.sh` crea el usuario/BD de la aplicación usando las credenciales
> internas; no confundir con `DB_USERNAME`/`DB_PASSWORD` que consume Spring.

---

## Resumen: qué es obligatorio para arrancar en local

```bash
# Mínimo para que ambas apps conecten a sus BD:
DB_USERNAME=postgres
DB_PASSWORD=<tu-password>
DB_PORT=5540
DB_USERNAME_AUTH=postgres
DB_PASSWORD_AUTH=<tu-password>
DB_PORT_AUTH=5541

# Seguridad JWT (¡obligatorio en serio!):
OAUTH2_JWT_SECRET=<openssl rand -base64 32>
OAUTH2_ADMIN_PASSWORD=<password-del-admin>

# Llamada service → auth en local (el default 443 NO sirve con http):
MS_AUTH_PORT=7800

# Si necesitas notificaciones push:
FIREBASE_PROJECT_ID=...
FIREBASE_PRIVATE_KEY=...
FIREBASE_CLIENT_EMAIL=...
```

---

## Observaciones

### `OAUTH2_JWT_REFRESH_TOKEN_SECURE` tiene un typo en el código

En `driver-schedule-auth/src/main/resources/application.yml:96` la propiedad se lee así:

```yaml
refresh-token-secure: ${OATH2_JWT_REFRESH_TOKEN_SECURE:dev}
#                     ^^^ OATH2 (falta la "U" → debería ser OAUTH2)
```

**Efecto**: exportar `OAUTH2_JWT_REFRESH_TOKEN_SECURE=prod` en `local.env` **no hace
nada**; el auth siempre usará el default `dev` salvo que exportes el nombre con typo:

```bash
export OATH2_JWT_REFRESH_TOKEN_SECURE=prod   # ← con el typo, funciona
```

Esto es un bug conocido y está **pendiente de corregir** a futuro (corregirlo es
compatible: renombrar la variable y documentar el cambio).

### `local.env.example` tiene valores que no aplican

| Variable en el ejemplo | Problema |
|---|---|
| `SPRING_PROFILES_ACTIVE` | Maven inyecta el perfil vía `@spring.profiles.active@`; usa `-Pprod` en su lugar. |
| `OAUTH2_JWT_AUDIENCE` | No se lee en ningún `application.yml` (el audience está hardcodeado en el service). |
| `OAUTH2_JWT_REFRESH_TOKEN_SECURE` | Ver el typo anterior. |
| `MS_AUTH_PORT=443` | El ejemplo trae `443`, pero en local con `http` debe ser `7800`. |

### Variables disponibles pero ausentes en `local.env.example`

`DB_SCHEMA`, `DB_SCHEMA_AUTH`, `APP_TITLE*`, `APP_DESCRIPTION*`, `APP_VERSION*`,
`APP_SERVER_DESCRIPTION*`, `OAUTH2_REALM`, `OAUTH2_RESOURCE`, `OAUTH2_ISSUER_URI`,
`SERVICE_BUCKET_*`, `RATE_LIMIT_BUCKET_*`.

Todas tienen default razonable; solo necesitas definirlas si quieres cambiarlos.

### Seguridad

- 🔒 `OAUTH2_JWT_SECRET`, `DB_PASSWORD*`, `OAUTH2_ADMIN_PASSWORD`, `FIREBASE_PRIVATE_KEY`
  son **secretos**. Nunca versionar `local.env`.
- El password de `compose/database/*/.env` está pensado solo para **desarrollo local**;
  no usar en ningún entorno compartido.
