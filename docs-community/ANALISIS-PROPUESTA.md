# Análisis de la propuesta original frente a la plataforma

Documento histórico: cómo se contrastó la propuesta inicial de `tpi-community` con el código real de la organización 2026-P4-BE, y qué hubo que corregir.

Última actualización: 2026-10-15

> **Documento histórico (2026-10-15).** Registra el análisis que dio origen a las decisiones. No se actualiza. Lo vigente está en [ARQUITECTURA.md](ARQUITECTURA.md), [INTEGRACIONES.md](INTEGRACIONES.md), [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md), [DECISIONES.md](DECISIONES.md), [FRONTEND.md](FRONTEND.md) y [PLAN-SPRINT-03.md](PLAN-SPRINT-03.md).

- **Propuesta evaluada:** `Análisis detallado microservicio comunidades.md`.
- **Fuentes:** ramas `develop` de todos los repositorios de `2026-P4-BE`: `tpi-api-gateway`, `tpi-system-compose`, `tpi-users`, `tpi-course`, `tpi-notifications`, `tpi-engine-challenge`, `tpi-practical-challenge`, `tpi-theoristcal-challenge`, `tpi-llm`, `tpi-backoffice`, `tpi-roadmap`, `tpi-market`, `tpi-accounting`, `tpi-practical-challenge-desktop`.

---

## 1. Qué proponía

Un microservicio nuevo, `tpi-community`, con backend Spring Boot 3, Java 21, PostgreSQL 16 y su interfaz en el frontend Angular monolítico. Una comunidad privada por cohorte al estilo Stack Overflow: foros oficiales, preguntas y respuestas, comentarios, votos, respuesta aceptada, sello docente, resoluciones de desafíos, adjuntos, moderación delegada en alumnos, reportes y auditoría.

Decisiones técnicas de la propuesta:
- Persistencia en Postgres con Flyway (un único `V1` al principio).
- Búsqueda full-text con `tsvector` en español e índice GIN.
- Adjuntos en MinIO con URLs firmadas.
- Caché Caffeine para perfiles de usuario.
- Kafka: producir en `notifications.events` y consumir `course.events`.
- Código organizado por feature.

Lo que la propuesta no definía o dejaba ambiguo:
- Cómo autentica sus llamadas a otros servicios (token de servicio, scopes).
- Formato de errores, observabilidad y health checks.
- Paginación.
- Qué hacer con los roles GESTOR y PROFESSOR_READ_ONLY.
- Qué servicio es dueño de `challenge_id`.
- Si los eventos se publican con outbox y si se deduplican.
- Cómo se resuelve el destinatario de cada notificación.
- El puerto del servicio.

## 2. Resumen del análisis

`tpi-community` es un microservicio **nuevo** y no duplica responsabilidades: ningún servicio de la organización tiene foros, votos, tags, reportes de contenido ni búsqueda full-text.

La forma general de la propuesta era correcta, pero tenía **errores concretos** frente a `develop`:

| La propuesta decía | La plataforma real |
|---|---|
| Spring Boot 3 | Spring Boot **4.0.x** (solo `tpi-llm` sigue en 3.5) |
| MinIO | **Garage** (S3 compatible), ya desplegado |
| Topic `course.events` | **`courses.events`** |
| Evento `COHORT_ARCHIVED` | **`COURSE_COHORT_ARCHIVED`** |
| `course_id` | **`course_base_id`** |
| "Alta en `GATEWAY_ALLOWLIST`" a mano | Se **genera** desde `registry/services.yml` al hacer el onboarding |
| Notificar en `notifications.events` | Topic propio **`community.events`** (decisión D3) |
| Roles PROFESSOR y STUDENT en la cohorte | La cohorte también tiene **GESTOR** y **PROFESSOR_READ_ONLY** |
| Endpoint manual `POST /cohorts/{cohortId}/archive` | El archivado lo decide `tpi-course` con su evento |
| Moderador vigente si `revoked_at IS NULL` y `expires_at > now()` | Esa condición dejaba sin efecto las asignaciones sin vencimiento; se corrigió |

## 3. Comparación por dimensión

Leyenda: ✅ alineado con la plataforma · ⚠️ diverge con justificación · ❌ diverge sin justificación o contradice la plataforma · ❓ sin información suficiente en la propuesta.

| Dimensión | Propuesta | Plataforma | Estado |
|---|---|---|---|
| Framework | Spring Boot 3 | Boot 4.x en todos salvo `tpi-llm` (3.5) | ❌ |
| Java / Postgres 16 / Flyway | sí | igual (`team/db/postgres.yml:4`) | ✅ |
| Estrategia de Flyway | un V1 que se recrea | V<n> incremental | ⚠️ sirve solo hasta el primer despliegue compartido |
| Paquetes por feature | sí | lo dominante es por capas; users, backoffice y engine-challenge son por feature | ⚠️ justificado |
| Broker | Kafka | solo Kafka, sin creación automática de topics | ✅ |
| Topic de cursos / evento | `course.events` / `COHORT_ARCHIVED` | `courses.events` / `COURSE_COHORT_ARCHIVED` | ❌ |
| Notificaciones | `notifications.events`, sobre de 6 campos | igual, pero requiere alta de cada tipo en `tpi-notifications` | ⚠️ |
| Almacenamiento | MinIO | Garage S3, buckets declarados en `registry/storage.yml` | ❌ |
| Identidad | headers del gateway | igual, y además `X-Principal-Type` (y `X-Service-Id` / `X-Service-Scopes` para tokens de servicio) | ✅ |
| Alta en el allowlist | editarlo a mano | se genera desde el registry al hacer el onboarding | ❌ |
| Llamadas a otros servicios | no definido | `RestClient` a través del gateway, token de servicio, scopes en `tpi-integration.yml` | ❓ |
| Errores | `GlobalExceptionHandler`, sin formato definido | RFC 9457 `problem+json` con `type=https://tpi.utn.frc/errors/<slug>` | ❓ |
| Publicación de eventos e idempotencia | no definido | outbox transaccional + tabla `processed_event` | ❓ |
| Roles en la cohorte | PROFESSOR / STUDENT | la cohorte también tiene GESTOR y PROFESSOR_READ_ONLY | ❌ faltaba contemplarlos |
| `course_id` | UUID | `course_base_id`, que los eventos de curso **no** traen como `course_id` | ❌ |
| Caffeine | caché de perfiles | solo lo usa roadmap; sin convención de plataforma | ✅ con TTL menor a 1 h |
| Full-text en Postgres | sí | no existe en otros servicios; no genera conflicto | ✅ |

Cómo se resolvió cada punto: [DECISIONES.md](DECISIONES.md).

## 4. Integraciones que surgieron del análisis

| Servicio | Tipo | Para qué |
|---|---|---|
| `tpi-api-gateway` + `tpi-system-compose` | Obligatoria | Exposición, identidad, base de datos, bucket, observabilidad |
| `tpi-course` | Obligatoria | Membresía y rol en la cohorte, alta y archivado de comunidades |
| `tpi-users` | Obligatoria | Nombre y avatar de los autores, cuentas desactivadas |
| `tpi-notifications` | Obligatoria | Avisos de respuestas, comentarios, aceptación y moderación |
| `tpi-engine-challenge` | Obligatoria (resoluciones) | Validar `challenge_id`, fecha límite, cierre de intentos |
| `tpi-llm` | Fase 2 | Moderación automática |
| `tpi-backoffice` | Futuro | Métricas de participación |

Detalle vigente de cada una: [INTEGRACIONES.md](INTEGRACIONES.md).

## 5. Servicios relevados que no se integran

| Servicio | Por qué no se integra en el MVP |
|---|---|
| `tpi-practical-challenge` y `tpi-theoristcal-challenge` | Solo guardan una referencia al `challenge_id` que crea `tpi-engine-challenge`; la comunidad se integra únicamente con el motor. |
| `tpi-practical-challenge-desktop` | Cliente de escritorio; no expone nada que la comunidad pueda usar. |
| `tpi-roadmap` / `tpi-accounting` | No tienen una API genérica para otorgar XP o monedas; convertir reputación en recompensas requiere un contrato nuevo (futuro). |
| `tpi-market` | Sin relación con la comunidad. |
| `tpi-llm` | Tiene moderación (`POST /api/llm/moderation/v1/decisions`), pero el MVP usa solo moderación humana (D7). Queda para fase 2. |
| `tpi-backoffice` | Podría ingestar `community.events` en sus reportes (tabla `SourceContract`); queda como integración futura. |
| `tpi-sandbox` | Sin relación con la comunidad. |

## 6. Hallazgos que justificaron decisiones

- **Una sola llamada a `/membership` alcanza** para saber el rol de alumnos y profesores (`CohortMembershipResolver.getMembershipForUser`); no hace falta `teaching-memberships`. Base de D2.
- **`tpi-course` no publica eventos cuando cambia un rol** desde la pestaña de participantes, así que una proyección solo con eventos se desincroniza. Base de D2.
- **Las URLs de avatar de `tpi-users` vencen en 1 hora** y no hay evento de perfil actualizado. Base de la caché de 50 minutos (D5).
- **El catálogo de desafíos no expone `due_date`** a tokens de servicio. Base del paso 2 pendiente de D6.
- **`id_course` en los eventos de cierre de intento es el id de la cohorte** (`attempt.getCourseCohortId()`). Base de la tabla `challenge_closures` (D6).
- **`tpi-notifications` descarta en silencio los tipos de evento no registrados** y su modelo de destinatarios (`student_id`/`docente_id`) no encaja con docentes. Base de D3.
- **Garage ya tiene el flujo de URLs firmadas documentado** y usado por los avatares. Base de D4.
- **El front exige el UI kit y la auditoría `ui-review`**, y prohíbe componentes propios. Base de D16.
