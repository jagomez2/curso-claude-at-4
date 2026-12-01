---
name: implement-plan
description: Implementa una issue de GitHub a partir del plan comentado en ella, usando git worktrees (uno por agente y un worktree principal de integración), verifica el resultado y deja preparada una pull request para revisión. Si la issue no tiene plan, se detiene y pide planificarla antes.
---

# implement-plan

Uso: `/implement-plan <número de issue>`

Requisitos: `gh` autenticado, árbol principal limpio en `main` y acceso de escritura al remoto `origin`.

## Modelo de trabajo: git worktrees

Toda la implementación se hace en **git worktrees**, nunca cambiando de rama en el checkout principal del repositorio.

- **Worktree principal (de integración)**: siempre existe, uno por issue. Es el único lugar donde se juntan los cambios de todos los agentes, se resuelven conflictos, se comprueba que todo funciona y se genera la PR. Vive en `<directorio padre del repo>/<nombre del repo>-worktrees/issue-<número>-<slug>/` y tiene la rama `issue-<número>-<slug>`.
- **Worktrees de agente**: si varios agentes trabajan en la misma issue, cada uno tiene su propio worktree y su propia rama `issue-<número>-<slug>-<agente>`, creada desde la rama de integración. Viven en `<directorio padre>/<nombre del repo>-worktrees/issue-<número>-<slug>-<agente>/`. Cada agente solo toca su worktree y hace commits en su rama.
- Si solo trabaja un agente, implementa directamente en el worktree principal; no hace falta crear otro.
- Nunca se trabaja directamente en `main` ni en el checkout principal del repositorio.

Cada worktree nuevo necesita sus dependencias: ejecuta `npm install` en la raíz del worktree (los workspaces no se comparten entre worktrees). Si la API necesita `.env` y no está en git, cópialo desde el repo original sin añadirlo a ningún commit.

## Pasos

1. **Leer la issue y su plan.**
   - `gh issue view <número> --comments` para leer la issue completa.
   - Busca el último comentario cuyo texto empiece por `## Plan de implementación`.
   - **Si no existe ese comentario, para aquí.** No implementes nada. Indica al usuario que la issue no tiene plan y que primero hay que planificarla con `/plan-feature <número>`.
   - Si la issue está cerrada, dilo y para.
   - Lee también `CLAUDE.md` y `docs/arquitectura/arquitectura-api.md` si el plan toca la API.
   - Divide los "Pasos de implementación" del plan en tareas independientes y decide cuántos agentes hacen falta. Si las tareas tocan los mismos ficheros, mejor un solo agente.

2. **Preparar los worktrees.**
   - Comprueba que el checkout principal esté limpio (`git status`). Si hay cambios ajenos a la issue, no los mezcles: pregunta antes.
   - Actualiza `main` (`git fetch origin` y `git switch main` + `git pull --ff-only` en el checkout principal, si estaba limpio).
   - Crea el worktree principal: `git worktree add -b issue-<número>-<slug> <ruta> main`, y ejecuta `npm install` dentro.
   - Si hay varios agentes, para cada uno: `git worktree add -b issue-<número>-<slug>-<agente> <ruta-agente> issue-<número>-<slug>` y `npm install` en esa ruta.

3. **Implementar** en cada worktree de agente según su tarea del plan:
   - Cada agente trabaja solo en su worktree y hace commits en su propia rama. No toca el worktree principal ni otros worktrees.
   - Respeta la arquitectura descrita en `CLAUDE.md`: rutas, controladores, servicios y repositorios en la API; `packages/web-shared` para código común de frontend.
   - Usa los alias de rutas de `packages/api/tsconfig.json` e imports con extensión `.js`.
   - Si una librería no se comporta como esperas, consulta su documentación en lugar de suponer.
   - Si un paso del plan no encaja con el código real, ajusta lo mínimo y anótalo para la PR.
   - Nunca edites ficheros bajo `constants.js` / `CONSTANTS.js` (los bloquean los hooks del proyecto).

4. **Integrar en el worktree principal.** Solo lo hace el worktree principal.
   - Fusiona cada rama de agente con `git merge --no-ff <rama-agente>`.
   - Resuelve los conflictos aquí, revisando que el resultado conserve la intención de cada agente y el plan.
   - Tras integrar todo, elimina los worktrees de agente con `git worktree remove` y borra sus ramas locales con `git branch -d` (solo si ya están fusionadas).

5. **Verificar** en el worktree principal, según la sección "Verificación" del plan. Como mínimo:
   - `npm test` (API, vitest).
   - `cd packages/api && npx tsc --noEmit`. Hay 12 errores previos conocidos, todos en `src/scripts/seed.ts`; cualquier error nuevo es responsabilidad de este cambio.
   - Si se tocó un frontend: `npm run build -w @resttek/<paquete>`.
   - Si el plan pide peticiones HTTP: arranca la API con `NODE_ENV=test` (base en memoria) y prueba con curl. No uses `packages/api/resttek.db` para pruebas que escriban.
   - Si algo falla, corrígelo en el worktree principal o dilo explícitamente. No des nada por verificado si no lo has ejecutado.

6. **Commit.** Usa Conventional Commits (`feat`, `fix`, `refactor`, `test`, `docs`...) en imperativo y minúsculas, y termina el mensaje con `Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>`. Añade solo los ficheros relacionados con la issue. No añadas `.env`, bases de datos `*.db` ni credenciales. Los commits de integración y de correcciones se hacen en el worktree principal.

7. **Push y PR.** Desde el worktree principal:
   - `git push -u origin issue-<número>-<slug>`.
   - Crea la PR con `gh pr create --base main --head issue-<número>-<slug> --title "<título>" --body-file <fichero en el scratchpad>`. El cuerpo debe incluir:
     - Resumen de lo implementado, reparto entre agentes y decisiones tomadas frente al plan.
     - Cómo se verificó y el resultado real (comandos ejecutados).
     - Lo pendiente o los riesgos, si los hay.
     - `Refs #<número>` (no `Closes`, para que la issue se cierre al revisar y mergear).
     - Al final, la línea `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
   - Deja la PR lista para revisión (no en borrador salvo que el usuario lo pida).

8. **Informar en el chat**: enlace a la PR, rama, ruta del worktree principal, resumen de cambios, resultado de la verificación y lo pendiente. Si algún paso quedó sin hacer o la verificación falló, dilo primero.

9. **Avisar por Slack.** Usa `mcp__slack__slack_post_message` con `channel_id` = `C0CN0UV4VBQ` (canal `curso-claude`, ID fijo: no hace falta listar canales) y un texto corto en español:
   ```
   *PR lista para revisión: #<número> <título de la issue>*
   Hecho: <resumen en 2-4 frases>
   PR: <enlace> · Rama: <rama>
   Verificación: <qué se probó y resultado>
   Pendiente: <o "nada">
   ```
   Si algún paso quedó sin hacer o la verificación falló, el aviso debe decirlo. Si la herramienta de Slack no está disponible o el envío falla, dilo en el chat con el error. No des por enviado un aviso que no se ha enviado.

## Reglas

- Sin plan en la issue no hay implementación.
- Todo el código se implementa en git worktrees. Cada agente tiene su worktree; siempre hay un worktree principal que integra, verifica y genera la PR.
- Nunca hagas push a `main`, ni merge de la PR. La revisión y el merge los hace una persona.
- No borres datos de la base de datos de desarrollo.
- No añadas un comentario de estado a la issue salvo que el usuario lo pida.
