# Caza BR · 2026-12-06 (domingo) · lint de la cola

Corrida de la mañana (06:35 America/Argentina/Buenos_Aires). Domingo = lint de la cola de BR y nada más
(`cazas/nube/NUBE.md` §5). No se corrió ninguna búsqueda en la Biblioteca de anuncios; el conector de Meta
(`ads_library_search`) se cargó bien.

## Cobertura

- Nodos BR en «El árbol»: 231 (32 `profundo`, 192 `superficial`, 0 `virgen`, 7 🔴).
- Filas de «Operadores a seguir» con BR revisadas por fecha de re-medición.
- Cruces: `cazas/descartados.md` (sin 🟡 BR), agenda de `cazas/cazas.md` (vacía), bandeja BR (72 tarjetas
  pendientes; «Revisiones» tiene una sola fila, de EN, n = 1).
- Fuente de las mediciones re-selladas: `RAW/cazas-auto/2026-12-01-br-C-operadores.md`,
  `RAW/cazas-auto/2026-12-04-br-C-operadores.md` y `RAW/cazas-auto/2026-12-04-br-B-estudantes-psicologia-tarde.md`
  (no se midió nada nuevo hoy).

## Hallazgos del lint

1. **Nodos sin tocar > 30 días:** ninguno (los más viejos son del 2026-11-09/11, 25-27 d; pasan el umbral el
   próximo domingo 13-12 si nadie los toca).
2. **🟡 vencidos:** ninguno.
3. **Re-mediciones con fecha cumplida (≤ 2026-12-06): 25 filas del árbol.** Las 5 de Operadores que aparecían
   vencidas ya estaban cerradas por los C del 01 y 04-12 (Diagramação Express, Brinca e Aprende, Riscos para
   Bordar, 1Mandala.Arte: no se siguen más; Sinapse Visual: decide Marisol).
   - **Medidas en los C → fecha nueva:** Notion Estudos ≥30/≥50 → 11-12; Ajuda com as letras ≥15/≥50 → 18-12;
     Didatxis 0/21 → 11-12; Biblioteca do Corte 29/35 (producto invisible) → 11-12; eleja.se 0/8, Acervo
     Português 4/4 y Tesouro dos Mestres 4/8 (caen) → mensual 2027-01-04.
   - **Cerradas:** Diagramação Express y Pequenos com Propósito (0 con ALL) → sus nodos quedan sin re-medición.
   - **Sin medir → C BR del martes 2026-12-08 (16 filas):** Guia dos Desorganizados, Estante, Campo Vibracional
     (4.º C seguido sin medirse: no tienen page_id en la cola), Camomila Criativa, Ajudai, Maria y Carlos Santos,
     Escola da Prevenção / Mundo do Aço, red Numerologia, fantasmas de alfabetização, ola de interpretação de
     texto, planners 2027 de profesor, Tia Ceci / Decoração Sem Complicação, testers de UTI, los tres hijos de
     eletricista (Tudo para Eletricista 9/41, Marina cardozo).
4. **Trampa de proceso (repetida del 29-11, sigue sin corregirse):** los C BR miden sobre «Operadores a seguir» y
   no re-sellan el árbol; las páginas que viven solo en el árbol o sin page_id nunca entran al C. Para el C del
   08-12: empezar por la lista del punto 3, buscar por nombre las que no tienen page_id y anotarlo en la fila.
5. **Orden de perforado (próximas B BR):** no queda ningún `virgen` BR. Siguen los `superficial` más viejos:
   `psicologia/materiais-psicanalise/autoconhecimento-cadernos`, `…/documentos-psicologo`,
   `…/ferramentas-clinicas-tcc`, `…/psicoterapia-infantil` (2026-11-11) y después los hijos de
   `mapas-visuais-r10` (2026-11-12).
6. **Bandeja:** 72 tarjetas BR pendientes desde el 09-11; la tasa de aprobación sigue sin poder calibrar la vara.

## Cambios escritos

- `cazas/cola.md`: 25 filas del árbol con «lint BR 2026-12-06: … → re-medir <fecha>» y la línea de la bitácora.
  Sin cambios de estado.
- `cazas/bandeja.md`: una línea bajo `TARJETAS-BR`.
- `log.md`: una línea.
