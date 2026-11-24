---
description: Crea un commit siguiendo la especificación Conventional Commits
argument-hint: [mensaje o contexto opcional]
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git add:*), Bash(git commit:*), Bash(git rev-parse:*)
---

Crea un commit para los cambios actuales siguiendo la especificación Conventional Commits 1.0.0.

Contexto adicional del usuario (puede estar vacío): $ARGUMENTS

Pasos:

1. Comprueba que estamos en un repositorio git con `git rev-parse --is-inside-work-tree`. Si no lo es, dilo y para.
2. Revisa el estado con `git status`, el diff con `git diff` y `git diff --staged`, y el estilo de mensajes recientes con `git log --oneline -10`.
3. Si hay cambios sin preparar que no pertenecen claramente a la misma tarea, no los mezcles: indica cuáles incluirías y pregunta antes de seguir. Si no hay nada preparado, añade con `git add` solo los ficheros relacionados entre sí. No añadas ficheros que parezcan secretos (`.env`, credenciales, claves).

4. Redacta el mensaje con este formato:

   ```
   <tipo>(<ámbito opcional>): <descripción en imperativo, minúsculas, sin punto final, máximo ~72 caracteres>

   <cuerpo opcional: el porqué del cambio, líneas de hasta 72 caracteres>

   <pie opcional: BREAKING CHANGE: ... o referencias a issues>

   Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
   ```

   Tipos permitidos: `feat` (nueva funcionalidad), `fix` (corrección de error), `docs`, `style` (formato, sin cambio de lógica), `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Si un cambio rompe la compatibilidad, añade `!` tras el tipo o el ámbito y un pie `BREAKING CHANGE:`.

   Usa el ámbito del paquete o módulo afectado cuando sea claro (por ejemplo `api`, `web-admin`, `web-clientes`, `order`). Escribe la descripción en el mismo idioma que el historial reciente del repositorio.
5. Usa la herramienta `AskUserQuestion` para preguntarle al usuario si el mensaje le parece correcto. Si no, entonces redacta otro y le vuelves a preguntar. Cuando te de el ok, sigue con los siguientes pasos. 

6. Crea el commit con `git commit` pasando el mensaje completo (por ejemplo con un heredoc para conservar los saltos de línea).
7. Muestra el resultado con `git log -1 --stat` y no hagas push.

Si el contexto del usuario describe el cambio, úsalo para el tipo y la descripción. Si el diff mezcla varios tipos de cambio, propón dividirlo en varios commits en lugar de forzar un único mensaje.
