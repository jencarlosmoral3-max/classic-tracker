# Handoff — Classic Physique Tracker

Documento vivo. Se actualiza al cerrar cada cambio.

## Estado actual
- PWA estática (`index.html` + `sw.js`), datos en `localStorage`. Sin build, sin CI.
- Programa UL/PPL 5 días, objetivo recomposición con enfoque Classic Physique.

## Registro de cambios

### 2026-12-10 — Fix: "Terminar sesión" no cerraba la sesión
**Síntoma:** tras pulsar "Terminar sesión", el inicio seguía mostrando "Continuar sesión".
**Causa raíz:** no existía estado "terminada". El botón usaba la misma acción `close` que la ✕ (solo `S.active=null`) y el inicio muestra "Continuar" con ≥1 serie anotada.
**Cambio:** campo `fin` en el registro de sesión. Acción nueva `finish` (botón "Terminar sesión") que pone `fin`, guarda y cierra. `openSession` conserva `fin` al reabrir. Inicio con `fin`: "Sesión terminada · N de M series", botón "Revisar sesión" y vuelve "Entrenar otra sesión". La ✕ sigue siendo pausa. `sw.js` → `cpt-v20`.
**Decisión:** reabrir una sesión terminada para editarla no le quita `fin`. Sesiones viejas sin `fin` se comportan como antes.
**Verificado:** `node --check`; Playwright en local (empezar, anotar, ✕ = "Continuar", terminar = "Revisar sesión", recarga y edición conservan `fin` en `localStorage`); `/codex-debug verify-fix`: `fixes_root_cause`; `/ponytail-review` sin hallazgos.
**No verificado:** en el teléfono tras el deploy.
**Revertir:** `git revert` del commit.

### 2026-12-10 — Dieta y horario para entrenar a las 10:00 (semana 8)
**Por qué:** el CTO pasa a entrenar entre 10:00 y 11:00 todos los días de pesas. Las 4 plantillas de dieta estaban armadas alrededor de horarios de clase con entreno por la tarde (15:00–17:30).

**Cambio:**
- `DIETA`: 4 plantillas (`lun`, `marjue`, `viesab`, `off`) → 2 (`ent`, `off`). `ent` reordena bloques ya validados: desayuno pre-entreno 7:30 · almuerzo post-entreno 11:30 · merienda 15:30 · cena 19:30 · yogur 22:00. 2648 kcal, P189 C346 G58.
- `off` igual (2149 kcal); solo cambia la nota del almuerzo que citaba la clase del miércoles.
- `DIETDOW` y chips de la pestaña Dieta a `ent`/`off`. Guard `DIETA[S.diet]` por si queda una clave vieja en memoria.
- `PROGRAM.*.hora` = `"10:00"`. Lista del súper y prep recalculadas para 5 días `ent` + 2 `off`. Nota en cardio: caminar separado de la sesión.
- `sw.js`: `cpt-v19`.

**Decisiones:**
- No se tocaron calorías ni macros totales: cambiar la hora del entreno es un cambio de reparto, no de energía. Media semanal pasa de ~2484 a ~2518 kcal/día (+34, dentro del ruido). Ajustar totales depende de la tendencia de peso real (Progreso → Gasto real), que vive en el teléfono.
- Supuesto: despertar ~7:00. Si es más tarde, la nota del desayuno indica mover el plátano a las 9:30.
- `tdeeReal()` usa `planKcalMedia()` sobre todo el historial: el +34 kcal se aplica también a semanas anteriores. Efecto despreciable.

**Verificado:** `node --check` del script inline y de `sw.js`; `DIETA` parsea y `tot` = suma de comidas en `ent` (en `off` la grasa suma 57 vs `tot` 56, ya venía así).
**No verificado:** la app en navegador/teléfono tras el deploy.
**Revertir:** `git revert` del commit de este cambio.

### 2026-11-25 — Más deltoide lateral y posterior, menos anterior
**Por qué:** el lateral tenía 7 series directas/semana (prioridad de la categoría) y el posterior solo 1 día/semana, mientras el anterior recibía ~15 series entre press inclinado, plano, militar y Arnold. En recomposición se reparte volumen en vez de sumarlo.

**Cambio:**
- Push: `arnold` (Press Arnold, 2 series) → `yraise` (Y-raise en banco inclinado, 3 × 12–15). Id nuevo a propósito: el historial "la vez anterior" se busca por id.
- Upper: `revcab` (Pájaros en polea cruzada, 2 × 15–20) en superserie B con `latdb`.
- `WU`: `yraise:0`, `revcab:0`. Tabla de volumen del Plan actualizada (lateral 10, posterior 8).
- `sw.js`: `cpt-v18` para que la PWA instalada tome el shell nuevo.

**Decisiones:**
- Trapecio superior sin trabajo directo, a propósito (Classic premia la V; trapecio alto estrecha visualmente el hombro). Medio/inferior cubiertos por remos, face pull, pájaros, Y-raise.
- Sesiones `arnold` viejas quedan en `localStorage` como entradas huérfanas: cuentan en volumen/series del historial, no rompen nada.

**Verificado:** `node --check` del script inline y de `sw.js`; `/code-review` sin hallazgos.
**No verificado:** la app abierta en navegador/teléfono tras el deploy.
**Revertir:** `git revert` del commit de este cambio.
