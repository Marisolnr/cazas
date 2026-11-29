# Caza ES · 2026-11-29 (domingo) · lint de la cola

Corrida de la mañana (06:41 America/Argentina/Buenos_Aires). Domingo = lint de la cola de ES y nada más
(`cazas/nube/NUBE.md` §5). No se corrió ninguna búsqueda en la Biblioteca de anuncios; el conector de Meta
(`ads_library_search`) se cargó bien.

## Cobertura

- Nodos del árbol con mercado ES (incluye los compartidos EN · ES y los 🔴): 177 → 145 `superficial`, 25 `profundo`,
  7 🔴. Ningún `virgen` ES.
- Operadores con país hispano en «Operadores a seguir»: ~50 filas revisadas por fecha de re-medición.
- Cruces: informes C del 23-11 y 26-11, B del 25-11 (`navideno-pesebre`) y del resto de la semana; bitácora de la
  cola; bandeja ES (45 tarjetas con «Decisión: —»).

## Hallazgos del lint

1. **Nodos sin tocar > 30 días:** ninguno. El más viejo es del 2026-11-09 (20 días): `manualidades/patrones-pdf`
   (profundo, solo modo C). El `superficial` ES más viejo es `oficios-digitales/guias-cricut/negocio-con-maquina`
   (2026-11-10).
2. **🟡 vencidos:** ninguno; no hay 🟡 en la cola.
3. **Re-mediciones vencidas dentro de nodos del árbol (25-28/11): 10 nodos.** Los C del 23 y 26-11 midieron parte
   pero no re-sellaron la fecha. Se anotó lo medido y:
   - `docentes/dinamicas-grupales/catequesis-jovenes`: HIJOS DEL REY CO 23/29 · ES 22/29 (23-11) → re-medir 2026-12-07.
   - `crochet-amigurumi` (padre): Emprende con Arte 16/18 y El Universo Del Crochet 24/36 (26-11) → 2026-12-10; ola
     navideña → C del lunes 30-11.
   - Al **C del lunes 2026-11-30** (lo no medido): `habilidades-perdidas` (ola hispana de clones), `navideno-tejido`
     (Puntada Maestra, Natália, Navidad Tejida con Amor), `tejido-dos-agujas` + `biblioteca-puntos` (Lily Morgan,
     Tejido con Amor, Lana y Magia; Mari Carmen Ortega ya cayó a ES 0/3), `bordado` (ola de 0-2 d; Cofre de cursos ya
     es tarjeta), `macrame-bisuteria` + `mostacilla-miyuki` (Método Miyuki Rentable, Rincón creativo; Sofía Ramírez
     CO ≥12/50 una fecha), `psicologos-terapeutas` (Sofía Rodrigues).
4. **Re-mediciones vencidas de operadores (25-27/11): 10 filas.**
   - Medidas y re-fechadas: HIJOS DEL REY → 07-12; Emprende con Arte → 10-12; Mente Ordenada (CO 13/23) → 10-12.
   - A mensual: Planos de arcilla y Planos de Barro (0 con ALL en CO/ES el 26-11: verificar en la PC si la página se
     eliminó) → 26-12; Odonto en Orden (AR) y Atelier Ruba · Valentina Ríos (IT · MX; Valentina CO/ES 0) → 26-12;
     The Hoord · Finanze di Casa · Recuerdo (IT/RO/MX, fuera de CO/ES) → 27-12.
   - Sin medir → C del lunes 30-11: Rachel Bennett · Mesa Ligera; Atelio Guides y Master Educativo MegaPacks.
5. **Decisión por default (sesión desatendida):** igual que el lint del 22-11, los operadores con país principal fuera
   de CO/ES no se borran; pasan a mensual hasta que Marisol diga si los sigue otra sesión (EU cubre IT; MX/AR no
   tienen sesión fuente desde el 17-11).
6. **Bandeja:** 45 tarjetas ES con «Decisión: —». La tasa de aprobación no se puede calcular (la tabla
   «Revisiones» sigue vacía).
7. **Próxima corrida B de ES:** `oficios-digitales/guias-cricut/negocio-con-maquina` (superficial más viejo,
   2026-11-10; nadie lo tocó en 7 días; el nodo EN homónimo `manualidades/svg-cricut-laser/negocio-con-maquina` es
   otro nodo). Después: `deportes/planificacion-entrenadores` y los hijos de `fichas-visuales-estudio` (11-11).

## Cambios de estado

Ninguno. Solo fechas y anotaciones en la columna «Próxima acción» de 10 nodos y en 10 filas de «Operadores a seguir».
