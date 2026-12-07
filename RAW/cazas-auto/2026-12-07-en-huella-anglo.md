# Caza automática — EN · A huella · (sin nodo) — 2026-12-07

Corrida de la mañana (lunes → A huella). 15 huellas nuevas × US/GB (30 consultas), distintas de todas las corridas
en las huellas del 09, 12, 16, 19, 23, 26 y 30-11 y del 03-12. Tres subagentes de solo lectura barrieron las
huellas y contaron unas 30 páginas con `page_ids` + país. El re-conteo propio fue de Your Therapy Ally (US y GB) y
de Cursos digitales (IT). Hubo 7 sondas de destino con ALL (IT, MX, MX/CO/AR, FR/PT/RO/DE/NL, FR, RO/PL/CZ/HU/GR)
y una búsqueda web, sin landing encontrada.

Limitación de la API, igual que en corridas anteriores: devuelve solo `ad_creative_link_title`, fechas y snapshot.
No trae el cuerpo del copy ni la URL, así que el embudo no se pudo verificar desde la nube.

## Shortlist

### 1. Your Therapy Ally — kit EMDR para terapeutas (TARJETA)
- page_id **1452415887936471** · US y GB (los mismos 85 ads en los dos países), moneda EUR.
- [Ads Library US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1452415887936471&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1452415887936471&search_type=page&media_type=all)
- **Cohorte 7+ / activos: ≥44/85 US · ≥44/85 GB.** De los 50 visibles, 6 son del 05-12 (churn) y 44 son de entre el
  16-10 y el 28-11. La API ordena del más nuevo al más viejo, así que los 35 no visibles son ≤ 16-10. La cohorte
  probable es 79/85, pero se reporta el piso.
- Escalonamiento (fechas de creación): 16-10 (×~24: los «fb.com» y los hooks «Read this if…») · 01-11 (×4) ·
  12-11 (×3) · 23-11 (×3) · 25-11 (×3) · 26-11 (×3) · 28-11 (×5, Black Friday «15 % + 15 % OFF») · 05-12 (×6).
  Son 8 fechas, con ≥1 ad en los últimos 30 días: operador vivo, no es zombi.
- Longevidad: el más viejo visible tiene 51 d (16-10, por API; snapshot no verificado).
- Tipo de página: marca sin persona. Ningún título usa nombre propio ni autoridad.
- Embudo: **no verificado** (sin URL; la búsqueda web «Your Therapy Ally EMDR toolkit» solo trae EMDRIA y otros).
  El formato probable es un PDF o «classeur» de protocolo; los clones lo venden como PDF a 17,90-19,90.
- Hooks: «EMDR Therapy Made Easy» (×22 en cohorte), «EMDR Toolkit for Therapists», «Read this if you're scared of
  doing EMDR wrong 👆», «Read this if your EMDR client says "I don't feel anything" 👆», «Read this if you quietly bend
  the EMDR protocol 👆», «When the EMDR container never made sense to her...», «Unlock Your EMDR Potential».
- Snapshots: [1639072757918893](https://www.facebook.com/ads/library/?id=1639072757918893) (16-10) ·
  [1762820778343855](https://www.facebook.com/ads/library/?id=1762820778343855) (16-10) ·
  [2090965275113806](https://www.facebook.com/ads/library/?id=2090965275113806) (16-10) ·
  [1617650962669822](https://www.facebook.com/ads/library/?id=1617650962669822) (12-11)
- Score 3/4: ① 51 d ✓ · ② ≥44 visibles (probable ~79) ✓ · ③ ×22 ✓ · ④ ✗ en IT/DE/FR/hispano.

### Destino (sondas con ALL)
| Mercado | Qué hay | Lectura |
|---|---|---|
| IT | Cursos digitales (1415664438299975) «Le 8 fasi EMDR, in un unico Kit», 23 activos, 1 en cohorte (29-11); Sara Brooks (1574600642393121) «Struttura EMDR…», 19,90 USD de Navidad, desde el 28-11 | clones de 1-9 d: ventana cerrándose |
| DE | Cursos digitales «EMDR-Protokoll-Kit: alle 8 Phasen» (05-12) | clon recién nacido |
| FR | Classeur EMDR (1468399306358271), «aujourd'hui 17,90 €», desde el 30-11 | clon con precio visible |
| Hispano (MX/CO/AR) | Dra. Valentina Martínez · EMDR (1527760527085219, hooks traducidos 1:1, 05-12); Programas Digitales para Profesionales (ARS, «Kit Protocolo EMDR listo para usar», 04-12); Valentina López Garcia (520204047839658, «Kit Visual EMDR: 80 herramientas», 25-11, BRL) | lleno |
| PT/BR | Mariana Torres - Recursos Terapêuticos (BRL, 05-12) | tester |
| RO/PL/CZ/HU/GR | solo Calm (app) y Smart Mind Reads (en inglés, polivagal) | **hueco provisorio**: 1 kw, con ALL |

## Veredicto provisorio
ENTRAR → **Rumania / Hungría** (validados), con el kit EMDR traducido. El par es US/GB → RO/HU. IT, DE, FR y el
hispano ya tienen clones de días: no conviene ir ahí. Es un nicho B2B (terapeutas), con un ticket de ~18-20 € en
los clones. Hay que verificar en la PC el formato, el precio y el checkout de Your Therapy Ally antes de decidir.

### Otros candidatos medidos (no tarjeta)
| Página | page_id | País | Cohorte/activos | Motivo |
|---|---|---|---|---|
| Amanda Garcia Resources | 1027711927276963 | US | 12/13 (~8 fechas, 30-07 → 02-12) | atada al currículo HMH «Into Reading» de EE.UU.; nombre de docente → señal |
| Ultimate Life OS | 258977330641466 | US · GB | ≥50/80 · ≥50/78 | ya tuvo tarjeta (21-11) |
| Cosmo Studio | 209343218938190 | US | 48/48 (98 d) | ya tuvo tarjeta (12-11) |
| Revelation Unsealed 3D | 1345541285309886 | US | 38/39 | ya tuvo tarjeta (21-11) |
| The Ascent Club | 102421131594782 | US | ≥14/478 (los 50 visibles son del 01-04/12) | ya tuvo tarjeta (14-11) |
| My Estate Kit | 1091977304009213 | GB | ≥14/89 | ya tuvo tarjeta (12-11) |
| Notorio Media | 1261298507061288 | US | ≥10/68 | ya tuvo tarjeta (03-12); SKU nuevo: «200 Ready-to-Use Therapy Sessions» |
| LifeTrove | 412976791897772 | US · GB | ≥27/140 · ≥50/56 | ya anotado como físico de ticket alto |
| Templation.io | 945627575281036 | US · GB | 22/22 · 21/21 | 1 sola fecha por país → posible zombi |
| Her Notion Planner | 1282088321645043 | US · GB | 17/17 | 2 fechas, la última el 14-10 → posible zombi |
| sciencebecomesher | 104394601560848 | US | 13/13 | 2 fechas → no pasa el filtro de zombis; posible creadora |
| Livebigly Publishing | 1031002583422006 | US | 11/11 | PDFs gratis (lead magnets) + novelas |
| Hermetic Made Visual | 1535530336290751 | US · GB | 9/9 · 8/8 | 1 tanda (24-11) |
| Madiha Converts | 1373181202550153 | US · GB | 0/138 | lanzamiento (guía ilustrada del Corán) |
| Uezen Resources | 1465913596600813 | US | 3/14 | Visual Yoga/Pilates Atlas |
| Labdigital | 1332998043219880 | US · GB | ≥2/303 | churn |
| Watercolor Painting Practice / My hobby is Watercolor | 514151511770644 · 103754748743913 | US | 0/16 · 0/18 | lanzamiento |
| Marcia Ferreira | 777449672108073 | US | 0/6 | «105 CBT session guides», nombre de persona |
| Kinward Family, Elena Marini, Left Tidy | 1406052899255665 · 102211338515426 · 1222206180986857 | US | 5/5 · 0/14 · 0/10 | ola de clones del binder de herencia |
| Speak Clearly Academy, TechNova, The Crochet Nook | 1295219996997308 · 101750956951836 · 534358449768435 | US | 0/14 · 0/24 · 5/25 | jóvenes |

## Cobertura
| Keyword | País | ACTIVE (est.) | ALL | Qué trajo |
|---|---|---|---|---|
| printable binder | US | 189 | — | binders de herencia (Elena Marini, Left Tidy, LifeTrove, Family Binder, CareBinder), IEP, TechNova |
| printable binder | GB | 49 | — | My Estate Kit, LifeTrove, The Found File, TinyBloom, Wren Guide |
| digital workbook | US | 909 | — | mezcla: tarot, SamCart, GroupApp, devocionales, PLR |
| digital workbook | GB | 281 | — | médium (marca personal), masajes, PLR |
| editable pdf | US | 400 | — | SaaS (QuantaDocs, Infograpia), VA Claims Mastery, kits CBT |
| editable pdf | GB | 174 | — | Infograpia, Dragon Fire, PLR Printables, Revit |
| pdf bundle | US | 1643 | — | patrones de crochet (Crochet Nook, Golden Wool), exam prep |
| pdf bundle | GB | 930 | — | crochet, juegos de Navidad, asesoría fiscal |
| printable organizer | US | 42 | — | binders de herencia, STL 3D, tax organizer |
| printable organizer | GB | 13 | — | LifeTrove, STL, costura |
| notion template | US | 83 | — | Ultimate Life OS, Cosmo, AI-coaches con nombre, SaaS |
| notion template | GB | 49 | — | Ultimate Life OS, Templation, Her Notion Planner |
| printable calendar | US | 377 | — | estacional < 7 d (Adviento, planners 2027) |
| printable calendar | GB | 207 | — | ídem |
| printable labels | US | 412 | — | basura: kits de velas y jabones, etiquetas físicas |
| printable labels | GB | 128 | — | ídem |
| printable diagrams | US | 128 | — | guías visuales de estudio, coaching, HVAC (excluido) |
| printable diagrams | GB | 58 | — | Labdigital, Revelation Unsealed, sciencebecomesher, GCSE |
| printable scripts | US | 142 | — | **Your Therapy Ally**, The Ascent Club, kits ABA (excluido: neurokids) |
| printable scripts | GB | 56 | — | Your Therapy Ally, Ascent Club |
| $9 pdf | US | 485 | — | marcas personales, planners, CBT (todo del 05-07/12) |
| £9 guide | GB | 7630 | — | basura: personas rotativas con dominios cloaked |
| pdf printable | US | 3010 | — | Notorio Media, Uezen, line art de acuarela, Livebigly |
| pdf printable | GB | 1766 | — | ídem + TinyBloom, Edulabs |
| illustrated ebook | US | 287 | — | Madiha Converts, masajes ilustrados |
| illustrated ebook | GB | 73 | — | Madiha, libros médicos pirateados, Hermetic Made Visual |
| printable notebook | US | 52 | — | Ascent Club, péndulo, docentes |
| printable notebook | GB | 35 | — | My Estate Kit, Ascent Club, tarjetas de overlock |
| digital journal | US | 1443 | — | basura: advertoriales de suplementos |
| digital journal | GB | 458 | — | libretas físicas, marca personal, PLR |
| EMDR | IT | — | 10390 | Cursos digitales (kit 8 fasi), Calm, Smart Mind Reads |
| EMDR | MX | — | 8410 | consultorios, marcas personales, Calm |
| EMDR terapeutas | MX/CO/AR | — | 449 | Dra. Valentina Martínez · EMDR (clon), Programas Digitales para Profesionales, kits de duelo |
| EMDR kit | FR/PT/RO/DE/NL | — | 941 | Cursos digitales DE, Sara Brooks IT, Valentina López Garcia, Mariana Torres |
| EMDR | FR | — | 12686 | Classeur EMDR 17,90 €, consultorios |
| EMDR | RO/PL/CZ/HU/GR | — | 11380 | solo Calm y Smart Mind Reads (inglés): hueco provisorio |

Trampas nuevas: `printable labels` (kits de manualidades y etiquetas físicas), `printable calendar` (estacional,
todo < 7 d en diciembre), `£9 guide` GB (personas rotativas con dominios cloaked), `digital journal` (advertoriales
de suplementos), `editable pdf` (SaaS de documentos). Rindieron: `printable scripts`, `printable diagrams` (GB),
`notion template` GB, `pdf printable`.

Nodos nuevos propuestos para la cola: `salud-mental/kits-terapeutas-en/emdr` (superficial, apareció por huella).
Hijos a perforar: polivagal, IFS, CBT/TCC por sesiones, DBT, terapia de pareja, duelo.

## Lo que no se pudo verificar
- La landing y el precio de Your Therapy Ally: sin URL en la API y sin resultado en la búsqueda web. ¿PDF, classeur
  físico o membresía?
- El orden de la API más allá de los 50 visibles (la cohorte ~79 es inferida).
- Un solo keyword por destino en RO/HU: hueco provisorio.
