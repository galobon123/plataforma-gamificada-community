# Integraciones de `tpi-community`

Onboarding en la plataforma y contrato con cada servicio externo: endpoints, scopes, caché, eventos y contacto.

Última actualización: 2026-10-22

Las rutas con formato `repo/ruta:línea` se pueden verificar en `develop`. Los payloads completos de los eventos están en [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md). Los pedidos abiertos a cada equipo se siguen en [PLAN-SPRINT-03.md](PLAN-SPRINT-03.md#4-pendientes-con-otros-equipos).

## Resumen

| Servicio | Tipo | Para qué |
|---|---|---|
| `tpi-api-gateway` + `tpi-system-compose` | Obligatoria | Exposición, identidad, base de datos, bucket, observabilidad |
| `tpi-course` | Obligatoria | Membresía y rol en la cohorte, alta y archivado de comunidades |
| `tpi-users` | Obligatoria | Nombre y avatar de los autores, cuentas desactivadas |
| `tpi-notifications` | Obligatoria | Avisos de respuestas, comentarios, aceptación y moderación |
| `tpi-engine-challenge` | Obligatoria (resoluciones) | Validar `challenge_id`, intentos abiertos (D18), cierre de intentos (publicar) |
| `tpi-roadmap` | Obligatoria (resoluciones), pendiente | Ventana de apertura de los desafíos en la cohorte (D18) |
| Garage (S3) | Obligatoria | Adjuntos |
| `tpi-llm` | Fase 2 | Moderación automática |
| `tpi-backoffice` | Futuro | Métricas de participación |

Todas las llamadas HTTP a otros servicios pasan por el gateway (`http://api-gateway:8080`) con un token de servicio `client_credentials` obtenido en `POST /api/users/public/auth/token` a través del `ServiceTokenProvider` compartido del starter authz, que lo cachea por audiencia, scope y organización. Todos los clientes lo usan (`RoadmapClient` también, con la organización de la cohorte); no queda un flujo `client_credentials` propio en `UsersClient`.

> **Catálogo de scopes (verificado el 2026-10-17):** el catálogo desplegado (`tpi-system-compose/registry/generated/platform.env`, `USERS_SCOPE_CATALOG`) ya ofrece los cuatro scopes que pide la comunidad: `users.profile.read` y `users.directory.by-ids` (destino `users-service`), `course.enrollment.read` (`course-service`) y `challenges.catalog.read` (`engine-challenge-service`). El `audience` pedido tiene que coincidir con el destino del scope. Lo que falta es el cliente de servicio de `community-service`: todavía no está en `registry/services.yml` (issue de onboarding `tpi-system-compose#234`), así que en la plataforma compartida todo pedido de token falla y cada cliente usa su camino de degradación (P1). **Actualización 2026-10-21:** el onboarding (`tpi-system-compose#234`) ya está cerrado y `community-service` figura en `registry/services.yml` de `develop`, con `attempts.open.read` entre sus `needs`. **Actualización 2026-11-05:** `roadmap.restrictions.read` (D18) ya está en los `needs` de `tpi-integration.yml`; falta que el grant del cliente `community-service` en la plataforma lo incluya.

---

## Onboarding en la plataforma

Con `tpi-api-gateway` y `tpi-system-compose`. Los valores fijos del servicio (nombre, ruta, base) están en [ARQUITECTURA.md](ARQUITECTURA.md#3-valores-fijos-del-servicio).

### Pasos

1. **Instalar las skills.** Clonar `tpi-system-compose` al lado del proyecto (`git clone https://github.com/2026-P4-BE/tpi-system-compose.git ../tpi-system-compose`; si pide credenciales, `gh auth login`) y copiar `skills/levantar-micro` y `skills/integrate-micro-gateway` a la carpeta de skills del agente. El clon queda en su lugar para actualizar con `git pull`. Conviene commitear la carpeta de skills en `tpi-community` para todo el equipo.
2. **Correr `integrate-micro-gateway`** en el repo `tpi-community`. Genera `tpi-integration.yml`, la configuración de Eureka, health, tracing y el cliente de tokens de servicio.
3. **Declarar en `tpi-integration.yml`:**
   - `team`: el equipo dueño.
   - `database: postgres`.
   - `needs` (scopes que la comunidad consume):
     - `course.enrollment.read`
     - `users.directory.by-ids`
     - `users.profile.read`
     - `challenges.catalog.read`
     - `attempts.open.read` (intentos abiertos de la cohorte; D18). Ya ofrecido por `engine-challenge-service` y declarado en los `needs` de `community-service` en `tpi-system-compose` (`registry/services.yml`, `develop`); lo consume HU-C7.3-T1
     - `roadmap.restrictions.read` (ventana de apertura; D18, ofrecido por Roadmap en [tpi-roadmap#269](https://github.com/2026-P4-BE/tpi-roadmap/issues/269) y ya declarado; HU-C7.3-T1 tiene el cliente)
     - `users.profile.mini.read` (mini perfil en lote; definido por `tpi-users` en [tpi-users#173](https://github.com/2026-P4-BE/tpi-users/pull/173))
   - `offers`: ninguno en el MVP.
4. **Issue de onboarding.** Lo abre la propia skill al terminar, en `2026-P4-BE/tpi-system-compose`. **Ese issue es el único canal con Identidad: los valores no se mandan por chat.**
5. **Levantar el micro contra el servidor con `levantar-micro`:**
   - Copia la plantilla a `.tpi/platform/` y pide completar `.env`: `SERVICE_ID`, `SEGMENT`, `PORT` y `DATABASE` (salen de `tpi-integration.yml`), `TS_AUTHKEY` (key de Tailscale `tag:microservicio` que entrega Identidad), `DB_PASSWORD` y `APP_CLIENT_SECRET` (la comunidad lo necesita porque llama a otros micros).
   - `.env` va en `.gitignore`; ningún secreto se pega en Taiga, en el chat ni en el repo.
   - Correr `.tpi/platform/up.sh mesh` y `.tpi/platform/verify.sh mesh`. Un 404 en `/api/community/public/ping` es esperado hasta que el onboarding esté mergeado y desplegado.
   - Avisar en el issue con el resultado.
   - Fallas: tabla síntoma → causa en `tpi-system-compose/docs/mesh.md`.
6. **El equipo de Identidad procesa el issue:**
   - abre la PR a `develop` con la entrada en `registry/services.yml`, generada con `scripts/onboard-local.sh --issue N`;
   - se revisa y se mergea; `scripts/render-registry.sh` regenera `registry/generated/platform.env`, que incluye `GATEWAY_ALLOWLIST`. **Nadie edita el allowlist a mano.**
   - con el próximo release llega al servidor, e Identidad corre los pasos finales: cliente de servicio, Vault del equipo (si es el primero) y `verify-onboarding.sh`.
7. **Resultado:** el micro rutea por el gateway y Prometheus lo scrapea.
8. **Pedir el bucket de Garage** ([sección Garage](#garage-almacenamiento-de-adjuntos)).

### Identidad que inyecta el gateway

El gateway valida el JWT (cookie `fu_at` para personas; `Authorization: Bearer` para tokens de servicio), borra los cinco headers de identidad reservados que vengan del cliente e inyecta `X-Principal-Type`, `X-User-Id` y `X-User-Roles` para usuarios, o `X-Principal-Type`, `X-Service-Id` y `X-Service-Scopes` para servicios. No hay ningún otro header de identidad ni de sesión. El servicio no valida el JWT ([ARQUITECTURA.md](ARQUITECTURA.md#2-reglas-de-red-y-seguridad)).

### Contacto

**Equipo de Identidad / plataforma.** Canal: el issue de onboarding. Pedido en la tarea HU-C0.0-T1 del backlog.

---

## tpi-course: cohortes, membresía y roles

### Membresía y rol (D2, D8)

Una sola llamada por usuario y cohorte resuelve todo. `tpi-course` ya devuelve el rol del usuario en la cohorte, sea alumno o profesor (`tpi-course/.../services/courseCohort/CohortMembershipResolver.java`, método `getMembershipForUser`). **No hace falta** el endpoint `teaching-memberships`.

```
GET /api/course/course-cohorts/{cohortId}/membership?user_id={userId}
Authorization: Bearer <token de servicio, aud=course-service>
Scope requerido: course.enrollment.read
```

Respuesta (snake_case):

```json
{
  "course_cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "cohort_status": "ACTIVE",
  "role": "STUDENT",
  "can_read": true,
  "can_write": false
}
```

- `role` puede ser `STUDENT`, `PROFESSOR`, `PROFESSOR_READ_ONLY`, `GESTOR` o `null` (no es miembro; responde **200**, no 403).
- **404** significa que la cohorte no existe o fue eliminada.
- **Ignorar `can_write`:** indica permisos de escritura sobre el curso, no sobre la comunidad. Un alumno siempre recibe `false`.
- Solo cuenta como alumno una inscripción `VALIDATED` y activa.
- **Caché:** Caffeine con clave `(cohortId, userId)` y vida de 2 a 5 minutos, invalidada por eventos.

Cómo se traduce el rol a permisos: [ARQUITECTURA.md](ARQUITECTURA.md#6-permisos).

### Datos de la cohorte

`GET /api/course/course-cohorts/{id}` (scope `course.cohorts.read` o `course.enrollment.read`), para crear la comunidad si llega un request antes que el evento de activación.

**Color de la cohorte.** Esa misma respuesta trae `settings`, un documento libre. El docente elige el color en la configuración de la cohorte del front (`settings.color`, un hexadecimal `#RRGGBB`; vacío significa sin color) y `GET /api/community/cohorts/{cohortId}` lo devuelve como `cohort_color`:

- Solo se acepta `#` y seis dígitos hexadecimales; cualquier otra cosa (un texto, un número, `settings` que no es un objeto) se trata como "sin color" y **nunca rompe el alta** de la comunidad.
- No se guarda en `cohort_communities`: el docente puede cambiarlo, así que se lee con una caché Caffeine del mismo TTL que la de membresía (`app.cache.membership-ttl`, 3 min por defecto). Cada consulta de la cohorte, incluida la del alta, refresca esa caché.
- Es decoración. Si `tpi-course` no responde o no conoce la cohorte, `cohort_color` se omite y la comunidad sigue funcionando; ese resultado no se cachea, así que la próxima lectura vuelve a intentar. Que la cohorte no tenga color sí se cachea.

### Docentes de la cohorte

`GET /api/course/course-cohorts/{cohortId}/participants?role={role}&page={page}&size=100` (scope `course.enrollment.read`), para saber a qué docentes avisarles de un reporte nuevo. Se pide con `role=PROFESSOR` y `role=GESTOR`, y se usan solo `user_id` y `status`: un `status` distinto de `ACTIVE` es un docente dado de baja. No se usa `/professors`, que es solo para personas con rol `GESTOR` o `ADMIN`: un token de servicio pasaría únicamente porque `authz-starter` no evalúa `@RequirePermission` en llamadas M2M.

### Eventos consumidos (`courses.events`)

Productor `tema-02-cursos-matricula`; clave del mensaje `course_cohort_id`. Fuente: `tpi-course/.../events/CourseEventTypes.java`, `tpi-course/docs/KAFKA-EVENT-CONTRACTS.md`.

| Evento | Qué hace la comunidad |
|---|---|
| `COURSE_COHORT_ACTIVATED` | Crea la comunidad (`status=ACTIVE`) |
| `COURSE_COHORT_ARCHIVED` | Pasa la comunidad a `READ_ONLY` y libera todas las resoluciones (D18) |
| `STUDENT_UNENROLLED` | Invalida la caché de membresía y revoca una asignación de moderador si la había |
| `PROFESSOR_UNASSIGNED` | Invalida la caché de membresía |

- El modo solo lectura **lo decide únicamente `tpi-course`**. No hay endpoint manual de archivado.
- `PROFESSOR_ASSIGNED` no hace falta: la caché expira sola.
- `tpi-course` no publica nada cuando cambia un rol desde la pestaña de participantes; por eso la caché tiene vida corta (D2).

### Modelo

`cohort_communities.cohort_id` = `course_cohort_id` de `tpi-course`; `course_base_id` es el curso madre (en la propuesta se llamaba `course_id`).

### Contacto

**Equipo de `tpi-course` (grupo-01).**
- No hace falta pedirles cambios para el MVP.
- Pedido opcional (P9): que publiquen un evento cuando cambia un rol desde la pestaña de participantes.

---

## tpi-users: autores y cuentas

### Endpoints

| Endpoint | Auth | Devuelve | Uso en la comunidad |
|---|---|---|---|
| `GET /api/users/profile/{id}/mini` (`MiniProfileController.java:62`) | Persona logueada o scope `users.profile.read` | `id, first_names, last_names, github_username, avatar_url, banner_url, description` | Tarjeta de autor (HU-C5.2-T1) |
| `POST /api/users/by-ids` (`UserDirectoryController.java:132`) | scope `users.directory.by-ids` | Hasta 200 ids → `user_id, found, first_names, last_names, role, account_status` (**sin avatar**) | En listados: solo para los `found: false` del lote, o para todos si el lote falla |
| `POST /api/users/profile/mini/by-ids` (`MiniProfileController.java:91`), en `tpi-users@develop` desde el 18/10 | Persona logueada o scope `users.profile.mini.read` | Hasta 200 ids → `id, found, first_names, last_names, github_username, avatar_url`. `found: false` para cuenta inexistente, borrada o no activa, sin distinguirlas | Nombres y avatares de los autores en feed e hilo (HU-C5.2-T1); ver [Autores en los listados](#autores-en-los-listados-hu-c51-t1-y-hu-c52-t1) |

- `/mini` responde **404** si la cuenta no existe, está desactivada o todavía no está activa: las tres responden igual.
- `avatar_url` y `banner_url` son **URLs firmadas que vencen en 1 hora** (`tpi-users/docs/SPEC-user-mini-profile.md:164`). La caché de perfiles tiene que vivir **menos de 1 hora**; se usan 50 minutos.

### Tarjeta de autor (HU-C5.2-T1)

La comunidad expone `GET /api/community/users/{userId}/card`, para que el front no hable directo con `tpi-users`. `UsersClient.miniProfile` llama a `/mini` con un token `aud=users-service`, `scope=users.profile.read` (ya está en `needs` de `tpi-integration.yml`); `UserMiniProfiles` cachea y `UserCardService` arma la respuesta.

| Respuesta de `tpi-users` | Respuesta de la tarjeta | ¿Se cachea? |
|---|---|---|
| 200 con el perfil | 200, `status: "ACTIVE"` y los siete campos de `/mini` | Sí |
| 404 | 200, `status: "DEACTIVATED"`, `id` y el resto en `null` | Sí |
| Falla: token, timeout, otro 4xx, 5xx o cuerpo vacío | 503 `service-unavailable` con `Retry-After: 30` | **No** |

- **Forma:** la tarjeta tiene siempre las ocho claves (`status, id, first_names, last_names, github_username, avatar_url, banner_url, description`); un campo ausente va en `null`, como en `/mini`. Es un superconjunto del `{status: "DEACTIVATED"}` de la especificación.
- **Quién la ve:** cualquier persona logueada; un servicio recibe 403. No se pide pertenecer a una cohorte porque `tpi-users` ya le da `/mini` a cualquier persona logueada: el filtro no protegería nada.
- La tarjeta y las búsquedas de autores envían `organization_id` a Users. Toda petición sin organización del gateway recibe el 404 genérico; ese 404 no significa que la cuenta esté desactivada.
- **Por qué la falla es un error y no un nombre de relleno:** a diferencia de los nombres de un listado, la tarjeta se pide a propósito y el front tiene un estado de error con reintento (`SPEC-user-mini-profile.md` §3.3). Un 404 sí es una respuesta: se muestra "Usuario desactivado".
- **Caché:** Caffeine por `user_id`, `app.users.mini-profiles.ttl` (por defecto `50m`, variable `USERS_MINI_PROFILES_TTL`), con tope de 10.000 entradas. **El servicio no arranca con un TTL de 1 hora o más**: serviría avatares con la firma vencida. `UserMiniProfiles.evict(userId)` queda para el consumidor de `ACCOUNT_DEACTIVATED` (HU-C5.1-T2).
- **Sin bloqueo de la caché durante la llamada:** dos pedidos simultáneos del mismo usuario sin caché hacen dos llamadas. Se evitó `Cache.get(key, loader)` porque retiene un lock de la caché mientras espera al gateway (hasta el read timeout, ver abajo).
- **Límite conocido:** `/mini` está en `tpi-users@develop` pero no en `main` (release 2.1.0). Si el `tpi-users` desplegado no lo tiene, el gateway contesta 404 y la tarjeta dice `DEACTIVATED` para todos: por el status no se distingue de una cuenta desactivada.
- **Parte 2 de la tarea (mini perfil en lote en los listados):** hecha; ver la sección siguiente.

### Autores en los listados (HU-C5.1-T1 y HU-C5.2-T1)

Cada `author` de feed e hilo es `{user_id, display_name, avatar_url}`. `avatar_url` es la URL firmada que devuelve `tpi-users` (vence en 1 hora) o `null`. `UserDisplayNames` (`integration/users`) arma los lotes de hasta 200 ids, cachea por `user_id` y aplica este orden:

1. **Lote:** `UsersClient.miniProfilesByIds` llama a `POST /api/users/profile/mini/by-ids` con `{"user_ids": [...]}` y un token `aud=users-service`, `scope=users.profile.mini.read`. Si todos los autores están activos, es **la única llamada** (CA3 de HU-C5.2).
2. **Solo los `found: false`:** el lote no distingue "desconocido" de "desactivado", así que esos ids van a `POST /api/users/by-ids` (`UsersClient.usersByIds`, `scope=users.directory.by-ids`) y conservan los nombres de HU-C5.1, sin avatar.
3. **Si el lote falla** (token rechazado porque el scope no está habilitado, 404 si el `tpi-users` desplegado no tiene el endpoint, 403, 5xx, timeout), **todos** los ids del lote van a `/by-ids`: el listado se ve como antes de HU-C5.2, con nombres y sin avatares. Se loguea un WARN.

| Respuesta | `display_name` | `avatar_url` | ¿Se cachea? |
|---|---|---|---|
| Lote: `found: true` | `first_names + " " + last_names` | La del lote | Sí |
| Lote: `found: false` → `/by-ids`: `found: false` | `Usuario desconocido` | `null` | Sí |
| Lote: `found: false` → `/by-ids`: otro estado | `Usuario desactivado` | `null` | Sí |
| Lote falla → `/by-ids` responde | Según la tabla de `/by-ids` de abajo | `null` | Sí (*) |
| Falla `/by-ids`, o un id que no vino en ninguna respuesta | `Usuario` | `null` | **No** |

(*) Consecuencia aceptada: si el lote estuvo caído, ese autor queda sin avatar hasta que vence su entrada (50 minutos).

- **TTL:** `app.users.display-names.ttl` tiene que ser menor a 1 hora, porque la caché ahora guarda URLs firmadas. El servicio no arranca con 1 hora o más, igual que la caché de la tarjeta.
- **Capas:** los DTO de `posts` no dependen de `integration` (regla de `ArchitectureTest`); `PostAuthors` (`posts/services`) traduce `AuthorSummary` a `PostAuthorResponse`.

#### Contrato de `/by-ids` (nombres)

`UsersClient.usersByIds` hace **una** llamada a `POST /api/users/by-ids` con `{"user_ids": [...]}` y un token `aud=users-service`, `scope=users.directory.by-ids` (token del proveedor compartido, igual que el resto del cliente).

**Contrato verificado contra `tpi-users@develop`** (`UserDirectoryController.java:132`, `ByIdsRequest.java:20`, `UserByIdResponse.java`):

- `user_ids` con 1 a 200 ids; fuera de rango es `400 validation`. Sin el scope es `403 access-denied` (no 401).
- Una fila por id distinto, en el orden pedido: `user_id, found, first_names, last_names, role, account_status`. Si `found` es `false`, la fila trae solo `user_id` y `found`.
- `found: true` es una cuenta no borrada **en cualquier estado** (`ACTIVE`, `PENDING_EMAIL`, `PENDING_COURSE`, `DEACTIVATED`): hay que mirar `account_status`.

| Respuesta de `tpi-users` | `display_name` | ¿Se cachea? |
|---|---|---|
| `found: true`, `ACTIVE` | `first_names + " " + last_names` | Sí |
| `found: false` | `Usuario desconocido` | Sí |
| `found: true`, cualquier otro estado | `Usuario desactivado` | Sí |
| Falla: token, timeout, 4xx, 5xx, cuerpo inválido, o un id que no vino en la respuesta | `Usuario` | **No** |

- **Caché:** Caffeine por `user_id`, `app.users.display-names.ttl` (por defecto `50m`, variable `USERS_DISPLAY_NAMES_TTL`), con tope de 10.000 entradas. Solo los ids que faltan en la caché van a la red, en lotes de 200 como máximo.
- **Fallas:** un listado nunca se rompe por los nombres. El lote que falla queda en `Usuario`, se loguea un WARN (sin el token) y **no se cachea**, para que el próximo listado reintente: cachear la falla 50 minutos dejaría todo en `Usuario` casi una hora después de que `tpi-users` vuelva. Un lote que falla no afecta a los demás.
- **Invalidación:** `UserDisplayNames.evict(userId)` borra un usuario de la caché. La usa el consumidor de `ACCOUNT_DEACTIVATED` (HU-C5.1-T2).
- **Sin transacción abierta:** la llamada se hace después de que la transacción de lectura terminó (en el feed, después del snapshot de `FeedService`).
- **Timeouts:** el `RestClient` del gateway (`HttpClientConfig`) tiene un connect timeout de 2 s (`app.http.connect-timeout`) y un read timeout de 3 s (`app.http.read-timeout`), cubierto por `HttpClientTimeoutTest`. Si `tpi-users` queda colgado, el listado espera como máximo ese tiempo y el autor cae en `Usuario`.

### Eventos consumidos (`users.events`)

| Evento | Qué hace la comunidad |
|---|---|
| `ACCOUNT_DEACTIVATED` | Invalida la caché del perfil y revoca una asignación de moderador vigente |

`tpi-users` no publica un evento de perfil actualizado (búsqueda: `PROFILE_UPDATED`, `USER_UPDATED`, `AVATAR_`, `NAME_CHANGED`). Por eso la caché de perfiles depende solo del tiempo de vida.

### Contacto

**Equipo de Identidad / `tpi-users`.**
- Mini perfil en lote (HU-C0.0-T4): lo pedimos en [tpi-users#171](https://github.com/2026-P4-BE/tpi-users/issues/171) y lo resolvieron en [tpi-users#173](https://github.com/2026-P4-BE/tpi-users/pull/173), con el endpoint y el scope `users.profile.mini.read` en el catálogo por defecto (`users.scopes.catalog`). La comunidad lo usa en los listados. Falta (a) sumar `users.profile.mini.read:users-service` a `USERS_SCOPE_CATALOG` en `tpi-system-compose`, porque esa variable reemplaza al catálogo por defecto, (b) volver a sembrar los clientes de servicio aprobados, entre ellos `community-service`, y (c) que todo llegue a `main` y al servidor. Hasta entonces los listados muestran nombres sin avatares.
- Además gestionan el onboarding y la siembra de credenciales.

---

## tpi-notifications: avisos

La comunidad publica en su propio topic `community.events` (D3). El contrato de los 4 eventos está en [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md#eventos-producidos-communityevents).

### Lo que hace la comunidad

- Publica los 4 eventos `COMMUNITY_*` por **outbox transaccional**, con envelope de 6 campos en snake_case y `event_version = 1` (notifications descarta cualquier otro valor: `NotificationService.java:41,170-176`).
- Clave del mensaje: `recipient_user_id`. Serialización JSON texto (`StringSerializer`), sin headers de tipo Java. Header opcional `traceparent`.
- No emite avisos cuando el actor es el mismo que el destinatario.
- `recipient_user_id` es un campo genérico. Hoy notifications espera `student_id` o `docente_id` (`NotificationRecipientResolver.java:21,30,61`), pero como el listener de `community.events` es nuevo, puede leer este campo directamente. El destinatario puede ser alumno o docente.

### Lo que tiene que hacer el equipo de `tpi-notifications`

1. Agregar `community.events` y `community.events.DLT` en `tpi-notifications/event-bus/init-topics.sh` y en el script espejo. **La creación automática de topics está apagada.**
2. Crear un listener nuevo para `community.events`, siguiendo `notifications/listener/MarketEventsListener.java`.
3. Migración Flyway con una fila por tipo en `notification_trigger_catalog` (`trigger_id = event_type`, `channel = 'IN_APP'`, `status = 'ACTIVO'`) y un template `APROBADA` por tipo en `notification_templates`. El ejemplo a copiar es `V30__chat_notification_templates.sql`.
4. Resolver el destinatario desde `recipient_user_id`.

- **Canal:** in-app, con push en vivo por SSE (`GET /api/notifications/stream`). El email existe solo para tipos `EMAIL_*` y no se usa en el MVP.
- **Idempotencia del lado de ellos:** deduplican por `event_id`, hacen 3 reintentos y después mandan el mensaje a la DLT.

### Contacto

**Equipo de `tpi-notifications` (Tema 11 / Grupo 2, dueño del event-bus).**
- Acordar el payload y los textos de los templates.
- Que creen el topic, el listener, los triggers y los templates (HU-C0.0-T3).

---

## tpi-engine-challenge: desafíos y resoluciones

### Dueño de `challenge_id`

`tpi-engine-challenge` (g09) crea el UUID del desafío. `tpi-practical-challenge` y `tpi-theoristcal-challenge` solo guardan una referencia a ese mismo UUID (`tpi-practical-challenge/.../PracticalChallengeRequest.java:31-36`, `tpi-theoristcal-challenge/.../V20260926100000__hu64_content_challenge_id.sql`). La comunidad se integra **solo con el motor**.

### Validar el desafío

```
GET /api/engine-challenge/challenges/{challengeId}
Scope requerido: challenges.catalog.read
Respuesta:         { id, status, current_version, type }
```

- **200** con `status` (`DRAFT`, `PUBLISHED`, `ARCHIVED`). La comunidad solo acepta resoluciones de desafíos `PUBLISHED`.
- **404** significa que el desafío no existe.
- La comunidad **ya no usa `due_date`** del catálogo (D18): la fecha de cierre de un desafío en la cohorte es la ventana de Roadmap ([sección siguiente](#ventana-de-apertura-de-desafíos-roadmap)). Según la verificación del 2026-10-18, la respuesta trae solo `id`, `status`, `current_version` y `type`; `due_date` solo aparece en `ChallengeResponse`, que se sirve únicamente a roles de autoría (`ChallengeController.java:148-165`).
- **Estado del código:** `ChallengeSummary` ya no lee `due_date` (solo `id`, `status`, `currentVersion` y `type`, e ignora campos desconocidos) y `ChallengeResolutionValidator` solo mira `CHALLENGE_COMPLETED`.
- **Caché:** Caffeine de unos 10 minutos por `challenge_id`.

### Eventos consumidos (`challenges.events`)

Productor `tema-03-challenges-service`; clave del mensaje `id_user`. Fuente: `tpi-engine-challenge/.../shared/events/ChallengeClosurePayload.java`, `AttemptExpiredPayload.java`, `AttemptClosureEventAssembler.java:138,156`.

| Evento | Qué hace la comunidad |
|---|---|
| `CHALLENGE_COMPLETED` | Registra el cierre en `challenge_closures`, que habilita **publicar** (no ver), e invalida la caché de liberación del par |
| `ATTEMPT_EXPIRED` | Invalida la caché de liberación del par sin registrar cierre (D18): es una notificación operativa, no un cierre, y no habilita ver ni publicar |
| `CHALLENGE_ABORTED` | Invalida la caché de liberación del par sin registrar cierre (D9, D18): el alumno puede abrir otro intento si le queda cupo, y no habilita ver ni publicar |

**Importante:** `id_course` **es el id de la cohorte** (`course_cohort_id`), aunque el nombre diga otra cosa; g09 lo confirmó el 2026-10-20. El ensamblador lo completa con `attempt.getCourseCohortId()`.

Ningún evento de este topic habilita ver una resolución por sí solo. La regla de visibilidad está en [ARQUITECTURA.md](ARQUITECTURA.md#8-visibilidad-de-resoluciones-de-desafíos-d9-d18).

**Estado del código:** `ChallengeEventsConsumer` está implementado según D18: `CHALLENGE_COMPLETED` registra el cierre e invalida la evaluación de liberación; `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` solo la invalidan, sin registrar cierre. Cualquier otro evento se ignora.

### Intentos abiertos (engine-challenge)

**Disponible en Engine** (tpi-engine-challenge#151, derivado de #125) y con el scope `attempts.open.read` ya ofrecido en el registry y declarado en los `needs` de `community-service` (onboarding tpi-system-compose#234). **Consumido por la comunidad (HU-C7.3-T1)** desde `ChallengeClient.openAttemptCount(cohortId, challengeId)`. Con la ventana de Roadmap, es una de las dos condiciones para liberar un desafío en la cohorte (D18).

```
GET /api/engine-challenge/courses/{courseId}/attempts/open-count
Audiencia: engine-challenge-service
Scope requerido: attempts.open.read
Respuesta: {"open_count": N}
Parámetro opcional: challenge_id
```

- `courseId` es el `course_cohort_id`. La liberación exige **0 intentos abiertos**.
- El filtro `challenge_id` está disponible en Engine ([tpi-engine-challenge#341](https://github.com/2026-P4-BE/tpi-engine-challenge/issues/341), cerrado en el PR #354) y el cliente lo envía siempre (`?challenge_id=`): cuenta solo los intentos abiertos de ese desafío. Un Engine anterior ignoraría el parámetro y devolvería el conteo de toda la cohorte, que es conservador (solo demora la liberación). Un `challenge_id` inválido da 400 y se trata como falla (fail-closed).
- Según #354, los intentos anulados y los rechazados por entrega tardía no cuentan como abiertos (D18).
- **Fail-closed:** timeout, 4xx (403 incluido), 5xx o fallo del token de servicio hacen que el cliente lance `CommunityException` 503; un cuerpo sin un `open_count` válido (ausente o negativo), 502. `ChallengeReleaseService` lo traduce a "no liberado": registra un WARN (sin tokens) y reintenta más tarde. Nunca se libera por error. El conteo no se cachea en el cliente.
- **Caché:** corta, por par `(cohorte, desafío)`, en `ChallengeReleaseService` (propiedad `app.challenges.release-cache-ttl`, 3 minutos por defecto) y solo mientras el par no está liberado. Las fallas no se cachean. `ChallengeReleaseService.invalidateEvaluation(cohortId, challengeId)` la descarta; lo usan los eventos de `challenges.events` (HU-C7.2-T1). La caché es Caffeine en memoria local; con más de una réplica del microservicio en el consumer group, las demás instancias esperan el vencimiento del TTL. Una vez guardada la fila en `challenge_releases`, no se vuelve a consultar.
- **Barrido del feed:** el listado de posts de un alumno consulta los desafíos con resoluciones sin liberar y los evalúa a lo sumo una vez por cohorte y ventana (`FeedReleaseSweep`, propiedad `app.challenges.release-sweep-ttl`, 5 segundos por defecto). `0s` desactiva tanto la caché como la unificación de requests concurrentes; los valores negativos impiden el arranque. Cada desafío se evalúa de forma aislada y el intento se recuerda durante la ventana aunque una dependencia falle, evitando una tormenta de reintentos. Las requests concurrentes esperan como máximo `app.challenges.release-sweep-wait-timeout` (1 segundo por defecto); después continúan con el feed mientras el primer barrido termina. Las otras cohortes nunca se bloquean. Una liberación aparece en el feed a lo sumo una ventana después, más la caché por par de arriba. Los docentes no hacen el barrido.

### Contacto

**Equipo de `tpi-engine-challenge` (g09).** Pedidos (HU-C0.0-T5):
1. ~~Que agreguen `due_date` a la respuesta del catálogo (P5).~~ Ya no hace falta: D18 toma la fecha de Roadmap.
2. ~~Que confirmen si el motor bloquea entregas después de `due_date` (P6).~~ Respondido el 2026-10-20: depende de la política de entrega tardía; con `late_policy = REJECT` la entrega rechazada genera `CHALLENGE_ABORTED` (D18).
3. ~~Que confirmen si un alumno puede reintentar después de `CHALLENGE_ABORTED`, y que `id_course` es siempre la cohorte (P7).~~ Confirmado el 2026-10-20 (D9, D18).
4. ~~Filtro opcional `challenge_id` y confirmación de que los intentos anulados y los rechazados por entrega tardía no cuentan como abiertos.~~ Entregado en tpi-engine-challenge#341 / #354. Nada pendiente con Engine.

---

## tpi-roadmap: ventana de apertura de los desafíos

### Ventana de apertura de desafíos (Roadmap)

**Cliente implementado (HU-C7.3-T1): `RoadmapClient.findWindow(cohortId, challengeId, organizationId)`.** Anunciado en [tpi-roadmap#269](https://github.com/2026-P4-BE/tpi-roadmap/issues/269); mientras Roadmap no lo despliegue o no ofrezca el scope, la llamada falla y rige el fail-closed. Es la otra condición para liberar un desafío en la cohorte (D18).

```
GET /api/roadmap/courses/{courseCohortId}/challenges/{challengeId}/window
Audiencia: roadmap-service
Scope: roadmap.restrictions.read
Respuesta: {"challenge_id", "course_cohort_id", "from", "until"}, con from (inclusivo) y until (exclusivo, nullable), ambos ISO-8601 con offset
404: el desafío no está en ningún nodo de la cohorte
503: Courses no responde (detrás de Roadmap)
```

- `courseCohortId` es el `course_cohort_id`, el mismo valor que Engine recibe como `courseId`.
- El token de servicio se pide con la organización de la cohorte (`token("roadmap-service", [roadmap.restrictions.read], null, organizationId)`), que `ChallengeReleaseService` lee de `cohort_communities` y nunca del contexto de seguridad del hilo. Sin organización el cliente responde el 404 genérico antes de pedir el token o llamar a Roadmap. Roadmap (`roadmap#389`) va a rechazar con 403 `organization-required` los tokens sin organización; el pedido con organización exige `users#237` y `system-compose#335`. La caché de ventanas sigue por `(cohorte, desafío)`, porque una cohorte pertenece a una sola organización.
- El cliente devuelve `Optional.empty()` ante un 404 y lanza `CommunityException` 503 ante un 403, un 5xx (el 503 de Roadmap incluido), un timeout, un fallo del token de servicio o un cuerpo vacío.
- `ChallengeReleaseService` aplica la regla: libera cuando `until` no es nulo, ya no es posterior a ahora y Engine informa 0 intentos abiertos; guarda la fila con `INSERT ... ON CONFLICT DO NOTHING` en `challenge_releases` (migración `V2`). Si el par ya figura en esa tabla, no consulta a ninguno de los dos servicios.
- `ChallengeReleaseService.windowUntil(cohortId, challengeId)` expone el `until` (vacío si es nulo, desconocido o Roadmap falla) y `unlocksAt(cohortId, challengeId)` lo devuelve solo si es futuro, para el `unlocks_at` de la UI.

- Roadmap es la fuente autoritativa: resuelve las restricciones (comisiones, `ANY` y `GROUP`, excepciones o prórrogas por alumno) y devuelve `until = null` si para alguien la apertura no cierra. La comunidad **no** agrega fechas por comisión: usa el `until` tal cual lo informa Roadmap. Solo se libera cuando ese `until` no nulo venció y Engine informa 0 intentos abiertos. Con `until` nulo la liberación por esta vía no ocurre (queda el archivo de la cohorte).
- `unlocks_at` del feed `tab=resolutions` es este `until` (una estimación, porque además tiene que haber 0 intentos abiertos), solo cuando las resoluciones bloqueadas son de un único desafío y el `until` es futuro.
- **Fail-closed:** timeout, 5xx, 403, 404, un fallo del token o un cuerpo vacío se tratan como "no liberado", con WARN (sin tokens), y se reintenta más tarde. `until` nulo tampoco libera.
- **Caché:** doble y corta. El cliente guarda la ventana que Roadmap respondió bien por par `(cohorte, desafío)` (propiedad `app.cache.roadmap-window-ttl`, 1 minuto por defecto; el 404 y los errores no se cachean). El servicio guarda además la evaluación completa (ver Engine). `invalidate` descarta las dos. Una vez liberado el par, no se consulta más.
- Mientras el endpoint o el scope no existan, las resoluciones se liberan solo al archivar la cohorte (D18).
- **Onboarding:** `roadmap.restrictions.read` ya está en los `needs` de `tpi-integration.yml` y en los `offers` de Roadmap (D18). El pedido de token falla hasta que el grant del cliente `community-service` en la plataforma incluya el scope; hasta entonces rige el fail-closed.

### Contacto

**Equipo de `tpi-roadmap`.** Pedido: [tpi-roadmap#269](https://github.com/2026-P4-BE/tpi-roadmap/issues/269) (endpoint de ventana y scope `roadmap.restrictions.read`).

---

## Garage: almacenamiento de adjuntos

### Alta del bucket

Entrada en `tpi-system-compose/registry/storage.yml` (la aplica `scripts/garage-provision.sh`):

```yaml
  community-attachments:
    owner: community-service
    quota: <a definir con plataforma>
```

- Cada servicio tiene **su propia credencial de Garage** y solo puede leer y escribir **sus propios buckets** (`docs/storage.md`, sección "Isolation between buckets").
- Toda entrada necesita una cuota. Propuesta: 2 GiB (pendiente de confirmar).
- El bucket lleva una regla de ciclo de vida que borra `pending/` después de 1 día.

### Configuración

- `S3_ENDPOINT=http://garage:3900`: para `HEAD`, copia y borrado desde el contenedor.
- `S3_PUBLIC_ENDPOINT=http://<MESH_ADDRESS>:3900`: para firmar las URLs que recibe el navegador. El edge de la plataforma reescribe ese origen a `/_s3`.
- Las credenciales salen del árbol de configuración que renderiza Vault; no van en el compose.

El flujo de subida y descarga está en [ARQUITECTURA.md](ARQUITECTURA.md#7-adjuntos-en-garage-d4).

### Contacto

**Equipo de plataforma / Identidad (`tpi-system-compose`).** Pedir el alta del bucket, la cuota y la credencial de Garage para `community-service` (HU-C0.0-T2).

---

## UI kit del front

El front se construye con el UI kit `@2026-p4-fe/ui` (equipo de la org `2026-P4-FE`). Los componentes que faltan se piden con `npm run ui-kit:issue` (HU-C0.0-T7). Detalle en [FRONTEND.md](FRONTEND.md).

---

## `tpi-llm`: notas del agente en los foros (D19)

Solo por eventos; la comunidad no llama a `tpi-llm` por HTTP.

| Dirección | Topic | Evento | Qué hace |
|---|---|---|---|
| Produce | `community.events` | `COMMUNITY_AGENT_MENTIONED` (key `request_id`) | Pide al agente que responda una mención a `@agente` en un post, una respuesta o un comentario. |
| Consume | `llm.events` | `AGENT_MENTION_RESOLVED` (`source: COMMUNITY`) | Completa la nota del agente: `READY`, `BLOCKED`, `DISCARDED`, `LIMITED` o `FAILED`. |

- `tpi-llm` aplica el switch del curso (apagado por defecto), la cuota y el freno de bucles, y busca solo en material de secciones abiertas para todo el curso. Si el agente está apagado o el curso no tiene IA, contesta `DISCARDED` y la nota se cierra sin texto.
- Contratos: [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md#eventos-consumidos-llmevents-d19) y [`docs/KAFKA-EVENT-CONTRACTS.md`](../docs/KAFKA-EVENT-CONTRACTS.md). El contrato lo propuso `tpi-llm` el 2026-10-22 y se publica en su AsyncAPI 9.11.0 cuando se cierre.

---

## Integraciones futuras (fuera del MVP)

| Servicio | Integración posible | Contacto |
|---|---|---|
| `tpi-llm` (g03) | Moderación automática antes de publicar con `POST /api/llm/moderation/v1/decisions` (scope `llm.moderation.decide`, `ModerationDecisionController.java:51`). D7 la deja para la fase 2; las notas del agente (D19) ya están integradas. | Equipo de `tpi-llm` |
| `tpi-backoffice` (grupo-06) | Ingestar `community.events` en sus reportes, registrando la fuente en su tabla `SourceContract`. | Equipo de backoffice |
| `tpi-roadmap` / `tpi-accounting` | Reputación convertida en XP o monedas. Hoy no tienen una API genérica para otorgarlas; hace falta un contrato nuevo. | Equipos de roadmap y accounting |
