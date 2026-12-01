# Moderación y reportes

Cómo cambian de estado los posts, el contenido oculto y los reportes; quién puede cada acción y qué deja registrado; y qué ve cada rol de lo que moderación ocultó. Para quien toca `moderation/` o necesita saber por qué una acción responde 409.

Última actualización: 2026-10-27

Cada regla cita la clase que la aplica y un test que la comprueba. El permiso base de cada rol sale de la matriz D8 ([ARQUITECTURA.md §6.2](ARQUITECTURA.md#62-matriz-de-permisos-d8)); acá solo se repite lo que cambia el resultado de una acción.

## Camino rápido

| Quiero saber | Ir a |
|---|---|
| A qué estados puede pasar un post y con qué acción | [1. Estado del post](#1-estado-del-post) |
| Qué pasa al ocultar una respuesta, un comentario o una nota | [2. Contenido oculto](#2-contenido-oculto) |
| Cómo nace, se resuelve y se cierra un reporte | [3. Reportes](#3-reportes) |
| Qué permiso pide cada acción y qué queda auditado o notificado | [4. Matriz de acciones](#4-matriz-de-acciones) |
| Quién ve el contenido oculto | [5. Visibilidad de lo oculto](#5-visibilidad-de-lo-oculto) |

**Quiénes son quiénes.** *Moderador* es el alumno moderador (`STUDENT_MODERATOR`), *staff* es `PROFESSOR`, `GESTOR` o `ADMIN` (`CommunityRole.isStaffOrAdmin`). El docente de solo lectura (`PROFESSOR_READ_ONLY`) no tiene ningún permiso de moderación: solo lee la auditoría.

---

## 1. Estado del post

`posts.status` toma cinco valores (`ck_posts_status`). Las transiciones las deciden `PostStatusStateService` (cerrar, reabrir, bloquear), `PostDuplicateStateService` (duplicada) y `ContentHiddenStateService` (ocultar). Una transición que el estado actual no admite responde **409**, nunca es un no-op silencioso.

```mermaid
stateDiagram-v2
    [*] --> OPEN: publicar
    OPEN --> CLOSED: CLOSE
    CLOSED --> OPEN: REOPEN
    OPEN --> LOCKED: LOCK
    CLOSED --> LOCKED: LOCK
    LOCKED --> OPEN: UNLOCK si estaba abierto
    LOCKED --> CLOSED: UNLOCK si estaba cerrado
    OPEN --> DUPLICATE: DUPLICATE
    CLOSED --> DUPLICATE: DUPLICATE
    LOCKED --> DUPLICATE: DUPLICATE
    OPEN --> HIDDEN: HIDE
    CLOSED --> HIDDEN: HIDE
    LOCKED --> HIDDEN: HIDE
    DUPLICATE --> HIDDEN: HIDE
    HIDDEN --> OPEN: RESTORE si estaba abierto
    HIDDEN --> CLOSED: RESTORE si estaba cerrado
    HIDDEN --> LOCKED: RESTORE si estaba bloqueado
    HIDDEN --> DUPLICATE: RESTORE si era duplicado
```

| Acción | Estado de partida | Estado resultante | Clase |
|---|---|---|---|
| `CLOSE` | `OPEN` | `CLOSED` | `PostStatusStateService` |
| `REOPEN` | `CLOSED` | `OPEN` | `PostStatusStateService` |
| `LOCK` | `OPEN` o `CLOSED` | `LOCKED` | `PostStatusStateService` |
| `UNLOCK` | `LOCKED` | El estado anterior al último `LOCK_POST` auditado; `OPEN` si no hay registro | `PostStatusStateService` |
| `DUPLICATE` | Cualquiera menos `HIDDEN` y `DUPLICATE` | `DUPLICATE`, con `canonical_post_id` | `PostDuplicateStateService` |
| `HIDE` | Cualquiera menos `HIDDEN` | `HIDDEN` | `ContentHiddenStateService` |
| `RESTORE` | `HIDDEN` | El estado anterior al último `HIDE_CONTENT` auditado; `OPEN` si no hay registro | `ContentHiddenStateService` |

- **`DUPLICATE` no tiene salida.** Ninguna acción lo cambia, salvo `HIDE`, y al restaurar vuelve a `DUPLICATE`. `REOPEN` sobre un duplicado responde 409 porque exige `CLOSED`.
- **Los estados previos salen de la auditoría.** `UNLOCK` y `RESTORE` leen el campo `before.status` del último registro de su acción (`ModerationAuditService.previousStatusBefore`). Si el registro falta o no se puede leer, vuelven a `OPEN` en lugar de fallar.
- **`HIDDEN` bloquea el resto.** Como `CLOSE` exige `OPEN`, `LOCK` exige `OPEN` o `CLOSED`, y `DUPLICATE` y `FEATURE` rechazan un post oculto, un post oculto no cambia de estado hasta restaurarlo.
- **La pregunta original de un duplicado** tiene que existir, ser de la misma cohorte, ser una `QUESTION`, ser distinta del post y no estar `DUPLICATE` ni `HIDDEN` (`PostDuplicateStateService.validateCanonical`).
- **`FEATURE` no cambia `status`**: alterna `is_featured` de una pregunta no oculta (`PostFeatureStateService`).
- Ocultar un post le resta uno al `usage_count` de cada uno de sus tags y restaurarlo se lo devuelve, para que un hilo oculto no empuje las etiquetas populares (`V10`, HU-C6.2-T15).

### Qué bloquea cada estado

| Estado | Respuestas nuevas | Comentarios nuevos | Votos | Aceptar respuesta | Adjuntos nuevos | Editar el post o una respuesta |
|---|---|---|---|---|---|---|
| `OPEN` | Sí | Sí | Sí | Sí | Sí | Autor y quien tenga el permiso |
| `CLOSED` | **409** | Sí | Sí | Sí | Sí | Igual que `OPEN` |
| `DUPLICATE` | **409** | Sí | Sí | Sí | Sí | Igual que `OPEN` |
| `LOCKED` | **409** | **409** | **409** | **409** | **409** | Solo staff; el resto recibe 409 |
| `HIDDEN` | 404 para quien no lo ve | 404 para quien no lo ve | 404 para quien no lo ve | 404 para quien no lo ve | **409** | Ver [5](#5-visibilidad-de-lo-oculto) |

Clases: `AnswerService.storeAnswer`, `CommentWriter.store`, `VoteService`, `AnswerAcceptance.storeAcceptance`, `AttachmentUploadService.requireAttachablePost` y `PostEditService.validateEditPermissions`. Un comentario solo lo edita su autor y `LOCKED` se lo impide también a él (`CommentEditService.requireEditable`).

Tests: `PostStatusStateServiceTest` (`validTransitionsChangeTheStatusUnderTheRightPermission`, `invalidTransitionsAreConflicts`, `unlockReturnsToTheStatusRecordedBeforeTheLock`), `ContentModerationEndpointIT` (`hideAndRestorePostRestoresPreviousStatus`, `duplicateOfHiddenOrDuplicatedQuestionConflicts`, `lockIsStaffOnlyAndUnlockRestoresThePreviousStatus`, `hiddenPostCannotBeFeatured`, `hiddenPostStopsCountingInItsTagsUntilRestored`), `CommentEndpointIT.commentOnClosedAndDuplicateQuestionsIsAllowed` y `.commentOnLockedQuestionReturnsConflict`, `VoteEndpointsIT.voteOnLockedPostRejectedWith409`, `AnswerAcceptEndpointIT.acceptAnswerPostLockedReturns409`, `AttachmentUploadServiceTest.createUploadUrlRejectsLockedOrHiddenPost`.

---

## 2. Contenido oculto

Una respuesta, un comentario o una nota del agente se oculta con `is_hidden`, sin cambiar ningún otro campo (`ContentHiddenStateService`). Solo tiene dos estados y dos acciones.

```mermaid
stateDiagram-v2
    [*] --> Visible
    Visible --> Oculto: HIDE
    Oculto --> Visible: RESTORE
```

- Ocultar contenido ya oculto, o restaurar contenido visible, responde **409**: nunca es un no-op.
- Se bloquea la fila con `FOR UPDATE`, así que dos `HIDE` simultáneos sobre el mismo contenido se serializan y el segundo recibe 409.
- El contenido borrado (`is_deleted`) no se puede moderar: responde 404, igual que si el post dueño estuviera borrado.
- Una nota del agente no tiene autor: ocultarla no notifica a nadie.

Tests: `ContentModerationEndpointIT` (`hideAnswerResolvesReportAuditsAndPublishes`, `restoreAnswerMakesItVisible`, `hideAndRestoreComment`, `hidingHiddenContentConflicts`, `restoringVisibleContentConflicts`, `hidingCommentOfDeletedPostIsNotFound`), `ContentHiddenStateServiceTest`, `AgentNoteEndpointIT.professorHidesAgentNote`.

---

## 3. Reportes

Un reporte nace `PENDING` y termina `RESOLVED` o `DISMISSED`. **El estado final no se reabre**: resolver un reporte que ya salió de `PENDING` responde 409 ("El reporte ya fue resuelto").

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /cohorts/{cohortId}/reports
    PENDING --> RESOLVED: PATCH RESOLVED, o acción de moderación con report_id
    PENDING --> DISMISSED: PATCH DISMISSED, o RESTORE con report_id
    RESOLVED --> [*]
    DISMISSED --> [*]
```

### 3.1 Crear un reporte

`POST /cohorts/{cohortId}/reports` con `target_type` (`POST`, `ANSWER`, `COMMENT` o `AGENT_NOTE`), `target_id`, `reason` (`SPAM`, `OFFENSIVE`, `DUPLICATE`, `INAPPROPRIATE` u `OTHER`) y `description`. `ReportService.createReport` valida en este orden:

| # | Regla | Si falla |
|---|---|---|
| 1 | Hay una persona autenticada | 403 |
| 2 | La comunidad existe y no es de solo lectura | 404 / 409 `community-read-only` |
| 3 | Es miembro de la cohorte según `tpi-course` (con su rol efectivo, incluido el de alumno moderador); `ADMIN` y `GESTOR` no consultan membresía | 403 |
| 4 | Quien reporta puede leer el contenido con las reglas del hilo ([§5](#5-visibilidad-de-lo-oculto)): post abierto para él, resolución liberada, nada oculto que no vea ni colgando de una respuesta borrada. Va antes de la transacción porque la liberación es una llamada remota | 404, igual que un contenido inexistente |
| 5 | Dentro de la transacción: la comunidad sigue siendo escribible | 409 `community-read-only` |
| 6 | Con `reason = OTHER`, `description` no queda vacía tras recortarla | 422 |
| 7 | El contenido existe, no está borrado y es de **esa** cohorte; una respuesta también exige que su post no esté borrado | 404 |
| 8 | El mismo usuario no tiene ya un reporte `PENDING` sobre ese contenido. Ante pedidos simultáneos lo garantiza el índice único parcial `uq_content_reports_one_pending` (`V19`) | 409 "Ya reportaste este contenido" |

El contenido reportado sigue visible hasta que un moderador decide.

**Aviso a los moderadores.** Si la cohorte no tenía reportes `PENDING`, la misma transacción registra un `COMMUNITY_REPORT_CREATED` por moderador, sin incluir a quien reportó ([contrato](../docs/KAFKA-EVENT-CONTRACTS.md#community_report_created-v1--communityevents-key-recipient_user_id)). Los docentes salen de `tpi-course`, que se consulta antes de abrir la transacción; si no responde, el reporte se crea igual y solo se avisa a los alumnos moderadores.

Límites del código actual que conviene conocer:

- El aviso mira la cola antes de abrir la transacción: dos primeros reportes simultáneos pueden avisar dos veces, y un reporte que llega mientras otro moderador vacía la cola puede no avisar. Si `tpi-course` falla en el primer reporte, los docentes no reciben aviso hasta que la cola se vacíe y vuelva a empezar; les queda el contador de la pantalla de moderación.

Tests: `ReportVisibilityEndpointIT`, `ReportEndpointIT` (`createReportForPostTarget`, `createReportOtherWithoutDescription`, `createDuplicatePendingReport`, `createReportForTargetOfAnotherCohort`, `createReportWhenCommunityReadOnly`, `globalProfessorCannotReportWithoutMembership`, `gestorCanReportWithoutMembership`), `PendingReportIndexIT`, `ReportServiceTest`.

### 3.2 Listar la bandeja

`GET /cohorts/{cohortId}/reports?status&page&size&search` pide `MANAGE_REPORTS` (moderador y staff). Sin `status` lista `PENDING`; `size` por defecto 20 y máximo 50; `page` es 0-based. Más reciente primero.

`search` no tiene largo mínimo y busca en motivo, descripción, notas de resolución, tipo, estado, nombres del reportante y del autor, extracto del contenido, y en las fechas que muestra la bandeja. Como los nombres y las fechas se resuelven **después** de la consulta, `ReportModerationService.list` carga todos los reportes del estado pedido, filtra y recién entonces corta la página en memoria; `total` cuenta lo que coincide con la búsqueda.

**Extracto del contenido (`target_excerpt`).** Son los primeros 200 caracteres del título y del cuerpo, con los espacios colapsados. Si el cuerpo de un post o una respuesta está en `HTML` (`content_format`), las etiquetas se sacan antes de recortar (se descartan `script` y `style` con su contenido y se decodifican las entidades básicas); en `MARKDOWN` y `TEXT` se recorta el texto tal cual, como siempre. Ver [QUESTIONS.md](QUESTIONS.md#content-format).

**El alumno moderador no ve lo que no puede leer.** Moderar exige leer el contenido, y una resolución de desafío no se le muestra a un alumno hasta su liberación (D18). Por eso los reportes sobre una resolución sin liberar, o sobre algo que cuelga de ella, quedan solo para los docentes: no aparecen en su bandeja, no cuentan en `total`, la búsqueda no los encuentra y resolverlos con `PATCH /reports/{reportId}` le responde 404. Al liberarse el desafío vuelven a su bandeja. El filtro está en `ReportTargetSummaryService.readableBy`.

Tests: `ReportTrayEndpointIT`, `ReportVisibilityEndpointIT`, `ReportModerationServiceTest` (`shouldSearchThroughTheQueryWhenTheTermIsText`, `shouldListReportsWithTargetSummaries`), `ReportSearchTermTest`.

### 3.3 Resolver

Hay dos caminos y los dos terminan igual.

| Camino | Quién | Resultado del reporte |
|---|---|---|
| `PATCH /reports/{reportId}` con `status` y `resolution_notes` (obligatorias, hasta 500 caracteres) | `MANAGE_REPORTS` | El `status` pedido, que solo puede ser `RESOLVED` o `DISMISSED` (con `PENDING` responde 422) |
| Una acción de moderación con `report_id` | El permiso de la acción | `DISMISSED` si la acción es `RESTORE`; `RESOLVED` con cualquier otra. El `reason` de la acción queda como `resolution_notes` (`Sin motivo` si la acción no lo exigía y no se escribió) |

Reglas comunes (`ReportModerationService`):

- **Una decisión cierra todos los reportes pendientes del mismo contenido**, con el mismo estado, notas, moderador e instante. No queda ningún `PENDING` sobre un contenido ya decidido. Los reportes de otro contenido no se tocan.
- **Rechazar se audita** (`DISMISS_REPORT`): `PATCH /reports/{reportId}` con `DISMISSED` escribe **una** fila en `moderation_audit_logs`, en la misma transacción que el cierre, aunque la decisión cierre varios reportes. La puede dejar quien tenga `MANAGE_REPORTS` (staff o alumno moderador; en este último caso `is_cohort_moderator_delegation` es verdadero). Lleva el `target_type` y el `target_id` del contenido reportado, `reason` igual a las `resolution_notes` y en `details` el `before` (`report_id` y `status` `PENDING`) y el `after` (`status` `DISMISSED` y, si hubo, `closed_report_ids` con los otros reportes cerrados). Si la auditoría falla se revierte el rechazo, y un rechazo que no se concreta (409, 403, 404, solo lectura) no deja fila. `RESOLVED` por este camino no se audita; el `RESTORE` con `report_id` ya deja `RESTORE_CONTENT`, no una segunda fila.
- Con `report_id`, el reporte tiene que ser de la cohorte del contenido (404 si no) y apuntar a ese contenido (422 si no). Cualquier falla revierte **toda** la acción.
- Si el reporte vinculado ya estaba revisado, la acción no lo reescribe, pero igual cierra los demás pendientes del contenido.
- Los reportes sobre una nota del agente se resuelven igual: la nota se oculta por `POST /agent-notes/{noteId}/moderation`.

Tests: `ReportModerationServiceTest` (`shouldCloseTheOtherPendingReportsOfTheContentWhenResolving`, `shouldLeaveAlreadyReviewedReportUntouched`, `shouldThrow422WhenReportPointsAtAnotherTarget`, `shouldThrow409WhenReportIsAlreadyResolved`), `ContentModerationEndpointIT` (`restoreWithReportDismissesIt`, `hideClosesTheOtherPendingReportsOfTheSameContent`, `mismatchedReportFailsAndRollsBack`, `reportFromAnotherCohortIsNotFound`).

---

## 4. Matriz de acciones

Rutas: `POST /posts/{postId}/moderation`, `POST /answers/{answerId}/moderation`, `POST /comments/{commentId}/moderation` y `POST /agent-notes/{noteId}/moderation`. El cuerpo es `{ "action", "reason", "report_id"?, "canonical_post_id"? }` y `reason` tiene hasta 500 caracteres. Es **obligatorio** en las sanciones (`HIDE`, `DUPLICATE`, `CLOSE` y `LOCK`) y **opcional** en las que las deshacen o no sancionan (`RESTORE`, `REOPEN`, `UNLOCK` y `FEATURE`), desde el commit `57d67fc6`. Sin motivo, o con uno en blanco, la auditoría guarda `Sin motivo` (`ModerationActionRequest.NO_REASON`) y no cambió el esquema. La regla vive en `ModerationAction.requiresReason()` y la aplica `ReasonWhenRequiredValidator` sobre el pedido: con una sanción sin motivo responde 422 con el error en `reason`.

| Acción | Aplica a | Permiso | Quién | Auditoría (`action`) | Evento |
|---|---|---|---|---|---|
| `HIDE` | Post, respuesta, comentario, nota | `HIDE_CONTENT` | Moderador, staff | `HIDE_CONTENT` | `COMMUNITY_CONTENT_MODERATED` al autor |
| `RESTORE` | Post, respuesta, comentario, nota | `HIDE_CONTENT` | Moderador, staff | `RESTORE_CONTENT` | — |
| `DUPLICATE` | Solo post `QUESTION` | `MARK_DUPLICATES` | Moderador, staff | `MARK_DUPLICATE` | `COMMUNITY_CONTENT_MODERATED` al autor |
| `FEATURE` | Solo post `QUESTION` | `FEATURE_POSTS` | Staff | `FEATURE_POST` | — |
| `CLOSE` | Solo post | `CLOSE_QUESTIONS` | Moderador, staff | `CLOSE_POST` | — |
| `REOPEN` | Solo post | `CLOSE_QUESTIONS` | Moderador, staff | `REOPEN_POST` | — |
| `LOCK` | Solo post | `LOCK_POSTS` | Staff | `LOCK_POST` | — |
| `UNLOCK` | Solo post | `LOCK_POSTS` | Staff | `UNLOCK_POST` | — |

Cómo se procesa una acción (`ContentModerationService` y `ModerationActionApplier`):

1. **Validación del pedido**, sin tocar la base: `action` presente y `reason` presente solo si la acción lo exige, `canonical_post_id` obligatorio en `DUPLICATE`, y las acciones de solo post sobre una respuesta o un comentario responden 422.
2. **Autorización, sin transacción abierta**, porque resolver el rol llama a `tpi-course`: el contenido tiene que existir (404), el rol necesita el permiso (403) y la comunidad no puede ser de solo lectura (409 `community-read-only`). Un alumno moderador además tiene que poder abrir el post del contenido: sobre una resolución de desafío sin liberar recibe 404 en las cuatro rutas, también con `report_id`, porque moderar exige leer (D18). La regla está en `ReportTargetCohorts.requireOpenTo`; docentes y staff moderan sin esa restricción.
3. **Escritura en una sola transacción**: bloquea la fila con `FOR UPDATE`, revalida cohorte y solo lectura (el contenido pudo cambiar mientras se resolvía el rol), cambia el estado, escribe la auditoría, cierra el reporte vinculado y agrega el evento al outbox. Si un paso falla no queda nada a medias. La transacción no hace llamadas remotas.

Reglas de la tabla:

- **Evento**: `COMMUNITY_CONTENT_MODERATED` se publica solo con `HIDE` y `DUPLICATE`, y solo si el contenido tiene autor y ese autor no es quien modera. El destinatario es el autor y lleva `target_type`, `target_id`, `action` y `reason` ([CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md)).
- **Auditoría**: `moderation_audit_logs` es solo de inserción. Guarda `moderator_system_role` (el primero que aplique entre `ADMIN`, `GESTOR`, `PROFESSOR`, `PROFESSOR_READ_ONLY`, si no `STUDENT`), `is_cohort_moderator_delegation` (verdadero cuando actuó con el rol de alumno moderador), el motivo recortado (o `Sin motivo`) y `details` con `before` y `after`. La consulta devuelve además `moderator_display_name`, el nombre completo de quien moderó, resuelto contra `users-service`, con un texto de reemplazo si este no lo conoce. Los target posibles son `POST`, `ANSWER`, `COMMENT` y `AGENT_NOTE` (y `COMMUNITY` en las acciones sobre la comunidad). Para los cuatro de contenido, la consulta también devuelve `target_post_id`, la pregunta que lo contiene (el propio `target_id` cuando es un `POST`), y `target_excerpt`, el extracto actual del contenido (el mismo que muestra la bandeja de reportes, no el texto al momento de moderar: en las acciones de edición el texto previo está en `details.before`); se resuelven al leer, con una consulta por tipo para toda la página, y quedan en `null` si el contenido ya no existe (incluido el borrado) o el target no es contenido.
- **Ediciones ajenas**: además de estas ocho acciones, un moderador o un docente que edita el título, las etiquetas o el cuerpo de un post de otro, o el cuerpo de una respuesta de otro, deja `EDIT_TITLE`, `EDIT_TAGS` o `EDIT_BODY` en la misma tabla, con `reason` obligatorio. La edición del propio autor no se audita ahí: va al historial de versiones ([HILOS.md](HILOS.md#6-ventana-de-edición-e-historial)).
- **Consulta**: `GET /cohorts/{cohortId}/moderation-audit?action&target_type&moderator_user_id&from&to&search&page&size` pide `VIEW_AUDIT`, que tienen staff y `PROFESSOR_READ_ONLY`. Más reciente primero, `size` máximo 50. `search` (hasta 200 caracteres, sin largo mínimo) busca en moderador, rol, acción, contenido, motivo y fecha tal como los muestra el front.

Tests: `ContentModerationServiceTest`, `ContentModerationControllerTest`, `ContentModerationEndpointIT` (`professorCanHideContent`, `plainStudentCannotHideContent`, `studentModeratorClosesAndReopensAPost`, `studentModeratorCannotFeaturePost`, `hidePostPublishesEvent`, `hidingOwnContentDoesNotPublishEvent`, `readOnlyCommunityBlocksHiding`, `moderationWithoutReasonFails`), `ModerationAuditServiceTest`, `ModerationAuditEndpointIT.patchPost_studentModeratorEditsTags_recordsAuditLog`, `ModerationAuditListEndpointIT` (`filtersByActionTargetModeratorAndDate`, `onlyRolesWithTheViewAuditPermissionCanRead`).

---

## 5. Visibilidad de lo oculto

La regla vive en `PostVisibilityService` (hilo, votos, comentarios) y, para el feed, en `PostVisibilitySql`. Ven el contenido oculto, según `seesHiddenContent`:

- `ADMIN`, `GESTOR`, `PROFESSOR` y `PROFESSOR_READ_ONLY`.
- El alumno moderador vigente de la cohorte (`STUDENT_MODERATOR`).

| Contenido oculto | Quien lo ve | Qué recibe el resto |
|---|---|---|
| Post (`HIDDEN`) en el **feed** y la búsqueda | Nadie: sale de todos los listados, también para el staff | — |
| Post (`HIDDEN`) en el **hilo** (`GET /posts/{postId}`) | Roles de arriba | **404**, también su propio autor |
| Respuesta o comentario | Roles de arriba **y su autor** | El elemento sigue en el hilo con `is_hidden: true` y el texto en `null` |
| Comentario de una respuesta oculta | Roles de arriba, el autor de la respuesta **y el autor del comentario** | Igual que un comentario oculto: `is_hidden: true`, sin texto ni adjuntos. El comentario no cambia en la base: vuelve a verse al restaurar la respuesta |
| Post borrado (`is_deleted`) en el **hilo** | Roles de arriba, para auditar; el texto del post sale en `null` | **404**, también su propio autor |
| Comentario de una respuesta borrada | Nadie, ni el staff ni el autor del comentario | `is_hidden: true`, sin texto ni adjuntos. Nada cambia en la base |
| Nota del agente | Roles de arriba (el autor del mensaje que la disparó no la ve) | La nota sigue en `agent_notes` con el texto y las citas vacíos. Si se oculta el mensaje que la disparó, o la respuesta de la que cuelga ese comentario, la nota también aparece oculta. Si se borra esa respuesta, la nota queda vacía para todos |

Efectos sobre las demás operaciones:

- **Descargar** un adjunto de un comentario de una respuesta oculta responde 404 a quien no ve esa respuesta y no es el autor del comentario. Si la respuesta está borrada, responde 404 a todos, igual que borrar ese adjunto o pedir una URL para subir otro.
- **Reportar** contenido que no se puede leer responde 404 ([§3.1](#31-crear-un-reporte), regla 4).
- **Moderar** una resolución sin liberar responde 404 al alumno moderador ([§4](#4-matriz-de-acciones), paso 2).

- **Votar** un post oculto responde 404 a quien no lo ve; votar una respuesta oculta, 404 a quien no la ve y no es su autor.
- **Comentar** una respuesta oculta responde 404 salvo a quien ve lo oculto o a su autor.
- **Editar** contenido moderado no está permitido a su autor: una respuesta o un comentario ocultos responden 409, y también un comentario bajo una respuesta oculta que su autor no puede ver. Dentro de un post `HIDDEN`, editar el post, una respuesta o un comentario responde 404 a quien no puede abrir ese post. Moderación puede seguir editando una respuesta oculta ajena, y esa edición se audita. La regla está en `PostVisibilityService.requireEditable`. Un comentario de una respuesta borrada responde 404 al editarlo.
- **Borrar** sigue la misma regla que editar. Dentro de un post que quien borra no puede abrir (oculto, borrado o resolución sin liberar), borrar el post, una respuesta o un comentario responde 404, también a su autor y antes que cualquier 403, así que el id parece no existir. El autor de una respuesta o un comentario ocultos recibe 409, y también el de un comentario bajo una respuesta oculta que no puede ver. Moderación sigue borrando una respuesta oculta ajena. Lo mismo vale para el adjunto de una respuesta o un comentario ocultos: su autor no puede borrarlo (409), como tampoco puede subir uno nuevo, porque es parte de lo que se moderó.
- **Aceptar** una respuesta oculta responde 404 a quien no la ve (antes que el 403 de no ser autor de la pregunta) y 409 a quien sí la ve. Una respuesta oculta no se acepta.
- **Moderar** un comentario o una nota del agente de una respuesta borrada responde 404 a todos, staff incluido: la respuesta borrada los enmascara para todos y no queda nada que moderar (`ContentHiddenStateService.requireLiveAnswer`). El chequeo del alumno moderador sobre una resolución sin liberar corre antes de la autorización, así que también `LOCK`, `UNLOCK` y `FEATURE`, que son solo de staff, le responden 404 y no 403.
- **Reportar** algo dentro de un post borrado (el post, una respuesta, un comentario o una nota) responde 404 a todos (`ReportTargetCohorts.requireInCohort`).
- **Orden de los chequeos** en estas escrituras: primero 404 si el hilo o el contenido no se puede ver, después 403 si falta el permiso y al final 409 si el contenido está moderado. Así un 403 o un 409 nunca confirma que existe algo que el usuario no puede ver.
- **Bajo el lock** se vuelve a chequear la moderación: si se oculta un post o una respuesta entre los chequeos y la escritura, editar o borrar responde lo mismo que si ya estuviera oculto (404 a quien no lo ve, 409 al autor de la respuesta). Quién ve lo oculto se decide con el rol efectivo de la cohorte, así que un alumno moderador que hizo la pregunta ve la respuesta oculta y recibe 409 al aceptarla.
- **Contadores**: ocultar un post le quita uso a sus etiquetas ([1](#1-estado-del-post)).
- **Resoluciones de desafío**: ocultar y liberar son reglas independientes. Una resolución oculta no se ve aunque su desafío esté liberado ([DIAGRAMAS.md §5](DIAGRAMAS.md#5-liberación-de-resoluciones-d18)).

Tests: `ThreadHiddenVisibilityEndpointIT` (`hiddenPostThreadIsNotFoundForOthersAndItsAuthorAndOpenForModeratorAndTeacher`, `hiddenAnswerAndCommentAreMaskedForOthersAndVisibleToAuthorModeratorAndTeacher`), `ModerationVisibilityEndpointIT` (`reportHideAndRestoreKeepsThePostAwayFromStudents`, `hiddenAnswerIsMaskedForStudentsAndVisibleToTeachers`), `VoteEndpointsIT` (`voteOnHiddenPostRejectedWith404`, `voteOnHiddenAnswerOnlyByWhoCanSeeIt`), `CommentEndpointIT` (`commentOnHiddenAnswerReturnsNotFoundForRegularUsers`, `commentOnHiddenAnswerIsAllowedForAuthorAndStaff`), `AgentNoteEndpointIT.hiddenTriggerHidesTheNote`, `HiddenAnswerCascadeEndpointIT`, `DeletedContentEndpointIT`, `ModeratedContentEditEndpointIT`, `ModeratedContentDeleteEndpointIT`. La tabla completa de actores, rutas y estados está en `AccessMatrixEndpointIT`, con las respuestas registradas en `src/test/resources/access/access-matrix.tsv`.

---

## Diferencias con ARQUITECTURA.md

Ninguna detectada en lo que cubre este documento.
