# Arquitectura de `tpi-community`

Diagrama, reglas de red y seguridad, modelo de datos, API, permisos y convenciones técnicas del servicio.

Última actualización: 2026-10-21

Las rutas con formato `repo/ruta:línea` se pueden verificar en la rama `develop` de cada repositorio de `2026-P4-BE`. Las integraciones con otros servicios están en [INTEGRACIONES.md](INTEGRACIONES.md), los eventos en [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md) y el porqué de cada decisión en [DECISIONES.md](DECISIONES.md).

---

## 1. Diagrama

```
  ┌───────────────────────────────────────────────────────────────────┐
  │                 NAVEGADOR · Frontend Angular (monolito)           │
  └───────┬───────────────────────────────────────────────┬───────────┘
          │ HTTP :3000 (nginx)                             │ PUT/GET directo con URL firmada
          ▼                                                ▼
  ┌──────────────────────────────┐                ┌──────────────────────────┐
  │  nginx → tpi-api-gateway     │                │  Garage (S3) :3900       │
  │  valida JWT (cookie fu_at)   │                │  bucket                  │
  │  inyecta X-Principal-Type,   │                │  community-attachments   │
  │  X-User-Id, X-User-Roles,    │                └────────────▲─────────────┘
  │  o X-Service-Id/-Scopes      │                             │ firma URLs, HEAD,
  │  ruta /api/community/**      │                             │ copia pending/ → final
  └──────────────┬───────────────┘                             │
                 ▼                                             │
  ┌─────────────────────────────────────────────────────────────┴───────┐
  │                 community-service (tpi-community)                    │
  │  Spring Boot 4 · Java 21 · Postgres 16 (db "community") · Caffeine   │
  │  outbox → community.events     processed_events ← consumidores       │
  └───┬──────────────┬──────────────────┬──────────────────┬────────────┘
      │ HTTP vía gateway con token de servicio (client_credentials)      │
      ▼              ▼                  ▼                                │ Kafka
  tpi-course     tpi-users       tpi-engine-challenge                    ▼
  membresía      perfiles        catálogo, intentos      ┌──────────────────────────┐
                                                         │ consume: courses.events  │
                                                         │   challenges.events      │
                                                         │   users.events           │
                                                         │ produce: community.events│
                                                         └────────────┬─────────────┘
                                                                      ▼
                                                             tpi-notifications
                                                          (listener nuevo, in-app)
```

## 2. Reglas de red y seguridad

Fuente: `tpi-system-compose/skills/integrate-micro-gateway/SKILL.md:77-84`, `tpi-api-gateway/docs/GATEWAY-REFERENCE.md`.

- El servicio **no valida el JWT**. Confía en los headers que inyecta el gateway, que antes elimina cualquier header de identidad que venga del cliente (`tpi-api-gateway/.../IdentityPropagationFilter.java:55-85`).
- Para personas, el gateway incluye `X-Organization-Id`; `authz-starter` resuelve permisos de `community` y aplica `ResourceOrgGuard` contra la organización del recurso persistido. Los scopes de servicio siguen separados de los permisos de persona.
- `AUTHZ_MODE` vale `off` por defecto y `MULTI_ORG_MODE` vale `on` por defecto. Toda petición de persona requiere `X-Organization-Id`; si falta, el servicio responde con el 404 genérico. `MULTI_ORG_MODE` controla la guarda de organización de filas: `off` no rechaza diferencias, `shadow` las registra y `on` las rechaza (comportamiento seguro fail-closed por defecto).
- Los eventos siempre requieren `organization_id`, y Community valida la organización de la cohorte contra Courses en cada evento. La consulta a Courses se acota con `organization_id` y Courses responde 404 para una cohorte de otra organización, por lo que una respuesta exitosa sin propietario se acepta como perteneciente a la organización pedida; si Courses informa un propietario distinto falla cerrado con el 404 genérico (`CohortCommunityService.requireCohortOwner`); el modo no completa organizaciones ni evita esta validación.
- El contenedor usa `expose` y **nunca** `ports:`. Solo se llega a él a través del gateway.
- Las llamadas a otros microservicios **siempre pasan por el gateway** (`http://api-gateway:8080`) con un token de servicio.
- Eureka con `fetch-registry: false` y `healthcheck.enabled: true`.

## 3. Valores fijos del servicio

| Clave | Valor | Fuente |
|---|---|---|
| `spring.application.name` | `community-service` | De ese nombre salen el id en Eureka, la entrada del allowlist, el `aud` del token y el segmento de la ruta (`GATEWAY-REFERENCE.md:186-188`) |
| Segmento / ruta | `community` → `/api/community/**` | Derivado por `AllowlistRouteLocator.java:231-233` |
| `app.api.private-path` | `/api/community` | Template del skill (`references/application.yml:42-45`) |
| `app.api.public-path` | `/api/community/public` | Ídem. Sin autenticación. |
| Puerto | 8102; el de gestión es 8103. | `src/main/resources/application.properties` (`SERVER_PORT`, `MANAGEMENT_PORT`) |
| Base de datos | Postgres 16, base = usuario = `community` | `tpi-system-compose/docs/databases.md:6-11` |

## 4. Modelo de datos

El esquema vive en migraciones Flyway. Todas las migraciones mergeadas están **congeladas** (D10): `FrozenMigrationsTest` rompe el build si alguien edita, renombra o borra una, y cada cambio de esquema es una migración nueva que se congela en su mismo PR. Los estados se guardan como `VARCHAR`, sin tipos enum nativos. `spring.jpa.hibernate.ddl-auto=validate`. `V11__organization_isolation.sql` agrega `organization_id` a comunidades, cierres, outbox y eventos procesados, y aplica deduplicación compuesta por organización y consumidor. `V12__organization_id_default.sql` les puso `DEFAULT` TUP temporalmente, y `V13__drop_organization_id_defaults.sql` elimina esos defaults para exigir organización explícita sin valores por defecto.

Cambios respecto de la propuesta original:
- `cohort_communities.course_id` pasa a `course_base_id`, que es el nombre en `tpi-course`.
- Regla de vigencia de alumnos moderadores corregida (ver 4.1).
- Índice único parcial para una sola respuesta aceptada por pregunta.
- Tablas nuevas: `challenge_closures`, `challenge_releases` (D18), `outbox_events` y `processed_events`.
- El V1 agrega, sobre los bloques SQL de abajo: claves foráneas compuestas en `post_comments`, CHECKs sobre los conjuntos cerrados de estados y tipos, y los índices `idx_outbox_pending` e `idx_posts_canonical`. Los bloques de abajo no se reescriben: el archivo V1 es la fuente de verdad de esas adiciones (ver D17).

### 4.1 Cohorte y moderadores

```sql
CREATE TABLE cohort_communities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL UNIQUE,          -- course_cohort_id de tpi-course
    course_base_id UUID NOT NULL,            -- antes "course_id": en tpi-course se llama course_base_id
    name VARCHAR(255) NOT NULL,              -- settings.display_name, si no course_base_name, si no "Comunidad de la cohorte"; al momento del alta
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE', -- 'ACTIVE' | 'READ_ONLY'
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    archived_at TIMESTAMP WITH TIME ZONE NULL
);

CREATE INDEX idx_cohort_communities_cohort_id ON cohort_communities(cohort_id);

CREATE TABLE cohort_moderator_assignments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    student_user_id UUID NOT NULL,           -- UUID del usuario en tpi-users
    assigned_by_user_id UUID NOT NULL,       -- Docente o Admin que designó
    assigned_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    expires_at TIMESTAMP WITH TIME ZONE NULL, -- NULL indica vigencia indefinida
    revoked_at TIMESTAMP WITH TIME ZONE NULL, -- NULL mientras esté vigente
    revoked_by_user_id UUID NULL,
    reason TEXT NULL,
    revocation_reason TEXT NULL
);

CREATE INDEX idx_active_cohort_moderators
ON cohort_moderator_assignments(cohort_id, student_user_id)
WHERE revoked_at IS NULL;
```

**Vigencia de un alumno moderador (corregida):** una asignación está vigente si `revoked_at IS NULL` **y** (`expires_at IS NULL` **o** `expires_at > now()`). La propuesta exigía `expires_at > now()`, y con eso una asignación sin vencimiento nunca quedaba vigente.

### 4.2 Foros y tags

```sql
CREATE TABLE forums (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    title VARCHAR(150) NOT NULL,
    description TEXT NULL,
    is_official BOOLEAN NOT NULL DEFAULT true,
    display_order INT NOT NULL DEFAULT 0,
    created_by_user_id UUID NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    is_archived BOOLEAN NOT NULL DEFAULT false
);

CREATE INDEX idx_forums_cohort ON forums(cohort_id);

CREATE TABLE tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    name VARCHAR(50) NOT NULL,
    normalized_name VARCHAR(50) NOT NULL,
    usage_count INT NOT NULL DEFAULT 0,
    created_by_user_id UUID NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    CONSTRAINT uq_cohort_tag UNIQUE(cohort_id, normalized_name)
);

CREATE INDEX idx_tags_cohort ON tags(cohort_id, usage_count DESC);
```

### 4.3 Preguntas, respuestas, comentarios y adjuntos

```sql
CREATE TABLE posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    forum_id UUID NOT NULL REFERENCES forums(id) ON DELETE CASCADE,
    author_user_id UUID NOT NULL,
    post_type VARCHAR(30) NOT NULL DEFAULT 'QUESTION', -- 'QUESTION' o 'CHALLENGE_RESOLUTION'
    challenge_id UUID NULL,                            -- desafío de tpi-engine-challenge
    title VARCHAR(255) NOT NULL,
    content_markdown TEXT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'OPEN',        -- 'OPEN', 'CLOSED', 'DUPLICATE', 'HIDDEN', 'LOCKED'
    canonical_post_id UUID NULL REFERENCES posts(id),  -- enlace si es DUPLICATE
    score INT NOT NULL DEFAULT 0,                      -- upvotes - downvotes
    upvotes_count INT NOT NULL DEFAULT 0,
    downvotes_count INT NOT NULL DEFAULT 0,
    answers_count INT NOT NULL DEFAULT 0,
    views_count INT NOT NULL DEFAULT 0,
    is_featured BOOLEAN NOT NULL DEFAULT false,        -- destacada arriba del foro
    is_teacher_validated BOOLEAN NOT NULL DEFAULT false, -- sello docente en resolución
    is_deleted BOOLEAN NOT NULL DEFAULT false,         -- soft delete
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    search_vector tsvector GENERATED ALWAYS AS (
        setweight(to_tsvector('spanish', coalesce(title, '')), 'A') ||
        setweight(to_tsvector('spanish', coalesce(content_markdown, '')), 'B')
    ) STORED
);

CREATE INDEX idx_posts_cohort_forum ON posts(cohort_id, forum_id, status);
CREATE INDEX idx_posts_search ON posts USING GIN(search_vector);
CREATE INDEX idx_posts_featured ON posts(cohort_id, is_featured DESC, created_at DESC);

CREATE TABLE post_tags (
    post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    tag_id UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (post_id, tag_id)
);

CREATE TABLE post_answers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    author_user_id UUID NOT NULL,
    content_markdown TEXT NOT NULL,
    score INT NOT NULL DEFAULT 0,
    upvotes_count INT NOT NULL DEFAULT 0,
    downvotes_count INT NOT NULL DEFAULT 0,
    is_accepted BOOLEAN NOT NULL DEFAULT false,        -- elegida por el autor de la pregunta
    is_teacher_validated BOOLEAN NOT NULL DEFAULT false, -- sello oficial docente
    is_hidden BOOLEAN NOT NULL DEFAULT false,
    is_deleted BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

CREATE INDEX idx_answers_post ON post_answers(post_id, is_accepted DESC, is_teacher_validated DESC, score DESC);
-- Una sola respuesta aceptada por pregunta
CREATE UNIQUE INDEX uq_answers_one_accepted ON post_answers(post_id) WHERE is_accepted;

CREATE TABLE post_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    answer_id UUID NULL REFERENCES post_answers(id) ON DELETE CASCADE,
    author_user_id UUID NOT NULL,
    content_text VARCHAR(1000) NOT NULL,
    is_hidden BOOLEAN NOT NULL DEFAULT false,
    is_deleted BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

CREATE INDEX idx_comments_parent ON post_comments(post_id, answer_id);

CREATE TABLE post_attachments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    filename VARCHAR(255) NOT NULL,
    file_size BIGINT NOT NULL,
    content_type VARCHAR(100) NOT NULL,
    s3_object_key VARCHAR(500) NOT NULL,               -- clave en Garage
    uploaded_by_user_id UUID NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

El nombre del índice único de aceptada (`uq_answers_one_accepted`) es orientativo; lo que se exige es la restricción `ON post_answers(post_id) WHERE is_accepted`.

### 4.4 Votos

```sql
CREATE TABLE post_votes (
    post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,
    vote_value SMALLINT NOT NULL CHECK (vote_value IN (1, -1)),
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    PRIMARY KEY (post_id, user_id)
);

CREATE TABLE answer_votes (
    answer_id UUID NOT NULL REFERENCES post_answers(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,
    vote_value SMALLINT NOT NULL CHECK (vote_value IN (1, -1)),
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    PRIMARY KEY (answer_id, user_id)
);
```

### 4.5 Moderación y auditoría

```sql
CREATE TABLE content_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    target_type VARCHAR(20) NOT NULL,                  -- 'POST', 'ANSWER', 'COMMENT'
    target_id UUID NOT NULL,
    reporter_user_id UUID NOT NULL,
    reason VARCHAR(50) NOT NULL,                       -- 'SPAM', 'OFFENSIVE', 'DUPLICATE', 'INAPPROPRIATE', 'OTHER'
    description TEXT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',     -- 'PENDING', 'RESOLVED', 'DISMISSED'
    reviewed_by_user_id UUID NULL,
    reviewed_at TIMESTAMP WITH TIME ZONE NULL,
    resolution_notes TEXT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

CREATE INDEX idx_reports_cohort_status ON content_reports(cohort_id, status);

CREATE TABLE moderation_audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    moderator_user_id UUID NOT NULL,
    moderator_system_role VARCHAR(20) NOT NULL,        -- 'STUDENT', 'PROFESSOR', 'ADMIN', 'GESTOR' (de tpi-users)
    is_cohort_moderator_delegation BOOLEAN NOT NULL DEFAULT false, -- true si actuó como alumno moderador
    action VARCHAR(50) NOT NULL,                       -- 'HIDE_CONTENT', 'RESTORE_CONTENT', 'CLOSE_POST', 'REOPEN_POST', 'MARK_DUPLICATE', 'EDIT_TAGS', 'EDIT_TITLE', 'EDIT_BODY', 'LOCK_POST', 'UNLOCK_POST', 'FEATURE_POST', 'DISMISS_REPORT', 'ARCHIVE_COMMUNITY', 'REACTIVATE_COMMUNITY', 'REPROVISION_COMMUNITY'
    target_type VARCHAR(20) NOT NULL,
    target_id UUID NOT NULL,
    reason TEXT NOT NULL,
    details JSONB NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

CREATE INDEX idx_moderation_logs_cohort ON moderation_audit_logs(cohort_id, created_at DESC);
```

La auditoría es inmutable y queda **solo en la base local**. Desde `V4`, `target_type` también admite `AGENT_NOTE` en las dos tablas (D19).

#### Notas del agente (D19, `V4`)

```sql
CREATE TABLE post_agent_notes (
    id UUID PRIMARY KEY,                               -- request_id de COMMUNITY_AGENT_MENTIONED
    cohort_id UUID NOT NULL REFERENCES cohort_communities(cohort_id) ON DELETE CASCADE,
    post_id UUID NOT NULL,                             -- FK compuesta (post_id, cohort_id) a posts
    answer_id UUID NULL,                               -- FK compuesta (answer_id, post_id) a post_answers
    comment_id UUID NULL REFERENCES post_comments(id) ON DELETE CASCADE,
    trigger_type VARCHAR(20) NOT NULL,                 -- 'POST', 'ANSWER', 'COMMENT'
    trigger_id UUID NOT NULL,                          -- mensaje que mencionó a @agente
    requested_by_user_id UUID NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',     -- 'PENDING', 'READY', 'BLOCKED', 'DISCARDED', 'LIMITED', 'FAILED'
    reply_markdown TEXT NULL,
    citations JSONB NULL,
    is_rate_limited BOOLEAN NOT NULL DEFAULT false,    -- V18: LIMITED por el límite del hilo, no la decidió llm-service
    is_hidden BOOLEAN NOT NULL DEFAULT false,
    is_deleted BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
-- Índices: (post_id, created_at), (post_id, requested_by_user_id, created_at) y
-- un único PENDING por mensaje: UNIQUE (trigger_id) WHERE status = 'PENDING'.
```

La nota no es una respuesta: no se vota, no se acepta y no cuenta en `answers_count`, así que no altera el orden de respuestas ni la pestaña "sin responder".

### 4.6 Cierres de intentos de desafíos

```sql
CREATE TABLE challenge_closures (
    user_id UUID NOT NULL,
    challenge_id UUID NOT NULL,
    cohort_id UUID NOT NULL,
    organization_id UUID NOT NULL,
    closed_at TIMESTAMP WITH TIME ZONE NOT NULL,
    source_event_type VARCHAR(30) NOT NULL,   -- 'CHALLENGE_COMPLETED' (D18)
    PRIMARY KEY (organization_id, user_id, challenge_id, cohort_id)
);

CREATE TABLE challenge_releases (
    cohort_id UUID NOT NULL,
    challenge_id UUID NOT NULL,
    released_at TIMESTAMP WITH TIME ZONE NOT NULL,
    PRIMARY KEY (cohort_id, challenge_id)
);
```

- `challenge_closures` se alimenta solo con `CHALLENGE_COMPLETED` de `challenges.events` ([CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md)). Desde D18 habilita **publicar** una resolución, no verlas. `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` no la alimentan ni habilitan ver ni publicar (D9, D18); solo invalidan la caché de liberación del par.
- `challenge_releases` registra que un desafío quedó liberado en una cohorte (sección 8). La fila es definitiva: una vez liberada, no se vuelve a consultar a Roadmap ni a Engine para ese par. Los eventos de `challenges.events` no la escriben; la escribe el chequeo de liberación.
- **Estado del código:** implementado. `ChallengeEventsConsumer` procesa `CHALLENGE_COMPLETED` (registra el cierre e invalida la caché de liberación) y `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` (solo invalidan esa caché, sin registrar cierre); `V3` borró las filas `ATTEMPT_EXPIRED` que hubiera en `challenge_closures` y restringió el CHECK de `source_event_type` a `CHALLENGE_COMPLETED`. `challenge_releases` la escribe el chequeo de liberación (`ChallengeReleaseService`).

V11 agrega `organization_id` y lo incluye en la clave primaria junto con usuario, desafío y cohorte; las búsquedas de cierre filtran por esa organización.

### 4.7 Mensajería: outbox y deduplicación

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,                    -- = event_id
    topic VARCHAR(100) NOT NULL,
    message_key VARCHAR(100) NOT NULL,
    event_type VARCHAR(60) NOT NULL,
    payload JSONB NOT NULL,                 -- envelope completo
    organization_id UUID NOT NULL,
    traceparent VARCHAR(100) NULL,
    request_id VARCHAR(128) NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    published_at TIMESTAMP WITH TIME ZONE NULL
);

CREATE TABLE processed_events (
    event_id UUID NOT NULL,
    topic VARCHAR(100) NOT NULL,
    consumer_id VARCHAR(100) NOT NULL,
    organization_id UUID NOT NULL,
    processed_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, consumer_id, event_id)
);
```

V11 agrega `organization_id`, `traceparent` y `request_id` a `outbox_events`. El relay emite la organización y las trazas como headers Kafka. La organización del evento se toma de la fila persistida de `cohort_communities`, nunca de un valor del request.

## 5. API por módulo

Todas las rutas van bajo `/api/community`. Los JSON van en snake_case.

**Contrato de paginación** (fijado con el front antes de que consuma feed, hilo y moderación): los listados devuelven `{ "items": [...], "page": ..., "size": ..., "total": ... }` (`FeedPageResponse` y `ReportPageResponse`); el hilo pagina sus respuestas dentro de `PostDetailResponse` con `page`, `size`, `total_answers` y `total_pages`. No hay envelope `ApiResponse` ni `PaginatedResponse<T>`: la forma de arriba es el contrato.

- **`page` es 0-based** (`@Min(0)`; sin parámetro arranca en 0).
- **`size`** es el tamaño pedido, acotado por endpoint:

| Listado | `size` por defecto | `size` máximo |
|---|:---:|:---:|
| Feed (`GET /cohorts/{cohortId}/posts`) | 20 | 50 |
| Bandeja de reportes (`GET /cohorts/{cohortId}/reports`) | 20 | 50 |
| Respuestas del hilo (`GET /posts/{postId}`) | 50 | 100 |

- **`total` es la cantidad total de elementos** que matchean los filtros, no de páginas; la cantidad de páginas se calcula en el cliente (`ceil(total / size)`).
- Un `size` fuera de rango responde `422 validation-failed` con `application/problem+json`.

Ejemplos JSON de feed, hilo y bandeja de reportes para tipar los modelos sin leer los DTO Java: [FRONTEND.md §7](FRONTEND.md#7-contrato-json-para-consumir-la-api).

### Módulo 1: Cohorte, membresía y moderadores

| Método | Ruta | Quién |
|---|---|---|
| GET | `/cohorts/{cohortId}` | Miembro (alta automática si la cohorte es válida). Incluye `cohort_color`, el color de la cohorte en `tpi-course` (`null` si no hay) |
| GET | `/cohorts/{cohortId}/me` | Miembro. Devuelve rol efectivo y matriz de permisos. |
| GET | `/cohorts/{cohortId}/summary` | Miembro. Resumen público de la comunidad para la tarjeta lateral «Acerca de la comunidad»: `posts`, `participants`, `questions_unanswered`, `active_participants_7d` (últimos 7 días, igual que `/stats`) y `median_first_response_seconds` (`null` sin preguntas respondidas o con menos de `app.stats.min-sample`, igual que `/stats`). Lo oculto o borrado no cuenta. Los contadores devuelven 0 si la comunidad está vacía. No expone `open_reports` ni `answers_validated_by_teacher` (solo staff, en `/stats`). |
| GET | `/cohorts/{cohortId}/moderators` | Docente, Admin. Una página del historial: `{ items, page, size, total, active_student_ids }`. Parámetros opcionales: `status` (`ACTIVE`, `REVOKED`, `EXPIRED`), `search` (nombres del alumno, de quien designó y de quien revocó, motivos, estado y fechas como las muestra el front, igual que la bandeja de reportes), `sort` (`ASSIGNED_AT`, `STUDENT`, `ASSIGNED_BY`, `STATUS`, `EXPIRES_AT`, `REASON`; por defecto `ASSIGNED_AT`), `direction` (`ASC`, `DESC`; por defecto `DESC`), `page` y `size` (1 a 50, por defecto 10). `search` admite hasta 200 caracteres (422 si se pasa). Cada fila trae `student_name`, `assigned_by_name` y `revoked_by_name`. `active_student_ids` lista los alumnos con designación vigente en toda la cohorte, sin importar los filtros. |
| POST | `/cohorts/{cohortId}/moderators` | Docente, Admin |
| PATCH | `/cohorts/{cohortId}/moderators/{studentUserId}` | Docente, Admin. Mueve el vencimiento de la designación vigente sin revocar ni designar de nuevo, así que el historial conserva una sola fila. `expires_at` es obligatorio y debe ser futuro; `reason` es opcional. Cada cambio queda en `moderator_expiration_changes` (quién, cuándo, vencimiento anterior y nuevo) y se ve en `expiration_changes` de cada fila del `GET`. Sin designación vigente responde 404. |
| DELETE | `/cohorts/{cohortId}/moderators/{studentUserId}` | Docente, Admin |

- No existe `POST /cohorts/{cohortId}/archive`: el archivado lo decide `tpi-course` con el evento `COURSE_COHORT_ARCHIVED`.
- La respuesta de `/me` incluye `cohort_role` y la matriz de permisos. `cohort_role` es el rol **wire**: `STUDENT | PROFESSOR | PROFESSOR_READ_ONLY | GESTOR | ADMIN`. `STUDENT_MODERATOR` **nunca** aparece en la API: un alumno moderador baja como `STUDENT` + `is_cohort_moderator: true` (el rol interno `wireRole` lo aplana). `NONE` tampoco aparece: los no miembros reciben 403 antes de llegar a `/me`.

Ejemplo de `/me` (forma de la propuesta, más `cohort_role`):

```json
{
  "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "cohort_role": "STUDENT",
  "is_cohort_moderator": true,
  "is_read_only": false,
  "permissions": {
    "can_create_posts": true,
    "can_reply": true,
    "can_vote": true,
    "can_edit_tags_and_titles": true,
    "can_close_questions": true,
    "can_mark_duplicates": true,
    "can_hide_content": true,
    "can_manage_reports": true,
    "can_validate_officially": false,
    "can_lock_posts": false,
    "can_feature_posts": false,
    "can_assign_moderators": false
  }
}
```

### Módulo 2: Foros y tags

| Método | Ruta | Quién |
|---|---|---|
| GET | `/cohorts/{cohortId}/forums` | Miembro |
| POST | `/cohorts/{cohortId}/forums` | Docente, Admin (sin `display_order`, el foro queda al final; máximo 50 foros por cohorte, archivados incluidos, el 51.º responde 409 `forum-limit-reached`; `description` de hasta 400 caracteres) |
| PUT | `/cohorts/{cohortId}/forums/order` | Docente, Admin (body `forum_ids` con todos los foros de la cohorte, archivados incluidos; responde la lista ordenada) |
| PATCH | `/forums/{forumId}` | Docente, Admin |
| DELETE | `/forums/{forumId}` | Docente, Admin (solo foros sin posts vivos; borrado lógico con `deleted_at`) |
| GET | `/cohorts/{cohortId}/tags` | Miembro |

### Módulo 3: Posts, respuestas, comentarios y adjuntos

| Método | Ruta | Notas |
|---|---|---|
| GET | `/cohorts/{cohortId}/posts?forum_id&tab&q&tag&page&size` | `tab`: `popular`, `recent`, `unanswered`, `answered`, `featured`, `resolutions`. `q` usa full-text en español (`websearch_to_tsquery` + `ts_rank`); la última palabra también coincide por prefijo (búsqueda mientras se escribe, ver FEED.md). Aplica la regla de visibilidad de resoluciones (sección 8). En `resolutions` devuelve además `locked_count` (resoluciones que existen pero el usuario todavía no puede ver) y, si corresponde, `unlocks_at` (el `until` de la ventana de apertura según `tpi-roadmap`, una estimación; HU-C7.3-T1). |
| GET | `/users/{userId}/card` | Tarjeta de autor: cualquier persona logueada. `status` `ACTIVE` con el mini perfil, o `DEACTIVATED` si `tpi-users` responde 404; 503 si no responde ([INTEGRACIONES.md](INTEGRACIONES.md#tarjeta-de-autor-hu-c52-t1)) |
| POST | `/forums/{forumId}/posts` | `post_type`: `QUESTION` o `CHALLENGE_RESOLUTION` (con `challenge_id`) |
| GET / PATCH / DELETE | `/posts/{postId}` | DELETE hace soft delete; después GET responde 404 salvo a quien ve lo oculto (moderación y staff), que lo sigue abriendo para auditar. GET y PATCH devuelven el hilo con `my_vote` (1, -1, 0) en el post y en cada respuesta (obtenidos en lote sin N+1), y `author: {user_id, display_name, avatar_url}` en el post, en cada respuesta y en todos los comentarios, sin quitar `author_user_id`. PATCH soporta paginación opcional de respuestas (`?page=0&size=50`) y alinea la validación de `title` con la de creación (10 a 255 caracteres, no en blanco). Nombres y avatares salen de una sola llamada a `tpi-users` cuando todos los autores están activos, hecha después de la transacción del hilo ([INTEGRACIONES.md](INTEGRACIONES.md#autores-en-los-listados-hu-c51-t1-y-hu-c52-t1)). |
| POST | `/posts/{postId}/answers` | Devuelve `ThreadAnswerResponse` con `author: {user_id, display_name, avatar_url}` y `my_vote` (0). |
| PATCH / DELETE | `/answers/{answerId}` | PATCH actualiza el markdown y devuelve `ThreadAnswerResponse` con `author` y `my_vote` (0). DELETE hace soft delete. |
| POST | `/answers/{answerId}/accept` | Solo el autor de la pregunta. Soporta paginación opcional de respuestas (`?page=0&size=50`) y devuelve el hilo completo actualizado con `my_vote` y `author`. |
| POST / DELETE | `/posts/{postId}/validation`, `/answers/{answerId}/validation` | Sello docente. Docente, GESTOR o ADMIN; **no** PROFESSOR_READ_ONLY. |
| POST | `/posts/{postId}/comments`, `/answers/{answerId}/comments` | — |
| PATCH / DELETE | `/comments/{commentId}` | PATCH `{ "content_text": "..." }`: solo el autor, mientras el comentario no esté oculto, el hilo no esté `LOCKED` y la cohorte no sea de solo lectura. DELETE sin cambios. |
| GET | `/posts/{postId}/agent-notes` | Solo las notas del agente del hilo (`{ "items": [...] }`), con los permisos y el enmascarado del detalle. El front lo consulta mientras haya una nota `PENDING` (D19). |
| POST | `/posts/{postId}/attachments/upload-url`, `/posts/{postId}/attachments` | Sección 7 |
| POST | `/answers/{answerId}/attachments/upload-url`, `/answers/{answerId}/attachments`, `/comments/{commentId}/attachments/upload-url`, `/comments/{commentId}/attachments` | Mismo flujo que en el post (sección 7), sobre una respuesta o un comentario |
| GET / DELETE | `/attachments/{attachmentId}/download-url`, `/attachments/{attachmentId}` | — |

Reglas de contenido (de la propuesta):
- **Soft delete:** el autor que borra su contenido setea `is_deleted = true`; el hilo, las respuestas y los comentarios se conservan en la base. Un post borrado responde 404 a quien no modera, y una respuesta borrada enmascara para todos sus comentarios, sus adjuntos y sus notas ([MODERACION.md §5](MODERACION.md#5-visibilidad-de-lo-oculto)).
- **Edición:** el alumno moderador solo edita títulos y tags; el docente y el admin editan título, tags y cuerpo; el autor edita su contenido mientras no esté `LOCKED` ni moderado ([MODERACION.md §5](MODERACION.md#5-visibilidad-de-lo-oculto)).
- **Estados del contenido:** no son compartidos. Las transiciones están en [MODERACION.md §1-2](MODERACION.md).

  | Contenido | Estado |
  |---|---|
  | Post | `status`: `OPEN`, `CLOSED`, `DUPLICATE`, `LOCKED`, `HIDDEN`; más `is_deleted` |
  | Respuesta | `is_hidden`, `is_deleted`; hereda `LOCKED` y `HIDDEN` de su post |
  | Comentario | `is_hidden`, `is_deleted`; hereda `LOCKED` y `HIDDEN` de su post y el ocultamiento de su respuesta |
  | Nota del agente | `status`: `PENDING`, `READY`, `BLOCKED`, `DISCARDED`, `LIMITED`, `FAILED`; más `is_hidden`, `is_deleted` |
- **Tags:** alumnos y docentes los proponen al publicar; se guardan normalizados por cohorte con su conteo de uso.
- **`@agente` (D19):** un post, una respuesta o un comentario nuevos que mencionan `@agente`, o una edición que agrega la mención, crean una nota del agente `PENDING` y emiten `COMMUNITY_AGENT_MENTIONED` en la misma transacción. No disparan en posts `CHALLENGE_RESOLUTION` ni en hilos `LOCKED`, `CLOSED` u `HIDDEN`. Hay una nota pendiente por mensaje y hasta 3 por usuario y por hilo en una hora; a partir de la cuarta se guarda una nota `LIMITED` con `rate_limited = true`, sin evento y sin contar para el límite. El hilo devuelve las notas en `agent_notes`.

### Módulo 4: Votos

| Método | Ruta | Notas |
|---|---|---|
| PUT | `/posts/{postId}/vote` | `{ "value": 1 \| -1 }`. Repetir el mismo voto lo anula; el voto opuesto lo cambia. No se puede votar lo propio. |
| PUT | `/answers/{answerId}/vote` | Ídem |

- Como máximo una respuesta aceptada por pregunta, elegida solo por el autor de la pregunta.
- El sello docente coexiste con la respuesta aceptada y puede estar en varias respuestas.

### Módulo 5: Moderación, reportes y auditoría

| Método | Ruta | Quién |
|---|---|---|
| POST | `/cohorts/{cohortId}/reports` | Miembro. Sobre contenido que quien reporta no puede leer responde 404, igual que en el hilo. `description` admite hasta 500 caracteres; ni ella ni los motivos y notas de moderación aceptan el carácter NUL (422). |
| GET | `/cohorts/{cohortId}/reports?status&page&size&search` | Alumno moderador, Docente, Admin. `search` es texto libre de hasta 200 caracteres (422 si se pasa), sin mínimo: matchea motivo, descripción, notas de resolución y los nombres resueltos, y además interpreta `dd/MM`, `dd/MM HH:mm`, `HH:mm` y `dd de MMMM` como rango de fecha/hora. El alumno moderador no recibe los reportes de una resolución de desafío sin liberar. |
| PATCH | `/reports/{reportId}` | Alumno moderador, Docente, Admin. El alumno moderador recibe 404 en un reporte de una resolución sin liberar. |
| POST | `/posts/{postId}/moderation` | `{ "action": "HIDE \| RESTORE \| CLOSE \| REOPEN \| DUPLICATE \| LOCK \| UNLOCK \| FEATURE", "reason": "...", "canonical_post_id": "..." }`. Permisos según la matriz: `CLOSE` y `REOPEN` con `CLOSE_QUESTIONS` (alumno moderador incluido), `LOCK` y `UNLOCK` con `LOCK_POSTS` (solo staff). `reason` es obligatorio para `HIDE`, `DUPLICATE`, `CLOSE` y `LOCK` (sin él responde 422 en el campo `reason`) y opcional para las acciones reversibles `RESTORE`, `REOPEN`, `UNLOCK` y `FEATURE`: si falta, la auditoría y la nota del reporte que la acción resuelve guardan `Sin motivo`. Una transición que el estado no admite (por ejemplo `REOPEN` de un post abierto) responde 409. Todas quedan en `moderation_audit_logs` (`CLOSE_POST`, `REOPEN_POST`, `LOCK_POST`, `UNLOCK_POST`); solo `HIDE` y `DUPLICATE` publican `COMMUNITY_CONTENT_MODERATED`. |
| POST | `/answers/{answerId}/moderation` | Mismo cuerpo que `/posts/{postId}/moderation`. Hoy sólo `HIDE \| RESTORE` (HU-C6.2-T2). |
| POST | `/comments/{commentId}/moderation` | Mismo cuerpo que `/posts/{postId}/moderation`. Hoy sólo `HIDE \| RESTORE` (HU-C6.2-T2). |
| GET | `/cohorts/{cohortId}/stats` | Docente, Docente solo lectura, Gestor, Admin (`VIEW_AUDIT`). Indicadores agregados, solo conteos: `posts`, `questions_unanswered`, `answers_validated_by_teacher`, `open_reports`, `active_participants_7d` (ventana de 7 días), `median_first_response_seconds`, `questions_resolved_pct`, `status` y `generated_at` (UTC). Lo oculto o borrado no cuenta. Un valor que no se puede calcular va `null`, nunca `0`: `status: NO_DATA` si no hay publicaciones (todos los indicadores `null`) y `INSUFFICIENT_SAMPLE` cuando hay menos de `app.stats.min-sample` preguntas respondidas (5 por defecto; la mediana va `null`). `questions_resolved_pct` es el porcentaje (0 a 100, un decimal) de preguntas visibles con una respuesta aceptada visible (`is_accepted`); va `null` si no hay preguntas visibles (también en `NO_DATA`) y no aplica `INSUFFICIENT_SAMPLE`. Una sola consulta SQL. |
| GET | `/stats/global` | Gestor, Admin de plataforma (`community.audit.read`). Indicadores agregados globales de la comunidad para el dashboard de BackOffice, acotados a la organización del llamador (`X-Organization-Id`): `posts`, `questions`, `questions_unanswered`, `answers`, `answers_validated_by_teacher`, `open_reports`, `active_participants_7d` (ventana de 7 días), `cohorts_with_activity_7d`, `status` y `generated_at` (UTC). Lo oculto o borrado no cuenta. Un valor que no se puede calcular va `null`, nunca `0`: `status: NO_DATA` si no hay publicaciones visibles en la organización (todos los indicadores `null`). Una sola consulta SQL. |
| GET | `/cohorts/{cohortId}/users/{userId}/participation` | Docente, Docente solo lectura, Gestor, Admin (`VIEW_AUDIT`) para cualquier usuario; si `{userId}` es el del llamador se trata como la propia y basta ser miembro. La ruta declara `community.cohort.read` y el servicio decide propia vs. staff (`VIEW_AUDIT`). Participación de ese usuario en la cohorte, solo conteos sobre contenido visible (lo oculto o borrado no cuenta, ni lo de otras cohortes): `questions_count` (preguntas), `answers_count`, `answers_accepted`, `answers_teacher_validated`, más `cohort_id`, `user_id`, `status` y `generated_at` (UTC). Sin actividad devuelve ceros reales con `status: OK`. 404 si la cohorte no tiene comunidad (antes de autorizar). |
| GET | `/cohorts/{cohortId}/me/participation` | Miembro. La ruta declara `community.cohort.read`; el servicio exige ser miembro (la propia, sin `VIEW_AUDIT`). Misma respuesta que la anterior para el propio llamador. |
| POST | `/agent-notes/{noteId}/moderation` | Mismo cuerpo; sólo `HIDE \| RESTORE` sobre una nota del agente (D19). Queda auditado con `target_type = AGENT_NOTE` y no publica `COMMUNITY_CONTENT_MODERATED`, porque la nota no tiene autor. Las notas también se reportan con `target_type = AGENT_NOTE`. |
| GET | `/cohorts/{cohortId}/moderation-audit?action&target_type&moderator_user_id&from&to&page&size&search` | Docente, Admin (`VIEW_AUDIT`). Más reciente primero; `search` busca en el nombre del moderador, la acción y el rol (también con las palabras de la tabla), el tipo de contenido, el motivo y la fecha como la muestra el front, igual que la bandeja de reportes; cada fila trae `moderator_display_name`, y `target_post_id` (la pregunta que contiene el contenido; es el propio `target_id` cuando es un `POST`) y `target_excerpt` (el extracto de texto plano actual del contenido, el que muestra la bandeja de reportes; se lee al consultar, no es el texto al momento de moderar: en las ediciones el texto previo está en `details.before`), ambos `null` si el contenido ya no existe (incluido el borrado) o el target no es contenido; `size` máximo 50; `search` hasta 200 caracteres (422 si se pasa); devuelve `items`, `page`, `size` y `total` del filtro. |

Reglas (de la propuesta):
- Los reportes nacen `PENDING` y el contenido sigue visible hasta que un moderador decida.
- `DUPLICATE` cierra la pregunta a respuestas nuevas y enlaza `canonical_post_id`.
- `FEATURE` alterna `is_featured`; una pregunta destacada sale primero en el listado de su foro.
- `LOCK` pone `status = 'LOCKED'` e impide votos, respuestas, comentarios, aceptar una respuesta y adjuntar archivos. Solo el staff puede editar el post y sus respuestas.

### Módulo 6: Mensajería

| Dirección | Topic | Eventos | Consumer group |
|---|---|---|---|
| Consume | `courses.events` | `COURSE_COHORT_ACTIVATED`, `COURSE_COHORT_ARCHIVED`, `STUDENT_UNENROLLED`, `PROFESSOR_UNASSIGNED` | `community-service-courses` |
| Consume | `challenges.events` | `CHALLENGE_COMPLETED` (registra el cierre e invalida la caché de liberación); `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` (solo invalidan la caché de liberación, sin registrar cierre, D9 y D18); los demás tipos de este topic se ignoran | `community-service-challenges` |
| Consume | `users.events` | `ACCOUNT_DEACTIVATED` | `community-service-users` |
| Consume | `llm.events` | `AGENT_MENTION_RESOLVED` con `source: COMMUNITY` (D19) | `community-service-llm` |
| Produce | `community.events` | Los 5 avisos `COMMUNITY_*` y `COMMUNITY_AGENT_MENTIONED` (D19, key `request_id`) | — |

El detalle de cada evento está en [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md).

### Módulo 7: Frontend

Ver [FRONTEND.md](FRONTEND.md).

### Módulo 8: Gestión administrativa de comunidades (#216)

Endpoints exclusivos para el rol `ADMIN` de la plataforma, acotados por organización y auditados:

| Método | Ruta | Quién | Descripción |
|---|---|---|---|
| GET | `/admin/communities` | Admin | Listado paginado de comunidades de la organización del admin con filtros por `status`, búsqueda insensible a mayúsculas por nombre/UUID, ordenamiento configurable (`NAME`, `STATUS`, `CREATED_AT`) y contadores calculados en lote (`posts_count`, `questions_count`, `questions_unanswered_count`, `open_reports_count`, `active_participants_7d`). |
| GET | `/admin/communities/{cohortId}` | Admin | Detalle administrativo completo de la comunidad con provisión bajo demanda contra `tpi-course`, color visual (`cohort_color`), contadores e indicadores de salud (`median_first_response_seconds`, `questions_resolved_pct`, `answers_validated_by_teacher`). |
| PATCH | `/admin/communities/{cohortId}/status` | Admin | Actualización de estado entre `ACTIVE` y `READ_ONLY` con actualización de `archived_at`; no escribe `challenge_releases` ni manda el aviso de liberación (D18, #206), así que es reversible. Requiere justificación obligatoria (`reason`, entre 3 y 500 caracteres), valida idempotencia (409 si ya está en ese estado) y registra auditoría en `moderation_audit_logs`. Excluido de `CommunityReadOnlyInterceptor`. |
| POST | `/admin/communities/{cohortId}/reprovision` | Admin | Reaprobación y sincronización explícita de metadatos (nombre, estado base) contra `tpi-course`. Admite motivo opcional de hasta 500 caracteres y genera registro de auditoría. Excluido de `CommunityReadOnlyInterceptor`. |

## 6. Permisos

### 6.1 Rol efectivo (`CohortPermissions`)

El rol sale de una sola llamada a `tpi-course` (`/membership`, ver [INTEGRACIONES.md](INTEGRACIONES.md#tpi-course-cohortes-membresía-y-roles)) más la tabla de moderadores.

| Origen | Rol efectivo en la comunidad |
|---|---|
| `X-User-Roles` contiene `ADMIN` | Admin (no consulta membresía) |
| `X-User-Roles` contiene `GESTOR` (plataforma) | Docente de la cohorte (no consulta membresía) |
| `role = GESTOR` o `PROFESSOR` | Docente de la cohorte |
| `role = PROFESSOR_READ_ONLY` | Docente de solo lectura |
| `role = STUDENT` + asignación vigente en `cohort_moderator_assignments` | Alumno moderador |
| `role = STUDENT` | Alumno |
| `role = null` | Sin acceso → 403 |

### 6.2 Matriz de permisos (D8)

| Acción | Alumno | Alumno moderador | PROFESSOR_READ_ONLY | Docente / GESTOR | ADMIN |
|---|:---:|:---:|:---:|:---:|:---:|
| Leer, publicar, responder, comentar, votar | ✅ | ✅ | ✅ | ✅ | ✅ |
| Reportar contenido | ✅ | ✅ | ✅ | ✅ | ✅ |
| Editar títulos y tags ajenos | ❌ | ✅ | ❌ | ✅ | ✅ |
| Editar cuerpo ajeno | ❌ | ❌ | ❌ | ✅ | ✅ |
| Cerrar o reabrir, marcar duplicada, ocultar | ❌ | ✅ | ❌ | ✅ | ✅ |
| Gestionar reportes | ❌ | ✅ | ❌ | ✅ | ✅ |
| Destacar, bloquear | ❌ | ❌ | ❌ | ✅ | ✅ |
| Sello docente | ❌ | ❌ | ❌ | ✅ | ✅ |
| Asignar o revocar moderador | ❌ | ❌ | ❌ | ✅ | ✅ |
| Ver auditoría | ❌ | ❌ | ✅ | ✅ | ✅ |
| Crear foros | ❌ | ❌ | ❌ | ✅ | ✅ |
| Ver resoluciones de un desafío todavía no liberado en la cohorte (D18) | ❌ | ❌ | ✅ | ✅ | ✅ |

- En una comunidad `READ_ONLY`, toda escritura responde **409** con `type = https://tpi.utn.frc/errors/community-read-only`.
- Un alumno (`role = STUDENT`) tiene que pertenecer a la cohorte según `tpi-course`; los `ADMIN` globales omiten esa restricción.
- `ADMIN` y `GESTOR` omiten la consulta de membresía solo dentro de su organización: con `MULTI_ORG_MODE=on`, el contenido de otra organización responde **404** a cualquier persona, también donde después se exige ser el autor (aceptar una respuesta, editar o borrar un comentario, subir un adjunto). Ese 404 tiene el mismo cuerpo que el de un id inexistente: todos los 404 de la comunidad usan el `detail` `Resource not found`.

### 6.3 Permisos de la API privada

`@RequirePermission` protege estas rutas con códigos del catálogo cerrado de `community`. Las reglas existentes de membresía, autoría, moderación, estado y solo lectura siguen en servicios; los scopes M2M no se convierten en permisos de persona.

| Método y ruta | Permiso |
|---|---|
| `GET /cohorts/{cohortId}`, `GET /cohorts/{cohortId}/me`, `GET /cohorts/{cohortId}/forums`, `GET /cohorts/{cohortId}/tags`, `GET /cohorts/{cohortId}/summary`, `GET /cohorts/{cohortId}/users/{userId}/participation`, `GET /cohorts/{cohortId}/me/participation` | `community.cohort.read` |
| `GET /cohorts/{cohortId}/moderators` | `community.moderator.read` |
| `POST /cohorts/{cohortId}/moderators`, `PATCH /cohorts/{cohortId}/moderators/{studentUserId}`, `DELETE /cohorts/{cohortId}/moderators/{studentUserId}` | `community.moderator.write` |
| `POST /cohorts/{cohortId}/forums`, `PUT /cohorts/{cohortId}/forums/order`, `PATCH /forums/{forumId}`, `DELETE /forums/{forumId}` | `community.forum.write` |
| `GET /cohorts/{cohortId}/posts`, `GET /posts/{postId}`, `GET /posts/{postId}/agent-notes` | `community.post.read` |
| `GET /attachments/{attachmentId}/download-url` | `community.post.read` (`sensitive=true`) |
| `POST /forums/{forumId}/posts`, `PATCH /posts/{postId}`, `DELETE /posts/{postId}`, `POST /posts/{postId}/attachments/upload-url`, `POST /posts/{postId}/attachments`, `POST /answers/{answerId}/attachments/upload-url`, `POST /answers/{answerId}/attachments`, `POST /comments/{commentId}/attachments/upload-url`, `POST /comments/{commentId}/attachments`, `DELETE /attachments/{attachmentId}` | `community.post.write` |
| `POST /posts/{postId}/answers`, `PATCH /answers/{answerId}`, `DELETE /answers/{answerId}`, `POST /answers/{answerId}/accept` | `community.answer.write` |
| `PUT /posts/{postId}/vote`, `PUT /answers/{answerId}/vote` | `community.vote.write` |
| `POST /posts/{postId}/comments`, `POST /answers/{answerId}/comments`, `PATCH /comments/{commentId}`, `DELETE /comments/{commentId}` | `community.comment.write` |
| `POST /cohorts/{cohortId}/reports`, `GET /cohorts/{cohortId}/reports`, `PATCH /reports/{reportId}` | `community.report.write`, `community.report.read`, `community.report.resolve` |
| `POST /posts/{postId}/moderation`, `POST /answers/{answerId}/moderation`, `POST /comments/{commentId}/moderation`, `POST /agent-notes/{noteId}/moderation` | `community.content.hide` |
| `POST/DELETE /posts/{postId}/validation`, `POST/DELETE /answers/{answerId}/validation` | `community.content.moderate` |
| `GET /cohorts/{cohortId}/moderation-audit`, `GET /cohorts/{cohortId}/content-revisions`, `GET /cohorts/{cohortId}/stats`, `GET /stats/global` | `community.audit.read` |
| `GET /users/{userId}/card` | `community.author.read` |

El catálogo tiene 17 códigos: los 16 de la tabla y `community.cohort-oversight.read`, que no protege una ruta. `CohortPermissionService` lo evalúa para dar a ADMIN y GESTOR la supervisión de cualquier cohorte de su organización (con `AUTHZ_MODE=off` cae en los roles `ADMIN`/`GESTOR` del gateway, igual que antes). Las anotaciones no llevan `legacyRoles`: PROFESSOR, GESTOR de cohorte y STUDENT_MODERATOR son roles de cohorte, así que con el modo apagado la decisión queda en el chequeo de cohorte. Las búsquedas de nombres y perfiles envían la organización seleccionada a Users; las tarjetas requieren una organización válida como cualquier otra petición. Las cachés locales de nombres y perfiles se particionan por organización.

## 7. Adjuntos en Garage (D4)

### 7.1 Flujo

1. **El front pide la URL de subida.**
   ```
   POST /api/community/posts/{postId}/attachments/upload-url
   { "filename": "Main.java", "content_type": "text/x-java", "size": 2048 }
   ```
   El backend valida extensión y tipo (`.java .sql .txt .pdf .json .zip .png .jpg`), tamaño (≤ 5 MB) y permisos sobre el post. Devuelve una **URL firmada de subida (PUT) válida por 1 minuto** sobre la clave `pending/{cohortId}/{postId}/{uuid}` y un `upload_id`.
2. **El navegador sube el archivo directo a Garage** con `fetch`, sin cookies ni header `Authorization`: Garage rechaza un request con dos firmas. El `Content-Type` tiene que ser exactamente el que se firmó, o Garage responde `403 SignatureDoesNotMatch`.
3. **El front confirma.**
   ```
   POST /api/community/posts/{postId}/attachments
   { "upload_id": "...", "filename": "Main.java" }
   ```
   El `filename` se repite porque el backend no guarda estado entre los dos pasos (no hay tabla de subidas pendientes): el `upload_id` es el UUID de la clave `pending/...`. El backend hace `HEAD` del objeto y verifica que exista y que pese entre 1 byte y 5 MB (si pesa más, lo borra y responde 413). Después lo **promueve**: lo copia de `pending/...` a `attachments/{cohortId}/{postId}/{uuid}` y borra el pendiente. Por último guarda la fila en `post_attachments`.
4. **Descarga.**
   ```
   GET /api/community/attachments/{attachmentId}/download-url
   ```
   Devuelve una **URL firmada de lectura (GET) válida por 1 hora**, después de verificar que el usuario puede ver el post (incluida la regla de la sección 8).

   **Vista previa.** El detalle (`GET /posts/{postId}`) trae en cada adjunto un `preview_url`: URL firmada de lectura, también de 1 hora y siempre como descarga (`Content-Disposition: attachment`; `<img>` y `fetch()` la ignoran, y abrir la URL nunca interpreta un `content_type` elegido por el cliente en el origen de la app), para imágenes (`png`, `jpg`) y archivos de texto (`java`, `sql`, `json`, `txt`). Un `pdf` es la excepción: su URL se firma para abrirse en línea, con tipo fijo `application/pdf`. `zip` y el resto traen `null`. El feed trae `preview_url` solo para imágenes ([FEED.md](FEED.md)). La confirmación de la subida (`POST .../attachments` de una publicación, respuesta o comentario) también devuelve `preview_url`, con la misma regla, para que el front no pida al endpoint de descarga (firmado como `attachment`) una URL que el visor de pdf no puede mostrar. El tipo sale de la **extensión** del nombre (sin distinguir mayúsculas), nunca del `content_type`, que elige el cliente. La regla vive en un solo lugar: `AttachmentPreviewUrls`.
5. **Abandonos:** lo que quede en `pending/` sin confirmar se borra solo al día siguiente. No hace falta un job de limpieza, pero sí una regla de ciclo de vida en el bucket (se pide junto con el alta, ver P8).

**Reglas del servicio** (`AttachmentUploadService`): solo el autor de la publicación, la respuesta o el comentario adjunta; la comunidad no puede estar en solo lectura, ni el foro archivado, ni la publicación `LOCKED` u oculta, ni la respuesta o el comentario ocultos (409); como máximo **10 adjuntos por publicación o respuesta y 5 por comentario** (409); extensión fuera de la lista, 415; más de 5 MB, 413. La URL firmada fija el `Content-Type` y el tamaño exactos. Si algo falla entre mover el objeto y guardar la fila, queda un objeto huérfano en `attachments/` (se registra el error, no se reintenta).

### 7.2 Configuración

Hay dos endpoints de Garage (`docs/storage.md`, "Two endpoints"):
- `S3_ENDPOINT=http://garage:3900`: para `HEAD`, copia y borrado desde el contenedor.
- `S3_PUBLIC_ENDPOINT=http://<MESH_ADDRESS>:3900`: para firmar las URLs que recibe el navegador. El edge de la plataforma reescribe ese origen a `/_s3`.

Las credenciales salen de `/run/secrets/app.env`, el archivo que renderiza Vault y que importa `spring.config.import`; no van en el compose. El código a copiar es el flujo de avatares de `tpi-users` (`AvatarController.java`). El alta del bucket está en [INTEGRACIONES.md](INTEGRACIONES.md#garage-almacenamiento-de-adjuntos).

## 8. Visibilidad de resoluciones de desafíos (D9, D18)

D18 reemplaza a D6. Un post `CHALLENGE_RESOLUTION` es visible para el usuario si se cumple **cualquiera** de estas condiciones:

1. Es admin, docente de la cohorte (incluye GESTOR) o docente de solo lectura.
2. Es el autor del post.
3. El desafío está **liberado** en la cohorte: hay una fila en `challenge_releases` para `(cohort_id, challenge_id)`.
4. La comunidad está en `READ_ONLY`, es decir, la cohorte se archivó. Es una visibilidad mientras dure el estado: el archivo manual del admin no registra liberaciones ni avisos y, al reactivar, las resoluciones sin liberar vuelven a ocultarse; solo el archivo por `COURSE_COHORT_ARCHIVED` libera para siempre.

**Liberación.** Un desafío se libera en una cohorte cuando se cumplen las dos condiciones a la vez:
- Pasó el `until` de su ventana de apertura según `tpi-roadmap`, que ya viene resuelta para la cohorte (la comunidad no agrega fechas por comisión). Con `until` nulo, la ventana no cierra y este paso no se cumple. El endpoint está anunciado en [tpi-roadmap#269](https://github.com/2026-P4-BE/tpi-roadmap/issues/269) y todavía no está desplegado ([INTEGRACIONES.md](INTEGRACIONES.md#ventana-de-apertura-de-desafíos-roadmap)).
- `tpi-engine-challenge` informa 0 intentos abiertos en la cohorte (`open-count`; [INTEGRACIONES.md](INTEGRACIONES.md#intentos-abiertos-engine-challenge)).

Reglas de la liberación:
- **Fail-closed:** si Roadmap o Engine responden con timeout, 5xx o 403, no se libera, se registra un WARN y se reintenta más tarde.
- **Caché corta por par** `(cohorte, desafío)` hasta que se libera. Una vez liberado el par, no se consulta más.
- **Eventos:** los de `challenges.events` no liberan nada por sí solos; solo invalidan esa caché para volver a consultar.
- Mientras no exista el endpoint de Roadmap (o el scope no esté habilitado), las resoluciones se liberan solo al archivar la cohorte.

- Las resoluciones que el usuario no puede ver se excluyen del listado, de la búsqueda, del hilo (404) y de la descarga de adjuntos, **en la consulta SQL**. No solo se ocultan en la UI.
- `CHALLENGE_ABORTED` y `ATTEMPT_EXPIRED` no habilitan ni ver ni publicar (D9, D18).
- La regla vive en dos lugares que cambian juntos: `PostVisibilitySql.RESOLUTION_RULE` (feed y búsqueda, en SQL) y `PostVisibilityService` (hilo y adjuntos, en Java).
- **Estado del código:** implementado. `RESOLUTION_RULE` lee `challenge_releases` y `PostVisibilityService` consulta `ChallengeReleaseService.isReleased`. Como el SQL del feed no puede llamar a Roadmap ni a Engine, `FeedService` evalúa antes (fuera de la transacción, salvo para docentes) los desafíos de la cohorte con resoluciones aún no liberadas y registra en `challenge_releases` los que se liberan. Un fallo de Roadmap o Engine corta esa evaluación y deja el par sin liberar.
- **Alumno moderador:** ya no ve resoluciones sin liberar (antes las veía por error). Solo las ve quien cumple 1 o 2.
- **Mientras Roadmap #269 no se despliegue**, los alumnos ven las resoluciones recién al archivarse la cohorte (cambio de comportamiento visible).

**Al crear un post `CHALLENGE_RESOLUTION`:**
- `challenge_id` es obligatorio y tiene que existir con estado `PUBLISHED`.
- Un alumno solo puede publicar una resolución si tiene su propio `CHALLENGE_COMPLETED` (fila en `challenge_closures`, D18). `ATTEMPT_EXPIRED` y la fecha `due_date` del catálogo ya no lo habilitan. Hasta la liberación del desafío, la ven solo su autor, los docentes y el staff, y la UI se lo avisa al publicar.
- **Estado del código:** `ChallengeResolutionValidator` exige `CHALLENGE_COMPLETED` (o ser staff) y `ChallengeSummary` ya no lee `due_date`.

## 9. Convenciones técnicas

| Tema | Convención | Fuente |
|---|---|---|
| Stack | Spring Boot **4.0.x** (Spring MVC, no WebFlux), Java 21. Starters de Boot 4: `spring-boot-starter-kafka`, `spring-boot-starter-flyway`. | `tpi-roadmap/pom.xml:69-73`, `tpi-backoffice/pom.xml:139-162`, `integrate-micro-gateway/SKILL.md:20-22` |
| Paquetes | Base `ar.edu.utn.frc.tup.p4.community`, por feature con capas adentro (como users, backoffice y engine-challenge) | Propuesta, sección 4 |
| Identidad | Copiar `GatewayIdentityFilter`, `IdentityHeaders` y `GatewayPrincipal` de `tpi-users`; `@RequirePermission` o `@PreAuthorize` en cada endpoint de negocio | `tpi-users/.../shared/security/` |
| Llamadas a otros servicios | `RestClient` a través del gateway; token `client_credentials` de `POST /api/users/public/auth/token`; un token por `aud` | `integrate-micro-gateway/references/UsersClient.java:51,76-93` |
| Errores | RFC 9457 `application/problem+json`, `type = https://tpi.utn.frc/errors/<slug>`, `instance` (path pedido por el cliente) y `requestId` (en camelCase, como el gateway, aunque el resto del JSON vaya en snake_case). Slugs mínimos unificados con el gateway: `not-found`, `access-denied` (403), `validation-failed`, `conflict`, `community-read-only`, `self-vote`, `attachment-too-large`, `attachment-type-not-allowed`, `challenge-not-found`, `challenge-not-published`, `resolution-not-allowed-yet`, `edit-window-expired` (409), `forum-limit-reached` (409), `forum-archived` (409), `service-unavailable` (503) | `GATEWAY-REFERENCE.md:359-378`, `tpi-users/.../ErrorTypes.java` |
| Contrato de eventos | `docs/KAFKA-EVENT-CONTRACTS.md` en `tpi-community`, con el formato del de `tpi-course`, y JSON de ejemplo validados por un test de contrato. Contenido base: [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md) | `tpi-course/docs/KAFKA-EVENT-CONTRACTS.md` |
| Base de datos | Postgres 16, Flyway `V<n>__snake_case.sql`, `ddl-auto=validate`; una migración mergeada no se edita y un cambio de esquema es una migración nueva (D10, `FrozenMigrationsTest`) | `tpi-system-compose/docs/databases.md` |
| Texto libre | Todo texto que llega por un DTO y termina en una columna `TEXT` rechaza NUL (respuestas, comentarios, cuerpo y motivo de un post, tags y filtros del feed con la restricción compartida de `shared/validation`; preguntas, foros, moderadores y moderación con su `@Pattern`): PostgreSQL rechaza el carácter NUL y sin la guarda terminaba en 500. Con la guarda responde 422 `VALIDATION_ERROR` sobre el campo. Los textos opcionales siguen aceptando `null`; los topes de largo se fijan con `@Size` | `odd/tasks/uniform-text-guard.md` |
| Búsqueda | `tsvector` generado en español + índice GIN | No existe en otros servicios; no genera conflicto |
| Caché | Caffeine: membresía 2–5 min, perfiles < 1 h (50 min), catálogo de desafíos ~10 min | `tpi-roadmap` usa Caffeine con TTL por cliente |
| Observabilidad | Actuator `health`, `info`, `prometheus` en el puerto de gestión; `/actuator/health/readiness`; patrón de logs `[app,traceId,spanId,requestId]`; reenviar `X-Request-Id`, `traceparent` y `X-Tpi-Variant` | `GATEWAY-REFERENCE.md:190-213,264-273` |
| Docker | `distroless/java21-debian12:nonroot`, jar ya compilado, `expose` | `tpi-users/Dockerfile`, `tpi-backoffice` |
| CI | `verify.yml`, `build-and-push.yml`, `branching-name-check.yml`; Checkstyle y PMD en `.code_quality/`; Testcontainers (Postgres, Kafka) | Igual en todos los repos |
| Idioma | Código, identificadores y documentación técnica en inglés; valores de `application.yml` en ASCII | `tpi-system-compose/AGENTS.md:17-23` |

Nota: esta documentación está en español por decisión del equipo; la convención de inglés aplica al código, identificadores y documentación técnica dentro del repo de la plataforma.
