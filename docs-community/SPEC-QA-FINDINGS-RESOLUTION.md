# Spec-Driven Development (SDD): Resolución de Hallazgos de QA en `community-service`

**Fecha:** 2026-11-22  
**Autor:** Antigravity Agent  
**Rama:** `feature/fix-community-qa-findings`  
**Referencia:** Auditoría de flujos contra `aulaquest-qa`  

---

## 1. Contexto y Objetivos

Durante la ejecución y auditoría de pruebas de QA sobre los flujos del microservicio `community-service` según la guía de pruebas `aulaquest-qa`, se identificaron dos defectos críticos en el backend que comprometen la seguridad y la integridad funcional:

1. **Aislamiento Multi-Tenant No Forzado por Defecto (Seguridad / Crítica):**  
   La propiedad `app.multi-org.mode` se encontraba en `off` por defecto. Cuando un usuario de la organización A intentaba acceder a filas (publicaciones, hilos, adjuntos) pertenecientes a la organización B, el método `OrganizationPolicy.requirePersonOwns` retornaba silenciosamente sin rechazar el acceso cross-organization.
2. **Falta de Validación de Auto-Aceptación de Respuestas (Integridad Académica / Lógica de Negocio):**  
   En el endpoint `POST /api/community/answers/{answerId}/accept`, el servicio `AnswerAcceptance` validaba que el usuario fuera el autor de la pregunta (`requireQuestionAuthor`), pero no validaba que el autor de la respuesta fuera distinto del autor de la pregunta. Esto permitía a un estudiante formular una pregunta, responderse a sí mismo y auto-marcarse su respuesta como aceptada (`is_accepted=true`), afectando las métricas comunitarias, ranking y reputación.

El objetivo de esta iniciativa es resolver ambos hallazgos aplicando la metodología **Spec-Driven Development (SDD)**, garantizando backward-compatibility, consistencia de RFC 9457 Problem Details y cobertura de pruebas unitarias, de integración y regresión.

---

## 2. Especificación de Requerimientos

### 2.1 Requerimiento 1: Aislamiento Multi-Tenant Estricto por Defecto

- **REQ-1.1 (Configuración Segura por Defecto):**  
  En `src/main/resources/application.properties`, el valor por defecto de `app.multi-org.mode` debe ser `on` (`app.multi-org.mode=${MULTI_ORG_MODE:on}`).
- **REQ-1.2 (Comportamiento de `OrganizationPolicy`):**  
  En modo `on`, toda invocación a `OrganizationPolicy.requirePersonOwns(user, resourceOrganizationId)` donde `callerOrganizationId != resourceOrganizationId` debe arrojar `CommunityException.notFound("Resource not found")` (HTTP 404), garantizando que no se filtre la existencia del recurso entre organizaciones.

### 2.2 Requerimiento 2: Prohibición de Auto-Aceptación de Respuestas

- **REQ-2.1 (Contrato de Error RFC 9457):**  
  Se debe incorporar el error de negocio de auto-aceptación:
  - `ErrorTypes.SELF_ACCEPTANCE = "self-acceptance"` (URI: `https://tpi.utn.frc/errors/self-acceptance`).
  - `ErrorCode.COMMUNITY_SELF_ACCEPTANCE`.
  - HTTP Status: `422 Unprocessable Content`.
  - Detalle: `"No es posible aceptar una respuesta propia"`.
- **REQ-2.2 (Guard de Dominio):**  
  En `AnswerGuards`, implementar el método `requireNotOwnAnswer(PostAnswerEntity answer, UserIdentity user)`:
  - Si `user.userId() != null` y coincide con `answer.getAuthorUserId()`, arrojar `CommunityException.selfAcceptance("No es posible aceptar una respuesta propia")`.
- **REQ-2.3 (Validación en `AnswerAcceptance`):**  
  - En `acceptAnswer(UUID answerId, UserIdentity user)`: invocar `AnswerGuards.requireNotOwnAnswer(answer, user)` antes de abrir la transacción de escritura.
  - En `storeAcceptance(UUID answerId, UUID postId, UUID cohortId, UserIdentity user)`: volver a validar `AnswerGuards.requireNotOwnAnswer(targetAnswer, user)` bajo bloqueo pesimista `findByIdForUpdate` para proteger de concurrencia.
- **REQ-2.4 (Contrato OpenAPI):**  
  En `AnswerController.java`, actualizar `@ApiResponses` del endpoint `acceptAnswer` indicando el código `422` ante intentos de auto-aceptación.

---

## 3. Matriz de Casos de Prueba (SDD)

| Componente | Caso | Entrada | Comportamiento Esperado | Tipo de Test |
|---|---|---|---|---|
| `OrganizationPolicy` | Promedio | Usuario org A accede a recurso org A | No lanza excepción (retorna limpio) | Unitario (`OrganizationPolicyTest`) |
| `OrganizationPolicy` | Error Cross-Org | Usuario org A accede a recurso org B con modo `on` | Arroja `CommunityException` HTTP 404 `"Resource not found"` | Unitario (`OrganizationPolicyTest`) |
| `AnswerGuards` | Promedio | Autor de pregunta A != Autor de respuesta B | Pasa validación sin excepciones | Unitario (`AnswerGuardsTest`) |
| `AnswerGuards` | Error Auto-Aceptación | Autor de pregunta A == Autor de respuesta A | Arroja `CommunityException` HTTP 422 `COMMUNITY_SELF_ACCEPTANCE` | Unitario (`AnswerGuardsTest`) |
| `AnswerGuards` | Borde | Autor con ID nulo | No lanza auto-aceptación (falla en chequeo previo de autor) | Unitario (`AnswerGuardsTest`) |
| `AnswerController` | Regresión | `POST /answers/{id}/accept` de respuesta ajena | HTTP 200 OK con `is_accepted = true` | MockMvc Controller Test |
| `AnswerController` | Error | `POST /answers/{id}/accept` de respuesta propia | HTTP 422 Unprocessable Entity con type `self-acceptance` | MockMvc Controller Test |
| `AnswerAcceptance` | Borde Toggle | `POST /answers/{id}/accept` de respuesta ya aceptada | Pasa `is_accepted = false` (desmarcar) | Integración / Servicio |

---

## 4. Plan de Implementación

1. Actualizar `application.properties` para fijar `app.multi-org.mode=${MULTI_ORG_MODE:on}`.
2. Actualizar `ErrorTypes.java` y `ErrorCode.java` para incorporar `SELF_ACCEPTANCE` y `COMMUNITY_SELF_ACCEPTANCE`.
3. Actualizar `CommunityException.java` con el método de fábrica `selfAcceptance(String detail)`.
4. Actualizar `AnswerGuards.java` con `requireNotOwnAnswer`.
5. Actualizar `AnswerAcceptance.java` para aplicar el guard antes y dentro de la transacción de escritura.
6. Actualizar `AnswerController.java` para reflejar la respuesta en OpenAPI.
7. Incorporar y ejecutar los tests unitarios y de controlador correspondientes.
8. Registrar la decisión de arquitectura en `docs-community/DECISIONES.md`.
