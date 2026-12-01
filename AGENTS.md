# tpi-community

Microservicio `community-service` de la plataforma TPI (Spring Boot, Maven, Postgres, Kafka).
Este archivo orienta a los agentes de IA que trabajan en el repo, sea cual sea el modelo o la herramienta.

## Skills de plataforma

Antes de escribir o modificar código Java, consultar el catálogo de skillhub (MCP `skillhub`):
`search_skills` con una descripción de la tarea y `get_skill` para leer el elegido.
El catálogo es la fuente de verdad; no editar a mano ninguna copia local.

Si tu cliente no tiene el MCP conectado, seguir `.skill-hub/connect-skillhub-mcp.md` (copia del skill
`connect-skillhub-mcp`). La API key nunca va en el repo ni en el chat.

Los skills son convenciones generales de la plataforma. Si uno contradice `docs-community/` (en especial
`DECISIONES.md` y `CONTRATOS-EVENTOS.md`) o el código, no lo apliques a ciegas: avisá la diferencia.

### Aplican a todo cambio

| Tema | Skills |
|---|---|
| Proceso | `project-gitflow-guard`, `project-quality-gate`, `javadoc-size-limit-when-documenting-java-methods`, `narrow-checkstyle-suppressions` |
| Gateway e integración | `api-gateway-contract-for-services-behind-it`, `backend-service-boundary`, `backend-service-integration` |
| Contratos | `snake-case-wire-java` (nombres `snake_case` en el JSON), `contratos-kafka` |

### Según la tarea

| Cuando | Skills |
|---|---|
| Llamar a otro servicio con token de servicio | `micro-to-micro-calls-with-a-service-token`, `users-service-http-contract` |
| Escribir tests | `java-junit` (genérico; el repo no usa su convención de nombres `_should_`) |
| Agregar `@ApiResponse` o anotaciones de springdoc | `application-problem-json-only-on-error-responses` (provisional) |
| Secretos y configuración | `team-secrets-in-vault`, `typed-configuration-env-vars-and-secret-files` |
| Levantar el servicio contra el servidor | `micro-on-the-tailscale-mesh` |
| Consumir `challenges.events` | `challenge-engine-kafka-events` (desactualizado frente a `contratos-kafka`; ver abajo) |

### Diferencias conocidas entre los skills y este repo

- **Migraciones:** igual que `backend-service-boundary`, una migración mergeada no se edita (D10, desde
  HU-C9.1-T3). `FrozenMigrationsTest` lo controla con `src/test/resources/db/frozen-migrations.sha256`: una
  migración nueva agrega su línea al manifiesto en el mismo PR, y un cambio de esquema es siempre una migración nueva.
- **Secretos:** `typed-configuration-env-vars-and-secret-files` propone `configtree`; el repo importa
  `/run/secrets/app.env` (como `team-secrets-in-vault`) y usa `@Value`, no `@ConfigurationProperties`.
- **Trazas:** `api-gateway-contract-for-services-behind-it` pide `micrometer-tracing-bridge-otel`; el `pom.xml`
  todavía no lo tiene.
- **Eventos:** `challenge-engine-kafka-events` y `users-service-kafka-contract` no coinciden con
  `contratos-kafka` ni con `docs-community/CONTRATOS-EVENTOS.md` (nombre del productor, tipos de evento, formato
  del envelope). Rige `CONTRATOS-EVENTOS.md`. No usar `users-service-kafka-contract` hasta reconciliarlo.
- **Perfiles:** `prod-profile-fails-fast-without-its-variables` (provisional) aplica: perfiles `dev` y `prod`
  reales, el jar no fija perfil y `ProdEnvironmentGuard` corta el arranque en `prod` nombrando las variables
  faltantes. No aplica su parte de Flyway (apagado en `dev` con Hibernate `update`): acá Flyway maneja el esquema
  en todos los perfiles (D10/D17).
- **No aplica:** `contratos-openapi-y-dtos-generados` (no hay `swagger.yaml` ni generador; los DTO son records
  escritos a mano).

## Skills del repo

En `.claude/skills/`: `integrate-micro-gateway` y `levantar-micro`. Esa carpeta la carga Claude por su
cuenta; con otras herramientas, leer a mano el `SKILL.md` de cada una.
