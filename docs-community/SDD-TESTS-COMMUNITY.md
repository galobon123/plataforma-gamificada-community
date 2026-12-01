# SDD — Estrategia de pruebas de `community-service`

**Estado:** estrategia operativa y matriz de cobertura estática
**Fecha:** 2026-10-28
**Rama:** `feature/community-tests-documentation`

> Esta documentación se basa en el código actual, `docs-community/DECISIONES.md`, `docs-community/CONTRATOS-EVENTOS.md`, `docs/KAFKA-EVENT-CONTRACTS.md`, `pom.xml` y `src/test/**`. En esta iniciativa solo se ejecuta `git diff --check`; no se ejecutan Maven, builds, Docker ni tests locales.

## 1. Objetivo y alcance

Proteger reglas de dominio, autorización, visibilidad, persistencia, migraciones, contratos HTTP/JSON, eventos Kafka, outbox, integraciones externas, configuración y calidad arquitectónica. La cobertura no se persigue como porcentaje aislado: cada test debe proteger un comportamiento observable y tener una razón clara de existir.

## 2. Arquitectura bajo prueba

El servicio Spring Boot expone controllers REST, coordina servicios de aplicación/dominio, persiste con JPA/PostgreSQL y Flyway, consume y publica Kafka, consulta users/course/challenges/roadmap por HTTP y usa almacenamiento S3/Garage para adjuntos. La seguridad propaga `GatewayPrincipal` y deriva `UserIdentity`.

Las unitarias aíslan colaboradores; PostgreSQL, Kafka, LocalStack y HTTP externo se reservan para integración/sistema explícitos.

## 3. Capas

### Unitarias

`src/test/java/**/**/*Test.java`: servicios con Mockito, dominio, validadores, mapeos, permisos, errores, normalizadores y límites. No requieren infraestructura externa.

### Integración y sistema

`*IT.java`: repositorios JPA, migraciones, Testcontainers, storage, endpoints completos, transacciones, Kafka e integraciones HTTP controladas.

### Migraciones

`src/test/resources/db/frozen-migrations.sha256` y pruebas Flyway verifican que una migración mergeada no se edite. Un cambio de esquema requiere migración nueva y actualización del manifiesto.

### Mensajería

Las suites Kafka verifican envelope, productor, versión, payload, outbox, deduplicación, redelivery y DLT según `docs-community/CONTRATOS-EVENTOS.md`.

## 4. Convenciones

- `SomethingTest.java` para pruebas rápidas; `SomethingIT.java` para integración/sistema.
- Nombres que describen comportamiento: `returnsEmpty...`, `rejects...`, `delegates...`, `maps...`, `propagates...`.
- JUnit 5, AssertJ y Mockito, respetando el estilo existente.
- Datos deterministas: UUIDs locales y fechas ISO explícitas; `Clock.fixed` para tiempo.
- Fixtures/helpers solo cuando mejoran la legibilidad.
- No usar sleeps, reloj real, red real ni datos aleatorios no controlados.

## 5. Fixtures y datos

Construir entidades con constructores/setters existentes, comparar records completos cuando representan contratos, mockear colaboradores y no lógica propia, aislar estado mutable por test y usar fixtures JSON de `src/test/resources/contracts`. No compartir entidades mutables entre tests.

## 6. Matriz por módulo

| Módulo | Componente | Tipo | Cubierto | Pendiente |
|---|---|---|---|---|
| posts | `PostSupplementalDataService` | unitario | tags vacíos/múltiples/orden/IDs/límites; attachments eliminados/vacíos/múltiples/campos/errores; agent notes por rol, null, identidad y errores; aislamiento | ejecución dinámica autorizada |
| posts | feed, posts, answers, comments, votos | unitario + IT | filtros, visibilidad, membresía, edición, eliminación, respuestas y votos; `QuestionController` conserva request/principal y delega creación; `CommentController` resuelve autor y devuelve `201`/`204`; `FeedController` conserva filtros y defaults; validación docente preserva target y flags | revisar JaCoCo y mutantes |
| moderation | acciones, reportes, auditoría, revisiones | unitario + endpoint IT | permisos, estados, acciones, errores y contratos; `ModerationActionApplier` cubre las ocho acciones (`HIDE`, `RESTORE`, `DUPLICATE`, `FEATURE`, `CLOSE`, `REOPEN`, `LOCK`, `UNLOCK`), auditoría, reportes, notificaciones y propagación de fallos sin efectos posteriores | ejecución dinámica autorizada |
| agentnotes | query/request/resolution/endpoints | unitario + IT | menciones, masking, estados y expiración; mapeo completo de contextos, persistencia de resoluciones limitadas y deduplicación | contrato D19 final con tpi-llm |
| cohorts | comunidad, permisos, membresías, moderadores | unitario + endpoint IT | roles, read-only, archivado y expiración; `CohortController` delega comunidad y vista `/me` con identidad exacta | concurrencia/persistencia adicional |
| challenges | release/resolution/closure | unitario + IT | ventanas, estados, fechas, fallos externos, conteo fresco no cacheado y límites de intentos abiertos cero/negativos/ausentes, además de token inválido | catálogo real |
| integraciones HTTP | users/course/challenges/roadmap | unitario + sistema controlado | tokens por audiencia y scope, cache aislada por clave, expiración, errores HTTP, bodies vacíos y contratos de perfiles/lotes | ambientes externos reales |
| attachments | upload, metadata, Garage/S3 | unitario + LocalStack IT | límites, URLs, confirmación y cleanup | bucket compartido fuera del repo |
| forums/tags | normalización y endpoints | unitario + IT | Unicode, whitespace, unicidad y archivado; `TagController` delega prefijo opcional y preserva respuestas vacías; `ForumController` conserva request/identidad y responde `201` al crear | filtros adicionales |
| Kafka/outbox | envelope, consumers, relay, dedup | unitario + IT | contratos, idempotencia, DLT y reintentos | topics del ambiente compartido |
| shared | errores, seguridad y configuración | unitario + slice/IT | Problem Details, gateway, JWKS, perfiles y guards; `JwksStatusController` expone el estado completo con claves estables; JWKS trata body vacío como documento válido sin claves y conserva el estado previo ante errores HTTP o JSON malformado | gates dinámicos |
| stats | servicios, repository y controllers de cohort metrics | unitario + IT | comunidad inexistente, autorización de docente, docente de solo lectura y `GESTOR` de plataforma en stats (summary admite a cualquier miembro), ventana fija de 7 días, `NO_DATA`, umbral de muestra, propagación de errores, payload completo, status `200` y acceso anónimo `401`; el repository verifica binding de cohorte/ventanas, reglas de visibilidad, mapeo JDBC con mediana nula/decimal y separación entre métricas staff y resumen público | consultas SQL reales adicionales |

Esta matriz es una guía estática; el estado definitivo requiere CI.

## 7. Seguridad y autorización

Aplicar cuando corresponda matrices para anónimo, autenticado sin membresía, STUDENT, STUDENT_MODERATOR, PROFESSOR, PROFESSOR_READ_ONLY, GESTOR y ADMIN. Verificar status y body de error, comunidad read-only, autor frente a tercero y permisos específicos de `CohortPermission`.

No simular permisos en producción: la fuente es `CohortPermissions` y `DECISIONES.md`.

## 8. Soft delete, ocultamiento y expiración

Distinguir registro activo, soft-deleted, contenido oculto, foro/comunidad archivado y asignaciones/ventanas expiradas. Verificar también que un estado local terminal evite consultas innecesarias, como attachments de un post eliminado.

## 9. JSON y snake_case

Validar `@JsonProperty`, controllers/endpoints, fixtures y Problem Details. Los DTOs son records escritos a mano; no introducir generadores inexistentes ni cambiar nombres Java para resolver nombres wire. Ante discrepancia, documentar fuente de verdad antes de modificar.

## 10. Kafka y eventos

Rige `docs-community/CONTRATOS-EVENTOS.md`. Verificar topic, group, envelope de seis campos, producer, versión, event type, payload snake_case, event_id estable en reintentos, deduplicación, DLT, outbox y ausencia de notificación al propio actor. No corregir contratos solo para hacer pasar un test.

## 11. Errores y Problem Details

Verificar status, type, title, detail, code, params, errors[], retry hints y ausencia de filtrado de valores sensibles. Cubrir diferenciación 404/403/409/413/415/422/502/503. Usar factories de `CommunityException`; no probar constructores privados.

## 12. Límites obligatorios

Priorizar listas vacías/múltiples, orden/paginación, null permitido, límites temporales y de tamaño, Unicode/locales, IDs de otra cohorte, estados eliminados/ocultos/archivados/expirados, dependencias fallidas, reintentos, usuario anónimo y read-only.

## 13. Qué no probar

No crear tests para getters/setters, records sin comportamiento, métodos privados, detalles irrelevantes de Mockito, cobertura artificial, sleeps, red compartida, contratos inventados ni builds como sustituto de tests.

## 14. Evitar fragilidad

Usar datos deterministas, `Clock.fixed`, comparación de objetos completos, no depender del orden de Set, verificar argumentos por valor salvo que la identidad sea el contrato, aislar infraestructura y no depender del orden de ejecución.

## 15. Detectar duplicación

Antes de agregar un test:

1. Buscar clase, método público y comportamiento en todo `src/test/java`.
2. Revisar unitarias y endpoint IT equivalentes.
3. Consultar esta matriz y el historial de la rama.
4. Ampliar asserts existentes si cubren la misma ruta.
5. Agregar un test solo si detecta una falla distinta.

## 16. Limitaciones del entorno

- Esta entrega no ejecuta Maven, builds, Docker ni tests.
- La verificación local disponible es `git diff --check`.
- CI requiere Java 21 y dependencias/servicios declarados.
- Garage, topics y contratos externos pueden no existir localmente.
- `debug.log` puede estar sin trackear y debe permanecer intacto.
- Algunos documentos históricos aparecen con codificación degradada en ciertos shells; evitar reescrituras no relacionadas.

## 17. Riesgos y deuda

- El porcentaje puede ocultar flujos críticos sin mutación detectada.
- Testcontainers puede ser lento o sensible al entorno.
- Kafka y storage dependen de otros repositorios/ambientes.
- Endpoint tests no sustituyen todos los escenarios de persistencia.
- Los conteos de inventario deben actualizarse al cambiar suites.
- Toda diferencia entre docs y código debe quedar explícita.

## 18. Plan priorizado

1. Ejecutar baseline autorizado y clasificar fallos.
2. Generar JaCoCo y mapear líneas críticas.
3. Priorizar autorización, visibilidad, soft delete, moderación y errores.
4. Completar contratos HTTP/JSON y Problem Details.
5. Cubrir repositorios JPA, relaciones y restricciones.
6. Validar outbox, dedup y DLT según contrato.
7. Reforzar migraciones e aislamiento IT.
8. Aplicar mutation testing focalizado.
9. Actualizar matriz y pendientes por lote.

## 19. Checklist de PR

- [ ] Prueba comportamiento observable.
- [ ] No duplica escenario existente.
- [ ] Nombre describe comportamiento.
- [ ] Datos deterministas.
- [ ] Asserts completos y relevantes.
- [ ] Interacciones importantes verificadas.
- [ ] Errores, permisos y límites aplicables cubiertos.
- [ ] IT aislada de base/Kafka/storage/reloj.
- [ ] Contratos coinciden con sus fuentes.
- [ ] Migraciones congeladas no fueron editadas.
- [ ] `git diff --check` pasa.
- [ ] Commit convencional sin atribución de IA.
- [ ] CI ejecuta el gate correcto.

## 20. Relación con archivos reales

- Estrategia: `docs-community/SDD-TESTS-COMMUNITY.md`.
- Decisiones: `docs-community/DECISIONES.md`.
- Eventos: `docs-community/CONTRATOS-EVENTOS.md`, `docs/KAFKA-EVENT-CONTRACTS.md`.
- Arquitectura: `docs-community/ARQUITECTURA.md`.
- Tests: `src/test/java/**`; fixtures: `src/test/resources/**`.
- Migraciones: `src/main/resources/db/migration/**`; hash: `src/test/resources/db/frozen-migrations.sha256`.
- Configuración/gates: `pom.xml`, `.code_quality/**`, `.github/workflows/verify.yml`.
- Producción documentada: `src/main/java/ar/edu/utn/frc/tup/p4/community/**`.

## 21. Estado de esta documentación

El documento describe la estrategia actual, la matriz por módulo, reglas de seguridad/errores/contratos, limitaciones y plan siguiente. Como inventario estático al 2026-10-28, el repositorio contiene 162 archivos `*Test.java` y 55 archivos `*IT.java`; todos los controllers productivos tienen actualmente un test directo correspondiente. Estos conteos deben regenerarse al modificar la suite. No afirma que CI esté verde: la ejecución dinámica queda pendiente de CI o de autorización explícita.
