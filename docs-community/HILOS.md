# Hilos: respuestas, votos, sello docente y edición

Reglas de lo que pasa dentro de un hilo una vez publicada la pregunta: aceptar una respuesta, votar, el sello docente, comentar, editar y el historial de versiones. Para quien toca `posts/` o necesita saber por qué una operación responde 409.

Última actualización: 2026-10-27

Cada regla cita la clase que la aplica y un test que la comprueba. Qué estado del post bloquea cada operación está en la tabla de [MODERACION.md §1](MODERACION.md#qué-bloquea-cada-estado); acá solo se repite cuando cambia el resultado.

## Camino rápido

| Quiero saber | Ir a |
|---|---|
| Quién puede aceptar y qué pasa con la aceptada anterior | [1. Aceptar una respuesta](#1-aceptar-una-respuesta) |
| Cómo se cancela o se cambia un voto | [2. Votos](#2-votos) |
| Qué es el sello docente y en qué se diferencia de aceptar | [3. Sello docente](#3-sello-docente) |
| Quién puede responder, comentar, editar o borrar | [4. Respuestas y comentarios](#4-respuestas-y-comentarios) |
| Cómo se editan título, etiquetas y cuerpo de un post | [5. Editar un post](#5-editar-un-post) |
| Cuánto tiempo puede editar el autor y dónde queda lo anterior | [6. Ventana de edición e historial](#6-ventana-de-edición-e-historial) |
| En qué orden salen las respuestas y qué trae el hilo | [7. Lectura del hilo](#7-lectura-del-hilo) |

---

## 1. Aceptar una respuesta

`POST /answers/{answerId}/accept`. La implementa `AnswerService.acceptAnswer`.

| Regla | Si falla |
|---|---|
| Solo el autor de la pregunta puede aceptar | 403 |
| El post tiene que ser una `QUESTION` | 409 |
| El post no puede estar `LOCKED`; `CLOSED` y `DUPLICATE` sí permiten aceptar | 409 |
| La comunidad no puede ser de solo lectura ni el foro estar archivado | 409 |
| La respuesta existe, no está borrada y es de la cohorte | 404 |

Qué hace, en una sola transacción que bloquea el post y la respuesta:

- **Aceptar de nuevo la ya aceptada la desmarca** (alterna) y no emite evento.
- **Aceptar otra mientras hay una aceptada** desmarca primero la anterior (`saveAndFlush`) y después marca la nueva. El orden importa: el índice parcial único `uq_answers_one_accepted` solo admite una aceptada por post, y sin el flush intermedio chocarían las dos escrituras.
- **Evento**: `COMMUNITY_ANSWER_ACCEPTED` al autor de la respuesta, y solo si no es quien acepta. Aceptar la propia respuesta no notifica.
- **Respuesta**: devuelve el hilo actualizado, sin contar una vista más (`trackView = false`).

Tests: `AnswerAcceptEndpointIT` (`acceptAnswerMarksAcceptedAndEmitsOutbox`, `acceptAnswerTogglesOffAlreadyAcceptedAnswerWithoutEvent`, `acceptAnswerReplacesPreviouslyAcceptedAnswer`, `acceptAnswerSelfAnswerDoesNotEmitEvent`, `acceptAnswerPostLockedReturns409`, `concurrentAcceptOnDifferentAnswersSerializesCorrectly`), `AnswerServiceTest`.

---

## 2. Votos

`PUT /posts/{postId}/vote` y `PUT /answers/{answerId}/vote`, con `value` igual a `1` o `-1`. Los implementa `VoteService`.

```mermaid
stateDiagram-v2
    [*] --> SinVoto
    SinVoto --> Arriba: value 1, score +1
    SinVoto --> Abajo: value -1, score -1
    Arriba --> SinVoto: value 1, score -1
    Abajo --> SinVoto: value -1, score +1
    Arriba --> Abajo: value -1, score -2
    Abajo --> Arriba: value 1, score +2
```

| Regla | Si falla |
|---|---|
| Repetir el mismo valor **cancela** el voto (`my_vote = 0`) | — |
| Mandar el valor opuesto **cambia** el voto; el score se mueve el doble del valor | — |
| No se vota el propio contenido | 422 `self-vote` |
| Hay que tener acceso a la cohorte (`CommunityRole.hasAccess`) | 403 |
| El post no puede estar `LOCKED`, la comunidad no puede ser de solo lectura ni el foro estar archivado | 409 |
| Un post o una respuesta oculta responde 404 a quien no la ve | 404 |

`CLOSED` y `DUPLICATE` siguen admitiendo votos. Los contadores (`score`, votos a favor y en contra) se actualizan con una sola sentencia (`updateVoteCounters`) mientras el post está bloqueado con `findByIdForUpdate`, así que dos votos simultáneos no pisan el contador.

Tests: `VoteEndpointsIT` (`postVoteCycleWithToggleAndSwitch`, `selfVoteOnPostRejectedWith422`, `voteOnLockedPostRejectedWith409`, `voteOnHiddenPostRejectedWith404`, `concurrentPostVotesFromDistinctUsersShouldUpdateCountersAtomically`), `VoteServiceTest`.

---

## 3. Sello docente

`POST` y `DELETE` sobre `/posts/{postId}/validation` y `/answers/{answerId}/validation`. Lo implementa `TeacherValidationService`.

- **Permiso**: `VALIDATE_OFFICIALLY`, solo staff. `PROFESSOR_READ_ONLY` recibe 403, y la comunidad tiene que ser escribible.
- **Es idempotente**: sellar dos veces, o quitar un sello que no existe, deja el mismo resultado sin error.
- **Es independiente de aceptar y de votar**. Una respuesta puede estar aceptada, sellada, ambas o ninguna, y **varias respuestas del mismo post pueden tener el sello**.

Tests: `TeacherValidationEndpointIT` (`professorValidatesAnswerAndKeepsAccepted`, `severalAnswersCanBeValidated`, `validatingTwiceIsIdempotent`, `readOnlyProfessorIsForbidden`), `TeacherValidationServiceTest`.

---

## 4. Respuestas y comentarios

### 4.1 Respuestas (`AnswerService`)

| Operación | Quién | Reglas |
|---|---|---|
| Crear | Quien tenga acceso a la cohorte (`CommunityRole.hasAccess`) | 409 si el post está `CLOSED`, `DUPLICATE` o `LOCKED`. Suma uno a `answers_count`, avisa al autor de la pregunta y puede pedir una nota del agente ([DIAGRAMAS.md §4](DIAGRAMAS.md#4-mención-de-agente-d19)) |
| Editar | Su autor o el staff | Un tercero tiene que mandar `reason`. `LOCKED` bloquea a quien no es staff. El autor está sujeto a la [ventana de edición](#6-ventana-de-edición-e-historial). Su autor recibe 409 si la respuesta está oculta, y quien no puede abrir un post `HIDDEN` recibe 404 ([MODERACION.md §5](MODERACION.md#5-visibilidad-de-lo-oculto)) |
| Borrar | Su autor o el staff | Borrado lógico; resta uno a `answers_count`. Sus comentarios, sus adjuntos y sus notas quedan enmascarados para todos ([MODERACION.md §5](MODERACION.md#5-visibilidad-de-lo-oculto)) |

Tests: `AnswerEndpointIT` (incluye el 409 con el post `CLOSED`), `AnswerServiceTest`.

### 4.2 Comentarios (`CommentService`, `CommentWriter`, `CommentEditService`)

| Operación | Ruta | Reglas |
|---|---|---|
| Crear | `POST /posts/{postId}/comments` y `POST /answers/{answerId}/comments` | Permiso `REPLY`; hasta 1000 caracteres (`content_text`); 409 con el post `LOCKED`; sobre una respuesta oculta, 404 salvo para quien ve lo oculto o su autor. `CLOSED` y `DUPLICATE` sí admiten comentarios |
| Editar | `PATCH /comments/{commentId}` | **Solo su autor**, aunque sea staff; 409 si el comentario está oculto, si su respuesta está oculta y no puede verla, o si el post está `LOCKED`; 404 en un post `HIDDEN` que no puede abrir o si su respuesta está borrada; sujeto a la ventana de edición; guarda una versión; si el texto agrega una mención a `@agente`, puede pedir una nota |
| Borrar | `DELETE /comments/{commentId}` | Solo su autor; borrado lógico |

Tests: `CommentEndpointIT`, `CommentEditEndpointIT`, `CommentServiceTest`, `CommentWriterTest`, `CommentEditServiceTest`.

---

## 5. Editar un post

`PATCH /posts/{postId}` (`PostEditService`). Qué puede cambiar cada rol:

| Campo | Autor | Alumno moderador | Staff |
|---|---|---|---|
| Título y etiquetas | Sí | Sí (`EDIT_TAGS_AND_TITLES`) | Sí |
| Cuerpo | Sí | **No** | Sí |

- Quien no es el autor tiene que mandar `reason`; sin él, 422.
- Un post `LOCKED` solo lo editan quienes son staff.
- Cada edición de un tercero deja `EDIT_TITLE`, `EDIT_TAGS` o `EDIT_BODY` en la auditoría ([MODERACION.md §4](MODERACION.md#4-matriz-de-acciones)).
- Borrar el post (autor o staff) es un borrado lógico y libera las etiquetas, salvo que el post ya esté `HIDDEN`: ese ya las había liberado al ocultarse. Después el hilo responde 404 a quien no modera ([7](#7-lectura-del-hilo)).

Tests: `PostEditEndpointIT`, `PostEditServiceTest`.

---

## 6. Ventana de edición e historial

### Ventana de edición

`app.edit-window-minutes` (variable `EDIT_WINDOW_MINUTES`) fija cuántos minutos después de publicar puede editar su autor. **El valor por defecto es 0 y significa sin límite.**

- Pasado el plazo, `EditWindow.requireOpen` responde 409 `edit-window-expired`.
- El post, las respuestas y los comentarios del hilo traen `editable_until` para que el front muestre el botón de editar o no.
- **Solo ata al autor.** El staff o el moderador que edita contenido ajeno no tiene plazo: se audita en su lugar.

Tests: `EditWindowTest`, `PostEditEndpointIT`, `CommentEditEndpointIT`.

### Historial de versiones

`ContentRevisionService.record` guarda en `content_revisions` el estado **anterior** a cada edición, en la misma transacción que la edición. Si la edición falla, la versión tampoco se guarda.

- Se registra tanto la edición de un tercero como la del propio autor, cuando cambia el título o el cuerpo.
- Un comentario guarda su texto anterior al editarse.
- `GET /cohorts/{cohortId}/content-revisions?target_type&target_id&page&size` pide `VIEW_AUDIT`; `target_type` y `target_id` son obligatorios. Más reciente primero (`edited_at DESC`).

Tests: `ContentRevisionEndpointIT`, `PostEditServiceTest`, `CommentEditServiceTest`.

---

## 7. Lectura del hilo

`GET /posts/{postId}` (`PostService.getPostThread`).

- Resuelve el rol efectivo del usuario **antes** de abrir la transacción, porque puede llamar a `tpi-course`, y vuelve a validar la visibilidad adentro. Un post que el usuario no ve responde 404, y también uno borrado a quien no ve lo oculto ([MODERACION.md §5](MODERACION.md#5-visibilidad-de-lo-oculto)).
- Las respuestas salen ordenadas por: aceptada, con sello docente, mayor `score`, más antigua y `id`. Es decir, `is_accepted DESC, is_teacher_validated DESC, score DESC, created_at ASC, id ASC`.
- Trae las notas del agente y `editable_until`.
- Cuenta una vista más mediante `ThreadViewCounter`: no cuenta al autor del post y cuenta a cada lector una sola vez por ventana (`app.posts.view-window`, 30 minutos por defecto). Las respuestas de aceptar ([1](#1-aceptar-una-respuesta)) y de editar el post no cuentan vista.

Tests: `ThreadHiddenVisibilityEndpointIT`, `DeletedContentEndpointIT`, `PostServiceTest`.

---

## Diferencias con ARQUITECTURA.md

Ninguna detectada en lo que cubre este documento.
