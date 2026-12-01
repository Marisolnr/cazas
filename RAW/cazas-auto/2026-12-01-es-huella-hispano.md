# Caza automática — ES · A huella · hispano (CO/ES) — 2026-12-01 (mañana)

Corrida desatendida en la nube. Martes → columna ES = A huella. 12 huellas nuevas (ninguna repetida de las
corridas A del 24-11 y del 27-11) × CO y ES, barridas por 3 subagentes de lectura; ~38 páginas contadas con
`page_ids` + país; re-conteo propio de Clara (CO), Bienestar Emocional (CO) y Edu Digital (ES); 10 sondas de
destino con ALL. La API devolvió solo títulos, fechas, moneda y `ad_snapshot_url` (sin cuerpo del creativo ni
URL): **ningún embudo verificable desde la nube**, WebFetch no se intentó (sin URL).
Corte de cohorte 7+: `ad_delivery_start_time` ≤ 2026-11-24 23:59 UTC.

## Shortlist

### 1. Clara - Loncheras Saludables (1112878781915559) — recetario para loncheras infantiles
- [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1112878781915559&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1112878781915559&search_type=page&media_type=all)
- **CO 37/50 (132 est., piso)**, re-conteo propio. Tandas de entrega en la cohorte: 12-11 ×3 · 18-11 ×9 · 20-11 ×9 · 22-11 ×9 · 24-11 ×7; fuera de la cohorte: 26-11 ×5 · 28-11 ×6 · 01-12 ×2. Fechas de creación: 11, 17, 26 y 30-11 (4 ≥ 3, la última hoy → operador vivo, no zombi). Ad más viejo 19 d.
- ES: ≥27/≥50 (152 est.) el 30-11 (no re-contado hoy).
- Título «¡Recetas nutritivas para niños!» en 50/50. Moneda USD. Página fantasma por API (nombre «Clara» + rubro; ningún título con persona): confirmar en la PC.
- Embudo: no verificado (la API no trae URL ni cuerpo). Precio y formato desconocidos.
- Destino: IT y PT ya tienen testers nuevos (Merende Allegre «200 merende per bambini · Ricettario PDF», 26-28/11; Sidemadee «+200 merende sane», 30-11, también en MX en español; Rutinas Creativas IT; Nuveloo Express «Manual da Lancheira Prática» PT, 21-22/11; Mariana Almeida BRL). FR con `recettes goûter enfants` ALL: solo Nutri-momes («Il a poussé l'assiette», 30-11/01-12) y ruido → **FR** con hueco provisorio (1 keyword).
- Score 2/4: duplicación (título ×37 en la cohorte) + hueco FR provisorio. Longevidad 19 d (no 45), cohorte 37 (no 50).

### 2. Edu Digital (100629922105479) — «La Mente del Estratega · 6 libros en PDF»
- [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=100629922105479&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=100629922105479&search_type=page&media_type=all)
- **ES 21/50 (77 est., piso)**, re-conteo propio: tandas 15-11 ×4 · 17-11 ×4 · 18-11 ×4 · 23-11 ×9, todas con el mismo título «La Mente del Estratega · 6 libros en PDF»; fuera de la cohorte 25-11 ×12, 26-11 ×2 («Piensa como un estratega»), 27-11 ×6 (otros SKU: «Dos libros. Cuatro regalos.», «Vuelve a elegirte, hoy»), 30-11 ×6, 01-12 ×4 («6 estrategas · 6 leyes»). Ad más viejo 16 d. CO 11/≥50 (135 est.) según subagente.
- Ya lo corre en italiano («La Mente dello Stratega · 6 libri in PDF», tandas 17, 18, 23-11 y 01-12; 15 ads con ALL en IT) y en MX. Página fantasma (nombre genérico). Multi-SKU, pero la cohorte entera es la misma oferta.
- Embudo: no verificado. Precio desconocido (moneda USD). Probable pack de clásicos de estrategia (¿dominio público?): confirmar.
- Destino: IT ya ocupado por el propio operador. PT con `estrategista livros PDF` ALL: **0** → hueco provisorio (1 keyword, frase de 3 tokens).
- Score 2/4: duplicación (título ×21 en la cohorte, ×~40 en los 50) + hueco PT provisorio.

### Tercera que pasa la vara y queda fuera por el tope de 2
- **Bienestar Emocional (1068310459696756)**: CO 24/37 (re-conteo propio; ES 24/40 según subagente, mismas tandas) · tandas 10, 13, 18, 21 y 24-11 en la cohorte; 8 fechas de creación, última hoy; ad más viejo 21 d. «QUIERO EL KIT» ×~20, «KIT PARA ADOLESCENTES», «Kit +200 recursos». El 18-11 estaba en 9/17: escaló. Quedó tercera porque el molde «kit terapéutico para adolescentes» ya corre en todos los destinos probados: IT Bussola TCC («80 strumenti per la terapia con adolescenti», 24-11) y «Anna» (BRL); PT Nova Era Recursos Terapêuticos, Kit Terapêutico, Valentina Greco, Luna Noire; FR Luna Noire («Plus de 80 Outils Thérapeutiques pour Adolescents», desde 10-10); MX KitPsico, Materiales Didácticos. Sin hueco.

## Veredicto provisorio
- Clara → **FR** (observar el hueco: confirmar con 3-4 keywords más desde la PC). Modelar: recetario PDF de loncheras/meriendas escolares.
- Edu Digital → **PT** (hueco provisorio). Modelar: pack «6 libros de estrategia» en PDF.
- Bienestar Emocional → observar (sin destino libre).
Nunca DESCARTAR.

## Cobertura

| Huella | País | ACTIVE (est.) | ALL | Qué trajo |
|---|---|---|---|---|
| `descarga inmediata` | CO / ES | 50 (2.007) / 50 (1.433) | — | útil: Aprende a su Ritmo, Gestión Profesional con Excel, GloboMagic, The Smart Corner («365 Minutos con Dios · US$17»), Atelio Guides (ES), Atlas Asana Yoga; ruido: Short Films, SOS Electrodomésticos (excluido), páginas con nombre de persona |
| `manual PDF` | CO / ES | 50 (702) / 50 (541) | — | Campus Digital, Doctor PDF, EMasterClass, Maestro Volt, Loja Mecatrónica, Melamina 3D; ruido: skincare, médicos-persona |
| `recetario PDF` | CO / ES | 50 (270) / 50 (117) | — | Sistema NutriPlan (COP), «40 recetas sin gluten US$9,99», Nuvora (chat), Pan de Casa en 1 Hora, **Batiato Digital**, Fit Sin Drama, Abuela Carmen 9,90 €; ruido: físico contra reembolso, chefs-persona |
| `fichas imprimibles` | CO / ES | 50 (120) / 50 (97) | — | **Bienestar Emocional**, **Lumen Akasha**, Aprende con Guias Profesionales, Ateneart, Kits Útiles USD 6; trampas: terapia infantil/autismo (vecino de neurokids), Clima técnico (excluido) |
| `kit digital` | CO / ES | 50 (1.911) / 50 (1.376) | — | mixto: Lectoescritura ya, Mega Plantillas Digitales; ruido: cursos, café, programa estatal «Kit Digital» en ES |
| `pack plantillas` | CO / ES | 50 (582) / 50 (354) | — | la mejor del set 2: Excel (Gestión Profesional, Plantillas Excel Pro $15, Mis Finanzas Pro), Neri Designer, packs Canva; todo de 0-2 d salvo Mis Finanzas Pro 3/20 (95 d) |
| `cuaderno ejercicios` | CO / ES | 50 (294) / 50 (344) | — | **Edu Digital**; en ES dominan diarios de marca personal (RomiManifiesta, Julia PensaClaro) |
| `checklist PDF` | CO / ES | 50 (385) / 50 (267) | — | Aprende con Guías Profesionales, Kenta Editorial, «¿Y la Plata?» (Guía PDF $24.900), Mundo Oficio; fitness-persona |
| `mapas mentales` | CO / ES | 50 (960) / 50 (987) | — | **Mapas del Derecho**, Derecho en Mapas, Maestro del Temario (oposiciones/Concurso Docente, $19.900 COP), Mapas de la Carrera, Resúmenes Acelerados; casi todos cuentas BRL |
| `ebook PDF` | CO / ES | 50 (458) / 50 (456) | — | recetarios, crochet; ruido: e-readers BOOX, ebooks en ruso |
| `5 dólares` | CO / ES | 50 (3.441) / 50 (2.632) | — | ruido: short-dramas, «Club de Lectura Romántica», copytrading |
| `recíbelo al instante` | CO / ES | 50 (173) / 50 (130) | — | CO: Gestión Profesional con Excel; ES: ruido (iPhone a plazos, físico) |

Páginas contadas (cohorte/activos): Clara CO 37/50 · Bienestar Emocional CO 24/37, ES 24/40 · Lumen Akasha CO 23/44, ES 16/≥50 · Edu Digital ES 21/≥50, CO 11/≥50 · Mapas del Derecho CO 17/36 · Batiato Digital CO=ES 16/22 · Derecho en Mapas CO 12/35 · Lectoescritura ya CO 12/48, ES 7/18 · Maestro del Temario CO 9/24, ES 2/≥50 · Mega Plantillas Digitales 7/20 (97 d) · Mis Finanzas Pro 3/20 (95 d) · Gestión Profesional con Excel 2/10 · Mapas de la Carrera 2/30 · y ~20 con cohorte 0 (Notorio Media 0/≥50, Aprende con Guias 0/≥50, Neri Designer 0/44, Mente estoica 0/31, Sistema NutriPlan 0/22, Resúmenes Acelerados 0/19, Pan de Casa 0/13, Centro Digital Terapéutico 0/12, Campus Digital, Atlas Visual Terapéutico, Atlas de las Escrituras, To Be Simple, Mundo Oficio, Maya Eagle…).

Sondas de destino (todas ALL, limit 15): `ricette merenda bambini` IT (1.770: Merende Allegre, Sidemadee, Rutinas Creativas) · `lancheira saudável receitas` PT (663: Mariana Almeida BRL, Nuveloo Express EUR, Chef Mari Dias) · `loncheras saludables` MX (2.070: Clara, recetas baby kids $3.97, Sidemadee, VIP Digital Shop) · `recettes goûter enfants` FR (2.334: Nutri-momes; resto ruido) · `adolescenti emozioni schede` IT (498: Anna BRL, Carlotta Amato, Bussola TCC) · `kit adolescentes emociones` MX (441: Materiales Didácticos, KitPsico, Bienestar Emocional, Paula Rivas, Psicologia & Recursos 2025) · `adolescentes recursos terapia` PT (728: Nova Era, Kit Terapêutico, Valentina Greco, Luna Noire, Irene Castaño) · `adolescents outils thérapie` FR (246: Luna Noire desde 10-10, Ressources EMDR) · `stratega libri PDF` IT (15: todo Edu Digital) · `estrategista livros PDF` PT (**0**) · `Mente del Estratega` MX (13.518 por token suelto: ruido + Edu Digital).

Trampas nuevas: `5 dólares` (short-dramas y novelas románticas), `recíbelo al instante` ES (iPhone a plazos, físico), `kit digital` ES (programa estatal Kit Digital), `cuaderno ejercicios` ES (diarios de marca personal), `ebook PDF` (e-readers BOOX y creativos en ruso).

Nodos nuevos propuestos para la cola: `recetas/loncheras-infantiles` (ES, superficial), `desarrollo-personal/libros-estrategia-pdf` (ES, superficial), `hogar/horno-de-barro` (ES, superficial).

## Lo que no se pudo verificar
- Ningún embudo: la API no devolvió cuerpo ni URL; snapshots con 403 desde la nube.
- Precio y formato de Clara, Edu Digital y Bienestar Emocional.
- Clara ES no se re-contó hoy (dato del 30-11).
- Marca personal de Clara («Clara» puede ser un personaje o una persona real): ver los creativos.
- Hueco de destino: una sola keyword por país; confirmar con 3-4 más.
