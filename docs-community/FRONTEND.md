# Frontend de `tpi-community`

Cómo se construye la interfaz de la comunidad: UI kit `@2026-p4-fe/ui`, auditoría de UI, componentes por pantalla, rutas y vistas, y las lecciones del prototipo aprobado por UX ([§6](#6-lecciones-del-prototipo)).

Última actualización: 2026-10-21

La interfaz vive en el frontend Angular monolítico compartido. Las decisiones que la rigen son D13 (historias de punta a punta) y D16 (UI kit y auditoría) en [DECISIONES.md](DECISIONES.md). La API que consume está en [ARQUITECTURA.md](ARQUITECTURA.md#5-api-por-módulo).

---

## 1. Rutas y vistas

- **Ruta: pendiente de la cátedra (2026-10-18).** Ninguna de las dos opciones está cerrada:
  - **Opción A (la del prototipo):** `/community` y `/community/:cohortId/...`, con **entrada propia en la barra lateral** (ícono `users`, clave i18n nueva `navbar.items.forum`, porque `navbar.items.community` ya es del chat).
  - **Opción B (la documentada hasta ahora):** `/courses/:cohortId/community`, montada en `features/courses/courses.routes.ts` igual que el chat de cohorte (`:cohortId/chat`).
  - En las dos, `:cohortId` es el `course_cohort_id`. Detalle de montaje y coordinación en §5. La propuesta original usaba `/cursos/:cursoId/cohortes/:cohorteId/comunidad`, pero el front exige paths en inglés y parámetros en camelCase (`AGENTS.md`).
- **Vistas** (de la propuesta):
  - estructura base de la comunidad con selector de foros oficiales;
  - feed con pestañas: Populares, Recientes, Sin respuesta, Respondidas, Destacadas, Resoluciones;
  - buscador full-text y filtro por tags;
  - vista de hilo con Markdown, snippets de código y respuestas ordenadas con la aceptada arriba;
  - modal de reportes y panel de moderación con bandeja de pendientes.
- **Vistas agregadas:**
  - una tarjeta de autor (mini perfil) al tocar nombre o avatar;
  - un aviso "Disponible cuando cierres tu intento o pase la fecha límite" en las resoluciones bloqueadas.
- **Actualización optimista** en votos e interacciones; se revierte si el backend responde error.
- **Adjuntos:**
  - subida con `fetch` directo a la URL firmada, sin `withCredentials`;
  - `Content-Type` idéntico al firmado;
  - un front local usa el edge de la mesh (skill `local-front-through-tailscale-mesh`).
- **Solo lectura:** si `/cohorts/{cohortId}/me` devuelve `is_read_only`, se muestra el aviso «Esta comunidad está archivada: solo lectura» y se ocultan las acciones de escritura.

## 2. Marco de referencia: UI kit `@2026-p4-fe/ui`

Toda tarea de front usa como marco de referencia el UI kit de la org: repo `2026-P4-FE/2026-PIV-TPI-UI-KIT`, paquete `@2026-p4-fe/ui` v0.8.0, Angular 22, componentes standalone con signals. Para estilos, componentes, tokens y accesibilidad, **lo que propone el kit manda**.

### 2.1 Cómo se consume

- Se instala desde GitHub Packages: `@2026-p4-fe:registry=https://npm.pkg.github.com` en `.npmrc` (o `npm run auth` en el repo del front) y `npm install @2026-p4-fe/ui`.
- Se importa **solo** desde `'@2026-p4-fe/ui'`. Cuidado: el README del kit todavía muestra subpaquetes (`@2026-p4-fe/ui/button`, `TpiButtonComponent`) y `theme.md` importa desde `'generic-ui'`. Esos imports no existen; manda `projects/tpi-ui/public-api.ts`.
- Estilos: `@import '@2026-p4-fe/ui/theme.css';` en `src/styles.css`, fuentes por `<link>` en `index.html` y `<html lang="es-AR" data-theme="dark" data-appearance="arcade">`, como indica el README del kit. Si el front ya lo tiene, no se duplica.
- El tema y la apariencia se cambian solo con `ThemeService` y `AppearanceService`; no hace falta registrar providers.

### 2.2 Reglas que toda tarea de front cumple

- **Solo componentes `generic-*` y tokens del kit. Nunca un componente propio.** Si falta un componente, variante o token: `npm run ui-kit:issue` en el repo del front y marcar la línea con `ui-kit#N` (ver 2.3).
- **Sin controles nativos** (`<button>`, `<table>`, `<input>`, …) ni colores, `font-size` o `font-family` a mano: el harness (`lint:all`) los bloquea.
- **Sin colores, tipografías ni espaciados a mano.**
  - Colores: tokens de `theme.css` (`--bg-*`, `--text-*`, `--border-*`, `--accent-*`, `--badge-*`).
  - Tipografía: `--font-*` y `--fs-*`.
  - Separaciones: la escala `--space-1` … `--space-7`. El padding interno de un componente va por su input (por ejemplo, `padding` en `generic-card`).
- **Se ve bien en los 4 modos:** `data-theme` `light` y `dark`, y `data-appearance` `arcade` y `sober`. En `sober` los íconos decorativos no se dibujan, así que ningún significado puede depender de un ícono solo.
- **Formularios:** los campos del kit (`generic-input`, `generic-textarea`, `generic-select`, …) **no implementan `ControlValueAccessor`**. Se enlazan con `[(value)]`. Si la feature usa Reactive Forms, se sincroniza `[(value)]` con el `FormControl` y el mensaje de error se pasa por el input `error` del campo.
- **Textos:** en español. Los textos por defecto del kit ya están en español y se cambian por sus inputs `*Label`.
- **Accesibilidad:** cada componente del kit trae sus ARIA y su teclado. Lo que se arme en la app sigue el mismo criterio: foco visible, `aria-*` correctos y respetar `prefers-reduced-motion`.
- **Íconos:** `generic-icon` con nombres de `icon-names.ts` (`arrow-up`, `arrow-down`, `edit`, `trash`, `more-vertical`, `search`, `chat`, `upload`, `check`, `star`, `alert`, `eye`, `link`, `user`).
- **El kit es solo presentación:** los modelos y las llamadas HTTP de la comunidad van en el front (`src/app/core/models/` y servicios de la feature), nunca en el kit.
- **Para comparar el aspecto:** `npm run showcase` en el repo del kit (http://localhost:4200).

### 2.3 Huecos del kit

La regla del front es: falta un componente, variante o token → `npm run ui-kit:issue` y se marca la línea con `ui-kit#N`. **Nunca un componente propio.** Los pedidos se hacen el día 1 en HU-C0.0-T7 (pendiente P10). Mientras el kit no los resuelva, se usa la alternativa con piezas del kit, directo en el template de la feature y con la línea marcada `ui-kit#N`.

| Necesidad | Estado en el kit | Mientras tanto |
|---|---|---|
| Input de tags con autocompletado | No existe → `ui-kit:issue` | `generic-input` + un `generic-badge` por tag, marcado `ui-kit#N` |
| Editor y vista previa Markdown | No existe → `ui-kit:issue` | `generic-textarea` + `generic-tabs` (Escribir / Vista previa), marcado `ui-kit#N` |
| Control de voto | No existe como componente; `generic-button` no expone `aria-pressed` | Directiva `genericButton` sobre `<button>` con `aria-pressed` real + `generic-icon` `arrow-up` / `arrow-down`, en una pastilla horizontal (§6.1) |
| Progreso de subida | Existe | `generic-progress` por archivo |
| «Cargar más» / paginación | Existe | `generic-pagination` a ancho completo, sin envolverla en un flex centrado (ui-review marca la paginación armada a mano) |
| Diálogo de confirmación | Existe como patrón | `generic-modal` con `[footer]` y botón `destructive` |
| Resaltado de sintaxis | `generic-code-block` no resalta | Sin resaltado; si se necesita, `ui-kit:issue` |
| Título sin fuente pixel | `GenericTitle` fuerza la fuente pixel en arcade y no tiene variante | En el hilo, `h1`/`h2` nativos con `--font-display` y la escala `--fs-*` (§6.1) |
| Card con contorno de color, título con clamp y meta estructurada | `GenericContentCard` no tiene tinte ni contorno de color, clamp de título ni fila de meta; `GenericCard` no tiene borde de éxito | Card armada en el CSS de la feature con tokens, como la card de Cursos (§6.1) |
| Volver y breadcrumb sin recarga | `generic-back-link` y los links de `generic-breadcrumb` hacen recarga completa | `(opened)` + `preventDefault()` + router, o `genericButton` con `routerLink` |

Otros defectos del kit encontrados en el prototipo (se reportan con `ui-kit:issue`; no se arreglan en la feature):
- `generic-tabs`: su caja interna se pasa 2 px y scrollea por dentro.
- `generic-dropdown`: abierto con Enter deja el foco en el disparador (hay que bajar con flecha).
- Contraste por debajo de AA: texto muted en claro sobrio, botón link en oscuro sobrio, etiqueta del `generic-code-block` y tab activa en oscuro. El scroll del `generic-code-block` no se alcanza con teclado.

## 3. Componentes del kit por pantalla

| Pantalla o pieza | Componentes del kit |
|---|---|
| Estructura base y foros | `generic-breadcrumb` (sin recarga, §2.3), `generic-title` con `app-help-hint` al lado, `generic-select` para el foro, `generic-skeleton` |
| Acceso denegado y vacíos | `generic-empty-state` |
| Aviso de solo lectura | `generic-callout` (con `live`) y botones de escritura con `disabled` |
| Feed y búsqueda | `generic-tabs` (con `count` y su `role="tabpanel"`), `generic-search-field`, `generic-view-toggle` (Tarjetas / Lista), card armada con tokens en el CSS de la feature (no `generic-content-card`, §2.3) con un solo `generic-badge` de estado y las etiquetas en la fila inferior, `generic-pagination` a ancho completo |
| Hilo y respuestas | `generic-breadcrumb` o `generic-back-link` (sin recarga, §2.3), `h1`/`h2` nativos (no `generic-title`), `generic-badge`, `generic-code-block`, `generic-card` para «Tu respuesta» con `generic-textarea` y `generic-button`. Pregunta y respuestas: card con tokens, texto arriba y acciones abajo (§6.1) |
| Editor de preguntas | `generic-input`, `generic-textarea` (`showCount`), `generic-tabs` Escribir / Vista previa |
| Comentarios | Con sangría y superficie sutil; reportar y eliminar como botón de ícono (`genericButton` + `generic-icon`) con `generic-tooltip`, nunca como link; `generic-textarea` (`showCount`, `maxLength` 1000); confirmación de borrado inline |
| Edición y borrado | `generic-dropdown` (`iconOnly`, ícono `more-vertical`) arriba a la derecha, solo en contenido propio, con «Editar» y «Eliminar» solo texto; confirmación de borrado inline |
| Adjuntos | `generic-file-modal` (`maxSizeMb` 5), `generic-progress`, `generic-data-list` |
| Votos, aceptada, sello y destacada | Votos: `genericButton` sobre `<button>` con `aria-pressed` + `generic-icon`. Comentar y Reportar: botones de ícono con `generic-tooltip`. `generic-badge`: `success` (aceptada), `primary` en tono info (validada por el docente, solo en el hilo), `gold` (destacada; en la card del feed, ícono estrella con texto accesible) |
| Tarjeta de autor | `generic-popover` + `generic-avatar` (el kit trae este mismo ejemplo); se abre con clic o teclado, no con hover; necesita `@angular/cdk` |
| Reportes, moderación y auditoría | `generic-modal`, `generic-radio-group`, `generic-tabs`, `generic-table`, `generic-dropdown` |
| Moderadores (panel docente) | `generic-table`, `generic-modal`, `generic-select`, `generic-textarea`, `generic-date-time-field` |
| Avisos (resoluciones bloqueadas, duplicadas) | `generic-callout`; confirmaciones con `ToastService` |
| Tipo de publicación | `generic-segmented` (Pregunta / Resolución de desafío) |

El componente concreto de cada tarea está en la descripción de la tarea en el backlog (`BacklogSprint3-tpi-community.md`).

## 4. Auditoría de UI (Definition of Done de toda tarea de front)

El repo del front tiene un harness que **bloquea** y una herramienta `ui-review` que **sugiere**:
- **Harness (`lint:all`), bloquea:** colores, `font-size` y `font-family` a mano, y controles nativos (`<button>`, `<table>`, `<input>`, …). En archivos nuevos la deuda tiene que ser cero.
- **`ui-review`, sugiere:**
  - uso correcto de cada componente (valores deprecados, variantes inexistentes, botones, modales, tablas, campos sin etiqueta);
  - esquinas, sombras y espaciado sin token;
  - patrones armados a mano (paginación, íconos, progreso);
  - listados con sus estados de carga, vacío y error;
  - textos sin traducir.

### 4.1 Pasos

Ninguna tarea de front se cierra sin esto:

```bash
# 1. Base actualizada: el kit instalado tiene que ser el que pide package.json
git switch develop && git pull && npm install

# 2. Auditoría del módulo, sin hallazgos abiertos en los archivos de la tarea
npm run ui:review -- community --out docs/skills/ui-review/reports/community-<AAAA-MM-DD>.md

# 3. Auditoría de diseño y accesibilidad de las pantallas cambiadas (requiere npx impeccable install)
/impeccable audit
impeccable detect --json src/app/features/community   # y --scope layout si cambia la estructura

# 4. Antes de abrir la PR: solo las líneas de la rama
git fetch origin && npm run ui:review:pr

# 5. Harness en verde (ng lint, stylelint, prettier, foco en overlays, check:tokens, check:ui-kit)
npm run check:fast && npm run check:tokens && npm run check:ui-kit
npm run lint:all

# 6. Verificación completa (la corre también el pre-push y publica el estado local-verify)
#    Sin ese heap, ng lint se queda sin memoria
NODE_OPTIONS=--max-old-space-size=8192 npm run verify

# 7. Solo si la tarea bajó deuda existente
npm run check:tokens:update && npm run check:ui-kit:update
```

En Windows, el paso 6 no funciona así: la asignación `VAR=valor comando` es de bash. Según la terminal:

```powershell
# PowerShell (la variable queda para toda la sesión de esa terminal)
$env:NODE_OPTIONS="--max-old-space-size=8192"; npm run verify
```

```bat
:: cmd
set "NODE_OPTIONS=--max-old-space-size=8192" && npm run verify
```

En Git Bash funciona el comando de bash tal cual.

Además:
- prueba visual en arcade/sobrio × claro/oscuro, con el harness de pantalla basado en `docs/skills/help-hint/templates/verify-screen.js.tpl`: claro/oscuro × arcade/sobrio, 320 px y 200 % de zoom, es/en, táctil, solo teclado (menús: Enter abre, flechas, Esc cierra y devuelve el foco), datos extremos y axe. **Medir** que las cards tengan el mismo alto en las dos vistas;
- hallazgos de accesibilidad de Impeccable corregidos y puntajes de Nielsen anotados en la PR. Impeccable se usa en rondas acotadas: `distill.md` para cards y listas, `layout.md` para pantallas y `polish.md` como pasada final. El detector en 0 no prueba buena jerarquía: mirar capturas;
- `npm run ui:review -- community` sin hallazgos de la feature;
- test primero (RED → GREEN) en la lógica de estado y de formularios;
- los specs de challenges `monaco-setup`, `sokoban-gate-dialog` y `evidence-telemetry` son inestables bajo carga: si fallan, correrlos solos antes de culpar a la tarea;
- DoD de accesibilidad de `docs/skills/accessibility/SKILL.md` §3;
- textos en `es.json` y `en.json`;
- listados con `generic-view-toggle` (Tarjetas / Lista) y `generic-pagination` a ancho completo (§6.1);
- ningún modal fuera de las excepciones de `overlays-and-disclosure`.

El DoD oficial de UI del front está en `docs/design/SKILL.md` §4.

### 4.2 Cuando algo no se puede arreglar

| Caso | Qué hacer |
|---|---|
| Falta un componente, variante o token en el kit | `npm run ui-kit:issue` y `ui-kit#N` en la línea. Nunca un componente propio. |
| La herramienta se equivoca | Comentario `ui-review: <motivo>` en esa línea o la anterior |
| Sugerencia marcada «(revisar)» | La decide una persona (por ejemplo, si un modal se justifica o cuál es la acción principal) y se anota en la PR |

### 4.3 Para agentes de IA

Seguir `docs/skills/ui-review/SKILL.md`, `docs/design/SKILL.md` y `AGENTS.md` del repo del front; correr `npm run ui:review -- community` antes y después; solo componentes y tokens de `@2026-p4-fe/ui`; si algo no existe, `npm run ui-kit:issue` y `ui-kit#N`; actualizar los specs que cambien de selector. Reglas completas en `docs/skills/ui-review/rules.md`, `docs/skills/ui-review/SKILL.md` y `docs/skills/ui-review/GUIA-GRUPOS.md` del front.

### 4.4 Verificado contra el repo del front (2026-10-15, `develop`)

- Los scripts existen en `package.json`: `lint:all`, `ui:review`, `ui:review:pr`, `check:tokens(:update)`, `check:ui-kit(:update)`, `ui-kit:issue`, `verify`, `auth`.
- El front depende de `@2026-p4-fe/ui` `^0.8.0`, la misma versión relevada del kit.
- `rules.md` y `GUIA-GRUPOS.md` no están en la raíz sino en `docs/skills/ui-review/`.
- El formato del informe de auditoría es `docs/skills/ui-review/reports/<feature>-<AAAA-MM-DD>.md` (`docs/skills/ui-review/SKILL.md`). La carpeta `reports/` todavía no existe; se crea con la primera corrida.
- `src/app/features/community` todavía no existe. Las demás features se nombran en inglés y en minúscula (`courses`, `chat`), así que `community` sigue la convención.

## 5. Cómo se trabaja en el repo del front (`2026-P4-FE/2026-PIV-TPI-FE`)

Relevado sobre `develop` el 2026-10-15. **Antes de empezar cualquier tarea de front se lee `AGENTS.md`**, que es la fuente de verdad del repo, también para agentes de IA. Lo que sigue resume lo que aplica a la comunidad.

**Puesta en marcha**
- Node 22.x o 24.15+. `npm run auth` (token de GitHub Packages con `read:packages`) y `npm install`.
- `npm run dev` levanta `ng serve` en el puerto 4200 con `proxy.conf.json`.
- **Backend de la comunidad:**
  - Por defecto, `/api` cae en el gateway en `http://localhost:8080`, así que alcanza con el compose del equipo levantado.
  - Para apuntar directo al micro: agregar en `proxy.conf.json` una regla `/api/community` con `target` al puerto de `community-service` y reiniciar `npm run dev` (`PROXY.md`). Sin el gateway no llegan los headers de identidad (`X-Principal-Type`, `X-User-Id`, `X-User-Roles`), así que las rutas privadas responden 401: sirve solo para `/api/community/public/**` o si el proxy agrega esos headers a mano.
  - Contra el servidor (mesh): `GATEWAY_URL=http://tpi-plataforma.example-tailnet.ts.net:8080 npx ng serve --port 4200 --proxy-config proxy.conf.backoffice-gateway.cjs` con login real (`PROXY.md`).
- `mock-server` solo cubre `users` y el consumo de IA: **no hay mock de la comunidad.** Se desarrolla contra el micro real.
- `DEV_MODE.md` es de otro equipo y está desactualizado: no aplica.

**Estructura de la feature** (`AGENTS.md`, patrón Container / Presentational)
- `src/app/features/community/`:
  - `pages/` (contenedores con ruta propia);
  - `ui/` (presentacionales: `input()`/`output()`, `OnPush`, sin servicios);
  - `data-access/` (`community.service.ts`, `*.store.ts`, `community.models.ts`);
  - `community.routes.ts`, que exporta `COMMUNITY_ROUTES`.
- Cada componente es una carpeta `x.component.{ts,html,css}` con su spec al lado. Archivos en kebab-case y código en inglés.
- **Rutas:** paths en inglés y kebab-case, parámetros en camelCase. La ruta de la comunidad está **pendiente de la cátedra (2026-10-18)** (§1):
  - Opción A: `/community` y `/community/:cohortId/...` con entrada propia en la barra lateral. `COMMUNITY_ROUTES` se monta como ruta de primer nivel y la entrada se agrega en `src/app/core/layout/navigation/navigation.ts` (ícono `users`, clave `navbar.items.forum`). `core/layout/navigation` es de otro equipo: se coordina.
  - Opción B: `/courses/:cohortId/community`, igual que el chat de cohorte (`:cohortId/chat` en `features/courses/courses.routes.ts`). Se monta con `loadChildren` hacia `COMMUNITY_ROUTES` desde `courses.routes.ts`; eso toca un archivo de la feature `courses`, así que se coordina con su equipo en la PR.
  - En las dos, nunca se registra la misma ruta en dos archivos.
- **Guards:** `authGuard` ya lo pone el shell. El rol contextual («miembro o docente de esta cohorte») va en un guard de la feature; se puede reutilizar `cohortMembershipGuard` de `courses`. Los roles globales usan `permissionGuard` de `core/`.
- **Navegación:** depende de la ruta (pendiente). Con la opción A hay entrada propia en `src/app/core/layout/navigation/navigation.ts`; con la opción B se entra desde la cohorte. `AGENTS.md` nombra `navbar.component.ts`, que no existe.

**HTTP, modelos y errores**
- Se inyecta `HttpGenericService` (`core/http`), que antepone `/api`: `const COMMUNITY_API = '/community'`.
  - Consultas con `.resource()` (httpResource).
  - Mutaciones con `post`/`put`/`patch`/`delete`, que devuelven Observables.
  - Patrón a copiar: `features/chat/data-access/chat.service.ts`.
- El interceptor `caseConverter` convierte automáticamente: los modelos del front van en camelCase y el backend usa snake_case.
- Los envoltorios compartidos (`ApiResponse`, `PaginatedResponse`) están en `src/app/core/models/`; los DTO de la comunidad, en `data-access/community.models.ts`.
- **Errores:** el front ya entiende `problem+json` (`core/models/problem-details.model.ts`, `ApiError`). Los slugs de la comunidad (`community-read-only`, `self-vote`, `resolution-not-allowed-yet`, …) se agregan a `ERROR_MESSAGES` en español. Para traducir por `code` (no por el slug) ver el contrato común de [§7.4](#74-errores--contrato-común-code-params-errors-timestamp).
  - Error de un campo o de la carga de una pantalla → `generic-callout` `danger` junto a lo que falló.
  - Falla puntual de una acción → toast `danger`.
- Nada de hosts escritos a mano: ESLint lo bloquea. La subida directa a Garage usa la URL firmada que devuelve el backend.

**Estado, formularios, i18n y tests**
- Solo signals, sin `BehaviorSubject`. `AGENTS.md` menciona NgRx SignalStore, pero el repo usa stores `@Injectable` con `signal`/`computed` (por ejemplo, `roadmap.store.ts`): seguir lo que existe.
- **Formularios:** conviven Signal Forms (`@angular/forms/signals`, en `admin`) y Reactive Forms. Los campos del kit se enlazan con `[(value)]`.
- **i18n (Transloco detrás de `core/i18n`):**
  - textos con el pipe `{{ 'community.x.y' | t }}` o con `I18nPort`;
  - claves `community.*` en `src/assets/i18n/es.json` **y** `en.json` (`dictionaries.spec.ts` lo exige);
  - prohibido importar `@jsverse/transloco` directo;
  - los specs usan `provideFakeI18n()`.
- **Tests:** Vitest (`ng test`), spec junto al código, inputs con `fixture.componentRef.setInput(...)`. No hay umbral de cobertura configurado.

**Diseño** (`docs/design/SKILL.md`; ante conflicto manda `AGENTS.md` > accesibilidad > skills > Impeccable)
- Skills **siempre** para UI: `docs/skills/accessibility` (WCAG 2.2 AA) y `docs/skills/nielsen-heuristics`.
- **Overlays** (`docs/skills/overlays-and-disclosure`):
  - evitar modales: primero página, después drawer, después inline;
  - `generic-modal` solo para confirmar o para una decisión bloqueante, en tamaño `sm`/`md`;
  - 4 campos o más en un modal se marca para revisión;
  - el contenido denso se colapsa con `generic-disclosure`.
- **Listados** (`docs/skills/list-views`):
  - alternar tarjetas ↔ lista con `generic-view-toggle`;
  - `generic-pagination` a ancho completo (como Ranking y Desafíos), de 10, 12 o 20 ítems por página. No se envuelve en un flex centrado: el host usa `container-type: inline-size` y queda con ancho 0;
  - estados de carga, vacío y error.
- El editor TinyMCE (`tinymce`, `@tinymce/tinymce-angular`) ya es dependencia del front. Se puede mencionar en el `ui-kit:issue` del editor Markdown (HU-C0.0-T7).

**Git y PR**
- **Ramas:** `feature/<descripcion>` o `fix/<descripcion>` desde `develop`, y PR a `develop`. CI exige el patrón `^(feature|fix|backport)/…`: `bugfix/` pasa el hook pero falla en CI.
- **Commits:** Conventional Commits en inglés con scope, por ejemplo `feat(community): add question feed`.
  - **Prohibido `Co-Authored-By` y cualquier atribución a IA** (`Claude-Session:`, «Generated with … Claude»): el hook `commit-msg` y CI los rechazan.
  - Prohibido saltear hooks salvo pedido explícito, y con trailer `Harness-Bypass: <motivo>`.
- **Hooks:** `pre-commit` corre `check:staged`; `pre-push` valida el nombre de la rama, corre `npm run verify` (`lint:all` + commits + tests) y publica el estado `local-verify`. Sin ese estado la PR no se puede mergear.
- **PR:**
  - abrir como **Draft**;
  - completar todo el template (descripción, contexto, alcance, cómo probar, **capturas** y riesgos);
  - checklist: `verify` + `local-verify`, solo kit y tokens, `ui-kit#N`, `ui:review:pr`, accesibilidad, i18n es/en, sin secretos;
  - pasar a Ready recién con CI en verde;
  - objetivo de menos de 400 líneas por PR (`GUIA-GRUPOS.md`);
  - revisan los CODEOWNERS.
- **Archivos protegidos:** solo CODEOWNERS o admins pueden tocar `package.json`, `package-lock.json`, `angular.json`, `tsconfig*`, la configuración de lint y formato, `.github/**` y `.husky/**`. **Agregar una dependencia** (por ejemplo, una librería de Markdown) **se pide a un CODEOWNER**.
- **Agentes de IA:** leer `AGENTS.md` primero; **nunca correr `ng build` en local**; no usar bypass; consultar el Skill Hub de la cátedra. Los hooks de `.claude/` piden confirmación ante comandos destructivos.
- **Plan por cambio:** el repo commitea un plan en `odd/tasks/<cambio>.md` (objetivo, alcance, restricciones y checklist con verificación RED → GREEN). Las tareas de la comunidad hacen lo mismo. Ver el detalle por tarea en el backlog.

**Documentación del front desactualizada** (manda el código)
- `navbar.component.ts` no existe: la navegación está en `navigation.ts`.
- NgRx SignalStore no se usa.
- El README dice que `pre-commit` corre `format:check`; en realidad corre `check:staged`.
- `api.config.ts` dice que `/api` va a `:3000`; `proxy.conf.json` lo manda a `:8080`.
- Falta `PRODUCT.md`, que referencia `docs/design/SKILL.md`.
- Los scripts de `DEV_MODE.md` no existen.

## 6. Lecciones del prototipo

Antes de las tareas de front se armó un prototipo navegable de la comunidad (feed, hilo y formulario de pregunta). Vive en la rama local `prototype/community` de Jerónimo Guemberena; las capturas se piden a él. UX (Marti) lo aprobó el 2026-10-17. Esta sección registra los errores que aparecieron al prototipar y la regla que los evita; toda tarea de front de la comunidad la cumple. La verificación que la acompaña está en §4.

### 6.1 Errores que cometimos y cómo se evitan

| Error | Regla |
|---|---|
| Cards con fondo teñido del color del curso | **Color solo en el contorno**: superficie `--bg-surface`, franja superior de 5 px con el color de la cohorte (`cohort_color` de `GET /cohorts/{id}`; si falta, borde neutro) y el resto del borde mezclado con `--border-subtle` (`color-mix`). Vale para cards del feed, la pregunta y cada respuesta del hilo. La respuesta aceptada usa contorno de éxito en vez del color del curso. Nunca `border-left` de color (>1 px). |
| Cards de distinto alto y con demasiada info | Mismo alto siempre: título con clamp a 2 líneas, **un solo** badge de estado (Resuelta / Respondida / Sin respuesta), destacada como ícono estrella con texto accesible «Destacada», fila inferior con autor · tiempo, votos y respuestas como ícono + número armados con partes estructuradas (nunca un string unido), máximo 2 etiquetas + «+N». «Validada por el docente» no va en la card del feed, solo en el hilo. |
| Se quitó la vista Tarjetas/Lista | Se mantiene el selector Tarjetas / Lista (patrón `list-views` del front), recordado por persona en `localStorage` con try/catch. Lista = una columna; Tarjetas = grilla `auto-fill` de columnas ≥ 20rem con `grid-auto-rows: 1fr`. Ítems de grilla con `min-width: 0` y filas internas que puedan hacer wrap. |
| Paginación cuadrada y centrada | `generic-pagination` a ancho completo, como Ranking y Desafíos. **No** envolverla en un flex centrado: el host usa `container-type: inline-size` y queda con ancho 0. |
| Scroll interno en las secciones | Sin `overflow` ni alturas fijas en las páginas: solo scrollea la página. (Queda un scroll de 2 px que es del kit, `generic-tabs`; ver §2.3.) |
| Acciones como links subrayados al lado del texto | Layout tipo Reddit: **texto arriba, acciones abajo**. Abajo a la izquierda: votos en una «pastilla» horizontal (`<button genericButton>` con `aria-pressed` real) + Comentar (con contador) y Reportar como botones de ícono con `GenericTooltip`. Arriba a la derecha: menú ⋮ (`GenericDropdown`, ícono `more-vertical`) con «Editar» y «Eliminar» **solo texto, sin íconos**, solo en contenido propio; eliminar mantiene la confirmación inline. Abajo a la derecha: «Aceptar respuesta» (o «Quitar aceptación»). En pantallas < 30rem los votos siguen en la fila de acciones, nunca en columna lateral. |
| Títulos del hilo enormes y en fuente pixel | Pregunta, «Respuestas (N)» y «Tu respuesta» **del mismo tamaño** (~24 px, fuente de UI Chakra Petch en arcade). `GenericTitle` fuerza la fuente pixel en arcade, así que se usan `h1`/`h2` nativos con `--font-display` y la escala de tokens. |
| Pregunta y respuestas idénticas | La pregunta se separa de las respuestas con un divisor y espacio antes de «Respuestas»; la aceptada lleva contorno de éxito + badge «Respuesta aceptada»; «Validada por el docente» en tono info (azul), no dorado (dorado es «Destacada»). |
| Comentarios con borde izquierdo de color | Comentarios con sangría y superficie sutil; reportar/eliminar comentario como botón de ícono con tooltip. |
| Errores del formulario que no se borran | Validar al enviar y, después del primer envío, recalcular los errores a partir de los valores actuales (computed); el banner de resumen desaparece cuando no quedan errores. Test que falle primero. |
| Formulario de pregunta con espacio vacío a la derecha | Formulario centrado, como `user-create-page` del admin. |
| Toasts que quedan de una pantalla a otra | La página que abre un toast lo cierra al salir (salvo el de confirmación que justamente anuncia el destino, p. ej. «Pregunta publicada»). |
| Volver/breadcrumb que recargan la página | `generic-back-link` y los links de `generic-breadcrumb` hacen recarga completa: usar `(opened)` + `preventDefault()` + router, o `genericButton` con `routerLink`. |
| Tabs sin panel | `generic-tabs` apunta `aria-controls` a `panelId(id)`: renderizar un `role="tabpanel"` con ese id. |
| `title="…"` como input de componente | `ui:review` lo toma como texto de ayuda (UI-058): nombrar el input `heading`. |

### 6.2 Decisiones vigentes

- **Ruta:** pendiente de la cátedra (2026-10-18). Las dos opciones están en §1 y §5; no se da ninguna por cerrada. El prototipo usa la opción A (`/community` con entrada propia en la barra lateral). Tocar `core/layout/navigation` es de otro equipo: se coordina.
- **Ayuda contextual (botón i):** `app-help-hint` al lado del título, nunca adentro. Los textos los aprobó Jerónimo Guemberena (claves `community.help.*` en `src/assets/i18n/es.json` y `en.json` del prototipo) y van en: título «Comunidad» (feed), título «Resoluciones» encima del aviso de bloqueadas, «Respuestas» y «Tu respuesta» (hilo). El campo Etiquetas usa el `hint` del campo: «Entre 1 y 5, separadas por coma.» Nadie inventa textos de ayuda: se sigue `docs/skills/help-hint/` y los aprueba la persona.
- **El «i» en blanco:** ya hay una issue en el kit. No se toca `core/ui/help-hint` (lo mantiene Julieta Abadín).
- Los datos de otros servicios (XP, monedas) no se definen desde la comunidad.

## 7. Contrato JSON para consumir la API

Contrato fijado antes de que el front implemente feed, hilo y moderación ([issue #78](https://github.com/2026-P4-BE/tpi-community/issues/78)). Los tres endpoints que ya consumen (`/cohorts/{cohortId}`, `/cohorts/{cohortId}/me` y `/cohorts/{cohortId}/forums`) no cambian. Se suma `PUT /cohorts/{cohortId}/forums/order` para reordenar los foros (body `{"forum_ids": [...]}` con todos los foros de la cohorte, archivados incluidos; responde `200` con la lista en el nuevo orden), y `POST /cohorts/{cohortId}/forums` sin `display_order` deja el foro al final en lugar de en la posición 0; el `GET` no cambia.

- **Fuente del contrato:** Swagger de dev (`/swagger-ui.html`), una vez que el cambio de perfiles lo habilite solo en dev ([issue #76](https://github.com/2026-P4-BE/tpi-community/issues/76), queda deshabilitado en prod). Mientras tanto, esta sección y [ARQUITECTURA.md §5](ARQUITECTURA.md#5-api-por-módulo) son la referencia.
- **Paginación:** la forma es `{ items, page, size, total }` — `page` 0-based, `total` en **elementos**, no en páginas (las páginas se calculan: `ceil(total / size)`). `size` por defecto 20 y máximo 50 en feed y reportes; en el hilo, 50 y 100. Detalle completo en [ARQUITECTURA.md §5](ARQUITECTURA.md#5-api-por-módulo). No hay envelope `ApiResponse` ni `PaginatedResponse<T>`.
- **Límites de foros:** una cohorte tiene como máximo **50 foros**, archivados incluidos (borrar uno libera lugar, aunque el borrado es lógico; archivar no), así que `GET /cohorts/{cohortId}/forums` no se pagina y devuelve siempre la lista completa. El `POST` número 51 responde **409 con `type` `forum-limit-reached`**, `code` `COMMUNITY_FORUM_LIMIT_REACHED` y `params.max` (50): no lo confundas con el 409 `conflict` de «el foro tiene posts», conviene mostrar un mensaje propio y deshabilitar «Nuevo foro» al llegar a 50. La `description` admite hasta **400 caracteres** (el `FORUM_DESCRIPTION_MAX_LENGTH` del formulario); pasarse es 422 `VALIDATION_ERROR` con `errors[].field` `description`, `VALIDATION_TOO_LONG` y `params.max` 400. Una descripción vieja de más de 400 caracteres se sigue listando y un `PATCH` que no envía `description` no falla.
- **Roles en `/cohorts/{cohortId}/me`:** `cohort_role` solo puede ser `STUDENT | PROFESSOR | PROFESSOR_READ_ONLY | GESTOR | ADMIN`. `STUDENT_MODERATOR` **nunca** llega: un alumno moderador baja como `STUDENT` con `is_cohort_moderator: true`. `NONE` tampoco (403). El modelo del front puede modelar `cohort_role` como unión cerrada de esos 5 valores y derivar «es moderador» de `is_cohort_moderator`.
- **Nulos:** el back serializa los campos nulos (solo `locked_count` y `unlocks_at` de `FeedPageResponse` usan `NON_NULL`); los ejemplos de abajo los muestran tal cual.

Los ejemplos son la forma real que devuelve el back (DTO `FeedPageResponse`, `PostDetailResponse` y `ReportPageResponse`). El interceptor `caseConverter` del front los convierte a camelCase automáticamente.

### 7.1 Feed — `GET /api/community/cohorts/{cohortId}/posts?page=0&size=20`

```json
{
  "items": [
    {
      "id": "8f14e45f-ea8f-4a1b-9f3e-2d5c6a7b8c9d",
      "forum_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "post_type": "QUESTION",
      "title": "No entiendo cómo funciona el outbox",
      "status": "OPEN",
      "author": {
        "user_id": "b7d9e2f1-4c6a-4e8b-9d3f-1a2b3c4d5e6f",
        "display_name": "Ana Pérez",
        "avatar_url": null
      },
      "tags": [
        {
          "id": "d4c3b2a1-9f8e-4d7c-b6a5-4e3f2d1c0b9a",
          "name": "Outbox",
          "normalized_name": "outbox",
          "usage_count": 4
        }
      ],
      "score": 5,
      "answers_count": 2,
      "is_featured": false,
      "has_accepted_answer": true,
      "is_teacher_validated": false,
      "created_at": "2026-10-20T14:03:22Z"
    }
  ],
  "page": 0,
  "size": 20,
  "total": 47
}
```

Notas:
- `post_type`: `QUESTION` o `CHALLENGE_RESOLUTION` (con `challenge_id` en el hilo).
- `status`: `OPEN`, `LOCKED`, `HIDDEN` (oculto por moderación: solo moderadores/docentes abren el hilo y nunca aparece en el feed; la etiqueta dice «OCULTO»), `CLOSED`, `DUPLICATE` (ver [ARQUITECTURA.md](ARQUITECTURA.md#5-api-por-módulo)).
- `author.avatar_url` puede ser `null` (URL presigned de una hora cuando tpi-users lo resuelve).
- En la pestaña `resolutions` se agrega `locked_count` (y `unlocks_at` cuando aplica) a la respuesta.

### 7.2 Hilo — `GET /api/community/posts/{postId}?page=0&size=50`

`PostDetailResponse`: el post con sus respuestas (una página), comentarios y adjuntos.

```json
{
  "id": "8f14e45f-ea8f-4a1b-9f3e-2d5c6a7b8c9d",
  "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "forum_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "author_user_id": "b7d9e2f1-4c6a-4e8b-9d3f-1a2b3c4d5e6f",
  "author": {
    "user_id": "b7d9e2f1-4c6a-4e8b-9d3f-1a2b3c4d5e6f",
    "display_name": "Ana Pérez",
    "avatar_url": null
  },
  "post_type": "QUESTION",
  "challenge_id": null,
  "title": "No entiendo cómo funciona el outbox",
  "content_markdown": "Estoy implementando el outbox y publico dos veces el mismo evento...\n\n```java\noutbox.save(event);\n```",
  "content_format": "MARKDOWN",
  "status": "OPEN",
  "canonical_post_id": null,
  "canonical_post": null,
  "score": 5,
  "upvotes_count": 6,
  "downvotes_count": 1,
  "my_vote": 0,
  "answers_count": 2,
  "views_count": 31,
  "is_featured": false,
  "is_teacher_validated": false,
  "is_deleted": false,
  "created_at": "2026-10-20T14:03:22Z",
  "updated_at": "2026-10-20T15:41:07Z",
  "tags": [],
  "attachments": [
    {
      "id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "post_id": "8f14e45f-ea8f-4a1b-9f3e-2d5c6a7b8c9d",
      "filename": "Main.java",
      "file_size": 2048,
      "content_type": "text/x-java",
      "uploaded_by_user_id": "b7d9e2f1-4c6a-4e8b-9d3f-1a2b3c4d5e6f",
      "created_at": "2026-10-20T14:05:00Z"
    }
  ],
  "comments": [
    {
      "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
      "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
      "post_id": "8f14e45f-ea8f-4a1b-9f3e-2d5c6a7b8c9d",
      "answer_id": null,
      "author_user_id": "e0a1b2c3-d4e5-4f6a-8b7c-9d0e1f2a3b4c",
      "author": {
        "user_id": "e0a1b2c3-d4e5-4f6a-8b7c-9d0e1f2a3b4c",
        "display_name": "Carlos Ruiz",
        "avatar_url": null
      },
      "content_text": "¿Probaste con el deduplicador?",
      "content_format": "MARKDOWN",
      "is_hidden": false,
      "is_deleted": false,
      "created_at": "2026-10-20T14:20:10Z"
    }
  ],
  "answers": [
    {
      "id": "f4e3d2c1-b0a9-4877-9665-5443322110ff",
      "post_id": "8f14e45f-ea8f-4a1b-9f3e-2d5c6a7b8c9d",
      "author_user_id": "9c8b7a6f-5e4d-4321-8765-43210fedcba9",
      "content_markdown": "El outbox publica una sola vez: el `published_at` se pone después del send.",
      "content_format": "MARKDOWN",
      "score": 3,
      "upvotes_count": 3,
      "downvotes_count": 0,
      "my_vote": 0,
      "is_accepted": true,
      "is_teacher_validated": false,
      "is_hidden": false,
      "is_deleted": false,
      "created_at": "2026-10-20T14:30:00Z",
      "updated_at": "2026-10-20T14:30:00Z",
      "comments": [],
      "author": {
        "user_id": "9c8b7a6f-5e4d-4321-8765-43210fedcba9",
        "display_name": "Lucía Torres",
        "avatar_url": null
      }
    }
  ],
  "page": 0,
  "size": 50,
  "total_answers": 2,
  "total_pages": 1,
  "forum_archived": false,
  "agent_notes": [
    {
      "id": "e5f6a7b8-6666-4c7d-9e8f-000000000050",
      "trigger_type": "ANSWER",
      "trigger_id": "f4e3d2c1-b0a9-4877-9665-5443322110ff",
      "answer_id": "f4e3d2c1-b0a9-4877-9665-5443322110ff",
      "comment_id": null,
      "status": "READY",
      "content_markdown": "Según la Unidad 4, el outbox se marca como publicado después del envío...",
      "citations": [
        {
          "document_id": "0f8e7d6c-1111-4a2b-9c3d-000000000001",
          "document_name": "Unidad 4.pdf",
          "page_number": 12,
          "chunk_index": 4,
          "excerpt": "El relay marca published_at recién cuando el broker confirma..."
        }
      ],
      "agent": { "display_name": "Agente", "avatar_url": null },
      "is_hidden": false,
      "created_at": "2026-10-20T14:30:01Z"
    }
  ]
}
```

Notas:
- **`content_format` (formato del contenido):** acompaña al cuerpo en el post, en cada respuesta y en cada comentario, y también en las respuestas de crear y editar (`POST/PATCH` de posts, respuestas y comentarios). Los nombres `content_markdown` (posts y respuestas) y `content_text` (comentarios) **no cambian**: el formato lo dice `content_format`.
  - Posts y respuestas: `MARKDOWN` o `HTML` (los existentes son `MARKDOWN`). Comentarios: `MARKDOWN` (nuevos y editados) o `TEXT` (los escritos antes de que existieran los formatos; mostrarlos como texto plano para que un `*` o un `#` no cambie de aspecto).
  - Al crear, `content_format` es opcional y vale `MARKDOWN` si falta; un valor fuera de la lista es 422 `validation-failed` con `errors[].field = content_format` (en comentarios solo se acepta `MARKDOWN`). Al editar, si no se manda se conserva el formato guardado; si se manda, hay que mandar también el cuerpo (`PATCH /posts/{postId}` con `content_format` y sin `content_markdown` es 422). Editar un comentario viejo (`TEXT`) lo deja en `MARKDOWN`.
  - Es `null` cuando el cuerpo es `null` (contenido borrado, u oculto para quien no puede verlo).
  - El back guarda el cuerpo tal cual y **no lo sanitiza**: el `HTML` se dibuja con la lista cerrada de etiquetas del kit (`generic-markup-view`), sin estilos, imágenes, scripts ni iframes. En `MARKDOWN` el HTML escrito se muestra como texto.
  - El historial de ediciones (`GET /cohorts/{cohortId}/content-revisions`) trae `previous_content_format` (`MARKDOWN`, `HTML` o `TEXT`) junto a `previous_content`.
  - El `excerpt` del feed y el de las denuncias salen sin etiquetas cuando el cuerpo es `HTML`.
- **`agent_notes` (D19):** notas del agente pedidas con `@agente` en el post, una respuesta o un comentario, de la más vieja a la más nueva y sin paginar. No son respuestas: no tienen `score`, `my_vote` ni `is_accepted`, y no cuentan en `answers_count`. Se muestran como un bloque aparte con el badge "Agente" y sus fuentes, junto al mensaje que las pidió (`trigger_type` + `trigger_id`).
  - **Textos de cada estado (D19, definitivos).** llm-service solo manda texto cuando responde (`ANSWERED`) o cuando no encuentra material (`NO_SOURCE`, con su propio texto de abstención); en los demás casos `content_markdown` llega `null` y el texto es este. Van tal cual, sin mostrar el motivo técnico: el alumno no puede hacer nada distinto si fue la cuota o el freno de bucles, y un motivo de moderación no se le explica.

    | `status` | Cuándo pasa | Qué se muestra |
    |---|---|---|
    | `PENDING` | Se publicó la mención y llm-service todavía no contestó | "El agente está buscando en el material del curso…" (con un indicador de carga) |
    | `PENDING` después de 24 consultas (2 min) | llm-service no contestó a tiempo; la nota sigue pendiente y se completa sola o, si a los 10 minutos no llegó la respuesta, pasa a `FAILED` | "El agente está tardando más de lo habitual. Su respuesta va a aparecer acá cuando esté lista." (se deja de consultar; al recargar el hilo se vuelve a leer) |
    | `READY` con `citations` | Respondió con el material del curso | `content_markdown` (markdown simple, sin HTML) y debajo "Fuentes:" con cada `document_name`, la página si viene `page_number` y el `excerpt` |
    | `READY` sin `citations` | No encontró el tema en el material (`NO_SOURCE`) | `content_markdown` tal cual: es el texto de abstención de llm-service ("No encontré esto en el material de tu curso…") |
    | `BLOCKED` | La consulta o la respuesta no pasaron los controles de seguridad y moderación | "El agente no puede responder esta consulta. Probá reformularla o consultá a tu docente." |
    | `DISCARDED` | El agente está apagado en el curso o el curso no tiene IA | "El agente no está disponible en este curso." Se muestra solo al autor del mensaje que lo mencionó (el front lo sabe por el autor del post, la respuesta o el comentario de `trigger_id`) y a los docentes; para el resto la nota no se dibuja, porque no aporta nada al hilo |
    | `LIMITED` con `rate_limited = false` | Se agotó la cuota del alumno o se frenó un bucle de menciones en el hilo (lo decidió llm-service) | "El agente alcanzó su límite por ahora. Probá de nuevo más tarde." |
    | `LIMITED` con `rate_limited = true` | El alumno ya pidió 3 notas en este hilo en la última hora (`app.agent-notes.max-per-user-thread-hour`); la nota se crea al instante, nunca estuvo `PENDING` y no se llamó al agente | "Llegaste al límite de consultas al agente". No hay que esperar: el front deja de consultar apenas la ve, y las notas con `rate_limited = true` no cuentan para el límite |
    | `FAILED` | llm-service falló al procesar la mención, o no contestó en 10 minutos | "El agente no pudo responder en este momento. Probá de nuevo más tarde." |
    | Cualquiera con `is_hidden = true` | La nota, o el mensaje que la pidió, fue ocultada por moderación | Para quien no modera: "Nota del agente oculta por moderación." (sin texto ni fuentes). Los moderadores ven el contenido con la marca "Oculta" |

    **Contrato:** cada nota trae `rate_limited` (boolean). Solo es `true` en una `LIMITED` creada por el límite por usuario e hilo; en cualquier otra es `false`.

    **Seguridad:** `content_markdown` de una nota lo genera un modelo, no una persona. Se dibuja como markdown sanitizado, sin HTML crudo ni `innerHTML` directo, para que una respuesta con HTML o scripts no se ejecute en el navegador (XSS).

    Como no hay reintento automático, en `LIMITED` y `FAILED` el alumno vuelve a llamar al agente editando su mensaje o escribiendo uno nuevo con `@agente` (la edición dispara solo si agrega la mención; si ya la tenía, tiene que escribir un mensaje nuevo).
  - Con `is_hidden = true` (la nota o el mensaje que la pidió están ocultos), `content_markdown` es `null` y `citations` vacía para quien no modera.
  - Mientras haya una nota `PENDING`, el front vuelve a leer **solo las notas** con `GET /api/community/posts/{postId}/agent-notes` (`{ "items": [ ... ] }`, mismos permisos y enmascarado) cada 5 s, hasta 24 veces.
  - Los moderadores ocultan o restauran una nota con `POST /api/community/agent-notes/{noteId}/moderation` y se reporta con `target_type = AGENT_NOTE`.
  - **Privacidad:** el texto del mensaje (y el del post o la respuesta a la que contesta) va al modelo. La ayuda del foro tiene que avisarlo al lado de la mención a `@agente`.
- Cada elemento de `answers` es **plano**: los campos de la respuesta (`PostAnswerResponse`, incluidos sus `comments` anidados) más `author`. No hay envoltorio.
- `my_vote`: `1`, `-1` o `0` (también en el post y en cada respuesta).
- `forum_archived`: `true` si el foro del hilo está archivado. El hilo queda de solo lectura para participar: el back responde 409 con `type` `forum-archived` y `code` `COMMUNITY_FORUM_ARCHIVED` a publicar, responder, comentar, votar, aceptar, editar o borrar contenido y adjuntar archivos, así que el front oculta esas acciones. Las acciones de moderación (ocultar, cerrar, destacar, duplicado, reportes) siguen permitidas al staff.
- `canonical_post_id` / `canonical_post` (`{ id, title }`) solo tienen valor cuando `status = DUPLICATE`.
- La paginación de respuestas es la de `page` / `size` / `total_answers` / `total_pages` del propio objeto (`GET /posts/{postId}?page=&size=`, y también en PATCH y POST `/answers/{answerId}/accept`).

### 7.3 Bandeja de reportes — `GET /api/community/cohorts/{cohortId}/reports?status=PENDING&page=0&size=20`

```json
{
  "items": [
    {
      "id": "5a6b7c8d-9e0f-4a1b-8c2d-3e4f5a6b7c8d",
      "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
      "target_type": "POST",
      "target_id": "2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e",
      "target_post_id": "2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e",
      "reason": "SPAM",
      "description": "Publicidad repetida en tres foros.",
      "status": "PENDING",
      "reporter_user_id": "b7d9e2f1-4c6a-4e8b-9d3f-1a2b3c4d5e6f",
      "reporter_display_name": "Ana Pérez",
      "reporter_avatar_url": null,
      "created_at": "2026-10-21T13:10:00Z",
      "reviewed_by_user_id": null,
      "reviewed_by_display_name": null,
      "reviewed_at": null,
      "resolution_notes": null,
      "last_modified_at": null,
      "target_author_user_id": "1f2e3d4c-5b6a-4978-8a9b-0c1d2e3f4a5b",
      "target_author_display_name": "Marcos Sosa",
      "target_author_avatar_url": null,
      "target_excerpt": "¡Visitá mi sitio! ¡Visitá mi sitio!",
      "target_hidden": false
    }
  ],
  "page": 0,
  "size": 20,
  "total": 3
}
```

Notas:
- `status` del query y del item: `PENDING` (default), `RESOLVED`, `DISMISSED`.
- `target_type`: `POST`, `ANSWER`, `COMMENT` o `AGENT_NOTE`; `target_post_id` siempre apunta al post que contiene el target (es el propio target cuando es un POST).
- `reviewed_*`, `resolution_notes` y `last_modified_at` son `null` mientras el reporte está `PENDING`; con `target_hidden: null` cuando el contenido ya no existe.

### 7.4 Errores — contrato común (`code`, `params`, `errors`, `timestamp`)

Contrato común de errores del issue [#89](https://github.com/2026-P4-BE/tpi-community/issues/89), el mismo que ya usan los demás servicios. El front traduce por el slug de `type` y por status, y por `code` en algunos casos, nunca por texto: no muestra `detail`, que queda para los logs. Es **aditivo**: `type`, `title`, `status`, `detail`, `instance` y `requestId` siguen igual.

Toda respuesta 4xx/5xx es `application/problem+json` (RFC 9457) y trae siempre estos cuatro miembros, también las que genera Spring Security (401/403), las rutas inexistentes, 405, 415, los JSON mal formados y las excepciones no previstas:

| Miembro | Tipo | Qué es |
|---|---|---|
| `code` | string | Identificador estable (`SCREAMING_SNAKE_CASE`). Nunca se renombra ni se reutiliza. |
| `params` | objeto | Valores que interpola el mensaje traducido. `{}` si no hay. |
| `errors` | arreglo | Errores por campo `{ field, code, params, message }` en los 422 de validación. `[]` en el resto. |
| `timestamp` | string | Instante del fallo, ISO-8601 en UTC (`2026-10-22T03:21:40.450Z`). |

Ejemplo (los valores de `params` y los campos son ilustrativos):

```json
{
  "type": "https://tpi.utn.frc/errors/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "detail": "The request is not valid",
  "instance": "/api/community/cohorts/…/posts",
  "requestId": "9f1c…",
  "code": "VALIDATION_ERROR",
  "params": {},
  "errors": [
    { "field": "title", "code": "VALIDATION_TOO_LONG", "params": { "max": 200 }, "message": "must be at most 200 characters" },
    { "field": "content_markdown", "code": "VALIDATION_REQUIRED", "params": {}, "message": "must not be blank" }
  ],
  "timestamp": "2026-10-22T03:21:40.450Z"
}
```

- **`errors[].field`** usa el nombre `snake_case` del JSON (`content_markdown`, `tags[0]`). Nunca se devuelve el valor que mandó el cliente.
- **`errors[].message`** es el mensaje del framework, que se conserva por compatibilidad; traducí por `errors[].code`.
- Un `Retry-After` en los 503 sigue viajando como cabecera.

**Códigos de error** (el enum completo se publica como `enum` del campo `code` en el esquema `Problem` del OpenAPI):

| `code` | HTTP | `params` | Cuándo |
|---|---|---|---|
| `NOT_FOUND` | 404 | — | El recurso o la ruta no existen. |
| `UNAUTHORIZED` | 401 | — | La petición no trae identidad validada. |
| `FORBIDDEN` | 403 | — | Autenticado, pero sin permiso. |
| `VALIDATION_ERROR` | 422 | — | El cuerpo o los parámetros no son válidos; mirá `errors`. |
| `CONFLICT` | 409 | — | Choca con el estado actual del recurso. |
| `BAD_REQUEST` | 400 | — | Petición mal formada (JSON ilegible, parámetro de tipo incorrecto, …). |
| `METHOD_NOT_ALLOWED` | 405 | — | El método no está permitido en la ruta. |
| `NOT_ACCEPTABLE` | 406 | — | Ninguna representación coincide con `Accept`. |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | — | `Content-Type` no soportado. |
| `INTERNAL_ERROR` | 500 | — | Fallo inesperado; el detalle interno nunca se expone. |
| `SERVICE_UNAVAILABLE` | 503 | `dependency` (`challenges`, `courses`, `database`, `roadmap`, `storage`, `users`) | Una dependencia no responde, o `database` cuando el servicio no consiguió una conexión a tiempo (pool agotado); reintentar tras `Retry-After`. |
| `BAD_GATEWAY` | 502 | `dependency` | Una dependencia respondió algo ilegible. |
| `COMMUNITY_READ_ONLY` | 409 | — | La comunidad está archivada y rechaza escrituras. |
| `COMMUNITY_SELF_VOTE` | 422 | — | Votar contenido propio. |
| `COMMUNITY_ATTACHMENT_TOO_LARGE` | 413 | `max` (bytes) | El adjunto supera el tamaño permitido. |
| `COMMUNITY_ATTACHMENT_TYPE_NOT_ALLOWED` | 415 | `allowed` (tipos MIME) | El tipo del adjunto no está permitido. |
| `COMMUNITY_CHALLENGE_NOT_FOUND` | 422 | — | El desafío referenciado no existe. |
| `COMMUNITY_CHALLENGE_NOT_PUBLISHED` | 422 | — | El desafío referenciado no está publicado. |
| `COMMUNITY_RESOLUTION_NOT_ALLOWED_YET` | 403 | — | Todavía no se puede ver la resolución del desafío. |
| `COMMUNITY_EDIT_WINDOW_EXPIRED` | 409 | `minutes` (plazo) | El autor ya no puede editar: venció su plazo. El front lo anticipa con `editable_until` del post, la respuesta o el comentario (`null` = sin límite). |
| `COMMUNITY_FORUM_LIMIT_REACHED` | 409 | `max` (foros por cohorte) | La cohorte ya tiene el máximo de foros (50, archivados incluidos); `type` `forum-limit-reached`. Distinto del `CONFLICT` 409 de «el foro tiene posts». |
| `COMMUNITY_FORUM_ARCHIVED` | 409 | — | El foro está archivado y rechaza publicar, responder, comentar, votar, aceptar, editar, borrar y adjuntar; `type` `forum-archived`. Distinto del `CONFLICT` 409 de una publicación bloqueada. |

**Códigos de campo** (`errors[].code`):

| `code` | `params` | Cuándo |
|---|---|---|
| `VALIDATION_REQUIRED` | — | Falta el campo o está en blanco. |
| `VALIDATION_TOO_LONG` | `max` | Supera el largo máximo. |
| `VALIDATION_TOO_SHORT` | `min` | No llega al largo mínimo. |
| `VALIDATION_OUT_OF_RANGE` | `min` y/o `max` | Número fuera de rango. |
| `VALIDATION_INVALID_FORMAT` | — | No cumple el formato esperado. |
| `VALIDATION_INVALID` | — | Inválido por un motivo sin código más específico. |

Notas:
- El slug del `type` (`not-found`, `access-denied`, `validation-failed`, `not-authenticated`, `bad-gateway`, …) se mantiene, pero ya no hace falta para traducir.
- Un **502 `BAD_GATEWAY`** es nuevo: hoy lo devuelve el conteo de intentos abiertos del motor de desafíos cuando responde un cuerpo sin `open_count` válido (antes salía como 503).
- Los casos de error de HU-C6 (reportes y moderación) usan los mismos códigos: un reporte repetido es `CONFLICT` (409) y una comunidad archivada es `COMMUNITY_READ_ONLY` (409).
