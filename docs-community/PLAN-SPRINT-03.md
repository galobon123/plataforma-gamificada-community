# Plan del Sprint 03 de `tpi-community`

Alcance, prioridades, pendientes con otros equipos, riesgos y orden de trabajo del sprint en que se construye el MVP.

Última actualización: 2026-10-22

El detalle de cada historia (descripción, criterios, escenarios y tareas escritas como spec) está en `BacklogSprint3-tpi-community.md`, listo para cargar en Taiga. Las decisiones de planificación son D12 a D16 en [DECISIONES.md](DECISIONES.md).

> **Actualizado 2026-10-20:** [D18](DECISIONES.md#d18-resoluciones-visibles-cuando-ya-nadie-puede-entregar) reemplaza a D6. Las resoluciones se liberan por desafío y cohorte cuando pasó el `until` de la ventana de Roadmap y Engine informa 0 intentos abiertos, o al archivar la cohorte. La comunidad ya no usa el `due_date` del catálogo ni `ATTEMPT_EXPIRED`. Cambian las filas de EPC7 y P5 a P7, y se suman P11 y P12. El resto del plan queda como estaba.

> **Actualizado 2026-10-22:** EPC7 (D18 en el hilo y el feed, `locked_count`, `unlocks_at`, publicación solo tras `CHALLENGE_COMPLETED`) está implementada. P12 se cerró.

---

## 1. Alcance y prioridad (D12)

- **Sprint:** `G08 - Sprint 03`, del 2026-10-12 al 2026-10-25, en el proyecto de Taiga «Plataforma de Aprendizaje Gamificado de Programación».
- **Entra:** todo el MVP descripto en [ARQUITECTURA.md](ARQUITECTURA.md).
- **Queda afuera (Won't):**
  - moderación automática con `tpi-llm`;
  - sugerencias de respuesta con IA, salvo las notas del agente con `@agente`, que suma D19 a pedido de `tpi-llm`;
  - reputación convertida en XP, monedas o insignias;
  - ingesta en los reportes de backoffice;
  - historial de ediciones visible.

| Prioridad | Historias | Story points |
|---|---|---|
| Must | 22 | 116 |
| Should | 7 | 22 |
| Could | 3 | 7 |
| **Total** | **32** | **145** |

**Regla de corte:** si el burndown se atrasa, se sacan primero las Could y después las Should. Las Must no se recortan; si hace falta, se recorta alcance dentro de la HU.

**Capacidad de referencia:** G08 cerró 94 SP en el Sprint 2 (14 días). Al Sprint 03 le quedan 11 días. Aun solo con lo Must (116 SP) el sprint queda exigido.

## 2. Épicas

| Épica | Contenido | SP | Must / Should / Could |
|---|---|---|---|
| EPC0 | Servicio base, acuerdos con otros equipos, esquema, identidad, errores, outbox | 18 | 18 / 0 / 0 |
| EPC1 | Cohorte, acceso, solo lectura, alumnos moderadores | 16 | 11 / 5 / 0 |
| EPC2 | Foros, preguntas, feed y búsqueda, hilo y respuestas, comentarios, edición | 37 | 34 / 3 / 0 |
| EPC3 | Adjuntos en Garage | 10 | 10 / 0 / 0 |
| EPC4 | Votos, respuesta aceptada, sello docente | 10 | 8 / 2 / 0 |
| EPC5 | Autores (nombres; tarjeta con avatar) | 6 | 3 / 0 / 3 |
| EPC6 | Reportes, bandeja, cerrar/bloquear, duplicadas, destacar, auditoría | 22 | 11 / 9 / 2 |
| EPC7 | Resoluciones de desafíos (liberación por Roadmap y Engine, y archivo de la cohorte; D18, antes D6) | 16 | 13 / 3 / 0 |
| EPC8 | Eventos `COMMUNITY_*` | 5 | 5 / 0 / 0 |
| EPC9 | Pruebas de punta a punta | 5 | 3 / 0 / 2 |

## 3. Forma del backlog (D13, D14, D15, D16)

- **Historias de punta a punta** (front, back y base) y **tareas por capa** (`backend`, `frontend`, `base de datos`, `integración`, `testing`, `configuración`).
- **Historias habilitadoras** para lo que no tiene pantalla: HU-C0.0 a HU-C0.3 y HU-C8.1.
- **HU-C0.0 Acuerdos y contratos con otros equipos:** una tarea `bloqueante` por equipo (T1 a T7), que se abren el día 1 (sección 4).
- **Front:** toda tarea de front usa el UI kit `@2026-p4-fe/ui` y cierra con la auditoría `ui-review` y el harness `lint:all` en verde (D16). Los faltantes del kit se piden en HU-C0.0-T7. Detalle en [FRONTEND.md](FRONTEND.md).
- **Tareas escritas como spec** para que las pueda ejecutar una persona o un agente:
  - Contexto;
  - Objetivo;
  - Especificación;
  - Criterios de terminado;
  - Fuera de alcance.
- **En Taiga:** toda épica, HU y tarea lleva `g08` y `community`. Los identificadores usan prefijo `C` (`G08 - EPCn`, `G08 — HU-Cn.m`, `HU-Cn.m-Tk`), así no chocan con las historias del sandbox.

## 4. Pendientes con otros equipos

Todos se gestionan en la **HU-C0.0 Acuerdos y contratos con otros equipos** del backlog (D14). Cada tarea trae qué pedir, el contrato propuesto y qué cuenta como acordado. El detalle técnico de cada integración está en [INTEGRACIONES.md](INTEGRACIONES.md).

| # | Pendiente | Con quién | Tarea | Bloquea |
|---|---|---|---|---|
| P1 | Onboarding, puerto (del 8102 en adelante), allowlist, scopes y credenciales de servicio | Equipo de Identidad / plataforma | HU-C0.0-T1 | Despliegue y llamadas a otros servicios |
| P2 | Número de tema para `producer`. **Resuelto:** es el 14 (`tema-14-community-service`) | Coordinación de la cátedra / plataforma | HU-C0.0-T6 | Nada (cerrado, issue #15) |
| P3 | Alta de `community.events`, listener, triggers, templates, textos y contrato de los 4 payloads | `tpi-notifications` (Tema 11) | HU-C0.0-T3 | Notificaciones |
| P4 | Contrato y scope del mini perfil en lote | `tpi-users` / Identidad | HU-C0.0-T4 | Listados con avatar (hay alternativa temporal) |
| P5 | `due_date` en el catálogo de desafíos. **Cerrado por D18 (2026-10-20):** ya no se necesita; la fecha sale de Roadmap | `tpi-engine-challenge` (g09) | HU-C0.0-T5 | Nada |
| P6 | ¿Se bloquean entregas después de `due_date`? **Respondido (2026-10-20):** depende de la política de entrega tardía; ver D18 | `tpi-engine-challenge` (g09) | HU-C0.0-T5 | Nada |
| P7 | ¿Se puede reintentar después de `CHALLENGE_ABORTED`? ¿`id_course` es siempre la cohorte? **Respondido (2026-10-20):** sí se puede reintentar si queda cupo, e `id_course` es la cohorte (D9, D18) | `tpi-engine-challenge` (g09) | HU-C0.0-T5 | Nada |
| P8 | Bucket `community-attachments`, cuota (propuesta 2 GiB), credencial de Garage, ciclo de vida de `pending/` (1 día) y CORS para `PUT` directo del navegador | Plataforma | HU-C0.0-T2 | Adjuntos en el entorno compartido (el código ya está, falta la infraestructura) |
| P9 | (Opcional) Evento por cambio de rol desde la pestaña de participantes | `tpi-course` (grupo-01) | — | Nada (la caché expira sola) |
| P10 | Componentes que faltan en el UI kit (`npm run ui-kit:issue`): input de tags, editor Markdown, estado «presionado» del voto, resaltado de sintaxis | Equipo del UI kit (2026-P4-FE) | HU-C0.0-T7 | Nada en forma dura: se usa la alternativa con piezas del kit marcada `ui-kit#N` |
| P11 | Endpoint de ventana de apertura de desafíos (`GET /api/roadmap/courses/{courseCohortId}/challenges/{challengeId}/window`) y scope `roadmap.restrictions.read` ([tpi-roadmap#269](https://github.com/2026-P4-BE/tpi-roadmap/issues/269); todavía no desplegado) | `tpi-roadmap` | HU-C7.3-T1 | Liberación de resoluciones antes del archivo (D18) |
| P12 | ~~Filtro opcional `challenge_id` en `open-count` y confirmación de que los intentos anulados y los rechazados por entrega tardía no cuentan como abiertos.~~ **Cerrado (2026-10-22):** entregado en tpi-engine-challenge#341 / PR #354; la comunidad ya envía `challenge_id` y declara `attempts.open.read` en `tpi-integration.yml` | `tpi-engine-challenge` (g09) | HU-C7.3-T1 | Nada |

**Mientras P11 no esté resuelto,** las resoluciones solo se liberan al archivar la cohorte (D18): hasta entonces las ven su autor, los docentes y el staff.

## 5. Orden sugerido

1. **Día 1:** abrir todos los pedidos de HU-C0.0.
2. **Días 1–2:** resto de EPC0 y HU-C1.1.
3. **Días 3–7:** EPC2, EPC3, EPC4, HU-C5.1, HU-C6.1 y HU-C6.2, por parejas backend + frontend.
4. **Días 6–9:** EPC7, HU-C8.1, HU-C1.2.
5. **Días 9–11:** Should y Could según el burndown, HU-C9.1, y congelar `V1` antes del primer despliegue compartido.

## 6. Riesgos

| Riesgo | Mitigación |
|---|---|
| Dependencia de otros equipos (notifications, users, engine-challenge, plataforma, UI kit) con un plan corto | Abrir todos los pedidos de HU-C0.0 el Día 1, en paralelo con el resto de EPC0. |
| Capacidad: lo Must suma 116 SP y G08 cerró 94 SP en 14 días en el Sprint 2; al Sprint 03 le quedan 11 días | Regla de corte por MoSCoW (primero Could, después Should) y trabajo en paralelo por parejas backend + frontend con historias de punta a punta. |
| Nombres de topics o eventos incorrectos: el consumer no recibe nada y no da error | Usar los nombres de [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md) y escribir tests de contrato del envelope. |
| Permisos de cohorte desactualizados | TTL corto + invalidación por eventos (D2). |
| Copia de soluciones | Regla de visibilidad aplicada en SQL y en el hilo (D18, que reemplaza a D6), fail-closed ante errores de Roadmap o Engine + `CHALLENGE_ABORTED` y `ATTEMPT_EXPIRED` ignorados (D9, D18). |
| Avatares vencidos en caché | Caché de perfiles de 50 minutos. |
| Recrear el V1 de Flyway después de un despliegue compartido | Congelar V1 antes de la primera subida a mesh o al servidor (D10). |
| Abuso de la moderación delegada | Toda acción queda auditada y el docente puede revertir. |
| Abuso de almacenamiento | Validación de tipo y tamaño antes de firmar, cuota por bucket y limpieza automática de `pending/`. |

## 7. Roadmap técnico original (referencia)

> Reemplazado por este plan: todo el MVP entra en el Sprint 03 (D12). Las fases quedan como referencia del orden técnico.

- **Fase 0 (Día 1–2): repositorio, plataforma y pedidos**
  - Inicializar `tpi-community` (Boot 4, Java 21) con el skill `integrate-micro-gateway`.
  - Abrir el issue de onboarding y los pedidos a cada equipo.
  - `V1__initial_schema.sql` con todas las tablas de la propuesta, más `challenge_closures`, `outbox_events` y `processed_events`, y el cambio `course_id` → `course_base_id`.
- **Fase 1 (Día 3–5): Módulos 1 y 2**
  - Cliente de `tpi-course` (`/membership`), `CohortPermissions` con la matriz de D8 y caché Caffeine.
  - Consumers de `courses.events`.
  - CRUD de foros y tags. Estructura base de la comunidad en Angular.
- **Fase 2 (Día 6–8): Módulos 3 y 4**
  - Posts, respuestas y comentarios con búsqueda full-text.
  - Adjuntos en Garage.
  - Votos, respuesta aceptada y sello docente.
  - Cliente de `tpi-users` y tarjeta de autor.
  - Consumer de `challenges.events` y regla de visibilidad D6 (reemplazada por D18; ver la nota de arriba).
- **Fase 3 (Día 9–11): Módulos 5 y 6**
  - Reportes, moderación y auditoría.
  - Outbox hacia `community.events` (con notifications ya listo).
  - Consumer de `users.events`.
  - Pruebas E2E con el front integrado.
  - Congelar V1 antes del primer despliegue compartido.

## 8. ADRs a escribir en el repo

Las decisiones ya están registradas en [DECISIONES.md](DECISIONES.md). Si el repo `tpi-community` adopta ADRs como archivos separados, estas son las primeras:

1. **ADR-001:** `tpi-community` como servicio nuevo y su bounded context (D1).
2. **ADR-002:** Autorización por cohorte: consulta a `/membership` + caché + invalidación por eventos, y matriz de roles con GESTOR y PROFESSOR_READ_ONLY (D2, D8).
3. **ADR-003:** Topic propio `community.events` y contrato con notifications (D3).
4. **ADR-004:** Adjuntos en Garage con URLs firmadas (D4).
5. **ADR-005:** Mini perfil en lote para mostrar autores (D5).
6. **ADR-006:** Visibilidad de resoluciones de desafíos cuando ya nadie puede entregar: liberación por ventana de Roadmap y 0 intentos abiertos, o archivo de la cohorte (D9, D18; reemplaza a D6).
7. **ADR-007:** Moderación humana en el MVP y moderación automática con `tpi-llm` en fase 2 (D7).
8. **ADR-008:** Estrategia de Flyway y congelamiento de V1 (D10).
