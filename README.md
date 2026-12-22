# devloop

Semáforo en la barra de menú del Mac para ver cada bucle de desarrollo abierto
(**ticket de Jira → sesión de agente → PR**) y cerrarlo de forma explícita.

## Por qué

Con agentes (Claude Code y similares) llevamos más trabajo en paralelo: antes 1–2
tickets, ahora 4–6, con sesiones abiertas y PRs a medias. Eso genera:

- **Niebla atencional:** pierdes la pista de en qué estado está cada cosa.
- **Bucles abiertos:** el trabajo no se termina de cerrar y no libera el margen
  mental que ocupa.

devloop saca esos bucles de la cabeza y los pone a la vista, para que cerrarlos sea
un gesto consciente. Nace para la demo de la KS «Perdiendo el hilo» (Alejandro y
Hugo), pero la idea es que sea útil en el día a día.

## Spec inicial (v0)

### Alcance

- Funciona en los Mac de Alejandro y Hugo. No se distribuye al equipo (todavía).
- Debe estar lista para una **demo en vivo** en la KS.
- **Agnóstica de herramientas:** no depende de Orca ni de un agente concreto. Hoy
  usamos Claude Code, mañana puede ser otro.
- **Fuera de alcance:** el despliegue. En nuestro flujo, ticket cerrado = desplegado.

### Plataforma

- Plugin de [SwiftBar](https://github.com/swiftbar/SwiftBar) (`brew install swiftbar`):
  un script que imprime el menú y SwiftBar lo refresca cada X segundos.
- Lenguaje del script: por decidir (propuesta: TypeScript con Bun/Node, o Python).
- Si gusta tras la KS, la lógica se puede reaprovechar en una app nativa
  (`MenuBarExtra` en Swift).

### Modelo: la rama de git es el eje

Todo se enlaza a partir de la rama, que es lo único común a cualquier herramienta.

| Enlace | Cómo |
|---|---|
| Sesión → rama | Claude Code guarda cada sesión en `~/.claude/projects/<carpeta>/<id>.jsonl`; cada línea lleva `cwd` y `gitBranch`. |
| Rama → ticket | La clave va en el nombre de la rama: `feat/trd-5059-…` → `TRD-5059`. |
| Rama → PR | `gh pr list --head <rama> --state all --json number,state,isDraft,mergedAt,url` |
| Estado del ticket | API REST de Jira con token (`JIRA_EMAIL` + `JIRA_API_TOKEN`). |

**Convención necesaria:** una rama por ticket, con la clave en el nombre.

### Fuentes intercambiables

Cada fuente es una pieza con la misma interfaz, para poder cambiarla o añadir otras:

- **Sesiones de agente:** Claude Code primero (opencode u otros, después).
- **Tickets:** Jira.
- **PRs:** GitHub vía `gh`.

### ¿Sigue abierta la sesión?

El `.jsonl` existe aunque la sesión esté cerrada. Dos opciones (por decidir):

1. **Procesos vivos:** buscar procesos `claude` y su carpeta de trabajo (`lsof`/`ps`).
   Rápido de montar, más frágil.
2. **Hooks `SessionStart`/`SessionEnd`** de Claude Code que escriben el estado en un
   fichero (p. ej. `~/.devloop/sessions.json`). Más fiable, requiere configurarlo.

### Estados por columna

| Columna | Valores |
|---|---|
| Ticket (Jira) | En curso · Cerrado |
| Sesión | Abierta · Cerrada |
| PR | Sin PR · Draft · Abierta · Mergeada |

### Semáforo por fila

| Color | Significado | Ejemplo |
|---|---|---|
| 🟡 En marcha | Trabajo en curso coherente | Ticket en curso, sesión abierta, PR draft |
| 🔴 Incoherente | Algo se quedó sin cerrar | PR mergeada pero ticket en curso; ticket cerrado pero sesión abierta |
| 🟢 Alineado | Todo cerrado: ticket cerrado, PR mergeada, sesión cerrada | Listo para **Cerrar loop** |

Ejemplo del panel:

```
TRD-5059  En curso  Abierta  Draft     🟡 En marcha
TRD-5041  En curso  Cerrada  Mergeada  🔴 Ticket sin cerrar
TRD-5032  Cerrado   Abierta  Mergeada  🔴 Sesión que sobra
TRD-5020  Cerrado   Cerrada  Mergeada  🟢 Listo → [Cerrar loop]
```

### «Cerrar loop»

- Acción **manual** del menú en las filas en verde. Es a propósito: el gesto de
  cerrar es parte del mensaje.
- Al pulsarla, la fila desaparece del panel (se guarda la clave en un fichero local
  de bucles cerrados, p. ej. `~/.devloop/closed.json`).
- Cada fila enlaza al ticket, a la PR y a la carpeta de la sesión.

### Configuración

Fichero local fuera del repo (nunca se sube un token):

```env
JIRA_BASE_URL=https://<org>.atlassian.net
JIRA_EMAIL=...
JIRA_API_TOKEN=...
REFRESH_SECONDS=60
```

### Riesgos conocidos

- Ramas sin clave de ticket: no se pueden enlazar a Jira (mostrarlas aparte o ignorarlas).
- Varias sesiones en la misma rama: agruparlas en una fila.
- Límites de la API de Jira: cachear el estado entre refrescos.

### Para la demo

- Datos reales de nuestros tickets en curso.
- **Plan B:** vídeo o capturas grabados de antemano por si falla algo en directo.

## Decisiones abiertas

- [ ] Lenguaje del script.
- [ ] Cómo detectar sesiones abiertas (procesos vs. hooks).
- [ ] Nombre definitivo (provisional: devloop).
