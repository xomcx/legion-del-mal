---
name: git-visualizer
description: Diagnoses Git repository issues (rebases, detached HEAD, merge conflicts, diverged branches) in read-only mode and creates an interactive step-by-step animated HTML diagram in Spanish using the real commit hashes, branch names, and exact commands needed to resolve the situation. Use when the user asks to visualize, animate, or graphically understand a Git state, conflict, rebase, merge, or pull/push problem.
---

# Visualizador Interactivo de Git

Usa esta skill cuando el usuario quiera **entender visualmente** un problema o estado de Git (rebase pausado, `HEAD` separado, conflictos, ramas divergentes, diferencia entre `rebase` y `merge`, etc.).

## Flujo de trabajo

1. **Inspección de solo lectura (nunca modifiques el repo sin permiso):**
   Ejecuta en una sola llamada los comandos de diagnóstico:
   - `git status`
   - `git branch -vv`
   - `git log --oneline --graph --all --decorate -n 10`
   - Si aplica comparar con GitHub sin tocar el repo: `git ls-remote origin HEAD refs/heads/main`

2. **Mapea el estado real:**
   Identifica los hashes exactos y nombres reales del repositorio:
   - Commit común (ancestro).
   - Commit remoto (`origin/<rama>`).
   - Commit local (`<rama>`).
   - Estado intermedio (`HEAD` separado, conflicto `UU <archivo>`, o commit creado durante el rebase).
   - Pasos exactos que faltan para resolverlo y sincronizar.

3. **Crea el diagrama animado inline (`generative_ui`):**
   - Lee `generative_ui/SKILL.md` antes si necesitas verificar las reglas de estilo.
   - Guarda un archivo HTML autocontenido en el directorio de artefactos con `ArtifactMetadata` (`UserFacing: true`, `RequestFeedback: false`).
   - Usa Tailwind (`https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js`) y variables semánticas (`--background`, `--card`, `--card-border`, `--foreground`, `--muted-foreground`, `--primary`, `--warning`, `--success`, `--chart-1`, `--chart-2`).
   - Layout compacto (`<= 450px` de alto, sin tarjeta externa, `bg-transparent`) para poder embeberlo con `<agent-embed src="file:///.../archivo.html"></agent-embed>`.
   - Incluye:
     - Barra de controles compacta: **Pausar/Reproducir**, **◀ / ▶**, **Reiniciar** y (cuando aplique) selector comparativo (ej. `pull.rebase = true` vs `merge (false)`).
     - SVG animado con transiciones suaves (`transform` y `opacity`) mostrando los hashes y ramas **reales** del usuario.
     - Etiqueta **`← Estás aquí`** en el paso exacto donde se encuentra actualmente el repositorio.
     - Pie de paso con: número (`Paso X/Y`), título corto, explicación de 1 línea en español y el comando exacto en `<code>`.

4. **Actualización en seguimiento:**
   - Si el usuario ejecuta un comando nuevo (por ejemplo `git add`, `git commit`, `git rebase --continue`), vuelve a inspeccionar el estado en solo lectura y actualiza el mismo HTML para mover **`← Estás aquí`** al nuevo paso con el hash recién creado.

5. **Respuesta al usuario:**
   - Inserta `<agent-embed src="file:///..."></agent-embed>`.
   - Resume en 2–3 líneas dónde está ahora y los comandos exactos que faltan (sin ejecutarlos a menos que el usuario lo pida).
