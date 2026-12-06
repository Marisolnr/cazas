# Caza EN · 2026-12-06 (domingo) · lint de la cola

Corrida de la mañana (06:38 America/Argentina/Buenos_Aires). Domingo = lint de la cola de EN y nada más
(`cazas/nube/NUBE.md` §5). El conector de Meta (`ads_library_search`) cargó bien. Las mediciones re-selladas salen
de los informes de los C del 02-12 (`2026-12-02-en-C-operadores.md`) y del 05-12 (`2026-12-05-en-C-agenda.md`).
Única excepción a «sin búsquedas»: 5 consultas para ubicar por nombre las páginas que llevan 3-4 C sin medirse
porque no tienen page_id (decisión tomada sin preguntar: sin page_id el C no las puede medir nunca).

## Cobertura

- Nodos EN en «El árbol»: 234 (0 `virgen`). Filas de «Operadores a seguir» con US/GB: 121.
- Cruces: `cazas/descartados.md` (sin 🟡 EN), agenda de `cazas/cazas.md`.
- Búsquedas: `Med Notes Guide` US ALL, `LCSW Study Notes` US ALL, `All Knittings` US ALL, `Grid Down Plan` US ALL,
  `page_ids` 1108568799006493 × US ACTIVE.

## Hallazgos

1. **Nodos sin tocar > 30 días:** ninguno (los más viejos, `ciberseguridad/plantillas-nist/*`, son del 09-11: 27 d;
   pasan los 30 el 09-12).
2. **🟡 vencidos:** ninguno.
3. **Re-mediciones con fecha cumplida sin re-sellar: 28 filas del árbol + 13 de Operadores.** Los C del 02 y
   05-12 midieron casi todo pero solo re-sellaron unas pocas filas. Se copió la última medición con
   «lint EN 2026-12-06: … → re-medir …»:
   - **→ C del miércoles 2026-12-09:** atlas-psicopatología (Zentra 29/49 GB), Visual Skin Library (GB nunca
     medido), Esthetician Mentorship (sin medir desde el 26-11), Music Solved, Shining Light (9/11, a 1 de la
     vara), Ultimate Task Tracker, Upstream HR, Acordes en Claro; **por nombre**: Med Spa Documents Kit,
     Business Toolkit, Go CDL Pro, Ash & Parchment, Divine & Modest, Amen & Ash, Eureka.labs; **por `page_ids`
     que ya estaban en Operadores** (el lint del 29-11 los creyó sin page_id): la red «Illustrated» (Visual Guide
     Lab, In pictures, Illustrated Manuals, Avenlo) y The Lost Skills of Independence.
   - **→ C agenda del sábado 2026-12-12:** Clay Blueprints, EaseUp, adviento (última de temporada), Mariana
     Williams, Revelation Unsealed 3D, Presence College, art of tarot.
   - **→ 2026-12-16 / 12-19:** Browpmupro, Excelbychris, Forever Planner + Wedding Mate, LCSW Study Notes ·
     ZeroGluten Chef, Creative Meadow, CraftFiles.
   - **→ mensual 2027-01-06:** Excel Sheets Pro + Sunday Budget (apagadas), Donna Whitfield (página = persona,
     rota a diario), y las páginas sin page_id que van 4 C sin medirse y no aparecen buscando por nombre: Med
     Notes Guide + PassPath (NCLEX), All Knittings + Knitter's Treasure Chest, Grid Down Plan + READY GB, ola de
     péndulo (Lumera, Creative Digital Studio, Labdigital). Si Marisol tiene sus page_id, vuelven a quincenal.
4. **Operadores sin fecha de re-medición: 37 filas US/GB** (cadencia quincenal vencida, la mayoría del 09 al 21-11).
   Fechadas: 22 → 2026-12-12, 9 → 2026-12-16, Planuppro → 12-18, Honey Home y fachadas → mensual 12-26 (alineado
   con `sistema-casa-entera`), clones de CustodyLogs → mensual 12-21, 4 → 12-09.
5. **Correcciones:** Rosie Crochet decía «mensual 2026-01-05» (fecha pasada por tipeo) → 2027-01-05.
6. **Página ubicada:** LCSW Study Notes = page_id 1108568799006493: 3/9 US (EUR), 7 fechas 25-11 → 05-12, promo
   navideña 20 %. Fila nueva en Operadores. No pasa la vara.
7. **Próximo B EN:** sin `virgen`; el `superficial` más viejo es `ciberseguridad/plantillas-nist/iso-27001`
   (09-11) y sus hermanos `soc2-politicas`, `incident-response`, `hipaa`, `estudio-examen` (lunes 07-12, tarde).

## Trampas nuevas

- `Grid Down Plan` y `All Knittings` como search_terms: el nombre de página no sirve como keyword (novelas,
  linternas, gaming). Ubicar páginas por nombre solo funciona si el nombre sale en el copy (LCSW Study Notes sí).
