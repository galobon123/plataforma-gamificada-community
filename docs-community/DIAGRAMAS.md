# Diagramas de `tpi-community`

El esquema real de la base (migraciones `V1` a `V19`) y las cuatro secuencias que cruzan varias clases: subida de adjuntos, outbox relay, mención de `@agente` (D19) y liberación de resoluciones (D18). Para quien necesita ver cómo encaja una pieza antes de leer el código.

Última actualización: 2026-10-27

Cada diagrama se dibujó leyendo el código de `develop` y cada sección termina con los tests que sostienen lo dibujado. Si un diagrama y el código discrepan, manda el código: corregí el diagrama en el mismo PR.

## Contenido

| Sección | Qué muestra |
|---|---|
| [1. Esquema de la base](#1-esquema-de-la-base) | Tablas, claves foráneas y relaciones sin clave foránea |
| [2. Subida de adjuntos](#2-subida-de-adjuntos-en-dos-pasos) | Pedir la URL, subir a Garage, confirmar y registrar |
| [3. Outbox relay](#3-outbox-relay) | De la escritura de negocio al topic `community.events` |
| [4. Mención de `@agente`](#4-mención-de-agente-d19) | De un mensaje del foro a la nota del agente |
| [5. Liberación de resoluciones](#5-liberación-de-resoluciones-d18) | Cuándo un alumno puede ver una resolución |

---

## 1. Esquema de la base

Fuente: `src/main/resources/db/migration/V1` a `V19`. Los SQL de [ARQUITECTURA.md §4](ARQUITECTURA.md#4-modelo-de-datos) son el diseño original con ajustes; el esquema que corre es el de las migraciones.

Los diagramas muestran claves, referencias y columnas de estado. Se omiten `created_at`, `updated_at` y los contadores que no cambian ninguna relación. `post_votes` y `answer_votes` repiten la forma de `(entidad, usuario, valor)`.

### 1.1 Cohorte, foros y contenido

```mermaid
erDiagram
    cohort_communities ||--o{ cohort_moderator_assignments : "cohort_id"
    cohort_communities ||--o{ moderator_expiration_changes : "cohort_id"
    cohort_moderator_assignments ||--o{ moderator_expiration_changes : "assignment_id"
    cohort_communities ||--o{ forums : "cohort_id"
    cohort_communities ||--o{ tags : "cohort_id"
    cohort_communities ||--o{ posts : "cohort_id"
    forums ||--o{ posts : "forum_id"
    posts |o--o{ posts : "canonical_post_id"
    posts ||--o{ post_tags : "post_id"
    tags ||--o{ post_tags : "tag_id"
    posts ||--o{ post_answers : "post_id"
    posts ||--o{ post_comments : "post_id + cohort_id"
    post_answers |o--o{ post_comments : "answer_id + post_id"
    posts ||--o{ post_attachments : "post_id"
    post_answers |o--o{ post_attachments : "answer_id"
    post_comments |o--o{ post_attachments : "comment_id"
    posts ||--o{ post_votes : "post_id"
    post_answers ||--o{ answer_votes : "answer_id"

    cohort_communities {
        uuid id PK
        uuid cohort_id UK "course_cohort_id de tpi-course"
        uuid organization_id "NOT NULL, V11"
        uuid course_base_id
        varchar name
        varchar status "ACTIVE | READ_ONLY"
        timestamptz archived_at
        boolean archived_by_admin "NOT NULL, V23"
    }
    cohort_moderator_assignments {
        uuid id PK
        uuid cohort_id FK
        uuid student_user_id
        uuid assigned_by_user_id
        timestamptz expires_at "NULL = indefinida"
        timestamptz revoked_at "NULL = vigente"
        uuid revoked_by_user_id
    }
    moderator_expiration_changes {
        uuid id PK
        uuid assignment_id FK
        uuid cohort_id FK
        uuid changed_by_user_id
        timestamptz previous_expires_at
        timestamptz new_expires_at
    }
    forums {
        uuid id PK
        uuid cohort_id FK
        varchar title
        boolean is_official
        int display_order
        boolean is_archived
    }
    tags {
        uuid id PK
        uuid cohort_id FK
        varchar name
        varchar normalized_name "UNIQUE con cohort_id"
        int usage_count
    }
    posts {
        uuid id PK
        uuid cohort_id FK
        uuid forum_id FK
        uuid author_user_id
        varchar author_role "rol del autor al publicar, NULL en filas previas"
        varchar post_type "QUESTION | CHALLENGE_RESOLUTION"
        uuid challenge_id
        varchar title
        text content_markdown
        varchar status "OPEN CLOSED DUPLICATE HIDDEN LOCKED"
        uuid canonical_post_id FK
        int score
        int answers_count
        int views_count
        boolean is_featured
        boolean is_teacher_validated
        boolean is_deleted
        tsvector search_vector "generada, GIN"
    }
    post_tags {
        uuid post_id PK
        uuid tag_id PK
    }
    post_answers {
        uuid id PK
        uuid post_id FK
        uuid author_user_id
        text content_markdown
        int score
        boolean is_accepted "una sola por post"
        boolean is_teacher_validated
        boolean is_hidden
        boolean is_deleted
    }
    post_comments {
        uuid id PK
        uuid cohort_id FK
        uuid post_id FK
        uuid answer_id FK "NULL = sobre el post"
        uuid author_user_id
        varchar content_text "max 1000"
        boolean is_hidden
        boolean is_deleted
    }
    post_attachments {
        uuid id PK
        uuid post_id FK
        uuid answer_id FK "NULL salvo adjunto de respuesta"
        uuid comment_id FK "NULL salvo adjunto de comentario"
        varchar filename
        bigint file_size
        varchar content_type
        varchar s3_object_key
        uuid uploaded_by_user_id
    }
    post_votes {
        uuid post_id PK
        uuid user_id PK
        smallint vote_value "1 | -1"
    }
    answer_votes {
        uuid answer_id PK
        uuid user_id PK
        smallint vote_value "1 | -1"
    }
```

### 1.2 Moderación, notas del agente e historial

El contenido reportado, auditado o editado se identifica con `target_type` y `target_id`, **sin clave foránea**: una misma columna apunta a un post, una respuesta, un comentario o una nota del agente. Lo que sí tiene clave foránea es la cohorte.

```mermaid
erDiagram
    cohort_communities ||--o{ content_reports : "cohort_id"
    cohort_communities ||--o{ moderation_audit_logs : "cohort_id"
    cohort_communities ||--o{ content_revisions : "cohort_id"
    cohort_communities ||--o{ post_agent_notes : "cohort_id"
    posts ||--o{ post_agent_notes : "post_id + cohort_id"
    post_answers |o--o{ post_agent_notes : "answer_id + post_id"
    post_comments |o--o{ post_agent_notes : "comment_id"

    content_reports {
        uuid id PK
        uuid cohort_id FK
        varchar target_type "POST ANSWER COMMENT AGENT_NOTE"
        uuid target_id "sin FK"
        uuid reporter_user_id
        varchar reason "SPAM OFFENSIVE DUPLICATE INAPPROPRIATE OTHER"
        text description
        varchar status "PENDING RESOLVED DISMISSED"
        uuid reviewed_by_user_id
        timestamptz reviewed_at
        text resolution_notes
    }
    moderation_audit_logs {
        uuid id PK
        uuid cohort_id FK
        uuid moderator_user_id
        varchar moderator_system_role
        boolean is_cohort_moderator_delegation
        varchar action
        varchar target_type "POST ANSWER COMMENT AGENT_NOTE COMMUNITY"
        uuid target_id "sin FK"
        text reason
        jsonb details "before y after"
    }
    content_revisions {
        uuid id PK
        uuid cohort_id FK
        varchar target_type "POST ANSWER COMMENT"
        uuid target_id "sin FK"
        varchar previous_title "solo posts"
        text previous_content
        uuid editor_user_id
        timestamptz edited_at
    }
    post_agent_notes {
        uuid id PK "request_id del evento"
        uuid cohort_id FK
        uuid post_id FK
        uuid answer_id FK
        uuid comment_id FK
        varchar trigger_type "POST ANSWER COMMENT"
        uuid trigger_id "mensaje que mencionó"
        uuid requested_by_user_id
        varchar status "PENDING READY BLOCKED DISCARDED LIMITED FAILED"
        boolean is_rate_limited
        text reply_markdown
        jsonb citations
        boolean is_hidden
        boolean is_deleted
    }
```

### 1.3 Tablas sin clave foránea

| Tabla | Para qué | Por qué no tiene clave foránea |
|---|---|---|
| `challenge_closures` | `(organization_id, user_id, challenge_id, cohort_id)` con `CHALLENGE_COMPLETED`: habilita **publicar** una resolución. Desde `V11` la organización es parte de la clave primaria (`pk_challenge_closures`) | La comunidad se crea al primer acceso, y el evento puede llegar antes que la fila de `cohort_communities` (`V1`) |
| `challenge_releases` | `(cohort_id, challenge_id)` liberado: habilita **ver** las resoluciones. Solo se inserta, nunca se actualiza ni se borra | Mismo motivo (`V2`) |
| `outbox_events` | Eventos a publicar en Kafka, con `published_at` nulo hasta que Kafka confirma. `V11` agrega `organization_id` (`NOT NULL`), `traceparent` (`VARCHAR(100)`) y `request_id` (`VARCHAR(128)`), nulos, para propagar la traza y el pedido que originó el evento | Es una cola, no una entidad del dominio |
| `processed_events` | Eventos ya consumidos, para deduplicar. Desde `V11` la clave primaria es `(organization_id, consumer_id, event_id)` (`pk_processed_events`): cada consumer deduplica por su cuenta dentro de su organización. `consumer_id` (`VARCHAR(100)`) arrancó valiendo el `topic` de las filas existentes | Ídem |

### 1.4 Lo que el diagrama no dice

| Regla | Dónde está |
|---|---|
| Las claves foráneas de `post_comments` y `post_agent_notes` son **compuestas**: `(post_id, cohort_id)` apunta a `posts(id, cohort_id)` y `(answer_id, post_id)` a `post_answers(id, post_id)`. Con `answer_id` nulo el segundo chequeo se saltea (`MATCH SIMPLE`). Así un comentario o una nota no pueden colgar de una respuesta de otro post ni de otra cohorte | `V1`, `V4` |
| Una sola respuesta aceptada por post: índice único parcial `uq_answers_one_accepted ON post_answers(post_id) WHERE is_accepted` | `V1` |
| Una sola nota `PENDING` por mensaje: `uq_agent_notes_one_pending ON post_agent_notes(trigger_id) WHERE status = 'PENDING'` | `V4` |
| Una sola nota limitada por mensaje: `uq_agent_notes_one_rate_limited ON post_agent_notes(trigger_id) WHERE is_rate_limited` | `V18` |
| Un solo reporte `PENDING` por autor y contenido: `uq_content_reports_one_pending ON content_reports(reporter_user_id, target_type, target_id) WHERE status = 'PENDING'`. `V19` descartó antes los duplicados previos | `V19` |
| Todas las claves foráneas borran en cascada, salvo `posts.canonical_post_id` | `V1` |
| Los estados son `VARCHAR`, sin tipos `enum` nativos, y los conjuntos cerrados (estado de la comunidad, de los posts y de los reportes, tipos de objetivo) llevan `CHECK`. `content_reports.target_type` y `moderation_audit_logs.target_type` aceptan `AGENT_NOTE` desde `V4`, y `moderation_audit_logs.target_type` también `COMMUNITY` desde `V15` | `V1`, `V4`, `V15` |
| Los contadores (`score`, `answers_count`, `usage_count`...) los mantiene la aplicación en la misma transacción que la escritura, sin triggers | `V1` (comentario de cabecera) |
| `V7` y `V10` no cambian el esquema: recalculan `answers_count` y `tags.usage_count` | `V7`, `V10` |
| `V11` agrega `organization_id UUID NOT NULL` a `cohort_communities`, `challenge_closures`, `outbox_events` y `processed_events` (las filas previas quedan en la organización `00000000-0000-4000-8000-000000000001`) y los índices `idx_cohort_communities_organization`, `idx_challenge_closures_organization`, `idx_outbox_organization_created` e `idx_processed_events_topic`. `cohort_communities.cohort_id` sigue siendo único: la organización no entra en esa clave | `V11` |
| `V12` puso un `DEFAULT` de organización para que las instancias que aún no conocían `organization_id` pudieran seguir escribiendo durante el despliegue gradual, y `V13` lo quitó: hoy la columna no tiene default y la aplicación debe informarla en cada fila | `V12`, `V13` |
| No hay unicidad de "una asignación vigente por alumno": la garantiza el servicio, porque `now()` no se puede usar en el predicado de un índice | `V1` |

Test que protege el esquema: `FrozenMigrationsTest` (`migrations/`) rompe el build si una migración mergeada cambia, y sus ITs corren sobre Postgres real con Flyway.

---

## 2. Subida de adjuntos en dos pasos

El navegador sube el archivo directo a Garage con una URL firmada; el backend nunca recibe los bytes. Clase: `AttachmentUploadService` (`attachments/services/`), almacenamiento: `GarageStorageService` (`storage/`).

```mermaid
sequenceDiagram
    autonumber
    participant B as Navegador
    participant API as community-service
    participant S3 as Garage (S3)
    participant DB as Postgres

    B->>API: POST /posts/{postId}/attachments/upload-url (filename, content_type, size)
    API->>DB: lee el post, el foro y cuenta los adjuntos
    Note over API: solo el autor, comunidad escribible, foro no archivado, post no LOCKED ni HIDDEN, extensión admitida, size hasta 5 MB, menos de 10 adjuntos
    API->>API: firma PUT sobre pending/{cohortId}/{postId}/{uploadId} (1 minuto, Content-Type y tamaño fijos)
    API-->>B: 200 upload_id, upload_url, content_type, required_headers, expires_at

    B->>S3: PUT directo a upload_url, sin cookies ni Authorization
    S3-->>B: 200

    B->>API: POST /posts/{postId}/attachments (upload_id, filename)
    API->>DB: repite las validaciones del paso 1
    API->>S3: HEAD pending/{cohortId}/{postId}/{uploadId}
    alt el objeto no existe
        API-->>B: 409 el archivo no se subió o la subida venció
    else vacío o de más de 5 MB
        API->>S3: DELETE del pendiente
        API-->>B: 413
    else tamaño válido
        API->>S3: COPY a attachments/{cohortId}/{postId}/{uploadId} y DELETE del pendiente
        API->>DB: transacción: FOR SHARE sobre el foro, INSERT en post_attachments
        alt el foro se archivó mientras tanto
            API->>S3: DELETE del objeto final
            API-->>B: 409 foro archivado
        else registrado
            API-->>B: 201 adjunto
        end
    end
```

| Qué | Detalle |
|---|---|
| Extensiones | `.java .sql .txt .pdf .json .zip .png .jpg`, sin distinguir mayúsculas; otra extensión responde 415 |
| Tamaño | Hasta 5 MB (`5 * 1024 * 1024` bytes); más responde 413 |
| Tope | 10 adjuntos por post (409). Se chequea en los dos pasos, **fuera** de la transacción de registro |
| Estado sin memoria | El backend no guarda nada entre los dos pasos: por eso `filename` se repite al confirmar, y el `upload_id` es el UUID final de la clave `pending/...` |
| Único paso transaccional | Solo el registro final abre transacción; el `FOR SHARE` sobre el foro evita registrar en un foro que se archiva a la vez |
| Huérfanos | Si el registro falla con una excepción de negocio (por ejemplo el foro archivado), se borra el objeto final. Si falla otra cosa entre mover el objeto y guardar la fila (por ejemplo la base), el objeto queda en `attachments/` sin fila y nada lo limpia |

Tests: `AttachmentUploadServiceTest` (`createUploadUrlRejectsWhenPostHasMaxAttachments`, `registerDeletesPendingWhenStorageSizeInvalid`, `registerRollsBackWhenForumIsArchivedMeanwhile`), `AttachmentUploadEndpointIT` y `AttachmentUploadLocalStackIT` (contra S3 simulado).

---

## 3. Outbox relay

Los eventos de dominio no se publican en Kafka dentro de la transacción de negocio: se escriben en `outbox_events` y un job los publica después. Clases: `OutboxWriter` (`integration/kafka/`), `OutboxRelay` y `OutboxPurgeJob` (`integration/kafka/outbox/`).

```mermaid
sequenceDiagram
    autonumber
    participant SVC as Servicio de negocio
    participant W as OutboxWriter
    participant DB as outbox_events
    participant R as OutboxRelay
    participant K as Kafka community.events
    participant P as OutboxPurgeJob

    SVC->>W: append(topic, key, event_type, payload) dentro de su transacción
    Note over W: Propagation.MANDATORY, falla si no hay transacción abierta
    W->>DB: INSERT con el envelope completo (event_id, event_type, event_version, timestamp, producer, payload)
    SVC->>SVC: commit: el dato de negocio y el evento nacen juntos

    loop cada 5 s (app.outbox.relay.fixed-delay)
        R->>DB: SELECT pendientes ORDER BY created_at FOR UPDATE SKIP LOCKED LIMIT 50
        loop por cada evento, mientras no venza el plazo
            R->>K: send asíncrono, con headers eventId, eventType, X-Request-Id y traceparent
        end
        R->>K: espera las confirmaciones hasta un único plazo de 5 s
        Note over R: por message_key solo cuenta el prefijo confirmado, tras el primer fallo de una clave sus eventos siguientes quedan pendientes
        R->>DB: UPDATE published_at = now() solo de los confirmados
    end

    loop cada 10 min (app.outbox.purge.fixed-delay)
        P->>DB: DELETE de lotes de 1000 con published_at anterior a 7 días, SKIP LOCKED
    end
```

| Regla | Consecuencia |
|---|---|
| Entrega **al menos una vez** | Un evento sin confirmar vuelve a intentarse en la corrida siguiente; los consumers deduplican por `event_id` (`processed_events`) |
| `SKIP LOCKED` | Varias réplicas no publican el mismo evento a la vez |
| Un único plazo por lote (`send-timeout-seconds`, 5) | Con el broker caído la transacción del relay dura alrededor de un plazo, no uno por evento, y suelta locks y conexión |
| Orden por clave | Nunca queda publicado un evento mientras uno anterior de su misma `message_key` sigue pendiente: un duplicado es inocuo, un hueco no |
| `X-Request-Id` y `traceparent` | Se derivan del `event_id`, así que un reintento lleva la misma correlación |
| Purga | Solo borra filas ya publicadas y más viejas que la retención. `processed_events` no tiene purga |

Los defaults salen de `application.properties`: `OUTBOX_RELAY_FIXED_DELAY`, `OUTBOX_RELAY_BATCH_SIZE`, `OUTBOX_RELAY_SEND_TIMEOUT_SECONDS`, `OUTBOX_PURGE_RETENTION` y `OUTBOX_PURGE_BATCH_SIZE`.

Tests: `OutboxRelayTest` (`doesNotMarkLaterEventsOfAKeyWhoseEarlierEventFailed`, `batchLastsOneTimeoutWhenBrokerDoesNotAnswer`, `publishesThePlatformHeaders`), `OutboxRelayIT` (`skipLockedSkipsRowsHeldByAnotherTransaction`, `leavesEventsPendingAndReleasesTheLocksWhenTheBrokerDoesNotAnswer`), `OutboxPurgeJobTest` y `OutboxPurgeJobIT`.

---

## 4. Mención de `@agente` (D19)

Mencionar `@agente` en un post, una respuesta o un comentario crea una **nota** pendiente, no una respuesta: no se vota, no se acepta y no cuenta en `answers_count`. `llm-service` la completa por Kafka. Contratos de los eventos: [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md).

```mermaid
sequenceDiagram
    autonumber
    participant B as Navegador
    participant F as Servicio de foros
    participant N as AgentNoteRequestService
    participant DB as Postgres
    participant K1 as Kafka community.events
    participant L as llm-service
    participant K2 as Kafka llm.events
    participant C as LlmEventsConsumer
    participant RS as AgentNoteResolutionService
    participant J as AgentNoteExpirationJob

    B->>F: publica un post, respuesta o comentario con @agente
    F->>DB: guarda el mensaje (transacción)
    F->>N: onNewMessage (misma transacción, MANDATORY)
    N->>N: MentionDetector: @agente fuera de bloques de código y con límite de palabra
    N->>N: el post no es CHALLENGE_RESOLUTION ni está LOCKED, CLOSED u HIDDEN
    N->>DB: cuenta las notas del usuario en el hilo en la última hora
    alt no hay mención o el hilo no admite al agente
        N-->>F: false, el mensaje se guarda igual y no hay nota
    else 3 o más
        N->>DB: INSERT nota LIMITED con is_rate_limited, sin evento
        N-->>F: false, el mensaje se guarda igual
    else
        N->>DB: INSERT nota PENDING si no hay otra PENDING para ese mensaje
        N->>DB: outbox COMMUNITY_AGENT_MENTIONED, key = id de la nota
        F-->>B: respuesta normal del endpoint
    end

    Note over DB,K1: el OutboxRelay publica el evento (sección 3)
    K1->>L: COMMUNITY_AGENT_MENTIONED (request_id, sender_role teacher o student, texto y contexto)
    L->>K2: AGENT_MENTION_RESOLVED (source COMMUNITY, request_id, status, reply_text, citations)
    K2->>C: consume
    C->>C: valida producer y versión, ignora otros tipos y source distinto de COMMUNITY
    C->>RS: resolve(event_id, resolución)
    RS->>DB: marca el evento procesado y bloquea la nota FOR UPDATE
    alt nota desconocida, de otra cohorte o que ya no está PENDING
        RS-->>C: se reconoce y se ignora
    else
        RS->>DB: status final, y reply y citas solo si es READY
    end

    loop cada 60 s
        J->>DB: UPDATE de las PENDING con más de 10 min a FAILED
    end
    B->>F: GET /posts/{postId}/agent-notes mientras haya una nota PENDING
```

Estados de la nota y su origen en el `status` de `AGENT_MENTION_RESOLVED` (`AgentNoteStatus.fromResolution`):

```mermaid
stateDiagram-v2
    [*] --> PENDING: mención aceptada
    PENDING --> READY: ANSWERED o NO_SOURCE
    PENDING --> BLOCKED: BLOCKED
    PENDING --> DISCARDED: DISCARDED
    PENDING --> LIMITED: QUOTA_EXCEEDED o LOOP_SUSPECTED
    PENDING --> FAILED: FAILED, o 10 min sin respuesta
    READY --> [*]
    BLOCKED --> [*]
    DISCARDED --> [*]
    LIMITED --> [*]
    FAILED --> [*]
```

| Regla | Dónde |
|---|---|
| Una edición dispara la nota solo si **agrega** la mención que el texto anterior no tenía | `MentionDetector.addedMention` |
| Tope de 3 notas por usuario y por hilo en una hora | `app.agent-notes.max-per-user-thread-hour` |
| Plazo de una nota pendiente: 10 minutos | `app.agent-notes.pending-timeout` |
| Un valor de `status` desconocido en el evento lanza `IllegalArgumentException` | `AgentNoteStatus.fromResolution` |
| Una respuesta tardía a una nota ya `FAILED` se ignora como cualquier respuesta a una nota completa | `AgentNoteResolutionService` |
| `reply_markdown` y `citations` solo se guardan con `READY` | `AgentNoteStatus.keepsReply` |
| Las notas se ocultan y se reportan con `target_type = AGENT_NOTE` | [MODERACION.md](MODERACION.md) |

Tests: `AgentNoteRequestServiceTest` (`rateLimitStoresALimitedNoteAndPublishesNothing`, `onePendingNotePerMessage`, `challengeResolutionNeverCallsTheAgent`, `closedThreadsDoNotCallTheAgent`, `editAddingMentionCreatesNote`), `MentionDetectorTest`, `AgentNoteResolutionServiceTest`, `LlmEventsConsumerTest`, `AgentNoteStatusTest` y `AgentNotePendingIT` (expiración).

---

## 5. Liberación de resoluciones (D18)

Una resolución de desafío (`post_type = CHALLENGE_RESOLUTION`) la ve un alumno solo cuando su desafío está **liberado** en la cohorte. La liberación la decide `ChallengeReleaseService` y queda en `challenge_releases`; el SQL del feed solo lee esa tabla porque no puede llamar a otros servicios.

```mermaid
sequenceDiagram
    autonumber
    participant B as Alumno
    participant FS as FeedService
    participant SW as FeedReleaseSweep
    participant CR as ChallengeReleaseService
    participant RM as tpi-roadmap
    participant EN as tpi-engine-challenge
    participant DB as Postgres

    B->>FS: GET /cohorts/{cohortId}/posts
    alt docente (también el de solo lectura), GESTOR o ADMIN
        Note over FS: ve todas las resoluciones, no hay barrido
    else alumno
        FS->>SW: sweep(cohortId)
        alt ya hubo un barrido en los últimos 5 s
            SW-->>FS: no hace nada
        else hay otro barrido en curso para la cohorte
            SW-->>FS: espera hasta 1 s su resultado
        else
            SW->>DB: desafíos de la cohorte con resoluciones sin liberar
            SW->>CR: evaluateAll(cohortId, desafíos)
            loop por cada desafío, con caché de 3 min por par
                CR->>DB: existe la fila en challenge_releases?
                alt ya liberado
                    Note over CR: no consulta a nadie más, nunca
                else
                    CR->>RM: ventana de apertura de la cohorte
                    Note over CR: sin ventana, until nulo o until en el futuro: no se libera
                    CR->>EN: cantidad de intentos abiertos
                    Note over CR: distinta de 0: no se libera
                    CR->>DB: INSERT ... ON CONFLICT DO NOTHING en challenge_releases
                end
            end
            Note over CR: cualquier error se registra como WARN, cuenta como no liberado y no se cachea
        end
    end
    FS->>DB: feed con PostVisibilitySql, que lee challenge_releases
    FS-->>B: página sin las resoluciones no liberadas, con locked_count en la pestaña resolutions
```

Quién ve una resolución, evaluado por `PostVisibilityService` (hilo, votos, adjuntos) y `PostVisibilitySql` (feed y búsqueda); tienen que cambiar juntos:

| Condición | Ve la resolución |
|---|---|
| Es docente (incluido el de solo lectura), GESTOR o ADMIN | Siempre |
| Es el autor del post | Siempre |
| La comunidad es `READ_ONLY` (cohorte archivada) | Cualquier miembro |
| El par `(cohorte, desafío)` está en `challenge_releases` | Cualquier miembro |
| Otro caso, incluido el alumno moderador | No: el hilo responde 404 y el feed la excluye |

| Regla | Consecuencia |
|---|---|
| Fail-closed | Con timeout, 5xx, 403, 404 o respuesta mal formada de Roadmap o Engine, no se libera |
| La liberación es definitiva | Con la fila escrita no se vuelve a consultar a Roadmap ni a Engine |
| El barrido no distingue éxito de falla | Se anota como hecho en la ventana de 5 s aunque haya fallado, así que un fallo se reintenta recién en la ventana siguiente |
| Hilo y adjuntos | `PostVisibilityService` llama a `ChallengeReleaseService.isReleased` por demanda, con la misma caché de 3 min |

Propiedades: `CHALLENGE_RELEASE_CACHE_TTL` (3 min), `CHALLENGE_RELEASE_SWEEP_TTL` (5 s, `0s` lo apaga) y `CHALLENGE_RELEASE_SWEEP_WAIT_TIMEOUT` (1 s).

Tests: `ChallengeReleaseServiceTest` (`isReleased_whenUntilPassedAndNoOpenAttempts_releasesAndInserts`, `isReleased_whenEngineFails_isNotReleased`, `isReleased_whenAlreadyRecorded_doesNotCallClients`), `FeedReleaseSweepTest` (`sweep_concurrently_evaluatesOncePerCohort`, `sweep_whenEvaluationFails_isCached`), `ChallengeResolutionEndpointIT` y `ChallengeReleaseJpaRepositoryIT`.

### Diferencias con ARQUITECTURA.md

Detectadas al verificar contra el código. No se corrigen acá: este PR no edita documentos previos.

| Dónde | Dice | El código hace |
|---|---|---|
| §8, "Eventos" | Los eventos de `challenges.events` solo invalidan la caché de liberación | `CHALLENGE_COMPLETED` además registra el cierre; `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` solo invalidan la evaluación (`ChallengeReleaseService.invalidateEvaluation`). La caché también vence por TTL (3 min) |
| §4.5 | `moderation_audit_logs.moderator_system_role` toma `STUDENT`, `PROFESSOR`, `ADMIN` o `GESTOR` | `ModerationAuditService` también escribe `PROFESSOR_READ_ONLY` |
