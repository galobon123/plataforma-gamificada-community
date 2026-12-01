# Plataforma Gamificada · Community

> Copia para portafolio del microservicio `community-service` del **Trabajo Práctico Integrador 2026**
> (Programación IV + Metodología de Sistemas II, Tecnicatura Universitaria en Programación, UTN FRC).
> El repositorio original es privado de la organización de la cátedra. Esta copia es un snapshot
> sin historial, con la infraestructura interna y los datos personales reemplazados por placeholders.

Repos relacionados de la misma plataforma:
[sandbox](https://github.com/galobon123/plataforma-gamificada-sandbox) ·
[frontend](https://github.com/galobon123/plataforma-gamificada-frontend)

---

## Qué es la plataforma

Una plataforma web de aprendizaje gamificado para la tecnicatura: desafíos teóricos y prácticos, XP,
monedas, ranking, roadmap y comunidad. Cada equipo de alumnos fue dueño de un microservicio (Spring
Boot + PostgreSQL + Kafka detrás de un API Gateway con Eureka) y de su parte del frontend Angular.

## Qué hace este microservicio

**Community** es la comunidad académica privada de cada cohorte, al estilo Stack Overflow:

- **Foros** oficiales por cohorte, **preguntas**, **respuestas**, **comentarios** y **votos**.
- **Respuesta aceptada**, **sello docente**, ventana de edición e **historial de versiones**.
- **Etiquetas** con contadores y **búsqueda full-text en español** (`tsvector` e índices GIN).
- **Adjuntos** en almacenamiento S3 con URLs firmadas.
- **Resoluciones de desafíos** que se liberan cuando el alumno completa el desafío.
- **Moderación delegada en alumnos**: reportes, bandeja de moderación, ocultar y restaurar contenido,
  auditoría y gestión de moderadores.
- **Notas del agente** (`@agente`): respuestas generadas por el tutor IA, con límite por usuario.

```mermaid
flowchart LR
  FE["Frontend Angular"] --> GW["API Gateway"]
  GW --> C["community-service"]
  C --> PG[("PostgreSQL 16")]
  C --> S3[("S3 / Garage")]
  C -->|outbox: community.events| K{{"Kafka"}}
  K -->|users.events, challenges.events| C
  C -->|M2M con token de servicio| O["course · users · notifications"]
```

**Stack:** Java 21, Spring Boot 4, PostgreSQL 16 (full-text, JSONB), Flyway, Kafka con patrón outbox,
S3, Testcontainers, Maven con Checkstyle, PMD y JaCoCo (cobertura mínima del 90 %).

## Mi participación

Fui uno de los desarrolladores principales del servicio, con **55 commits** en `main`. Lo principal:

**Moderación y reportes (HU-C6)**, el módulo `moderation/`:
- Dominio y persistencia de **reportes**, con el endpoint de creación y sus validaciones (rechaza
  contenido ya borrado, texto con NUL o demasiado largo).
- **Bandeja de moderación** con listado, resolución y **búsqueda** por texto, motivo y fecha visible.
  Expone nombres, avatares, si el contenido está oculto ahora (`target_hidden`) y la fecha de la última
  acción (`last_modified_at`).
- Acciones de **ocultar y restaurar** contenido: una decisión cierra todos los reportes pendientes
  del mismo contenido, y al restaurar se descartan los reportes.
- **Visibilidad de lo oculto**: el autor, los moderadores y los docentes siguen viendo el contenido
  oculto, y un hilo oculto sale del feed y de los tags en tendencia.
- **Auditoría** con el nombre del moderador, motivo opcional en las acciones reversibles, e
  historial de moderadores paginado, con búsqueda y orden.
- Tests de hardening multi-organización: una persona de otra organización recibe 404 en todos los
  endpoints de moderación.

**Eventos y contratos**
- **Publicador de eventos** de la comunidad sobre Kafka, con el contrato `community.events`
  documentado y tests que verifican cada evento contra fixtures versionadas.
- Respuesta de error uniforme (`code`, `params`, `errors`, `timestamp`) en todos los 4xx y 5xx, y
  el contrato de paginación y roles fijado antes de que lo consumiera el front.

**Hilos y posts**
- Endpoints de **validación docente** de posts y respuestas (HU-C4.3).
- Reglas de visibilidad unificadas entre el feed y el hilo, también al votar.
- Una vista de hilo que cuenta una sola vez por lector y ventana, y nunca para el autor.
- Liberación de `answers_count` y del uso de tags al borrar contenido.

**Base de datos y CI**
- **Congelamiento de migraciones**: `FrozenMigrationsTest` controla el SHA-256 de cada migración
  Flyway ya mergeada.
- Índice de adjuntos por post y una base de tests de integración con mocks compartidos que reduce los
  contextos de Spring.
- `verify` en los PRs a `develop` y una imagen de dev separada de la de prod.

## Cómo correrlo

```bash
docker run -d --name community-pg -p 5432:5432 \
  -e POSTGRES_DB=community -e POSTGRES_USER=community -e POSTGRES_PASSWORD=community \
  postgres:16-alpine

./mvnw spring-boot:run   # perfil dev
./mvnw verify            # tests + Checkstyle + PMD + JaCoCo (necesita Docker para Testcontainers)
```

Usá **JDK 21**. En el perfil `dev`, Swagger queda en `http://localhost:8102/swagger-ui.html`. Las
llamadas a otros servicios de la plataforma (usuarios, cursos, notificaciones) necesitan el gateway,
así que en local fallan sin romper el resto.

## Documentación

- [README original del equipo](docs/README-original.md)
- [Índice de la documentación de diseño](docs-community/README.md)
- [Moderación y reportes](docs-community/MODERACION.md)
- [Contratos de eventos](docs-community/CONTRATOS-EVENTOS.md)
- [Decisiones de arquitectura](docs-community/DECISIONES.md)

## Créditos

Community fue un trabajo colectivo del equipo y de la cátedra de la UTN FRC. Esta copia solo busca
mostrar mi aporte. El código pertenece a sus autores.
