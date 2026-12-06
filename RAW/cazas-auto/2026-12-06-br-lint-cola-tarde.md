# Caza BR · 2026-12-06 (domingo) · lint de la cola, tarde

Corrida de la tarde (18:35 America/Argentina/Buenos_Aires). Domingo = lint de la cola de BR y nada más
(`cazas/nube/NUBE.md` §5). La lint de la mañana (`2026-12-06-br-lint-cola.md`) sigue vigente; esta corrida
solo hizo la tarea que esa lint dejó pendiente para el C del martes 08-12: ubicar por nombre las tres páginas
BR que van 4 C sin medirse por no tener page_id. Conector de Meta cargado sin problemas.

## Cobertura

- Búsquedas por nombre, `countries: ["BR"]`, `ad_active_status: ALL`: `Guia dos Desorganizados` (16 est.),
  `Campo Vibracional` (2784 est., ruido), `Estante psicanálise` (43 est.).
- Conteos por `page_ids` + `countries: ["BR"]` + ACTIVE, `limit: 50`: 2 páginas.
- Sin modo A/B/C, sin tarjetas (domingo).

## Resultados

| Página | page_id | Cohorte / activos BR | Fechas de creación | Lectura |
|---|---|---|---|---|
| Guia dos Desorganizados | 1468944306295036 | 0 / 10 | 01-12, 04-12, 05-12, 06-12 | relanzó: «18 métodos curtos pra imprimir», «Começa hoje, não em janeiro», «Organização pra quem desiste no 3º dia». Vivo, sin cohorte todavía. |
| Estante Psicanalitica | 157429975010367 | 18 / 27 | 9 fechas (04-05 → 02-12) | pasa el número, pero lo que corre es mezcla: conferencia internacional «Autismos e Psicanálise» (evento en vivo → Filtro C), «Curso Interpretação dos Desenhos» (curso, ¿grabado?), y títulos tipo libro («Psicanálise, Psicologia das Massas e Comportamento Humano», «Psicanálise e Fascismo»). No es tarjeta hoy (domingo); el C del 08-12 tiene que leer qué se vende en cada grupo antes de contar. |
| Campo Vibracional | — | — | — | sin match por nombre (sale Portal Vibracional, terapeutas-persona, joyerías). Si el C del 08-12 tampoco la encuentra → mensual 2027-01-06. |

Longevidad por API, snapshot no verificado desde la nube.

## Cambios escritos

- `cazas/cola.md`: notas «lint BR 2026-12-06 tarde» en las filas `rotina-casa-maes`, `psicanalise` y
  `radiestesia-mapas`; línea en la bitácora. Sin cambios de estado.
- `cazas/bandeja.md`: una línea bajo `TARJETAS-BR`.
- `log.md`: una línea.
