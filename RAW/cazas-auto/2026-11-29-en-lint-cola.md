# Caza EN · 2026-11-29 (domingo) · lint de la cola

Corrida de la mañana (06:38 America/Argentina/Buenos_Aires). Domingo = lint de la cola de EN y nada más
(`cazas/nube/NUBE.md` §5). No se corrió ninguna búsqueda en la Biblioteca de anuncios; el conector de Meta
(`ads_library_search`) se cargó bien. Las mediciones que se re-sellaron salen de los informes de las corridas C del
25-11 (`2026-11-25-en-c-operadores.md`) y del 28-11 (`2026-11-28-en-C-agenda.md`), no de consultas nuevas.

## Cobertura

- Nodos EN revisados en «El árbol»: 180 (26 `profundo`, 153 `superficial`, 1 `virgen`).
- Filas de «Operadores a seguir» con US/GB: 99.
- Cruces: `cazas/descartados.md` (sin 🟡), agenda de `cazas/cazas.md` (vacía), bandeja EN (57 tarjetas pendientes;
  la tabla «Revisiones» sigue vacía).

## Hallazgos del lint

1. **Nodos sin tocar > 30 días:** ninguno. Los más viejos son los de `ciberseguridad/plantillas-nist`, del 2026-11-09 (20 días).
2. **🟡 vencidos:** ninguno.
3. **Re-mediciones con fecha cumplida (≤ 2026-11-29) sin fecha nueva: 43 filas** (21 del árbol, 22 de Operadores).
   Igual que en BR, los C del 25 y del 28-11 midieron casi todo pero no re-sellaron la cola. Se copió la última
   medición y se puso fecha nueva («lint EN 2026-11-29: … → re-medir …»):
   - **→ C del miércoles 2026-12-02:** páginas **nunca medidas porque no tienen fila con page_id** en Operadores
     (3.ª vez que se pasan: el C tiene que buscarlas por nombre): Med Notes Guide, PassPath (NCLEX), LCSW Study
     Notes, la red «Illustrated» (`formato-visual-fabricas`), All Knittings y Knitter's Treasure Chest, Grid Down
     Plan y READY GB (apagón), Lost Skills, la ola de péndulo (Lumera, Creative Digital Studio, Labdigital). También
     Music Solved y Mariana Williams (alineados con sus filas de Operadores).
   - **→ C del sábado 2026-12-05:** Studio Facile, Excel Sheets Pro / Sunday Budget, los lanzamientos de
     `navidad` (última re-medición de temporada) y `adviento`, ZeroGluten Chef (migró de página), The EaseUp
     Planners (≥50/50 pero una sola fecha), Presence College (≥31/50, gate dudoso), art of tarot (rotó todo).
   - **→ quincenal 2026-12-12:** Contador en Acción 5/8, Build The Past (apagado), ELA Skill Builder ≥38/50,
     Sproutpals ≥46/50, Made for Pre-K ≥39/50, Fingerstyleguitarschool 5/17, Elisabeth.says 23/32, Nonna Sweets
     21/21 · 22/22, Claudia Williams ≥50/50, The Printed Kitchen 25/26, The Lighter House 9/42, Realifestation ≥45/50,
     Emily D 37/44, Eureka.labs 9/11, Printable WITH Lisa 0/11, Sarah Whitfield, PlanPro, Digital Academy 6/17.
   - **→ mensual 2026-12-26:** `sistema-casa-entera` (las 4 fachadas del molde «Cleaning Planner» apagadas),
     Darlene Fisk (sin ads nuevos desde el 08-10), The Savvy Mama (0 con ALL), HookieNest (1/1).
4. **Esta semana vencen además** (ya fechadas en la cola): 30-11 `plantillas-reclamos-veteranos` (el único `virgen`
   EN) y `manager-nuevo`; 01-12 `digital-tablet`, `ipad-goodnotes`, `war-room`, Methodyco, OnePercent, Visual Skin
   Library; 02-12 `capillas-imprimibles`, `bible-journaling`, `bundles-canva`, Church Policy, Mission Designer,
   Shining Light, Stitch Well/Elsie Brooks; 03-12 `atlas-psicopatologia`, `plantillas-ceramica`, `esteticista-protocolos`,
   Lamorial, Zentra, Planning Playtime, Quilt With Emma, Smart Kitchen Lab, Aesthetic Atlas, Legaciesbydesign y otros;
   04-12 hijos de `atlas-esteticos` y `planillas-vida`, Forever Planner, Wedding Mate, Excelbychris, LaserCurio,
   Ultimate Budget Planner; 05-12 Creative Meadow, CraftFiles, RMKLY, Donna Whitfield, Revelation Unsealed 3D,
   Ultimate Life OS, The Clay Blueprints, `workbooks-conexion`, `visual-ilustrada`.
5. **Orden de perforado (próximas B EN):** el único `virgen` es `negocios/plantillas-reclamos-veteranos` (23-11;
   VA Claims Mastery 0/6, lead magnet gratis el 28-11; se salteó el 28-11 por no tener destino). Después, los
   `superficial` más viejos sin perforar.
6. **Tarjetas de la bandeja con la página caída o apagada** (dato de los C del 25 y 28-11): Honey Home (molde
   cerrado), HookieNest (1/1), Build The Past (apagado), Printable WITH Lisa (0/11, rotó), The art of tarot (rotó
   toda la cohorte), Mary's Little Chapels y las capillas hispanas (0 con ALL), Mary Simmons y Darlene Fisk (posibles zombis).
7. **Bandeja:** 57 tarjetas EN pendientes desde el 09-11 y la tabla «Revisiones» vacía: la tasa de aprobación todavía
   no puede calibrar la vara.
8. **Trampa de proceso (igual que BR):** los C EN miden pero no re-sellan la fila de la cola. Las páginas citadas
   solo en el texto de un nodo, sin fila propia en Operadores, se caen de cada C.

## Cambios escritos

- `cazas/cola.md`: 43 filas con «lint EN 2026-11-29: <última medición> → re-medir <fecha>» y la línea de la
  bitácora. Sin cambios de estado.
- `cazas/bandeja.md`: una línea bajo `TARJETAS-EN`.
- `log.md`: una línea. `cazas/nube/log-nube.md`: una línea (push del «en curso» rechazado por HEAD separado).
