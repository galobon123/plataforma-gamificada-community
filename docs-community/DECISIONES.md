# Registro de decisiones de `tpi-community`

Decisiones de diseño y de proceso (D1 a D19), con su contexto, las alternativas evaluadas y sus consecuencias.

Última actualización: 2026-10-29

Cada entrada sigue el formato de una ADR. Una decisión no se borra: si cambia, se agrega una entrada nueva y la anterior se marca como "Reemplazada por Dn". El análisis que dio origen a estas decisiones está en [ANALISIS-PROPUESTA.md](ANALISIS-PROPUESTA.md).

## Índice

| ID | Decisión | Estado |
|---|---|---|
| D1 | Microservicio nuevo | Aceptada |
| D2 | Autorización híbrida: HTTP a `tpi-course` + caché + eventos | Aceptada |
| D3 | Topic propio `community.events` | Aceptada |
| D4 | Adjuntos en el MVP, en Garage | Aceptada |
| D5 | Mini perfil en lote para mostrar autores | Aceptada |
| D6 | Resoluciones visibles en tres pasos | Reemplazada por D18 |
| D7 | Solo moderación humana en el MVP | Aceptada |
| D8 | Permisos de GESTOR y PROFESSOR_READ_ONLY | Aceptada |
| D9 | `CHALLENGE_ABORTED` no habilita resoluciones | Aceptada |
| D10 | Flyway: un único V1 hasta el primer despliegue compartido | Aceptada (todas las migraciones mergeadas congeladas, con test; los cambios van en migraciones nuevas) |
| D11 | Convenciones de la plataforma | Aceptada |
| D12 | Todo el MVP en el Sprint 03, con MoSCoW | Aceptada |
| D13 | Historias de punta a punta, tareas por capa | Aceptada |
| D14 | Pedidos a otros equipos agrupados en HU-C0.0 | Aceptada |
| D15 | Etiqueta `community` y prefijo `C` en Taiga | Aceptada |
| D16 | UI kit como marco único y auditoría de UI como DoD | Aceptada |
| D17 | Integridad del esquema V1 (revisión de #6) | Aceptada |
| D18 | Resoluciones visibles cuando ya nadie puede entregar | Aceptada |
| D19 | Notas del agente (`@agente`) en los foros | Propuesta (contrato a cerrar con `tpi-llm`) |
| D20 | Gestión administrativa de comunidades de cohortes (#216) | Aceptada |
| D21 | Aislamiento multi-tenant por defecto y restricción de auto-aceptación de respuestas | Aceptada |

---

## D1. Microservicio nuevo

- **Estado:** Aceptada.
- **Contexto:** la propuesta plantea un servicio nuevo. Había que descartar que la responsabilidad ya existiera o que conviniera como módulo de otro servicio.
- **Decisión:** `tpi-community` es un **microservicio nuevo**. Nunca una extensión de `tpi-course`.
- **Alternativas consideradas:**
  - A. Servicio nuevo. A favor: contexto bien separado, sin solapamientos. En contra: un servicio más para operar.
  - B. Módulo dentro de `tpi-course`. En contra: es de otro equipo, su API se genera desde `swagger.yaml` y mezcla dominios.
- **Consecuencias:** hay que hacer el onboarding completo en la plataforma ([INTEGRACIONES.md](INTEGRACIONES.md#onboarding-en-la-plataforma)). Ningún servicio relevado tiene foros, votos, tags, reportes ni búsqueda full-text.

## D2. Autorización híbrida

- **Estado:** Aceptada.
- **Contexto:** la comunidad necesita saber, en cada request, si el usuario pertenece a la cohorte y con qué rol. Ese dato es de `tpi-course`.
- **Decisión:** consulta HTTP a `GET /api/course/course-cohorts/{id}/membership?user_id=` + **caché Caffeine de 2 a 5 minutos**, invalidada por `STUDENT_UNENROLLED`, `PROFESSOR_UNASSIGNED` y `COURSE_COHORT_ARCHIVED`.
- **Alternativas consideradas:**
  - A. Llamar a `tpi-course` en cada request. A favor: siempre al día. En contra: latencia y acoplamiento a la disponibilidad de course.
  - B. Proyección local armada solo con eventos. En contra: se desincroniza, porque `tpi-course` no publica nada cuando cambia un rol desde la pestaña de participantes (`tpi-course/docs/KAFKA-EVENT-CONTRACTS.md`).
  - C. Híbrida: HTTP + caché corta + invalidación por eventos. **Elegida.**
- **Consecuencias:** un cambio de rol sin evento tarda como máximo el TTL de la caché en verse. Una sola llamada a `/membership` alcanza: ya devuelve el rol de alumnos y profesores, así que no hace falta `teaching-memberships`.

## D3. Topic propio `community.events`

- **Estado:** Aceptada.
- **Contexto:** la comunidad tiene que avisar respuestas, comentarios, aceptaciones y moderación. La propuesta publicaba en `notifications.events`.
- **Decisión:** **topic propio `community.events`**. El equipo de `tpi-notifications` agrega el topic y un listener nuevo.
- **Alternativas consideradas:**
  - A. Publicar en `notifications.events`, como backoffice. A favor: sin topic nuevo. En contra: hay que sumar los tipos al allowlist de notifications y su modelo de destinatarios (`student_id`/`docente_id`) encaja mal con un docente como destinatario.
  - B. Topic propio + listener en notifications, como market y chat. A favor: los eventos quedan disponibles para otros consumidores (por ejemplo backoffice). En contra: más trabajo del lado de notifications. **Elegida.**
- **Consecuencias:** dependencia del equipo de `tpi-notifications` (pedido P3, HU-C0.0-T3). Contrato en [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md).

## D4. Adjuntos en el MVP, en Garage

- **Estado:** Aceptada.
- **Contexto:** la propuesta usaba MinIO. La plataforma ya tiene Garage (S3 compatible) con un flujo documentado de URLs firmadas (`tpi-system-compose/docs/storage.md`).
- **Decisión:** **adjuntos dentro del MVP**, en un bucket propio de Garage con URLs firmadas.
- **Alternativas consideradas:**
  - A. Bucket propio en Garage. **Elegida.**
  - B. El endpoint de assets de `tpi-users`. En contra: solo acepta imágenes y modelos.
  - C. Sin adjuntos en el MVP (código en snippets Markdown).
- **Consecuencias:** esfuerzo estimado de 1 a 2 días de una persona, copiando el flujo de avatares de `tpi-users`. Requiere el bucket, la cuota y la credencial (P8). Flujo en [ARQUITECTURA.md](ARQUITECTURA.md#7-adjuntos-en-garage-d4).
- **Actualización (2026-10-22):** la subida (`upload-url` y registro) está implementada, pero sin probar contra el Garage compartido del cluster: todavía no existe el bucket `community-attachments` (`tpi-system-compose/registry/storage.yml`, HU-C0.0-T2). Sin el bucket el resto del servicio funciona y solo falla la subida en el entorno compartido; en `mvn verify`, `GarageStorageServiceLocalStackIT` y `AttachmentUploadLocalStackIT` (HU-C3.1-T4) prueban de punta a punta el flujo contra un S3 local en Testcontainers (pedir URL, subir por HTTP `PUT`, confirmar y verificar promoción a `attachments/` y eliminación de `pending/`). Valores asumidos: 10 adjuntos por publicación, solo el autor adjunta, y el `filename` se repite al confirmar porque no hay estado entre los dos pasos. Pendiente en P8: bucket, cuota (2 GiB), credencial, ciclo de vida de `pending/` y CORS para `PUT`.

## D5. Mini perfil en lote para mostrar autores

- **Estado:** Aceptada.
- **Contexto:** la comunidad solo guarda el UUID de cada autor. Nombre y avatar son de `tpi-users`. Un listado con muchos autores generaba muchas llamadas.
- **Decisión:** **pedir a `tpi-users` un mini perfil en lote** (`/mini/by-ids`). Mientras no exista: `/by-ids` para nombres y `/mini` por autor para el avatar.
- **Alternativas consideradas:**
  - A. `/mini` por autor con caché. En contra: N llamadas por listado.
  - B. `/by-ids` (nombres, sin avatar) y `/mini` solo al abrir un hilo.
  - C. Pedir a `tpi-users` un `/mini/by-ids`. **Elegida**, con B como alternativa temporal.
- **Consecuencias:** dependencia de `tpi-users` (P4, HU-C0.0-T4). La caché de perfiles vive menos de 1 hora porque las URLs de avatar vencen en 1 hora.

## D6. Resoluciones visibles en tres pasos

- **Estado:** Reemplazada por D18.
- **Contexto:** los posts `CHALLENGE_RESOLUTION` permiten publicar soluciones de desafíos. Mostrarlas mientras otro alumno todavía puede entregar es un riesgo de integridad académica.
- **Decisión:** visibilidad en **tres pasos**:
  1. antes de la fecha límite, solo quien cerró su intento;
  2. después de la fecha límite, todos los miembros de la cohorte;
  3. al archivar la cohorte, todas visibles.
- **Alternativas consideradas:**
  - A. Sacar las resoluciones del MVP.
  - B. Validar `challenge_id` contra el catálogo y mostrar a cada alumno solo después de su `CHALLENGE_COMPLETED` o `ATTEMPT_EXPIRED`.
  - C. Habilitarlas después del `due_date`, que hoy el catálogo no expone.
  - Final: B como base, más C (paso 2) y la liberación al archivar (paso 3), para que también las vea quien no hizo el desafío una vez que ya nadie puede entregar.
- **Consecuencias:** la regla se aplica en SQL ([ARQUITECTURA.md](ARQUITECTURA.md#8-visibilidad-de-resoluciones-de-desafíos-d9-d18)). El paso 2 depende de que el motor exponga `due_date` (P5) y bloquee entregas tras esa fecha (P6); mientras tanto solo valen los pasos 1 y 3.

## D7. Solo moderación humana en el MVP

- **Estado:** Aceptada.
- **Contexto:** `tpi-llm` ya tiene un módulo de moderación (`POST /api/llm/moderation/v1/decisions`).
- **Decisión:** **solo reportes humanos** en el MVP; moderación automática con `tpi-llm` en fase 2.
- **Alternativas consideradas:**
  - A. Solo reportes humanos. **Elegida.**
  - B. Además, una decisión previa de `tpi-llm` antes de publicar.
- **Consecuencias:** menos dependencias en el MVP. La integración con `tpi-llm` queda documentada como futura ([INTEGRACIONES.md](INTEGRACIONES.md#integraciones-futuras-fuera-del-mvp)).

## D8. Permisos de GESTOR y PROFESSOR_READ_ONLY

- **Estado:** Aceptada.
- **Contexto:** `tpi-course` define en la cohorte los roles GESTOR y PROFESSOR_READ_ONLY, que la propuesta no contemplaba.
- **Decisión:** **GESTOR** (de plataforma o de cohorte) = profesor de la cohorte. **PROFESSOR_READ_ONLY** = lee, responde y vota; no modera ni pone el sello docente.
- **Alternativas consideradas:** no se evaluaron otras; se aceptó la propuesta por defecto.
- **Consecuencias:** matriz de permisos actualizada ([ARQUITECTURA.md](ARQUITECTURA.md#62-matriz-de-permisos-d8)).
  La regla de contenido oculto de HU-C6.2: un hilo oculto lo abren solo los moderadores vigentes y los docentes
  (`PostVisibilityService.seesHiddenContent`); su autor ya no (HU-C6.2-T15). No aparece en ningún listado del
  feed, para nadie (`PostVisibilitySql.HIDDEN_RULE`), y no cuenta en el uso de sus tags. Una respuesta o un
  comentario ocultos siguen mostrándole el texto a su autor.

## D9. `CHALLENGE_ABORTED` no habilita resoluciones

- **Estado:** Aceptada.
- **Contexto:** no se sabe si, después de un abort, el alumno puede volver a intentar el desafío.
- **Decisión:** **`CHALLENGE_ABORTED` no habilita** ver resoluciones, hasta que engine-challenge confirme si se puede reintentar.
- **Alternativas consideradas:** contar el abort como cierre. Descartado: si el alumno puede reintentar, ver la resolución sería copiar.
- **Consecuencias:** se revisa cuando g09 responda (P7).
- **Confirmación (2026-10-20):** g09 confirmó que, después de un abort, el alumno puede abrir otro intento si le queda cupo (los abortos cuentan como intento usado). La decisión se mantiene y [D18](#d18-resoluciones-visibles-cuando-ya-nadie-puede-entregar) la incorpora.

## D10. Flyway: un único V1 hasta el primer despliegue compartido

- **Estado:** Aceptada.
- **Contexto:** el modelo va a cambiar mucho al principio del desarrollo.
- **Decisión:** **un único `V1` que se recrea** hasta el primer despliegue en mesh o en el servidor. Después, migraciones incrementales `V2`, `V3`, etc.
- **Alternativas consideradas:** migraciones incrementales desde el primer día.
- **Consecuencias:** agilidad al principio sin romper ambientes compartidos. Hay que congelar `V1` antes de la primera subida compartida.
- **Actualización (2026-10-22):** `V1` y `V2` están congelados. Desde entonces el esquema cambia solo con migraciones nuevas: `V3` (cierres solo por `CHALLENGE_COMPLETED`). Las menciones de abajo a "editar el V1 en el lugar" (D17, D18) quedan como historia.
- **Actualización (2026-10-23, HU-C9.1-T3):** quedan congeladas todas las migraciones mergeadas en `develop` (`V1`–`V4` y `V8`), y toda migración nueva se congela en el mismo PR que la agrega. `FrozenMigrationsTest` compara cada archivo con su SHA-256 en `src/test/resources/db/frozen-migrations.sha256` y rompe el build si una migración congelada se edita, se renombra o se borra, o si aparece una sin congelar. Un cambio de esquema siempre es una migración nueva; las líneas del manifiesto solo se agregan.

## D11. Convenciones de la plataforma

- **Estado:** Aceptada.
- **Contexto:** la propuesta no definía varias convenciones y algunas no coincidían con el resto de los servicios.
- **Decisión:** Spring Boot 4.0.x, paquetes por feature, errores RFC 9457, outbox + `processed_events`, auditoría solo local, `community.events` con 4 eventos.
- **Alternativas consideradas:** no se evaluaron otras: es lo que hace el resto de la plataforma.
- **Consecuencias:** tabla completa en [ARQUITECTURA.md](ARQUITECTURA.md#9-convenciones-técnicas).

## D12. Todo el MVP en el Sprint 03, con MoSCoW

- **Estado:** Aceptada.
- **Contexto:** la estimación inicial era de unos 137 SP y la recomendación fue repartirlo en dos sprints. G08 cerró 94 SP en el Sprint 2.
- **Decisión:** **todo el MVP entra en el Sprint 03**, salvo la moderación automática con LLM y lo marcado Won't. Priorizado con MoSCoW: Must 116 SP, Should 22 SP, Could 7 SP.
- **Alternativas consideradas:**
  - A. Dos sprints: Sprint 3 con ~93 SP y Sprint 4 con lo que depende de otros equipos.
  - B. Todo en el Sprint 03 con regla de corte por prioridad. **Elegida.**
- **Consecuencias:** si el sprint se atrasa, se recortan primero las Could y después las Should. Plan en [PLAN-SPRINT-03.md](PLAN-SPRINT-03.md).

## D13. Historias de punta a punta, tareas por capa

- **Estado:** Aceptada.
- **Contexto:** el primer desglose separaba el frontend en una épica aparte.
- **Decisión:** **historias de punta a punta** (front, back y base). Las tareas se separan por capa. Lo que no tiene pantalla va en historias `habilitador`.
- **Alternativas consideradas:** historias por capa (backend por un lado, Angular por otro).
- **Consecuencias:** cada HU entrega algo usable y demostrable; los problemas de integración aparecen dentro de la misma HU. Se trabaja en parejas backend + frontend.

## D14. Pedidos a otros equipos agrupados en HU-C0.0

- **Estado:** Aceptada.
- **Contexto:** los pedidos a otros equipos estaban repartidos como tareas sueltas en distintas historias.
- **Decisión:** **todos en una historia propia, HU-C0.0**, con una tarea `bloqueante` por equipo, abiertas el día 1.
- **Alternativas consideradas:** dejar cada pedido dentro de la historia que bloquea.
- **Consecuencias:** las dependencias externas se ven desde el primer día. Lista en [PLAN-SPRINT-03.md](PLAN-SPRINT-03.md#4-pendientes-con-otros-equipos).

## D15. Etiqueta `community` y prefijo `C` en Taiga

- **Estado:** Aceptada.
- **Contexto:** G08 comparte el mismo proyecto de Taiga y la etiqueta `g08` con el trabajo del sandbox.
- **Decisión:** **etiqueta `community`** en toda épica, HU y tarea, además de `g08`. Identificadores con prefijo `C` (`G08 - EPCn`, `G08 — HU-Cn.m`, `HU-Cn.m-Tk`).
- **Alternativas consideradas:** no se evaluaron otras.
- **Consecuencias:** las historias de la comunidad no chocan con las HU-1.x … HU-9.x del sandbox. La etiqueta `community` hay que crearla en Taiga.

## D16. UI kit como marco único y auditoría de UI como DoD

- **Estado:** Aceptada.
- **Contexto:** el front de la plataforma está en un proceso de unificación de UI con el UI kit `@2026-p4-fe/ui`, un harness que bloquea y la herramienta `ui-review`.
- **Decisión:** **UI kit `@2026-p4-fe/ui` como marco único** (componentes `generic-*` y tokens). Nunca un componente propio ni controles nativos: lo que falta se pide con `npm run ui-kit:issue` (HU-C0.0-T7) y se marca `ui-kit#N`. **La auditoría `ui-review` es Definition of Done de toda tarea de front**, junto con el harness `lint:all` en verde.
- **Alternativas consideradas:** componer en la feature los componentes que faltan. Descartado: contradice la regla del front ("nunca un componente propio").
- **Consecuencias:** dependencia del equipo del UI kit para el input de tags, el editor Markdown, el estado «presionado» del voto y el resaltado de sintaxis; mientras tanto se usan alternativas con piezas del kit marcadas `ui-kit#N`. Detalle en [FRONTEND.md](FRONTEND.md).

## D17. Integridad del esquema V1 (revisión de #6)

- **Estado:** Aceptada.
- **Contexto:** la revisión del V1 ya mergeado detectó huecos de integridad y decisiones implícitas que conviene dejar escritas.
- **Decisión:**
  - **Contadores desnormalizados** (`score`, `upvotes_count`, `downvotes_count`, `answers_count`, `views_count`, `usage_count`): los mantiene la aplicación en la misma transacción que la escritura que los cambia (`UPDATE ... SET x = x + :delta`). Sin triggers.
  - **Una sola designación vigente de alumno moderador por cohorte:** la valida el servicio. `idx_active_cohort_moderators` no es único, porque una designación vencida pero no revocada no se puede excluir en el predicado de un índice (`now()` no es inmutable).
  - **`challenge_closures` sin FK a `cohort_communities`:** la comunidad de la cohorte se crea de forma perezosa en el primer acceso, así que el evento de cierre puede llegar antes de que exista la fila.
  - **FKs compuestas en `post_comments`:** `(post_id, cohort_id)` hacia `posts` y `(answer_id, post_id)` hacia `post_answers`, para que un comentario pertenezca al mismo post que su respuesta y lleve la cohorte del post. Con `answer_id` nulo no se chequea.
  - **CHECKs sobre los conjuntos cerrados** de estados y tipos (`status`, `post_type`, `target_type`, `reason`, `source_event_type`). No se agregan para `action` ni `moderator_system_role`, cuyos conjuntos no son cerrados.
- **Alternativas consideradas:**
  - Triggers para los contadores. Descartado: lógica oculta en la base y más difícil de testear.
  - `UNIQUE` parcial más un job que revoque al vencer. Descartado: ese job no existe.
- **Consecuencias:** el V1 se edita en el lugar, según D10. Quien tenga una base local creada con el V1 anterior debe recrearla (`docker compose down -v`).

## D18. Resoluciones visibles cuando ya nadie puede entregar

- **Estado:** Aceptada (2026-10-20). Reemplaza a D6.
- **Contexto:** `tpi-engine-challenge` (g09) respondió el 2026-10-20 las consultas de HU-C0.0-T5. Su respuesta deja sin sustento los pasos 1 y 2 de D6:
  - `CHALLENGE_COMPLETED` cierra un intento, pero no las oportunidades del alumno. Si le queda cupo (intento inicial más reintentos configurados), puede abrir otro.
  - `ATTEMPT_EXPIRED` es una notificación operativa, no un cierre. Según `on_time_limit`, el intento puede seguir abierto o pasar a entrega o corrección, y el evento puede llegar después de que el intento cambió de estado.
  - Un intento sin timer ni `due_date` tiene `expires_at = null` y no se cierra nunca solo, ni siquiera cuando termina la ventana de apertura de Roadmap.
  - Una entrega tardía rechazada (`late_policy = REJECT`) genera `CHALLENGE_ABORTED` con motivo `EXPIRED` y causa `LATE_DELIVERY_REJECTED`, no `ATTEMPT_EXPIRED`.
  - `id_course` en `CHALLENGE_COMPLETED`, `CHALLENGE_ABORTED` y `ATTEMPT_EXPIRED` es el `course_cohort_id` del intento.

  Con D6, un alumno con cupo restante podía ver las resoluciones de otros y usarlas en su intento siguiente. Liberar solo por fecha tampoco alcanza: un intento abierto antes del cierre de la ventana puede seguir en curso.
- **Decisión:** las resoluciones de un desafío se ven en la cohorte **cuando ya nadie puede entregar**:
  1. **Liberación del desafío en la cohorte:** cuando se cumplen las dos condiciones siguientes. La liberación se guarda en `challenge_releases (cohort_id, challenge_id, released_at)` y es definitiva: después no se vuelve a consultar ni a Roadmap ni a Engine para ese par.
     - Pasó el `until` de la ventana de apertura del desafío en la cohorte, informado por `tpi-roadmap`. Roadmap resuelve internamente las restricciones (comisiones, combinaciones `ANY` y `GROUP`, excepciones o prórrogas por alumno) y devuelve una ventana ya resuelta para la cohorte: su `until` es el momento desde el cual nadie de la cohorte puede abrir un intento. La comunidad no agrega ni compara fechas por comisión. Con `until` nulo (la apertura no cierra para alguien), este paso no se cumple.
     - `tpi-engine-challenge` informa que no queda ningún intento abierto de ese desafío en la cohorte. `open-count` acepta el filtro `challenge_id` (tpi-engine-challenge#341, PR #354) y la comunidad lo envía siempre.
  2. **Archivo de la cohorte:** al archivarse (`READ_ONLY`) se ven todas, sin condiciones. Solo el archivo que decide `tpi-course` (`COURSE_COHORT_ARCHIVED`, el fin real de la cohorte) registra las liberaciones; el archivo manual del admin (`PATCH /admin/communities/{cohortId}/status`) es reversible: muestra todo mientras la comunidad está `READ_ONLY`, pero no escribe `challenge_releases` ni manda el aviso, así que al reactivarla vuelve a regir D18 (2026-11-12). Si `COURSE_COHORT_ARCHIVED` llega mientras la comunidad sigue archivada por el admin, ese archivo sí registra las liberaciones y manda el aviso: `cohort_communities.archived_by_admin` (V23) lo distingue de una comunidad ya archivada por `tpi-course` o provista como `READ_ONLY`, que siguen sin reanunciar (2026-11-15).

  Además:
  - **El autor, los docentes y el staff** ven la resolución siempre.
  - **Fail-closed:** si Roadmap o Engine no responden (timeout, 5xx o 403), la resolución no se muestra y la consulta se repite más tarde. Nunca se libera por error.
  - **Eventos:** los de `challenges.events` no habilitan nada por sí solos. Sirven para volver a consultar el estado de liberación antes de que venza la caché.
  - **Publicar:** un alumno puede publicar una resolución después de su propio `CHALLENGE_COMPLETED` (fila en `challenge_closures`). Hasta la liberación solo la ven él, los docentes y el staff, y la UI se lo avisa al publicar. `ATTEMPT_EXPIRED` ya no habilita publicar.
  - **D9 se mantiene:** `CHALLENGE_ABORTED` no habilita ni ver ni publicar.
  - **Aviso de liberación (#206, 2026-10-30):** `COMMUNITY_CHALLENGE_RESOLUTIONS_RELEASED` anuncia la liberación global o el archivo de la cohorte por `tpi-course` (no el archivo manual del admin) a quienes tienen `CHALLENGE_COMPLETED` del desafío/cohorte/organización. No modifica D18, no otorga acceso individual y se registra atómicamente con la liberación, una sola vez.
  - **Invalidación de la caché:** `ATTEMPT_EXPIRED` y `CHALLENGE_ABORTED` solo invalidan la caché de evaluación de liberación del par `(cohorte, desafío)`: cambian los intentos abiertos en el Engine, pero no registran cierre ni habilitan nada.
- **Alternativas consideradas:**
  - A. Sumar un paso por alumno: verlas apenas el alumno no tiene intentos abiertos y agotó su cupo. A favor: quien agotó su cupo no espera el cierre. En contra: requiere un endpoint por alumno que Engine no tiene y estado por alumno en la comunidad. No se incorpora: el equipo mantiene la liberación global por cohorte; un alumno habilitado podría compartir las soluciones con compañeros que aún pueden entregar (ratificado por el equipo, 2026-10-30).
  - B. Liberar por desafío y cohorte, más el archivo. **Elegida.**
  - C. Calcular el cupo en la comunidad a partir de los eventos. Descartada: el cupo depende de la configuración de Engine y de los abortos y anulaciones, y habría que duplicar esa lógica.
  - D. Mantener D6. Descartada: deja ver resoluciones con intentos pendientes.
- **Consecuencias:**
  - **Dependencias:**
    - `tpi-roadmap`: endpoint de ventana ([tpi-roadmap#269](https://github.com/2026-P4-BE/tpi-roadmap/issues/269)), scope sugerido `roadmap.restrictions.read`.
    - `tpi-engine-challenge`: `GET .../courses/{courseId}/attempts/open-count` con el scope `attempts.open.read` ya está disponible (tpi-engine-challenge#151, derivado de #125) y el scope ya figura en los `needs` de `community-service` (`tpi-system-compose#234`). El filtro opcional `challenge_id` y la regla de que los intentos anulados y los rechazados por entrega tardía no cuentan como abiertos ya están entregados (tpi-engine-challenge#341, PR #354).
    - `roadmap.restrictions.read` está en los `offers` de `tpi-roadmap` y en los `needs` de `community-service`; falta actualizar el grant del cliente en la plataforma.
  - **Mientras no exista el endpoint de Roadmap** (o el scope no esté habilitado), las resoluciones solo se liberan al archivar la cohorte.
  - **Un intento abandonado sin timer ni `due_date`** demora la liberación de toda la cohorte hasta que el alumno entregue, un docente anule el intento o se archive la cohorte. Se recomienda a la cátedra que los desafíos con resoluciones en la comunidad tengan timer o `due_date`.
  - **Implementación:** la regla de visibilidad vive en dos lugares que cambian juntos: `PostVisibilitySql.RESOLUTION_RULE` (feed, en SQL) y `PostVisibilityService` (hilo). `challenge_releases` entró en `V2` y el CHECK de `challenge_closures.source_event_type` quedó restringido a `CHALLENGE_COMPLETED` en `V3` (ajusta D17).
  - **Documentación a alinear:** [ARQUITECTURA.md](ARQUITECTURA.md#8-visibilidad-de-resoluciones-de-desafíos-d9-d18) §8, [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md) (`id_course` confirmado y el rol de cada evento) e [INTEGRACIONES.md](INTEGRACIONES.md).

## D19. Notas del agente (`@agente`) en los foros

- **Estado:** Propuesta (2026-10-23). El contrato de eventos lo propuso `tpi-llm` (Tema 07, G03) el 2026-10-22 y se cierra con ellos antes de publicarlo en su AsyncAPI 9.11.0.
- **Contexto:** `tpi-llm` ya responde `@agente` en el chat con RAG sobre el material del curso, con un switch por curso (apagado por defecto), cuota y freno de bucles. Pidió llevarlo a los foros por eventos, sin HTTP entre servicios. El PLAN-SPRINT-03 dejaba la IA fuera del MVP.
- **Decisión:** un post, una respuesta o un comentario que menciona `@agente` crea una **nota del agente** en el hilo:
  1. En la misma transacción que guarda el mensaje se crea la nota `PENDING` en `post_agent_notes` (V4) y se escribe `COMMUNITY_AGENT_MENTIONED` en el outbox, por `community.events` y con key `request_id` (el id de la nota).
  2. `tpi-llm` contesta siempre con `AGENT_MENTION_RESOLVED` en `llm.events`. La comunidad aplica solo `source: COMMUNITY` y los `request_id` de notas propias, marca el evento procesado y completa la nota en una sola transacción.
  3. La nota pasa a `READY`, `BLOCKED`, `DISCARDED`, `LIMITED` o `FAILED` según el `status` del evento, y el hilo la muestra en `agent_notes` y en `GET /posts/{postId}/agent-notes`.

  Reglas:
  - **La nota no es una respuesta:** no se vota, no se acepta, no cuenta en `answers_count` y no saca al post de "sin responder". Por eso va en una tabla aparte.
  - **Disparan** los mensajes nuevos y las ediciones que agregan una mención que antes no estaba. La detección no distingue mayúsculas, exige límite de palabra e ignora el código.
  - **No disparan** los posts `CHALLENGE_RESOLUTION` (el agente no puede dar la solución del desafío), los hilos `LOCKED`, `CLOSED` u `HIDDEN` ni una comunidad de solo lectura.
  - **Límites:** una nota `PENDING` por mensaje y hasta 3 notas por usuario y por hilo en una hora (`app.agent-notes.max-per-user-thread-hour`). La nota se inserta con `ON CONFLICT DO NOTHING` sobre `uq_agent_notes_one_pending`: si dos pedidos llegan a la vez sobre el mismo mensaje, el segundo espera al primero y no hace nada, y el mensaje se guarda igual. Un `exists` seguido de un `INSERT` no alcanzaba: la violación del índice abortaba la transacción del mensaje. El límite por usuario sigue siendo un conteo previo; en una carrera se puede pasar por una nota, pero nunca se pierde el mensaje.
  - **Al llegar al límite:** la mención no desaparece. El servicio guarda una nota `LIMITED` con `is_rate_limited = true` (columna de V18, un índice único parcial `uq_agent_notes_one_rate_limited` la limita a una por mensaje), no publica `COMMUNITY_AGENT_MENTIONED` y el hilo la devuelve con `rate_limited: true`; el front la muestra con el aviso de `LIMITED`. Esas notas **no cuentan** para el límite, o un usuario que insiste quedaría bloqueado para siempre. Las `LIMITED` que decide llm-service (`QUOTA_EXCEEDED`, `LOOP_SUSPECTED`) siguen con `rate_limited: false` y siguen contando.
  - **Sin respuesta:** una nota que sigue `PENDING` después de `app.agent-notes.pending-timeout` (10 minutos) pasa a `FAILED`. Lo hace `AgentNoteExpirationJob` cada minuto, con un único `UPDATE` que es seguro con varias réplicas. Así el hilo no queda esperando para siempre si llm-service está caído o se perdió el evento, y el mensaje puede volver a llamar al agente. Una respuesta que llega después del vencimiento se ignora, como cualquier respuesta para una nota ya completada.
  - **Respuesta tardía:** si llega con el hilo cerrado, bloqueado u oculto, se guarda igual y se aplica el enmascarado normal.
  - **Contenido no confiable:** `reply_markdown` lo genera un modelo y se guarda y se sirve tal cual. El front lo dibuja como markdown sanitizado, sin HTML crudo ([FRONTEND.md](FRONTEND.md) §7.2). El texto del mensaje y el del padre los escribe cualquier alumno y llegan al prompt: la defensa contra la inyección de instrucciones es de `tpi-llm`, y falta confirmarlo con ellos.
  - **Enmascarado:** el mismo de las respuestas. Si el mensaje que llamó al agente se oculta o se borra, la nota también.
  - **D7 se mantiene:** la moderación sigue siendo humana. Las notas se ocultan, se restauran y se reportan como cualquier contenido (`AGENT_NOTE`), sin aviso al autor porque no lo tienen.
- **Alternativas consideradas:**
  - A. Guardar la nota como una respuesta más. Descartada: choca con aceptar, votos, el orden de respuestas, `answers_count` y la pestaña "sin responder".
  - B. Llamar a `tpi-llm` por HTTP al publicar. Descartada: ata la escritura a la latencia del modelo, y `tpi-llm` pidió eventos.
  - C. Tabla aparte y eventos con outbox. **Elegida.**
- **Consecuencias:**
  - **Ajusta D3 y D11:** `community.events` suma un quinto evento, `COMMUNITY_AGENT_MENTIONED`. Es el único sin destinatario, así que su key es `request_id` y no `recipient_user_id`. `tpi-notifications` descarta los tipos que no conoce como `unsupported_type`; hay que confirmarlo con ellos.
  - **Consumo nuevo:** `llm.events`, grupo `community-service-llm`, producer `tema-07-llm-service`. Un payload inválido va a `llm.events.DLT`.
  - **Privacidad:** el texto del mensaje y el del padre van al modelo. La ayuda del foro tiene que decirlo ([FRONTEND.md](FRONTEND.md) §7.2).
  - **Textos de cada estado (definidos por la comunidad):** llm-service solo manda texto con `ANSWERED` (la respuesta) y con `NO_SOURCE` (su abstención); en el resto de los estados el texto lo pone la comunidad y no explica el motivo técnico. La tabla completa, incluidos la espera larga y la nota oculta, está en [FRONTEND.md](FRONTEND.md) §7.2:
    - `PENDING`: "El agente está buscando en el material del curso…"
    - `BLOCKED`: "El agente no puede responder esta consulta. Probá reformularla o consultá a tu docente."
    - `DISCARDED`: "El agente no está disponible en este curso." (solo para quien lo mencionó y los docentes)
    - `LIMITED`: "El agente alcanzó su límite por ahora. Probá de nuevo más tarde."
    - `FAILED`: "El agente no pudo responder en este momento. Probá de nuevo más tarde."
  - **Contrato con `tpi-llm`:** ya implementado de su lado ([tpi-llm#276](https://github.com/2026-P4-BE/tpi-llm/pull/276), AsyncAPI 9.11.1) con los mismos campos, topes y estados. Queda por confirmar con ellos el límite de 3 notas por usuario y por hilo en una hora.

## D20. Gestión administrativa de comunidades de cohortes (#216)

- **Estado:** Aceptada (2026-10-29).
- **Contexto:** Se requiere brindar a los administradores de la plataforma herramientas de gestión y monitoreo centralizado de comunidades de cohortes correspondientes a su organización. Esto incluye listado con contadores de actividad agregados, vista de detalle con métricas de salud (porcentaje de dudas resueltas, respuestas validadas por docentes, mediana de primer tiempo de respuesta), archivado/reactivación con justificación obligatoria y reaprovisionamiento bajo demanda contra `tpi-course`.
- **Decisión:**
  1. **Endpoints privados:** Se exponen bajo el prefijo privado `${app.api.private-path:/api/community}/admin/communities`, protegidos a nivel método con `@PreAuthorize("hasRole('ADMIN')")`.
  2. **Aislamiento por organización:** Las peticiones deben pertenecer a la misma organización del administrador. Solicitudes que intenten operar sobre comunidades de otra organización devuelven 404 (Resource not found), preservando la seguridad multi-tenant.
  3. **Barrera de solo lectura:** Las rutas administrativas (`/api/community/admin/**`) quedan excluidas del interceptor `CommunityReadOnlyInterceptor` para permitir explícitamente la reactivación y el reaprovisionamiento de comunidades que se encuentren en estado `READ_ONLY`.
  4. **Listado con contadores en lote:** `GET /admin/communities` calcula en lote y en una única consulta por recurso (`posts`, `questions`, `unanswered_questions`, `open_reports`, `active_participants_7d`) evitando el problema N+1. Soporta paginación, ordenamiento por nombre/estado/creación y búsqueda insensible a mayúsculas/minúsculas.
  5. **Auditoría obligatoria de moderación:** Los cambios de estado (`ARCHIVE_COMMUNITY`, `REACTIVATE_COMMUNITY`) y sincronizaciones (`REPROVISION_COMMUNITY`) se registran indefectiblemente en `moderation_audit_logs` con `target_type: COMMUNITY`, identificando al usuario administrador y guardando los estados previo y posterior en `before_state` y `after_state`.
  6. **Migración Flyway V15:** Se introduce la migración `V15__add_community_to_moderation_audit_target_type.sql` para incorporar `'COMMUNITY'` al check constraint `ck_moderation_audit_target_type` y las nuevas acciones administrativas a `ck_moderation_audit_action`.
  7. **Comportamiento transaccional en lecturas:** La consulta de detalle (`GET /admin/communities/{cohortId}`) se ejecuta bajo una transacción de lectura/escritura (`@Transactional`) en lugar de `readOnly = true`. Esto permite que el aprovisionamiento bajo demanda (`CohortCommunityService.ensureProvisioned`) inserte la entidad en PostgreSQL cuando la cohorte aún no fue visitada o persistida localmente, evitando fallos transaccionales de solo lectura.

## D21. Aislamiento multi-tenant por defecto y restricción de auto-aceptación de respuestas

- **Estado:** Aceptada (2026-11-22).
- **Contexto:** La auditoría de calidad y seguridad basada en la guía `aulaquest-qa` detectó:
  1. `app.multi-org.mode` configurado en `off` por defecto, permitiendo que si no se define la variable de entorno, `OrganizationPolicy.requirePersonOwns` no bloquee peticiones hacia recursos pertenecientes a otras organizaciones.
  2. Ausencia de validación en `AnswerAcceptance.java`, permitiendo que el autor de una pregunta acepte su propia respuesta (`is_accepted=true`), lo cual distorsiona el ranking y las métricas de participación comunitaria en el flujo A6.
- **Decisión:**
  1. **Aislamiento multi-tenant estricto por defecto:** Se establece `app.multi-org.mode=${MULTI_ORG_MODE:on}` en `application.properties`. Cualquier intento de acceso cross-organization es rechazado con HTTP 404 (`Resource not found`), preservando el aislamiento entre instituciones.
  2. **Prohibición de auto-aceptación:** Se prohíbe que el autor de una pregunta marque como aceptada una respuesta creada por él mismo. La violación es rechazada con HTTP 422 (`UNPROCESSABLE_CONTENT`), tipo `https://tpi.utn.frc/errors/self-acceptance` y código estable `COMMUNITY_SELF_ACCEPTANCE`, tanto en la pre-validación de servicio como dentro de la transacción bajo bloqueo pesimista `findByIdForUpdate`.
- **Consecuencias:** Se eliminan riesgos de filtración cross-organization y se protege la integridad académica y gamificación de la plataforma. Se añaden tests unitarios, de regresión y de integración en `AnswerGuardsTest`, `AnswerControllerTest` y `OrganizationPolicyTest`.

---

## Nota: corrección de la vigencia de alumnos moderadores

La propuesta original consideraba vigente una asignación de moderador con `revoked_at IS NULL` y `expires_at > now()`. Con esa condición, una asignación sin vencimiento (`expires_at IS NULL`) nunca quedaba vigente.

**Regla corregida:** una asignación está vigente si `revoked_at IS NULL` **y** (`expires_at IS NULL` **o** `expires_at > now()`). Ver [ARQUITECTURA.md](ARQUITECTURA.md#41-cohorte-y-moderadores).
