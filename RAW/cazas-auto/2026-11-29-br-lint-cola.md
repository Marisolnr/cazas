# Caza BR · 2026-11-29 (domingo) · lint de la cola

Corrida de la mañana (06:35 America/Argentina/Buenos_Aires). Domingo = lint de la cola de BR y nada más
(`cazas/nube/NUBE.md` §5). No se corrió ninguna búsqueda en la Biblioteca de anuncios; el conector de Meta
(`ads_library_search`) se cargó bien.

## Cobertura

- Nodos BR revisados en «El árbol»: 164 (23 `profundo`, 139 `superficial`, 2 `virgen`).
- Filas de «Operadores a seguir» con BR: 105.
- Cruces: `cazas/descartados.md` (sin 🟡 BR), agenda de `cazas/cazas.md` (vacía), bandeja BR (55 tarjetas
  pendientes; la tabla «Revisiones» sigue vacía).
- Fuente de las mediciones que se re-sellaron: `RAW/cazas-auto/2026-11-24-br-C-operadores.md` y
  `RAW/cazas-auto/2026-11-27-br-C-operadores.md` (no se midió nada nuevo hoy).

## Hallazgos del lint

1. **Nodos sin tocar > 30 días:** ninguno (los más viejos son del 2026-11-09, 20 d).
2. **🟡 vencidos:** ninguno.
3. **Re-mediciones con fecha cumplida (≤ 2026-11-29) sin fecha nueva en la cola: 39 filas** (17 del árbol, 22 de
   Operadores). La mayoría se midieron en los C del 24-11 y del 27-11, pero esas corridas no re-sellaron la cola.
   El lint copió la última medición de esos informes y puso fecha nueva:
   - **Medidas → C del viernes 2026-12-04:** Diagramação Express 18/25, Notion Estudos ≥50/≥50 (sin ads nuevos
     desde el 19-11), eleja.se 1/≥50, Ajuda com as letras 14/≥50, Tesouro dos Mestres 13/14, Biblioteca do Corte
     33/33, Clube do Devocional 0/9, Arquivos que encantam 20/29, Edufisicavisual 0/11, Tia Juliana 16/≥50,
     Domine a Nutrição 11/27, Caixa do Terapeuta + red Numerologia, Facilitaê 38/≥50, Ana Julia 4/35.
   - **Páginas desaparecidas (0 con ALL el 27-11):** Caeli y Sinapse Visual → 2026-12-04; si siguen en 0, decide
     Marisol (tarjetas de Caeli pendientes en la bandeja).
   - **Medidas y flojas → quincenal 2026-12-11:** Packs para Empreendedoras 5/9, Livingbooksbr 30/30 (lanzamiento
     cerrado), Valéria Moura 9/12, Ester Caiafa ≥36/≥50 (parece consultoría + persona), RH Performa (alineado).
   - **Mensual:** Revistinhas Lucrativas (19/19, último ad 28-10) → 2026-12-27; Cozinhanoprato alineado con su
     nodo → 2026-12-20.
   - **Sin medir → C del martes 2026-12-01:** Estante, Guia dos Desorganizados, Campo Vibracional (las tres sin
     page_id en la cola: el C las busca por nombre), Mundo do Aço / Escola da Prevenção (DDS), Camomila Criativa,
     Ajudai, Maria y Carlos Santos (técnico de enfermagem), Riscos para Bordar (0/4 el 24-11), testers de
     capelinhas (MX/PT/IT).
4. **Para el C del martes 01-12** también vencen las re-mediciones con fecha 30-11 / 01-12 que ya están en la cola
   (Professora Giovanna, Alfabeteca, Estrelinha, Kadosh, Pequenos com Propósito, Bíbliateca, Prof. Juliana Costa,
   Lição Kids, Relatório Pronto, Arsenal Católico, 52 Estudos, Brinca e Aprende).
5. **Orden de perforado (próximas corridas B BR):** hay 2 `virgen` BR del 2026-11-28:
   `oficios/manuais-visuais-oficios` (semilla Ideias Práticas, tarjeta del 28-11) y
   `automotivo/guias-pintura-mecanica` (Rota de Estudo 12/29). Primero `oficios/manuais-visuais-oficios`.
6. **Bandeja:** 55 tarjetas BR pendientes desde el 09-11 y la tabla «Revisiones» vacía: la tasa de aprobación
   todavía no puede calibrar la vara.
7. **Trampa de proceso:** los C BR miden pero no re-sellan la fila de la cola. Ojo para la próxima C: después de
   medir, cambiar la fecha «re-medir» de cada fila tocada.

## Cambios escritos

- `cazas/cola.md`: 39 filas con «lint BR 2026-11-29: <última medición> → re-medir <fecha>» y la línea de la
  bitácora. Sin cambios de estado.
- `cazas/bandeja.md`: una línea bajo `TARJETAS-BR`.
- `log.md`: una línea.
