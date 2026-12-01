# Documentación de `tpi-community`

Punto de entrada a la documentación del microservicio de comunidad académica.

Última actualización: 2026-10-27

---

## Qué es `tpi-community`

`tpi-community` (`community-service`) es un microservicio nuevo de la plataforma 2026-P4-BE. Agrega una comunidad privada por cohorte al estilo Stack Overflow: foros oficiales, preguntas, respuestas, comentarios, votos, resoluciones de desafíos, adjuntos y moderación delegada en alumnos.

Ningún servicio de la organización tiene foros, votos, tags, reportes de contenido ni búsqueda full-text, así que la comunidad no duplica responsabilidades. Se integra con `tpi-api-gateway` y `tpi-system-compose` (exposición e identidad), `tpi-course` (membresía y rol en la cohorte), `tpi-users` (autores), `tpi-notifications` (avisos) y `tpi-engine-challenge` (desafíos).

El backend es Spring Boot 4.0.x con Java 21 y Postgres 16. La interfaz vive en el frontend Angular monolítico compartido y se construye con el UI kit `@2026-p4-fe/ui`.

## Documentos

| Documento | Para qué sirve | Cuándo leerlo |
|---|---|---|
| [ARQUITECTURA.md](ARQUITECTURA.md) | Diagrama, reglas de red y seguridad, modelo de datos completo, API por módulo, matriz de permisos, adjuntos, visibilidad de resoluciones y convenciones técnicas | Antes de tocar código del backend o de diseñar un endpoint |
| [INTEGRACIONES.md](INTEGRACIONES.md) | Onboarding en la plataforma y cada servicio externo: endpoints, scopes, caché, eventos y contacto | Al implementar un cliente HTTP o coordinar con otro equipo |
| [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md) | Envelope, topics y payload de cada evento consumido y producido | Al escribir un consumer o un productor de Kafka |
| [DECISIONES.md](DECISIONES.md) | Registro de decisiones D1 a D18 con contexto, alternativas y consecuencias | Para entender por qué algo es como es, o antes de cambiarlo |
| [QUESTIONS.md](QUESTIONS.md) | Publicación de preguntas: contrato HTTP, validaciones, permisos y persistencia transaccional | Al trabajar en HU-C2.2-T1, el feed o lecturas de posts |
| [TAGS.md](TAGS.md) | Normalización, asignación y contadores de etiquetas; contrato transaccional de TagService | Al trabajar con etiquetas o publicar posts |
| [FORUMS.md](FORUMS.md) | Foros de la cohorte: listado, alta y edición parcial, permisos D8, comunidad inexistente o en solo lectura | Al trabajar en HU-C2.1 o en el selector de foros |
| [FEED.md](FEED.md) | Feed y búsqueda en español: parámetros, orden, visibilidad por rol y el predicado `PostVisibilitySql` | Al trabajar en el feed, la búsqueda o la visibilidad de resoluciones (HU-C7.2) |
| [DIAGRAMAS.md](DIAGRAMAS.md) | Esquema real de la base (V1 a V19) y secuencias de adjuntos, outbox, `@agente` y liberación de resoluciones, en Mermaid | Para ver cómo se conectan las tablas o los flujos que cruzan varias clases |
| [MODERACION.md](MODERACION.md) | Estados del post, del contenido oculto y del reporte; matriz acción, permiso, auditoría y evento; visibilidad de lo oculto | Al tocar moderación o reportes, o al investigar un 409 |
| [HILOS.md](HILOS.md) | Aceptar, votar, sello docente, comentarios, ventana de edición e historial de versiones | Al tocar respuestas, votos o ediciones |
| [FRONTEND.md](FRONTEND.md) | UI kit `@2026-p4-fe/ui`, auditoría de UI (Definition of Done), mapa de pantallas a componentes, rutas y vistas, lecciones del prototipo | Antes de cualquier tarea de front |
| [PLAN-SPRINT-03.md](PLAN-SPRINT-03.md) | Alcance, prioridades, pendientes con otros equipos, riesgos y orden de trabajo del Sprint 03 | Para planificar o seguir el avance del sprint |
| [ANALISIS-PROPUESTA.md](ANALISIS-PROPUESTA.md) | Documento histórico: la propuesta original contrastada con la plataforma real | Para conocer el origen de las decisiones |

Material relacionado:
- Backlog del sprint, listo para cargar en Taiga: `BacklogSprint3-tpi-community.md` (en `tpi-sandbox`).
- Propuesta original: `Análisis detallado microservicio comunidades.md`.

## Cómo levantar el servicio

El detalle completo del onboarding está en [INTEGRACIONES.md](INTEGRACIONES.md#onboarding-en-la-plataforma).

### 1. Instalar las skills de la plataforma

```bash
git clone https://github.com/2026-P4-BE/tpi-system-compose.git ../tpi-system-compose
# si pide credenciales: gh auth login
```

Copiar `skills/levantar-micro` y `skills/integrate-micro-gateway` a la carpeta de skills del agente que use cada uno. Dejar el clon en su lugar para actualizar las skills con `git pull`.

### 2. Integrar con el gateway

Correr la skill `integrate-micro-gateway` en el repo `tpi-community`. Al terminar deja `tpi-integration.yml` y abre el issue de onboarding en `2026-P4-BE/tpi-system-compose`. **Ese issue es el único canal con Identidad: los valores no se mandan por chat.**

### 3. Levantar en local

Con el compose del equipo: Postgres 16 (`team/db/postgres.yml`, base y usuario `community`), actuator en el puerto de gestión (puerto de la app + 1) y readiness en `/actuator/health/readiness`.

### 4. Levantar contra el servidor (mesh)

Correr la skill `levantar-micro`. Copia la plantilla a `.tpi/platform/` y pide completar `.tpi/platform/.env`:

| Variable | Valor |
|---|---|
| `SERVICE_ID` | `community-service` (de `tpi-integration.yml`) |
| `SEGMENT` | `community` |
| `PORT` | el puerto asignado en el onboarding |
| `DATABASE` | `postgres` |
| `TS_AUTHKEY` | la key de Tailscale con `tag:microservicio` que entrega Identidad |
| `DB_PASSWORD` | la contraseña de la base |
| `APP_CLIENT_SECRET` | el secreto del cliente de servicio; obligatorio porque la comunidad llama a otros micros |
| `USERS_TOKEN_URL` | opcional; URL del token de servicio de users (default `${GATEWAY_URL}/api/users/public/auth/token`) |
| `AUTHZ_SERVICE_TOKEN_CACHE_MAX_ENTRIES` | opcional; tope de tokens de servicio en caché, uno por audiencia, scope y organización (default `1000`) |

Sin `APP_CLIENT_SECRET` la aplicación no arranca: el proveedor de tokens de servicio del starter authz exige el secreto.

`.tpi/platform/.env` va en `.gitignore`. Ningún secreto se pega en Taiga, en el chat ni en el repo.

```bash
.tpi/platform/up.sh mesh
.tpi/platform/verify.sh mesh
```

- Cada FAIL de `verify.sh` indica el próximo paso.
- Un **404 en `/api/community/public/ping` es esperado** hasta que el onboarding esté mergeado y desplegado.
- Fallas sin resolver: tabla síntoma → causa en `tpi-system-compose/docs/mesh.md`.
- Avisar en el issue de onboarding con el resultado de `verify.sh mesh`.

## Cómo mantener esta documentación

| Cuando cambia… | Se actualiza |
|---|---|
| Un endpoint, una tabla, un permiso o una convención técnica | [ARQUITECTURA.md](ARQUITECTURA.md) |
| Un endpoint, scope o comportamiento de otro servicio, o el proceso de onboarding | [INTEGRACIONES.md](INTEGRACIONES.md) |
| Un topic, un tipo de evento o un payload | [CONTRATOS-EVENTOS.md](CONTRATOS-EVENTOS.md) y el test de contrato |
| Se toma o se revierte una decisión de diseño | [DECISIONES.md](DECISIONES.md): se agrega una entrada nueva; las anteriores no se borran, se marcan como reemplazadas |
| El UI kit, las reglas de auditoría o las pantallas | [FRONTEND.md](FRONTEND.md) |
| Se resuelve un pendiente, cambia el alcance o termina el sprint | [PLAN-SPRINT-03.md](PLAN-SPRINT-03.md) |
| — | [ANALISIS-PROPUESTA.md](ANALISIS-PROPUESTA.md) no se actualiza: es histórico |

Cada documento lleva su fecha de "Última actualización".
