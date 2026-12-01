# Datos de prueba para la prueba de punta a punta (HU-C9.1-T1)

Cómo dejar lista, en el entorno del equipo, **una cohorte activa con un alumno inscripto
`VALIDATED` y un profesor asignado**, y cómo obtener la sesión de cada uno para probar la
comunidad de punta a punta (front → gateway → `community-service`).

La comunidad no tiene usuarios ni cohortes propios: el rol de cada persona en una cohorte lo
resuelve `tpi-course` (`GET /api/course/course-cohorts/{id}/membership`, ver
[INTEGRACIONES.md](../docs-community/INTEGRACIONES.md#tpi-course-cohortes-membresía-y-roles)).
Por eso los datos de prueba viven en `tpi-course` y `tpi-users`, no en esta base.

> **Fuente de cada paso.** Los endpoints, cuerpos y reglas salen del código de
> `tpi-course@develop` (`9e73ae5`) y `tpi-users@develop`, leído el 20/10/2026. Si alguno de
> esos repos cambia el contrato, este documento hay que actualizarlo junto con él.

## 0. Antes de empezar

| Qué | Dónde |
| --- | --- |
| Plataforma levantada (gateway, `users-service`, `course-service`, Kafka, Mailpit) | `tpi-system-compose`: `.tpi/platform/up.sh local` (ver su `docs/flows.md`) |
| `community-service` registrado en el gateway | Onboarding de [INTEGRACIONES.md](../docs-community/INTEGRACIONES.md#onboarding-en-la-plataforma) |
| `course-service` con el **seed de desarrollo** aplicado | En `tpi-course`: `make db-up` (suma `db/dev-seed` a Flyway) |
| Bandeja de mails de prueba | Mailpit, `http://localhost:8025` (en el servidor compartido, `:8025` por la tailnet) |

En los comandos, `GW` es la URL del gateway tal como la ve el navegador. Todas las llamadas
llevan la cookie de sesión `fu_at`: nunca se arma un header `X-User-*` a mano (el gateway los
borra).

```bash
GW=http://localhost:8080   # ajustar al puerto del gateway de tu entorno
```

## 1. Ids fijos del seed de `tpi-course`

`tpi-course/src/main/resources/db/dev-seed/R__seed_dev_data.sql` crea, con los mismos UUID en
todos los entornos de desarrollo:

| Recurso | Id |
| --- | --- |
| Materia (`course_base`) «Programacion IV» | `725a8647-57b9-43d8-9d3c-475ef929c255` |
| **Cohorte activa** | `7926fe83-ab14-40b7-b146-63724c7f1586` |
| Profesor del seed (`course_cohort_professor`) | `2db91e4f-a408-4b4f-85ec-a68804984cad` |

**Usar esa cohorte.** El profesor del seed es solo un id: no existe como cuenta en
`tpi-users`, así que no se puede loguear. El paso 3 asigna un profesor real a la misma
cohorte.

El seed no trae alumnos: el paso 4 inscribe uno.

```bash
COHORT=7926fe83-ab14-40b7-b146-63724c7f1586
```

## 2. Sesión de administrador

`users-service` crea un ADMIN al arrancar si no hay ninguno (`users.bootstrap.*`): mail
`ADMIN_BOOTSTRAP_EMAIL` (por defecto `admin@frc.utn.edu.ar`) y contraseña
`ADMIN_BOOTSTRAP_PASSWORD` (en Vault, `secret/tpi/<equipo>/env`, o en el `.env` local).

```bash
curl -s -c admin.txt -H 'Content-Type: application/json' \
  -d '{"email":"admin@frc.utn.edu.ar","password":"<ADMIN_BOOTSTRAP_PASSWORD>"}' \
  "$GW/api/users/public/auth/login"
```

`admin.txt` queda con la cookie `fu_at`. Si la respuesta pide segundo factor
(`/api/users/public/auth/2fa/verify`), el código llega a Mailpit.

## 3. Profesor asignado a la cohorte

1. **Cuenta de profesor.** Con la sesión de admin, invitar a la persona desde el backoffice
   del front (padrón de staff) con rol `PROFESSOR`. La invitación llega por mail (Mailpit) y
   se completa en `/api/users/public/staff-invitations/register` + `verify-otp`, o desde el
   enlace del mail en el front. `users-service` no expone un alta directa de staff por API:
   solo invitación, reenvío (`POST /api/users/staff-invitations/{id}/resend`) y baja.
2. **Su id.** Logueado como el profesor, `GET $GW/api/users/me` devuelve su `id`.
3. **Asignarlo a la cohorte** (ADMIN o GESTOR):

   ```bash
   curl -s -b admin.txt -H 'Content-Type: application/json' \
     -d '{"professor_id":"<ID_PROFESOR>","rol":"PROFESSOR"}' \
     "$GW/api/course/course-cohorts/$COHORT/professors"
   ```

   `rol` acepta `GESTOR`, `PROFESSOR` y `PROFESSOR_READ_ONLY` (el campo se llama así, `rol`,
   en el contrato de `tpi-course`).

## 4. Alumno inscripto `VALIDATED`

Un alumno cuenta para la comunidad solo con una inscripción **`VALIDATED` y activa**. El
camino corto es el padrón: quien está en el padrón queda validado automáticamente
(`Enrollment.createFromRoster`).

1. **Sumar su mail al padrón de la cohorte** (ADMIN, GESTOR o profesor con permiso):

   ```bash
   curl -s -b admin.txt -H 'Content-Type: application/json' \
     -d '{"institutional_email":"alumno.e2e@frc.utn.edu.ar"}' \
     "$GW/api/course/course-cohorts/$COHORT/student-roster/entries"
   ```

   La cohorte del seed está activa, así que la invitación sale en el acto. El mail tiene que
   ser de un dominio habilitado (si no, `users-service` responde `email-not-whitelisted`).
2. **Registrar al alumno.** Abrir el enlace del mail en Mailpit y completar el registro en el
   front (o `POST $GW/api/users/public/invitations/register` con el token del enlace). El
   código de 6 dígitos llega a Mailpit y se confirma en `.../invitations/verify-otp`.
3. Al terminar el registro, `tpi-course` crea la inscripción desde el padrón, ya `VALIDATED`.

**Si el alumno ya tenía cuenta**, que se inscriba con el código de la cohorte y el profesor
apruebe la excepción:

```bash
# código de invitación de la cohorte (ADMIN, GESTOR o profesor): POST lo genera o lo devuelve
curl -s -b admin.txt -X POST "$GW/api/course/course-cohorts/$COHORT/invitation-code"

# el alumno, con su sesión: queda PENDING si no estaba en el padrón
curl -s -b alumno.txt -H 'Content-Type: application/json' \
  -d '{"invitation_code":"<CODIGO>","student_number":"<LEGAJO>"}' \
  "$GW/api/course/enrollments"

# el profesor aprueba la excepción: pasa a VALIDATED
curl -s -b profesor.txt -H 'Content-Type: application/json' \
  -d '{"reason":"Datos de prueba e2e"}' \
  "$GW/api/course/enrollments/<ID_INSCRIPCION>/approve-exception"
```

## 5. Sesiones para la prueba

Una cookie por persona, con el mismo login del paso 2:

```bash
curl -s -c profesor.txt -H 'Content-Type: application/json' \
  -d '{"email":"<MAIL_PROFESOR>","password":"<CLAVE>"}' "$GW/api/users/public/auth/login"
curl -s -c alumno.txt -H 'Content-Type: application/json' \
  -d '{"email":"alumno.e2e@frc.utn.edu.ar","password":"<CLAVE>"}' "$GW/api/users/public/auth/login"
```

En el navegador alcanza con loguearse en el front: la cookie `fu_at` es `HttpOnly` y viaja
sola.

## 6. Comprobar que quedó bien

La comunidad responde el rol que resolvió para cada sesión:

```bash
curl -s -b alumno.txt   "$GW/api/community/cohorts/$COHORT/me"   # cohort_role: STUDENT
curl -s -b profesor.txt "$GW/api/community/cohorts/$COHORT/me"   # cohort_role: PROFESSOR
curl -s -b alumno.txt   "$GW/api/course/enrollments/me"          # status: VALIDATED
```

La primera llamada a `/api/community/cohorts/$COHORT` crea la comunidad de la cohorte si el
evento `COURSE_COHORT_ACTIVATED` todavía no llegó.

| Síntoma | Causa probable |
| --- | --- |
| `403` en `/me` del alumno | La inscripción no está `VALIDATED` o no está activa (paso 4). |
| `403` en `/me` del profesor | No está en `/course-cohorts/$COHORT/professors`, o su rol de plataforma no es `PROFESSOR`. |
| `401` | Falta la cookie `fu_at` o venció: repetir el login. |
| `503` o nombres «Usuario desconocido» | `community-service` sin cliente de servicio en el gateway (onboarding pendiente). |

## 7. Dejar todo como estaba

- Alumno: `POST $GW/api/course/enrollments/<ID_INSCRIPCION>/withdraw` y quitarlo del padrón.
- Profesor: `tpi-course` no expone la baja por API; `PATCH
  $GW/api/course/course-cohorts/$COHORT/professors/<ID_PROFESOR>` solo cambia su `rol` (por
  ejemplo a `PROFESSOR_READ_ONLY`). Para quitarlo, desde el backoffice.
- El seed de `tpi-course` es idempotente: `make db-reset` en `tpi-course` vuelve al estado
  inicial (borra los datos locales de ese servicio).

## 8. Prueba manual de `CHALLENGE_COMPLETED` y resoluciones (HU-C9.2-T2)

Cuando no hay intentos reales disponibles, `scripts/e2e-challenge-resolution-event.sh`
publica un evento `CHALLENGE_COMPLETED` de prueba y comprueba el efecto observable en la API:

1. Antes del evento, el alumno no puede publicar una resolución de ese desafío (HTTP 403).
2. El script publica en `challenges.events` un envelope válido, con el productor
   `tema-03-challenges-service`, `id_user`, `challenge_id` e `id_course` (el UUID de la cohorte).
3. Espera a que el consumidor procese el evento; la publicación del alumno pasa a HTTP 201.
4. Consulta el hilo y verifica que el alumno pueda leer la resolución que acaba de publicar.

La prueba es **solo para Kafka y gateway locales** (`localhost`, `127.0.0.0/8`; el broker
también admite `::1`). Rechaza destinos remotos para impedir que un evento sintético contamine
un entorno compartido. Ejecutarla con los servicios levantados localmente y con IDs de ese
entorno. El evento queda guardado en el topic local y la publicación queda en la base local.

Requisitos: `curl`, `jq`, `uuidgen`, `kafka-console-producer`, el gateway local levantado y una
sesión vigente del alumno en un cookie jar. `FORUM_ID` debe pertenecer a `COHORT_ID`; el UUID
de `CHALLENGE_ID` debe corresponder a un desafío `PUBLISHED` conocido por el servicio de retos.

```bash
STUDENT_COOKIE_JAR=./alumno.txt \
COHORT_ID=7926fe83-ab14-40b7-b146-63724c7f1586 \
STUDENT_ID=<UUID_DEL_ALUMNO> \
FORUM_ID=<UUID_DEL_FORO> \
CHALLENGE_ID=<UUID_DEL_DESAFIO_PUBLICADO> \
bash scripts/e2e-challenge-resolution-event.sh
```

Opcionalmente, se pueden definir `GATEWAY_URL` (default `http://localhost:8080`),
`KAFKA_SERVERS` (default `localhost:9094`, listener de host de la plataforma),
`KAFKA_BOOTSTRAP_SERVERS` (alias alternativo si no se definió `KAFKA_SERVERS`), `API_PREFIX` (default
`/api/community`) y `EVENT_TIMEOUT_SECONDS` (default 45). El script valida primero el estado
negativo, usa un ID de evento nuevo por ejecución y no imprime cookies ni credenciales. Si el
prechequeo devuelve HTTP 201 porque ya existe el cierre del alumno, borra lógicamente la
publicación recién creada y termina con error; hace falta otra tupla alumno/desafío/cohorte para
probar el estado anterior al evento. Si la limpieza falla, informa el ID para revisión manual.

**Alcance de D18:** `CHALLENGE_COMPLETED` habilita al alumno a publicar su propia resolución;
no libera resoluciones de otros autores. La liberación colectiva depende de `challenge_releases`
(Roadmap + cero intentos abiertos) o de que la cohorte esté archivada. Por eso el flujo e2e
verifica publicación y lectura de la resolución propia; la visibilidad bloqueada de resoluciones
ajenas se cubre en `ChallengeResolutionEndpointIT`.
## 9. Moderación punta a punta (HU-C9.2-T1, #9694)

Este recorrido usa los datos y sesiones de los pasos anteriores, más un segundo alumno,
designado moderador por el profesor. La prueba sigue una pregunta desde el reporte hasta la
auditoría; no se debe reutilizar una pregunta que ya esté oculta ni reportar dos veces el
mismo contenido con la misma cuenta.

Se necesitan cinco sesiones: `admin.txt`, `profesor.txt`, `alumno.txt` (quien reporta y es
autor), `moderador.txt` y `otro-alumno.txt` (quien comprueba la visibilidad). Los dos últimos
alumnos deben tener inscripción `VALIDATED` y activa en `COHORT`. Obtener sus ids con
`GET $GW/api/users/me` y verificar su membresía con `GET $GW/api/community/cohorts/$COHORT/me`.
El segundo alumno debe ser distinto del autor y del moderador.

### 9.1 Designar al alumno moderador

Con la sesión del profesor, designar al alumno previamente registrado. La asignación sin
`expires_at` no vence mientras no sea revocada:

```bash
MODERATOR_ID=<ID_MODERADOR>

curl -i -b profesor.txt -H 'Content-Type: application/json' \
  -d '{"student_user_id":"'"$MODERATOR_ID"'","reason":"Prueba e2e HU-C9.2"}' \
  "$GW/api/community/cohorts/$COHORT/moderators"
```

Esperado: `201` y el `student_user_id` designado. Un profesor con asignación activa previa
para el mismo alumno puede conservarla; si el endpoint responde `409`, consultar
`GET /cohorts/$COHORT/moderators` y continuar con la asignación vigente. Confirmar la
condición con `GET $GW/api/community/cohorts/$COHORT/me` usando `moderador.txt`:
`cohort_role` debe ser `STUDENT` e `is_cohort_moderator` debe ser `true` (el valor interno
`STUDENT_MODERATOR` no se envía como `cohort_role`).

### 9.2 Reportar desde el autor

Publicar una pregunta nueva desde el front como `alumno.txt`, en un foro de la cohorte, y
guardar el `id` devuelto como `POST_ID`. Por API, el endpoint es
`POST /api/community/forums/{forumId}/posts` con un cuerpo como
`{"title":"Pregunta de prueba ofensiva","content_markdown":"Texto para moderar","tags":["prueba"],"post_type":"QUESTION"}`.
Después, el autor la reporta:

```bash
POST_ID=<ID_PREGUNTA>

curl -i -b alumno.txt -H 'Content-Type: application/json' \
  -d '{"target_type":"POST","target_id":"'"$POST_ID"'","reason":"OFFENSIVE"}' \
  "$GW/api/community/cohorts/$COHORT/reports"
```

Esperado: `201`, reporte en `PENDING` y un `id` de reporte que se guarda como `REPORT_ID`.
El reporte no oculta la pregunta: antes de moderarla, verificar con `otro-alumno.txt` que
aparece en el feed `GET /api/community/cohorts/$COHORT/posts` y que
`GET /api/community/posts/$POST_ID` responde `200`.

### 9.3 Revisar la bandeja y ocultar

La bandeja solo es accesible para un rol con permiso `MANAGE_REPORTS`. El alumno moderador
consulta los pendientes y confirma que aparece `REPORT_ID` con `target_type = POST` y
`target_id = POST_ID`:

```bash
curl -s -b moderador.txt \
  "$GW/api/community/cohorts/$COHORT/reports?status=PENDING&page=0&size=20"
```

Ocultar la pregunta enlazando el reporte. Usar un motivo de acción concreto: se guarda en la
auditoría, y el reporte pasa a `RESOLVED` en la misma transacción.

```bash
curl -i -b moderador.txt -H 'Content-Type: application/json' \
  -d '{"action":"HIDE","reason":"Contenido ofensivo; verificado en HU-C9.2","report_id":"'"$REPORT_ID"'"}' \
  "$GW/api/community/posts/$POST_ID/moderation"
```

Esperado: `200`, `hidden = true`, `report_status = RESOLVED`. La acción de moderación no es
un cambio del estado del reporte aislado: también oculta el contenido y escribe su auditoría.

### 9.4 Comprobar la visibilidad desde otro alumno

Con `otro-alumno.txt`, volver a pedir el feed. La pregunta no debe aparecer en `items` y el
hilo debe responder `404` (se oculta también su existencia para ese alumno). Como control,
repetir `GET /api/community/posts/$POST_ID` con `alumno.txt`: el autor sí puede consultar su
contenido oculto y la respuesta indica `status = HIDDEN`.

```bash
curl -s -b otro-alumno.txt \
  "$GW/api/community/cohorts/$COHORT/posts?tab=recent&page=0&size=50"
curl -i -b otro-alumno.txt "$GW/api/community/posts/$POST_ID"  # esperado: 404
curl -i -b alumno.txt "$GW/api/community/posts/$POST_ID"       # esperado: 200, status HIDDEN
```

### 9.5 Confirmar la auditoría, el resultado y la limpieza

El docente consulta la auditoría filtrada por el moderador; esto valida que la delegación
queda atribuida al alumno y que el profesor puede leerla:

```bash
curl -s -b profesor.txt \
  "$GW/api/community/cohorts/$COHORT/moderation-audit?action=HIDE_CONTENT&target_type=POST&moderator_user_id=$MODERATOR_ID&page=0&size=20"
```

Esperado: un ítem para `POST_ID` con `moderator_user_id = MODERATOR_ID`,
`moderator_system_role = STUDENT`, `is_cohort_moderator_delegation = true`,
`action = HIDE_CONTENT` y el motivo enviado en el paso 9.3. El reporte debe dejar de aparecer
en `status=PENDING` y aparecer en `status=RESOLVED`.



El flujo queda **verde** cuando se cumplen conjuntamente estas comprobaciones: reporte nuevo
`PENDING`; visible antes de moderar; aparece en la bandeja; HIDE por el alumno moderador
responde `200` y resuelve el reporte; otro alumno deja de verlo; el autor conserva acceso al
hilo oculto; y el docente encuentra la acción con la delegación correcta en auditoría.

Para repetirlo, usar otra pregunta y otra cuenta reportante, o restaurar el contenido desde
un rol autorizado. Para limpiar los datos de la cohorte de desarrollo, seguir el paso 7
(`make db-reset` en `tpi-course` también elimina los datos locales de ese servicio).
