# Caza EN · 2026-12-06 (domingo) · lint de la cola, tarde

Corrida de la tarde (18:37 America/Argentina/Buenos_Aires). Domingo = lint de la cola de EN y nada más
(`cazas/nube/NUBE.md` §5). La lint de la mañana (`2026-12-06-en-lint-cola.md`) sigue vigente; esta corrida solo
hizo la tarea que esa lint dejó para el C del miércoles 09-12: ubicar por nombre las páginas EN sin page_id que la
mañana no buscó. Conector de Meta cargado sin problemas. Decisión tomada sin preguntar: mismo alcance que la lint
tarde de BR (búsquedas por nombre + conteo de lo ubicado), sin tarjetas.

## Cobertura

- Búsquedas por nombre, `countries: ["US","GB"]`, `ad_active_status: ALL`, `limit: 25`: `PassPath NCLEX` (113 est.),
  `Knitter's Treasure Chest` (462 250 est., short-dramas), `Business Toolkit manager` (811 est.), `Ash & Parchment`
  (210 203 est., novelas), `Go CDL Pro` (149 est.), `Church Media Templates` (1295 est.; para Divine & Modest y Amen & Ash).
- Conteo por `page_ids` + `countries: ["US"]` + ACTIVE, `limit: 50`: 1 página (Go CDL Pro).
- Cruce con Operadores: Med Spa Documents Kit (1318045718067882) y Eureka.labs (1093038623903745) ya tenían page_id;
  la lint de la mañana los mandó «por nombre» por error: el C del 09-12 los mide por `page_ids`.

## Resultados

| Página | page_id | Cohorte / activos US | Fechas de creación | Lectura |
|---|---|---|---|---|
| Go CDL Pro | 1066314876557111 | 13 / ≥50 (99 est., piso) | 7 fechas: 17-11, 18-11, 02-12, 03-12, 04-12, 05-12, 06-12 | No es zombi: relanzó con copys de dolor («Tried everything and the CDL test still will not stick», «I blanked on 7 questions in one practice run», «His practice scores were perfect. He still could not answer out loud»). La cohorte son los ads del 17-18/11 («Prep Like You Mean It», «One Card at a Time», «Know What to Study First»). Pasa el número; quedan abiertas dos dudas del gate: si el producto son flashcards físicas («One Card at a Time») o PDF/app, y el embudo (la API no trae URL). Domingo: no es tarjeta; el C del 09-12 lo tiene que resolver. |
| PassPath | — | — | — | sin match: `PassPath NCLEX` trae Path to Nursing (guía de enfermería $50, todo del 06-12), Gradens, Archer Nursing, Nurse Nicole (persona). Path to Nursing = semilla a mirar en el C si sigue viva. |
| Knitter's Treasure Chest | — | — | — | sin match (short-dramas). |
| Business Toolkit | — | — | — | sin match; sale «Pet Care Business Toolkit» (Sabrina, 06-12) y Excel Sheets Pro (apagada, ya en Operadores). |
| Ash & Parchment | — | — | — | sin match (novelas «Endless Stories»). |
| Divine & Modest · Amen & Ash | — | — | — | sin match con `Church Media Templates`; salen Church in Order, Church Policy, Recursos Worship, Mission Designer (ya tarjeta), NewChurches, Flock&Canvas. |

Longevidad por API, snapshot no verificado desde la nube.

## Cambios escritos

- `cazas/cola.md`: fila nueva en Operadores (Go CDL Pro), nota «lint EN 2026-12-06 tarde» en
  `examenes-ilustrados/oficios-licencias`, 1 fila de trampas, línea en la bitácora. Sin cambios de estado.
- `cazas/bandeja.md`: una línea bajo `TARJETAS-EN`.
- `log.md`: una línea.

## Trampas nuevas

- Nombres de página genéricos como search_terms (`Knitter's Treasure Chest`, `Ash & Parchment`) traen
  short-dramas y novelas; solo sirven si el nombre sale en el copy (Go CDL Pro sí).
