# Contratos de eventos de Comunidad

Eventos que publica y consume `tpi-community` (productor `tema-14-community-service`). El envelope conserva los seis campos comunes y agrega `organization_id` para aislar eventos por organización; todos los campos viajan en **snake_case**.

```json
{ "event_id": "uuid", "event_type": "NOMBRE", "event_version": 1,
  "timestamp": "2026-10-15T18:00:00Z", "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111", "payload": { } }
```

El envelope tiene siete campos: los seis canónicos de contratos-kafka v8 más `organization_id`.

| Campo | Regla |
|---|---|
| `event_id` | UUID nuevo por evento. Se **reutiliza en los reintentos** de publicación. |
| `event_type` | SCREAMING_SNAKE_CASE. |
| `event_version` | `1`. Cualquier otro valor se descarta al consumir. |
| `timestamp` | ISO-8601 en UTC. |
| `producer` | `tema-14-community-service`. El número de tema 14 es el que asignó la cátedra a la comunidad ([issue #15](https://github.com/2026-P4-BE/tpi-community/issues/15)); sale de la propiedad `app.events.producer`. |
| `organization_id` | UUID propietario derivado de la cohorte persistida. Aditivo; `event_version` sigue en `1`. |
| `payload` | Objeto en snake_case, específico de cada evento. |

Los trece JSON de ejemplo de abajo son idénticos a los fixtures de `src/test/resources/contracts/`, y `CommunityEventContractTest` verifica que lo que publica los publicadores de Community coincidan con ellos campo por campo, en orden y con los mismos tipos. Si cambia un payload, hay que actualizar fixture y documento juntos.

## Formato en el cable

- **snake_case en todo el JSON**, publicado y consumido: sobre (`event_id`, `event_type`, `event_version`, `timestamp`, `producer`, `organization_id`, `payload`) y payload (`recipient_user_id`, `cohort_id`, …). Los campos salen siempre en el mismo orden.
- **JSON texto** (`StringSerializer`), sin headers de tipo Java.
- **Headers** (`OutboxRelay`, D19): `eventId` y `eventType` repiten el sobre; `organization_id` lleva la organización propietaria. `X-Request-Id` y `traceparent` salen de la fila outbox (capturados al escribir el evento); si la fila no los tiene, son el `event_id` y un W3C derivado del `event_id`, así un reintento lleva la misma correlación. `tpi-llm` rechaza un evento sin `traceparent` ni `X-Request-Id`.
- **Fechas ISO-8601:** `timestamp` como `"2026-10-15T18:00:00Z"`. Nunca epoch.
- **Campos desconocidos se ignoran** al leer, en el sobre y en el payload: un productor puede agregar un campo sin mandar a los consumidores al DLT.

## Reglas comunes

- **Outbox transaccional.** El evento se inserta en `outbox_events` dentro de la transacción de negocio y un relay lo publica después. El `event_id` no cambia entre reintentos, y el consumidor deduplica por `(organization_id, consumer_id, event_id)` contra `processed_events`.
- **Organización obligatoria.** Un envelope sin `organization_id` se rechaza para reintento y llega a `<topic>.DLT`. Si envelope y header llevan organización, deben coincidir.
- **Envío del relay y limpieza del outbox.** El relay manda el lote completo sin esperar evento por evento y espera las confirmaciones contra un único plazo (`app.outbox.relay.send-timeout-seconds`, 5 s): con un broker que no responde, la transacción (y las filas bloqueadas) dura alrededor de un timeout y no uno por evento. Solo se marca como publicado lo confirmado a tiempo; el resto queda pendiente para el ciclo siguiente (al menos una vez) y, tras el primer evento sin confirmar de una `key`, tampoco se marcan los siguientes de esa `key`. Las filas publicadas se borran pasada la retención (`app.outbox.purge.retention`, 7 días), de a lotes de `app.outbox.purge.batch-size` (1000) cada `app.outbox.purge.fixed-delay` (10 min); las pendientes nunca se borran. `app.outbox.purge.enabled=false` apaga la limpieza.
- **Reintentos de consumo y DLT.** Un registro que falla se reintenta y después va a `community.events.DLT`.
- **Sin auto-aviso.** No se emiten eventos cuando `actor_user_id` es el mismo que `recipient_user_id`. `COMMUNITY_CONTENT_MODERATED` no lleva `actor_user_id`; el servicio de moderación excluye el auto-aviso antes de publicar.
- **Contenido no disponible.** Si la publicación está oculta o borrada, el evento no lleva `post_id` ni `post_title` y `link` apunta a la comunidad de la cohorte: el título puede ser el motivo del ocultamiento.
- **Clave del mensaje.** `recipient_user_id` en los avisos: los eventos de un mismo destinatario quedan en la misma partición, en orden. `COMMUNITY_AGENT_MENTIONED` no tiene destinatario y va con `request_id` (D19).
- **Topics.** La creación automática está apagada en la plataforma, así que todo topic tiene que estar en un `init-topics.sh`. `community.events` y `community.events.DLT` están en el de `tpi-notifications` (`event-bus/init-topics.sh`), pero todavía no en el de `tpi-system-compose`, que es el que crea los topics del entorno compartido. Se pidieron en [tpi-system-compose#234](https://github.com/2026-P4-BE/tpi-system-compose/issues/234).

## Publicados por la Comunidad

Tópico `community.events`. Publicadores: `integration/kafka/CommunityEventPublisher` y `CommunityActivityPublisher`; comparten `CommunityNotificationContext` y el outbox. Consumidor: `tpi-notifications` ([issue #203](https://github.com/2026-P4-BE/tpi-notifications/issues/203), cuatro tipos originales aceptados con templates V55; ampliación #205/#206 con V126/V127 en [tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351), descrita al final).

### COMMUNITY_ANSWER_RECEIVED v1 — `community.events`, key `recipient_user_id`

- **Cuándo se emite:** al crear una respuesta en un hilo (`POST /api/community/posts/{postId}/answers`).
- **Destinatario:** el autor de la pregunta.
- **Payload:** `recipient_user_id, cohort_id, post_id, post_title, answer_id, target_type, target_id, actor_user_id, link`.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000001",
  "event_type": "COMMUNITY_ANSWER_RECEIVED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:00:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "answer_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "target_type": "ANSWER",
    "target_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "actor_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010#answer-a3e4f5b6-3333-4d5e-9f6a-000000000020"
  }
}
```

Los avisos sobre contenido incluyen el título persistido del hilo y su `link`. Los templates conservan un respaldo «sin título» para eventos históricos. No se hacen consultas remotas de nombres dentro de las transacciones: `actor_user_id` identifica al actor cuando es público.

### COMMUNITY_COMMENT_RECEIVED v1 — `community.events`, key `recipient_user_id`

- **Cuándo se emite:** al crear un comentario sobre una pregunta o una respuesta.
- **Destinatario:** el autor del contenido comentado.
- **Payload:** `recipient_user_id, cohort_id, post_id, post_title, target_type, target_id, comment_id, actor_user_id, link`.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000002",
  "event_type": "COMMUNITY_COMMENT_RECEIVED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:05:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "target_type": "ANSWER",
    "target_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "comment_id": "d1e2f3a4-5555-4b6c-8d7e-000000000040",
    "actor_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010#comment-d1e2f3a4-5555-4b6c-8d7e-000000000040"
  }
}
```

### COMMUNITY_ANSWER_ACCEPTED v1 — `community.events`, key `recipient_user_id`

- **Cuándo se emite:** cuando el autor de la pregunta marca una respuesta como aceptada.
- **Destinatario:** el autor de la respuesta aceptada.
- **Payload:** `recipient_user_id, cohort_id, post_id, post_title, answer_id, target_type, target_id, actor_user_id, link`.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000003",
  "event_type": "COMMUNITY_ANSWER_ACCEPTED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:10:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "answer_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "target_type": "ANSWER",
    "target_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "actor_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010#answer-a3e4f5b6-3333-4d5e-9f6a-000000000020"
  }
}
```

### COMMUNITY_CONTENT_MODERATED v1 — `community.events`, key `recipient_user_id`

- **Cuándo se emite:** cuando una acción de moderación cambia un contenido. Se emite para `HIDE`, `RESTORE`, `DUPLICATE`, `CLOSE`, `REOPEN`, `LOCK` y `UNLOCK`. `FEATURE` queda fuera de esta entrega. No se avisa al autor cuando él mismo modera ni cuando el contenido no tiene autor humano (notas del agente).
- **Destinatario:** el autor del contenido.
- **Payload:** `recipient_user_id, cohort_id, target_type, target_id, post_title, action, action_label, reason, post_id, link`.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000004",
  "event_type": "COMMUNITY_CONTENT_MODERATED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "target_type": "ANSWER",
    "target_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "post_title": "NullPointerException al guardar la entidad",
    "action": "HIDE",
    "action_label": "Ocultamos tu contenido",
    "reason": "Contenido ofensivo",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010#answer-a3e4f5b6-3333-4d5e-9f6a-000000000020"
  }
}
```

No trae `actor_user_id`: Community excluye el auto-aviso antes de publicar. `action` es un código y `reason` es el texto escrito por el moderador. La decisión de producto del 2026-10-28 exige mostrar ambos al autor. Esto reemplaza el criterio de presentación de [issue #203](https://github.com/2026-P4-BE/tpi-notifications/issues/203); el template V126 está mergeado en [tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351) y no se da por desplegado con este productor.

### COMMUNITY_REPORT_CREATED v1 — `community.events`, key `recipient_user_id`

- **Cuándo se emite:** en la transacción que crea un reporte, solo si la cohorte no tenía reportes `PENDING`. Mientras la cola siga con pendientes no se vuelve a avisar, así una tanda de reportes no llena la campana.
- **Destinatarios:** un evento por cada moderador, sin incluir a quien reportó: los alumnos con asignación vigente y los participantes `ACTIVE` con rol `PROFESSOR` o `GESTOR` en `tpi-course`. `PROFESSOR_READ_ONLY` no modera y queda afuera. Si `tpi-course` no responde, el reporte se crea igual y solo se avisa a los alumnos moderadores.
- **Payload:** `recipient_user_id, cohort_id, report_id, target_type, target_id, reason, target_url`. `target_type` es `POST`, `ANSWER`, `COMMENT` o `AGENT_NOTE`; `reason` es `SPAM`, `OFFENSIVE`, `DUPLICATE`, `INAPPROPRIATE` u `OTHER`. `target_url` es la pantalla de moderación de la cohorte.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000006",
  "event_type": "COMMUNITY_REPORT_CREATED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:20:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "report_id": "f7a8b9c0-7777-4d8e-9f0a-000000000060",
    "target_type": "ANSWER",
    "target_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "reason": "OFFENSIVE",
    "target_url": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/moderation"
  }
}
```

No trae `actor_user_id` ni la descripción del reporte: quien reportó se usa para no avisarle, pero el payload se guarda como metadata de la notificación y no debe identificarlo. Tampoco trae el total de pendientes, que al emitirse siempre sería 1.

**Pendiente en `tpi-notifications`:** hoy lo descarta como `unsupported_type`. Falta sumarlo a `COMMUNITY_ALLOWED_TYPES` y a `RecipientPolicy` como `RECIPIENT_USER`, y crear su trigger `IN_APP` y su template. `InAppChannel` ya toma el enlace de `target_url`.


### COMMUNITY_AGENT_REPLY_READY v1 — `community.events`, key `recipient_user_id`

- **Cuándo:** al pasar una nota del agente de `PENDING` a `READY`, una sola vez. No se emite para fallos, respuestas descartadas, contenido oculto o eliminado, ni respuestas para otra organización.
- **Destinatario:** quien solicitó la nota, que puede ser distinto del autor del hilo.
- **Payload:** `recipient_user_id, cohort_id, post_id, post_title, target_type` (`AGENT_NOTE`), `target_id` (nota), `link`. No lleva prompt, respuesta generada ni citas.
- **Integración:** listener y template en `tpi-notifications` (V126, [tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351)); falta confirmar el despliegue. `organization_id` y headers los agrega el outbox existente.
- **Destino:** `link` es una ruta de la aplicación; el consumidor debe resolverla dentro del contexto de organización del destinatario, sin inventar `/o/tup`.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000006",
  "event_type": "COMMUNITY_AGENT_REPLY_READY",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "target_type": "AGENT_NOTE",
    "target_id": "e5f6a7b8-6666-4c7d-9e8f-000000000050",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010"
  }
}
```

### COMMUNITY_REPORTS_PENDING_REMINDER v1 — `community.events`, key `recipient_user_id`

- **Cuándo:** evaluación horaria; primer envío cuando el reporte pendiente más antiguo tiene al menos 48 horas. Siguientes envíos con un mínimo de 48 horas desde el último evento, mientras queden pendientes. Puede haber hasta una hora adicional por la frecuencia de evaluación.
- **Destinatarios:** solo moderadores alumnos designados vigentes de una comunidad `ACTIVE`; no docentes por su rol. Se excluyen revocados y vencidos.
- **Payload:** `recipient_user_id, cohort_id, pending_count, link`. Cuenta todos los reportes `PENDING` actuales, no solo los nuevos.
- **Persistencia:** V20 crea `report_reminder_deliveries`; su clave incluye organización, cohorte y destinatario, sin default de organización. La organización se obtiene de la cohorte persistida. Claim y outbox se escriben en la misma transacción, también con varias réplicas. Una falla revierte ambos.
- **Configuración:** `REPORTS_REMINDERS_ENABLED` (true) y `REPORTS_REMINDERS_FIXED_DELAY` (3600000 ms). Cambiar la frecuencia de evaluación no altera el mínimo de 48 horas. No se depende de la retención del outbox.
- **Integración:** listener y template en `tpi-notifications` (V126, [tpi-notifications#351](https://github.com/2026-P4-BE/tpi-notifications/pull/351)); falta confirmar el despliegue. `organization_id` y headers los agrega el outbox existente.
- **Destino:** `link` es una ruta de la aplicación; el consumidor debe resolverla dentro del contexto de organización del destinatario, sin inventar `/o/tup`.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000007",
  "event_type": "COMMUNITY_REPORTS_PENDING_REMINDER",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "pending_count": 3,
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/moderation"
  }
}
```

### COMMUNITY_AGENT_MENTIONED v1 — `community.events`, key `request_id`

- **Cuándo se emite:** cuando un post, una respuesta o un comentario nuevos mencionan `@agente`, o cuando una edición agrega una mención que antes no estaba (D19). Nunca en posts `CHALLENGE_RESOLUTION` ni en hilos `LOCKED`, `CLOSED` u `HIDDEN`.
- **Destinatario:** ninguno. Lo consume `tpi-llm` y contesta con `AGENT_MENTION_RESOLVED` en `llm.events`. Por eso la key es `request_id` y no `recipient_user_id`.
- **Payload:** `request_id, course_cohort_id, context_type, context_id, message_id, sender_user_id, sender_role, text, context, mentioned_at`.
  - `request_id` es el id de la nota del agente; cada mención crea una nota nueva.
  - `context_type` es `FORUM_POST`, `FORUM_ANSWER` o `FORUM_COMMENT`; `context_id` es el id del post (el hilo) y `message_id` el del mensaje que mencionó.
  - `sender_role` es `student` o `teacher` (docentes, gestores y administradores).
  - `text` se recorta a 4000 caracteres. `context.parent_text` es el post o la respuesta a la que contesta el mensaje, recortado a 2000, y no viaja en los posts.
- **Contrato:** propuesto por `tpi-llm` el 2026-10-22; se cierra con ellos antes de publicarlo en su AsyncAPI 9.11.0.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000005",
  "event_type": "COMMUNITY_AGENT_MENTIONED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:10:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "request_id": "e5f6a7b8-6666-4c7d-9e8f-000000000050",
    "course_cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "context_type": "FORUM_ANSWER",
    "context_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "message_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "sender_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "sender_role": "student",
    "text": "Probé con Optional y sigue fallando, @agente ¿qué dice el apunte?",
    "context": {
      "thread_title": "NullPointerException al guardar la entidad",
      "parent_text": "Al llamar a save() me tira NullPointerException."
    },
    "mentioned_at": "2026-10-15T18:10:00Z"
  }
}
```

## Consumidos por la Comunidad

El detalle de qué hace la comunidad con cada uno está en [`docs-community/CONTRATOS-EVENTOS.md`](../docs-community/CONTRATOS-EVENTOS.md). Todos se deduplican por `event_id` y solo se acepta el productor y la versión listados; el resto se descarta.

### `courses.events` — productor `tema-02-cursos-matricula` (`tpi-course`)

| Evento | Key | Payload que usa la comunidad |
|---|---|---|
| `COURSE_COHORT_ACTIVATED` | `course_cohort_id` | `course_cohort_id, course_base_id, institution_id, start_date, end_date` |
| `COURSE_COHORT_ARCHIVED` | `course_cohort_id` | `course_cohort_id, course_base_id, archived_at, actor_id` (`actor_id` puede ser `null`) |
| `STUDENT_UNENROLLED` | `enrollment_id` | `enrollment_id, course_cohort_id, student_id, reason, performed_by_user_id, unenrolled_at` |
| `PROFESSOR_UNASSIGNED` | `course_cohort_id` | `course_cohort_id, course_base_id, professor_id, unassigned_by_user_id, unassigned_at` (declarado; todavía no publicado) |

Los payloads exactos se leen en [`tpi-course/docs/KAFKA-EVENT-CONTRACTS.md`](https://github.com/2026-P4-BE/tpi-course/blob/develop/docs/KAFKA-EVENT-CONTRACTS.md). La comunidad ignora el resto de los tipos del topic (incluido `PROFESSOR_ASSIGNED`: la caché de membresía expira sola).

### `challenges.events` — productor `tema-03-challenges-service` (`tpi-engine-challenge`)

| Evento | Key | Payload que usa la comunidad |
|---|---|---|
| `CHALLENGE_COMPLETED` | `id_user` | `id_user, challenge_id, id_course` |
| `ATTEMPT_EXPIRED` | `id_user` | `id_user, challenge_id, id_course` |

`id_course` es el id de la cohorte, aunque el nombre diga otra cosa. El topic trae eventos de otros productores; solo se aceptan los de `tema-03-challenges-service`. `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` invalidan la evaluación de liberación sin registrar un cierre (D9, D18).

### `users.events` — productor `tema-01-users-service` (`tpi-users`)

| Evento | Key | Payload que usa la comunidad |
|---|---|---|
| `ACCOUNT_DEACTIVATED` | — | `user_id, role, deactivated_by, deactivated_at` |

### `llm.events` — productor `tema-07-llm-service` (`tpi-llm`)

| Evento | Key | Payload que usa la comunidad |
|---|---|---|
| `AGENT_MENTION_RESOLVED` | `request_id` | `request_id, source, course_cohort_id, status, reply_text, citations` |

Solo se aplica con `source: COMMUNITY` y cuando `request_id` es una nota propia (el chat usa el mismo evento). Consumer group `community-service-llm`; un payload inválido va a `llm.events.DLT` (D19).

## Estado original del contrato (antes de esta ampliación)

- **Aceptado** por `tpi-notifications` en el [issue #203](https://github.com/2026-P4-BE/tpi-notifications/issues/203): los 4 templates quedaron `APROBADA` en su migración V55, con la categoría `COMMUNITY`.
- **Implementado** en el `develop` de `tpi-notifications` (verificado en `aa8ba10` el 2026-10-20). Esto es lo que hace con `community.events`:
  - Lo lee `CommunityEventsListener`, con el consumer group `social-notifications-group`. Un registro que falla se reintenta 3 veces cada 2 s y después va a `community.events.DLT`.
  - Acepta solo los cuatro tipos de aviso de arriba y `event_version` 1. El resto se descarta (`unsupported_type`, `unsupported_version`), así que `COMMUNITY_AGENT_MENTIONED` no genera notificaciones; falta confirmarlo con ellos (D19).
  - Resuelve el destinatario con `payload.recipient_user_id` en los cuatro tipos. Si falta, descarta el evento.
  - **No valida el `producer`.** Cambiar el número de tema no le afecta.
  - No lee la clave del mensaje ni los headers, y deduplica por `event_id`.
  - Guarda el payload completo como `metadata` de la notificación. Los templates no incluyen enlaces.
  - Por cada campo del payload que el template no declara, registra un `WARN` `CAMPO_SOBRANTE`. Es solo ruido de log, no cambia el resultado.
  - Cada tipo tiene un trigger `IN_APP` obligatorio. Solo `COMMUNITY_ANSWER_RECEIVED` usa una variable (`post_title`). Los textos se cambian con una versión nueva del template, del lado de notifications.
- **Producer:** el número de tema de la comunidad es el 14 ([issue #15](https://github.com/2026-P4-BE/tpi-community/issues/15)). Si algún día cambiara, hay que cambiar `app.events.producer` y todos los JSON de ejemplo de este documento y de `src/test/resources/contracts/`; el test de contrato falla hasta que queden sincronizados.


## Ampliación aceptada #205/#206 (2026-10-29)

Los avisos de contenido comparten `post_id`, `post_title`, `target_type`, `target_id` y `link`.
Los avisos de cohorte (designaciones y recordatorios) no inventan un post ni un título.
El destino del duplicado conserva el post original en `post_id` y agrega `canonical_post_id`;
`link` abre el canónico. Respuestas usan `#answer-{id}` y comentarios `#comment-{id}`,
soportados por ThreadPageComponent del frontend develop 17fc7e5ac.
Si el hilo o su canónico están ocultos, eliminados o ausentes, el destino de respaldo
es la pantalla Community de la cohorte. Se conserva el contexto sin ampliar permisos.

`action` conserva los códigos estables de moderación; `action_label` aporta el texto legible.
`reason` es el motivo escrito que el usuario decidió mostrar al autor. No es el mismo contrato
que un reporte revisado: ese aviso nunca lleva notas internas ni identidad del moderador.

| Evento | Disparador / destinatario | Datos adicionales |
|---|---|---|
| COMMUNITY_TEACHER_VALIDATION_CHANGED | Transición real de validación de post o respuesta / autor humano | validated, validation_label, actor_user_id |
| COMMUNITY_REPORT_REVIEWED | PENDING → RESOLVED o DISMISSED / reportero | report_id, status, status_label; sin notas ni actor |
| COMMUNITY_MODERATOR_ASSIGNMENT_CHANGED | Designar, revocar o cambiar vencimiento / alumno afectado | assignment_id, action, action_label, previous_expires_at, expires_at, actor_user_id |
| COMMUNITY_CONTENT_EDITED | Edición ajena con cambios reales / autor original | changed_fields (title/body/tags), actor_user_id |
| COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED | Liberación global D18 o archivo / alumnos que completaron el desafío en la organización y cohorte | challenge_id; contexto público opcional; sin soluciones ni actor |

Cada uno mantiene versión 1, tópico community.events, key recipient_user_id y organización
obligatoria derivada de la cohorte persistida. No se notifica al actor ni a autores ausentes.
Reportes del mismo contenido se cierran juntos y se avisa a cada reportero afectado, también
cuando el cierre viene de moderación; un reporte ya cerrado no genera otro aviso.
Los cambios de designación se serializan por cohorte. Cambiar solo el motivo o repetir el
vencimiento no avisa. Revocar varias designaciones históricas activas produce un solo aviso.
Las ediciones de un post agrupan título, cuerpo y etiquetas normalizadas en una notificación.
Los comentarios conservan su permiso de edición exclusiva del autor.

Notifications: se prepara una actualización del consumidor en un checkout aislado sobre
d6f22f86, con siete tipos adicionales, política RECIPIENT_USER, templates versionados y lectura
de `link` para target_url. Es una propuesta local; no implica acuerdo externo ni despliegue.
La prueba de integración consume los fixtures de este productor y verifica almacenamiento de
campana, texto, destino, destinatario, organización y deduplicación con Postgres real.

### COMMUNITY_TEACHER_VALIDATION_CHANGED v1

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000008",
  "event_type": "COMMUNITY_TEACHER_VALIDATION_CHANGED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "target_type": "ANSWER",
    "target_id": "a3e4f5b6-3333-4d5e-9f6a-000000000020",
    "validated": true,
    "validation_label": "Validación docente otorgada",
    "actor_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010#answer-a3e4f5b6-3333-4d5e-9f6a-000000000020"
  }
}
```

### COMMUNITY_REPORT_REVIEWED v1

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000009",
  "event_type": "COMMUNITY_REPORT_REVIEWED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "report_id": "e5f6a7b8-6666-4c7d-9e8f-000000000050",
    "target_type": "POST",
    "target_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "status": "DISMISSED",
    "status_label": "descartado",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010"
  }
}
```

### COMMUNITY_MODERATOR_ASSIGNMENT_CHANGED v1

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000010",
  "event_type": "COMMUNITY_MODERATOR_ASSIGNMENT_CHANGED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "assignment_id": "e5f6a7b8-6666-4c7d-9e8f-000000000050",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community",
    "action": "ASSIGNED",
    "action_label": "Te designaron como moderador",
    "previous_expires_at": null,
    "expires_at": null,
    "actor_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

### COMMUNITY_CONTENT_EDITED v1

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000011",
  "event_type": "COMMUNITY_CONTENT_EDITED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "target_type": "POST",
    "target_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "changed_fields": [
      "title",
      "tags"
    ],
    "actor_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010"
  }
}
```


### COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED v1

Agregado el 2026-10-30. Key `recipient_user_id`, mismo topic.
La liberación sigue siendo global por cohorte: ventana cerrada y cero intentos
abiertos, o archivo. Se publica una vez por alumno con CHALLENGE_COMPLETED del
desafío, cohorte y organización; no es una habilitación individual. Se persisten
liberación y todos los eventos en una sola transacción local, después de las
consultas remotas. Carreras/reintentos no duplican. Las liberaciones históricas ya
registradas no se reanuncian, tampoco las de una cohorte que ya estaba `READ_ONLY`.
El archivo por evento de curso y el del endpoint de administración avisan igual. Los
cierres que llegan después de la liberación los avisa el job de reconciliación (cada
minuto); la lectura del feed no escribe. No se incluye texto de soluciones ni actor.

`post_id` y `post_title` son opcionales: se usa la primera resolución pública
existente y su enlace; sin contenido disponible se abre Community de la cohorte.
El aviso anuncia que se habilitó la consulta, sin prometer nuevas publicaciones.

```json
{
  "event_id": "5f0c2a9e-1111-4c2b-9d3a-000000000012",
  "event_type": "COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED",
  "event_version": 1,
  "timestamp": "2026-10-15T18:15:00Z",
  "producer": "tema-14-community-service",
  "organization_id": "11111111-1111-4111-8111-111111111111",
  "payload": {
    "recipient_user_id": "c7d8e9f0-4444-4a1b-8c2d-000000000030",
    "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
    "challenge_id": "11111111-2222-4333-8444-555555555555",
    "post_id": "9b1d7c3e-2222-4a8b-8c1d-000000000010",
    "post_title": "NullPointerException al guardar la entidad",
    "link": "/courses/7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f/community/posts/9b1d7c3e-2222-4a8b-8c1d-000000000010"
  }
}
```

Notifications: séptimo tipo nuevo (once avisos en total), plantilla/trigger/categoría
IN_APP V127. La propuesta anterior conserva su SQL renumerado a V126, porque
develop incorporó V125 de broadcast. No se modificaron migraciones aplicadas.

La migración Community V21 habilita avisos únicamente para liberaciones y archivos
registrados desde este cambio; las liberaciones históricas quedan sin anunciar.
Un cursor durable por organización/cohorte/desafío/alumno se confirma junto al
outbox y evita duplicados incluso después de purgarlo. La reconciliación periódica
(cada minuto por defecto) recupera eventos CHALLENGE_COMPLETED que llegan después
de liberar o archivar, también si el primer cierre del desafío llega tras el
archivo. Un fallo del aviso tardío no revoca una liberación ya registrada.
La propuesta de recordatorios, aún no integrada, pasa V15→V20 sin cambiar SQL:
develop incorporó V15–V19. No se renumera ninguna migración aplicada.
