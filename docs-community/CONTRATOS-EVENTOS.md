# Contratos de eventos de `tpi-community`

Envelope, topics y payload de cada evento que la comunidad consume o produce en Kafka.

Última actualización: 2026-10-30

Este documento sigue el formato de `tpi-course/docs/KAFKA-EVENT-CONTRACTS.md` y es la base del `docs/KAFKA-EVENT-CONTRACTS.md` que va en el repo `tpi-community` (con JSON de ejemplo validados por un test de contrato). Las tablas `outbox_events` y `processed_events` están en [ARQUITECTURA.md](ARQUITECTURA.md#47-mensajería-outbox-y-deduplicación).

---

## 1. Envelope

Los eventos de Community usan los seis campos comunes más `organization_id`, todos en snake_case:

```json
{
  "event_id": "b3a1c0de-0000-4000-8000-000000000001",
  "event_type": "COMMUNITY_ANSWER_RECEIVED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:00:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": { }
}
```

| Campo | Regla |
|---|---|
| `event_id` | UUID nuevo por evento. Se **reutiliza en los reintentos** de publicación. |
| `event_type` | SCREAMING_SNAKE_CASE |
| `event_version` | `1`. `tpi-notifications` descarta cualquier otro valor (`NotificationService.java:41,170-176`). |
| `timestamp` | ISO-8601 en UTC (`YYYY-MM-DDTHH:mm:ssZ`). Los consumidores aceptan sufijo `Z` o `z`, offsets numéricos (`+HH:MM`, `+HHMM`) y formato local sin offset asumiendo UTC. |
| `producer` | `tema-NN-<servicio>` (NN = número de tema del servicio). El de la comunidad es `tema-14-community-service` (P2, cerrado). |
| `organization_id` | UUID de la organización propietaria, derivada de la fila persistida de cohorte; no se toma del request. El campo es aditivo y mantiene `event_version = 1`. |
| `payload` | Objeto en snake_case, específico de cada evento |

## 2. Reglas comunes

**Al producir:**
- Se publica con **outbox transaccional**: el evento se inserta en `outbox_events` dentro de la transacción de negocio y un relay lo publica después (como roadmap, backoffice, market y accounting).
- Serialización JSON texto (`StringSerializer`), sin headers de tipo Java. Headers `eventId`, `eventType`, `organization_id`, `X-Request-Id` y `traceparent`: los dos últimos salen de la fila outbox (capturados al escribir el evento) y, si la fila no los tiene, se derivan del `event_id` (W3C), estables entre reintentos (D19).
- No se emiten avisos cuando el actor es el mismo que el destinatario.

**Al consumir:**
- Todo listener deduplica por `(organization_id, consumer_id, event_id)` contra `processed_events` y acepta solo el `producer` y el `event_version` que espera. El header `organization_id`, si existe, debe coincidir con el envelope. Los campos desconocidos se ignoran.
- Un mensaje de un tipo que requiere organización y llega sin `organization_id` se rechaza para reintento y llega a `<topic>.DLT`; la organización nunca se deduce de datos del usuario ni de otros headers. Los eventos globales o de plataforma pueden traerlo nulo: los tipos que el consumidor no maneja se confirman sin procesar, y `ACCOUNT_DEACTIVATED` sin organización revoca las asignaciones en todas las organizaciones.
- Los mensajes que fallan van a `<topic>.DLT`.
- Un listener por topic, cada uno con su `groupId`.
- La creación automática de topics está apagada en la plataforma, así que todo topic nuevo tiene que estar en un script `init-topics.sh`. `community.events` y `community.events.DLT` ya están en el de `tpi-notifications` (`event-bus/init-topics.sh:34-35`), pero no en el de `tpi-system-compose`; se pidieron en tpi-system-compose#234.

## 3. Topics

| Dirección | Topic | Eventos | Consumer group |
|---|---|---|---|
| Consume | `courses.events` | `COURSE_COHORT_ACTIVATED`, `COURSE_COHORT_ARCHIVED`, `STUDENT_UNENROLLED`, `PROFESSOR_UNASSIGNED` | `community-service-courses` |
| Consume | `challenges.events` | `CHALLENGE_COMPLETED` (registra el cierre e invalida la caché de liberación); `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` (solo invalidan la caché de liberación, sin registrar cierre, D9 y D18) | `community-service-challenges` |
| Consume | `users.events` | `ACCOUNT_DEACTIVATED` | `community-service-users` |
| Consume | `llm.events` | `AGENT_MENTION_RESOLVED` con `source: COMMUNITY` (D19) | `community-service-llm` |
| Produce | `community.events` (+ `community.events.DLT`) | `COMMUNITY_ANSWER_RECEIVED`, `COMMUNITY_COMMENT_RECEIVED`, `COMMUNITY_ANSWER_ACCEPTED`, `COMMUNITY_CONTENT_MODERATED`, `COMMUNITY_REPORT_CREATED`, `COMMUNITY_AGENT_MENTIONED` (D19), `COMMUNITY_AGENT_REPLY_READY`, `COMMUNITY_REPORTS_PENDING_REMINDER`, `COMMUNITY_TEACHER_VALIDATION_CHANGED`, `COMMUNITY_REPORT_REVIEWED`, `COMMUNITY_MODERATOR_ASSIGNMENT_CHANGED`, `COMMUNITY_CONTENT_EDITED`, `COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED` | — |

---

## Eventos producidos: `community.events`

El contrato versionado de los trece eventos (doce avisos de campana y la solicitud al agente: `COMMUNITY_ANSWER_RECEIVED`, `COMMUNITY_COMMENT_RECEIVED`, `COMMUNITY_ANSWER_ACCEPTED`, `COMMUNITY_CONTENT_MODERATED`, `COMMUNITY_REPORT_CREATED`, `COMMUNITY_AGENT_MENTIONED`, `COMMUNITY_AGENT_REPLY_READY`, `COMMUNITY_REPORTS_PENDING_REMINDER`, `COMMUNITY_TEACHER_VALIDATION_CHANGED`, `COMMUNITY_REPORT_REVIEWED`, `COMMUNITY_MODERATOR_ASSIGNMENT_CHANGED`, `COMMUNITY_CONTENT_EDITED`, `COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED`) está en [`docs/KAFKA-EVENT-CONTRACTS.md`](../docs/KAFKA-EVENT-CONTRACTS.md#publicados-por-la-comunidad): payload, destinatario, JSON de ejemplo y lo que valida el consumidor. Es la única fuente de verdad, y `CommunityEventContractTest` la compara con lo que publica el código.

- **`COMMUNITY_CONTENT_MODERATED`:** se emite para `HIDE`, `RESTORE`, `DUPLICATE`, `CLOSE`, `REOPEN`, `LOCK` y `UNLOCK`, excepto auto-moderación y notas sin autor humano. `FEATURE` queda excluido. Se decidió mostrar la acción y el motivo escrito; el template se actualizó en Notifications V126 ([tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351)).
- **Productor:** `tema-14-community-service` (el tema 14 que asignó la cátedra, P2 cerrado).
- **Clave del mensaje:** `recipient_user_id`, salvo `COMMUNITY_AGENT_MENTIONED`, que no tiene destinatario y va con `request_id` (D19).
- El envelope incluye `organization_id`; `event_version` permanece en `1` por ser un campo aditivo.
- **Consumidor:** `tpi-notifications`. Los cuatro tipos originales fueron aceptados en tpi-notifications#203, con templates V55. Los siete tipos adicionales, templates V126/V127 y destinos de campana entraron en [tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351). Falta confirmar el despliegue y la prueba de punta a punta.
- **Recordatorios:** cada 48 horas por moderador designado vigente y cohorte activa, desde que el pendiente más antiguo alcanza 48 horas; evaluación horaria, cursor V20 y outbox atómicos. Solo alumnos designados, no docentes por rol.
- **Resoluciones liberadas (D18):** `COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED` avisa una sola vez por destinatario al registrarse la liberación global o por el archivo de la cohorte que decide `tpi-course` (el archivo manual del admin no libera ni avisa); solo alumnos con `CHALLENGE_COMPLETED` del desafío/cohorte/organización. Mismo topic, envelope v1 y key `recipient_user_id`; sin actor ni soluciones. Incluye `challenge_id`, destino y contexto público si existe. Liberación, cursor por destinatario y outbox atómicos (V21). Reconciliación cada minuto para entregas tardías, incluso tras archivo; no se reanuncian liberaciones históricas ya registradas.
- **Respuesta del agente disponible:** se avisa al solicitante cuando la nota pasa de `PENDING` a `READY`, sin contenido generado, y se conserva el aislamiento por organización.
- **`COMMUNITY_REPORT_CREATED`:** avisa a los moderadores cuando la cola de reportes pendientes de la cohorte deja de estar vacía. `tpi-notifications` todavía lo descarta como `unsupported_type`; falta que lo acepte y cree su template.
- **`COMMUNITY_AGENT_MENTIONED` (D19):** lo consume `tpi-llm` para responder una mención a `@agente` en un post, una respuesta o un comentario. Se emite en la misma transacción que crea la nota `PENDING`; su contrato está en [`docs/KAFKA-EVENT-CONTRACTS.md`](../docs/KAFKA-EVENT-CONTRACTS.md#community_agent_mentioned). `tpi-notifications` lo descarta como `unsupported_type`; falta confirmarlo con ellos.

---

## Eventos consumidos: `courses.events`

- **Productor:** `tema-02-cursos-matricula` (`tpi-course`).
- **Clave del mensaje:** `course_cohort_id`.
- **Fuente:** `tpi-course/.../events/CourseEventTypes.java`, `tpi-course/docs/KAFKA-EVENT-CONTRACTS.md`.

### COURSE_COHORT_ACTIVATED

- **Payload:** `course_cohort_id, course_base_id, institution_id, start_date, end_date`.
- **Qué hace la comunidad:** crea la comunidad con `status=ACTIVE`. Si llega un request antes que el evento, el alta se hace en ese momento con `GET /api/course/course-cohorts/{id}`.

```json
{
  "course_cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "course_base_id": "1a2b3c4d-6666-4e5f-8a9b-000000000050",
  "institution_id": "2b3c4d5e-7777-4f6a-9b0c-000000000060",
  "start_date": "2026-08-01",
  "end_date": "2026-12-15"
}
```

### COURSE_COHORT_ARCHIVED

- **Payload:** `course_cohort_id, course_base_id, archived_at, actor_id` (`actor_id` puede ser `null`).
- **Qué hace la comunidad:** pasa la comunidad a `READ_ONLY`, completa `archived_at` y libera todas las resoluciones (D18). Si la comunidad no existe, la crea ya en `READ_ONLY`. Si un admin la había archivado a mano (`archived_by_admin`), libera y avisa igual aunque ya esté en `READ_ONLY`.

```json
{
  "course_cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "course_base_id": "1a2b3c4d-6666-4e5f-8a9b-000000000050",
  "archived_at": "2026-12-20T03:00:00Z",
  "actor_id": null
}
```

### STUDENT_UNENROLLED

- **Payload:** trae el alumno y la cohorte. **Los nombres exactos de los campos se leen en `tpi-course/docs/KAFKA-EVENT-CONTRACTS.md`** antes de implementar.
- **Qué hace la comunidad:** invalida la caché de membresía `(cohortId, userId)` y, si el alumno tenía una asignación de moderador vigente, la revoca (`revocation_reason = 'STUDENT_UNENROLLED'`).

### PROFESSOR_UNASSIGNED

- **Payload:** trae el profesor y la cohorte. **Los nombres exactos de los campos se leen en `tpi-course/docs/KAFKA-EVENT-CONTRACTS.md`.**
- **Qué hace la comunidad:** invalida la caché de membresía.

No se consume `PROFESSOR_ASSIGNED`: la caché expira sola.

---

## Eventos consumidos: `challenges.events`

- **Productor:** `tema-03-challenges-service` (`tpi-engine-challenge`). El topic tiene eventos de otros productores; se aceptan solo los de este productor y estos tipos.
- **Clave del mensaje:** `id_user`.
- **Fuente:** `tpi-engine-challenge/.../shared/events/ChallengeClosurePayload.java`, `AttemptExpiredPayload.java`, `AttemptClosureEventAssembler.java:138,156`.
- **`id_course` es el id de la cohorte** (`course_cohort_id`), aunque el nombre diga otra cosa: el ensamblador lo completa con `attempt.getCourseCohortId()`. Confirmado por g09 el 2026-10-20 para `CHALLENGE_COMPLETED`, `CHALLENGE_ABORTED` y `ATTEMPT_EXPIRED`.
- **Ningún evento de este topic habilita ver una resolución por sí solo** (D18). Los eventos solo habilitan **publicar** (`CHALLENGE_COMPLETED`) o invalidan la caché de liberación; la regla de visibilidad está en [ARQUITECTURA.md](ARQUITECTURA.md#8-visibilidad-de-resoluciones-de-desafíos-d9-d18).

| Evento | Qué hace la comunidad |
|---|---|
| `CHALLENGE_COMPLETED` | Registra el cierre en `challenge_closures` (habilita publicar) e invalida la caché de liberación del par `(cohorte, desafío)` |
| `ATTEMPT_EXPIRED` | Invalida la caché de evaluación de liberación del par `(cohorte, desafío)` sin registrar cierre |
| `CHALLENGE_ABORTED` | Invalida la caché de evaluación de liberación del par `(cohorte, desafío)` sin registrar cierre |

**Estado del código:** consumidor `ChallengeEventsConsumer` implementado según D18: procesa `CHALLENGE_COMPLETED` (registra el cierre e invalida la evaluación de liberación) y procesa `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` invalidando la evaluación de liberación del par `(cohorte, desafío)` sin registrar cierre en `challenge_closures`. `PostVisibilitySql`, `PostVisibilityService` y `ChallengeResolutionValidator` no usan `ATTEMPT_EXPIRED` ni `CHALLENGE_ABORTED`, y la migración `V3` restringió el CHECK de `challenge_closures` a `CHALLENGE_COMPLETED`.

**Eventos que publica la comunidad:** las acciones `CLOSE`, `REOPEN`, `LOCK` y `UNLOCK` de `POST /posts/{id}/moderation` quedan auditadas y también publican `COMMUNITY_CONTENT_MODERATED` para el autor humano, excepto auto-moderación. El payload mantiene `action` y `reason`; se amplían las acciones emitidas y se solicita mostrar ambos campos.

### CHALLENGE_COMPLETED

- **Campos que usa la comunidad:** `id_user, challenge_id, id_course`. El payload trae más campos; la comunidad ignora el resto.
- **Qué hace la comunidad:** `INSERT … ON CONFLICT DO NOTHING` en `challenge_closures` con `closed_at` = `timestamp` del envelope (formato ISO-8601: `Z`/`z`, `+HH:MM`, `+HHMM` o sin offset asumiendo UTC) y `source_event_type = 'CHALLENGE_COMPLETED'`. Cierra un intento, no las oportunidades del alumno: si le queda cupo puede abrir otro, por eso solo habilita publicar y no ver (D18). Además invalida la caché de liberación de `(id_course, challenge_id)`.

```json
{
  "id_user": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "challenge_id": "e5f6a7b8-8888-4c9d-8e0f-000000000070",
  "id_course": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f"
}
```

### ATTEMPT_EXPIRED

- **Qué hace la comunidad:** invalida la caché de evaluación de liberación de `(id_course, challenge_id)` sin registrar cierre en `challenge_closures` (D18). No habilita publicar ni ver directamente, pero permite que una evaluación posterior consulte los intentos abiertos actualizados en Engine.

### CHALLENGE_ABORTED

- **Qué hace la comunidad:** invalida la caché de evaluación de liberación de `(id_course, challenge_id)` sin registrar cierre en `challenge_closures` (D9, D18). No habilita publicar ni ver directamente, pero permite que una evaluación posterior consulte los intentos abiertos actualizados en Engine.

---

## Eventos consumidos: `users.events`

- **Productor:** `tema-01-users-service` (`tpi-users`).

### ACCOUNT_DEACTIVATED

- **Payload:** `user_id, role, deactivated_by, deactivated_at`. Clave del mensaje: `user_id`. Verificado contra `tpi-users` (`UserService.deactivate`, `AccountDeactivatedPayload`).
- **Qué hace la comunidad** (HU-C5.1-T2, `UserAccountEventsConsumer` → `AccountDeactivationService`):
  - olvida el autor —nombre y avatar— (`UserDisplayNames`) y el mini perfil (`UserMiniProfiles`) cacheados del `user_id`;
  - revoca, en todas las cohortes, las asignaciones de moderador vigentes al momento de la baja: `revoked_at = deactivated_at`, `revoked_by_user_id = deactivated_by`, `revocation_reason = 'ACCOUNT_DEACTIVATED'`. Una asignación que ya había vencido o estaba revocada no se toca.
- Los demás `event_type` de `users.events` se confirman sin efectos. Sin `user_id`, `deactivated_by` o `deactivated_at` usables, el evento va a `users.events.DLT`.

```json
{
  "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "role": "STUDENT",
  "deactivated_by": "9f8e7d6c-9999-4b5a-8c3d-000000000080",
  "deactivated_at": "2026-10-15T20:00:00Z"
}
```

`tpi-users` no publica un evento de perfil actualizado; la caché de perfiles depende solo del tiempo de vida.

---

## Eventos consumidos: `llm.events` (D19)

- **Productor:** `tema-07-llm-service` (`tpi-llm`). El topic tiene muchos tipos de eventos; la comunidad solo aplica `AGENT_MENTION_RESOLVED` con `source: COMMUNITY`.
- **Clave del mensaje:** `request_id`.
- **Consumer group:** `community-service-llm` (`app.events.llm.*`).
- **Contrato:** propuesto por `tpi-llm` el 2026-10-22; se publica en su AsyncAPI 9.11.0 cuando se cierre.

### AGENT_MENTION_RESOLVED

- **Campos que usa la comunidad:** `request_id`, `source`, `course_cohort_id`, `status`, `reply_text` y `citations`. El resto (`context_type`, `context_id`, `message_id`, `retry_after_seconds`, `resolved_at`) se ignora.
- **Llega siempre**, también cuando no hay respuesta, y responde a un `COMMUNITY_AGENT_MENTIONED` publicado por la comunidad.
- **Qué hace la comunidad** (`LlmEventsConsumer` → `AgentNoteResolutionService`): en una sola transacción marca el evento en `processed_events` y completa la nota `PENDING` de `post_agent_notes` cuyo `id` es el `request_id`. Se ignoran, con ack, los eventos de `source: CHAT`, los `request_id` que no son notas propias, los de otra cohorte y los de notas ya resueltas.
- **Estado de la nota según el `status`:**

| `status` | Nota | Texto y fuentes |
|---|---|---|
| `ANSWERED` | `READY` | Se guardan |
| `NO_SOURCE` | `READY` | Se guarda el texto de abstención |
| `BLOCKED` | `BLOCKED` | No |
| `DISCARDED` | `DISCARDED` | No |
| `QUOTA_EXCEEDED`, `LOOP_SUSPECTED` | `LIMITED` | No |
| `FAILED` | `FAILED` | No |

- **Payload inválido** (sin `request_id` o `course_cohort_id` usables, con un `status` desconocido o `citations` que no son una lista): `IllegalArgumentException` y el evento va a `llm.events.DLT`.

```json
{
  "request_id": "e5f6a7b8-6666-4c7d-9e8f-000000000050",
  "source": "COMMUNITY",
  "course_cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "context_type": "FORUM_ANSWER",
  "context_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
  "message_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
  "status": "ANSWERED",
  "reply_text": "Según la Unidad 3, un record es una clase inmutable...",
  "citations": [
    {
      "document_id": "0f8e7d6c-1111-4a2b-9c3d-000000000001",
      "document_name": "Unidad 3.pdf",
      "page_number": 12,
      "chunk_index": 4,
      "excerpt": "Un record es una clase inmutable que..."
    }
  ],
  "resolved_at": "2026-10-15T18:10:05Z"
}
```

Los avisos de ciclo de vida y el contexto unificado de #205/#206 están detallados en la sección «Ampliación aceptada» de docs/KAFKA-EVENT-CONTRACTS.md. La parte de Notifications entró en [tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351).
