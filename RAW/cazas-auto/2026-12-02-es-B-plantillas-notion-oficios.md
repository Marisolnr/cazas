# Caza automática — ES · B perforar (mañana) · productividad/plantillas-notion-oficios — 2026-12-02

Corrida desatendida en la nube (06:45 ART, miércoles → B perforar). No hay nodos ES `virgen`. Como hicieron las
corridas B anteriores, se tomó el `superficial` con menos cobertura y «perforar» como próxima acción:
`productividad/plantillas-notion-oficios` (superficial desde el 2026-11-12, 1 keyword, nadie lo tocó en 7 días).
Mercados CO y ES, cada país por separado. 3 subagentes de lectura (2 subnichos cada uno) + re-conteo propio de
Claridad y Acción ES, Contratista en Números CO (y CO + hispano) y Sin Enredos Tools CO + 6 sondas de destino con ALL
(MX, IT, FR ×2, RO, PT) + 2 búsquedas web (sin resultados útiles).

**Límite de la API:** `ads_library_search` devolvió solo `ad_creative_link_title`, fechas, moneda y snapshot. No trajo
el cuerpo del anuncio ni la URL de destino, así que ningún embudo se pudo verificar desde la nube.

## Shortlist

### 1. Contratista en Números — CO (tarjeta)
- page_id `1409110152285258` · [Ads Library CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1409110152285258&search_type=page&media_type=all)
- **Cohorte 7+/activos CO: 26/39** (re-conteo propio). Escalonamiento: 3 ads a 31 d · 3 a 26 d · 2 a 24 d · 1 a 19,6 d ·
  12 a 18,4-18,6 d · 5 a 11,6 d. Tandas nuevas el 26-11, 28-11, 01-12 y 02-12: operador vivo. Ninguna tanda apagada.
- Con `countries` MX/PE/EC/GT/BO/CL/AR: 41 estimados con los mismos ids → los ads se entregan en todo el hispano
  (cohorte por país no separable con la API). ES: 0 en esta página; hermana «Contratista en Números España»
  (1521662584358197) con 1 ad de 0,8 d.
- Vende: «Guía + 4 planillas para tu obra», «Tu constructora en 4 planillas», «Recorre las 4 planillas por dentro»:
  cotizador en planillas (Excel/Sheets) para contratistas y remodeladores. Ángulos: «Cotiza una obra completa en 15
  minutos y sabe cuánto te deja» (×8, 7 en la cohorte), «¿Cuánto cobrar por una remodelación?», «Tu utilidad real de
  cada obra», «Cuánto te deben tus clientes hoy», «Tu ganancia separada de la gasolina», «El precio mínimo que no
  debes bajar». Moneda USD. Precio: no está en los títulos.
- Tipo de página: fantasma, marca de concepto (no persona). Marca personal no verificada en los creativos.
- Embudo: no verificado desde la nube (la API no trajo la URL; búsqueda web sin rastro de la página).
- Snapshots más viejos: [31 d](https://www.facebook.com/ads/library/?id=1839859047440714) · [31 d](https://www.facebook.com/ads/library/?id=1796838201621498) · [31 d](https://www.facebook.com/ads/library/?id=4691030574472979) · [«Guía + 4 planillas»](https://www.facebook.com/ads/library/?id=1408814098000696)
- Score 1/4: longevidad 31 d (no llega a 45) · volumen 26 (no llega a 50) · duplicación ×7 en cohorte (no llega a 10) ·
  hueco PT provisorio (sí).

### 2. Sin Enredos Tools — CO = ES (señal)
- page_id `970912822753446` · 21 activos, los mismos ids en CO y ES. Cohorte 7+ **18/21**: **15 de docentes** (tandas
  23-11 a 14,5 d, 27-11 a 8,5 d, 25-11… ; 3 fechas) y 3 de obra («Ajusta el presupuesto de tu obra en minutos»).
- Vende «El sistema más completo para profesores», «Recupera hasta un 30 % de tus horas como profesor», «Así cierra
  período un docente sin ceder en sus notas»; y otro SKU de obra («Cotiza la obra con materiales incluidos y gana
  hasta un 30 % más»). Formato desconocido: «Tools» y «sistema» pueden ser software o planilla. Sin precio.
- No va a tarjeta: el producto no se puede identificar como infoproducto desde la nube y la cohorte tiene 14,5 d de
  techo. Re-medir 2026-12-09 y ver el snapshot en la PC.

### 3. Claridad y Acción — ES (ya tuvo tarjeta el 12-11)
- ES **≥31/≥50** (71 estimados): 21 ads a 15,2 d (estudio jurídico + arquitectos/obras) y 10 a 22,2 d (freelancers);
  hoy lanzó 19 ads de un SKU nuevo para **inmobiliarias** («Propiedades, CRM y comisiones», «Comenta INMOBILIARIA»)
  y más de obras/abogados. Sigue sumando un oficio cada 1-2 semanas.

## Veredicto provisorio
- **Contratista en Números → ENTRAR en Portugal** (validado). Par fuente CO → destino PT.
  - MX no: el mismo operador ya se entrega en MX y hay testers locales (Obra Rentable 0/3 de 6 d, Zakao Digital,
    Oficina Lucrativa).
  - IT no: `preventivo excel` con ALL trae a Mauro Colombo («Preventivo Blindato · 50 schede», 1 d), Alessandro Ferrini
    (el mismo molde «preventivo in 15 minuti» para marmolistas y mudanzas) y Mirco Gasparotto.
  - RO no: `deviz excel` con ALL = molde ya traducido («Deviz în 15 minute, marja la vedere», Recuerdo a Recuerdo, 0,6 d),
    Nova Skills (pack de construcción −92 %, 30 d), Metodika (60 fichas, 149 lei), Deviz Încasat (79 lei), Devizul Gata.
  - FR casi no: `devis chantier` con ALL = servicios y SaaS BTP; `devis excel` FR/BE/CH = SaaS, Luna di Cromo (kit de
    estudio de interiorismo 15,90 €) y **Recuerdo a Recuerdo ya traduciendo el molde** («Chiffrez en 15 min, voyez votre
    marge», 1,2 d). Ventana cerrándose.
  - PT: `orçamento obra` con ALL = constructoras, remodelaciones, SaaS (Inov8 Digital) y Nova Kits (planos); ningún
    vendedor de planillas de cotización. Hueco provisorio (una keyword).
- **Recuerdo a Recuerdo (1380262455173217)** es un clonador multi-idioma del molde (RO y FR, creados 01-02/12): a seguir.

## Cobertura

| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| plantilla Notion psicólogos / Notion psicólogos | CO·ES | 0 | 0 | nada |
| Notion consultorio | CO·ES | 0 | 8 / 12 | Excelência nutri (BRL), K100 |
| plantilla pacientes | CO / ES | 38 / 60 | — | Doctoralia (lead magnet de SaaS), SaaS clínicos, plantillas de calzado (físico), marcas personales |
| Excel pacientes | CO / ES | 47 / 32 | — | SaaS (Mental Force, Clinova24, ZeeClip…), Doctoralia |
| historia clínica plantilla | CO / ES | 14 / 6 | — | Psicoideas Recursos Digitales (0/13), Vínculo/Medilink (SaaS), marcas personales |
| Notion docentes | CO·ES | 0 | 4 / 36 | Lola Sánchez (persona), Barreira (escuela) |
| plantilla Notion profesores / Notion profesores | CO·ES | 0 | 0 | nada |
| planificador docente Excel | CO·ES | 5 | — | solo Sin Enredos Tools |
| Excel calificaciones | CO / ES | 4 / 2 | — | Sin Enredos Tools, Saberly (SaaS) |
| registro de notas plantilla | CO / ES | 10 / 7 | — | Expediente Familiar, Psicoideas, Claridad y Acción |
| Notion emprendedoras | CO / ES | 1 / 0 | — / 55 | servicios y marcas personales, casi todo inactivo |
| plantilla Notion negocio | CO / ES | 14 / 15 | — | Claridad y Acción + Brain Master (curso), peach.estudio |
| Notion clientes | CO / ES | 38 / 34 | — | Claridad y Acción, cursos/agencias, SaaS |
| CRM Notion | CO / ES | 1 / 28 | — | SaaS |
| Notion freelancer | CO / ES | 159 / 19 | — | tiendas genéricas (ruido) + Claridad y Acción |
| plantillas Excel | CO / ES | 213 / 74 | — | Dragon Fire Method, Excel Listo, Mis Finanzas Pro, SaaS, cursos de Excel |
| Excel automatizado | CO / ES | 35 / 18 | — | cursos, GastroCost, Imperio Digital (24/24, sin ads en 30 d: posible zombi), SaaS de RRHH |
| plantilla Google Sheets | CO / ES | 64 / 39 | — | Mateo Rivas, Academia Contable, Finanzas Bonitas, Caja Freelancer (USD 6), De un Vistazo (9,90 €), Sunday Budget |
| Excel inventario | CO / ES | 254 / 27 | — | software de inventario y POS |
| Excel contabilidad plantilla | CO / ES | 11 / 5 | — | Plantillas Excel Pro ($15, 0/4), Organizando Tu Vida (9/19), Excel Listo |
| Notion estudiantes | CO / ES | 2 / 2 | — | ruido |
| Notion universidad | CO / ES | 0 / 0 | 6 / 184 | Planning Estudio (0 activos), granjas de artículos |
| Notion oposiciones | CO / ES | 0 / 1 | 0 / — | nada |
| segundo cerebro | CO / ES | 2.192 / 2.383 | — | novelas y dramas; Majosbook |
| plantilla Notion estudio | CO / ES | 7 / 10 | — | Claridad y Acción, 180.estudio, peach.estudio |
| plantilla abogados | CO / ES | 47 / 24 | — | Claridad y Acción, Expediente Familiar, Carpeta Tranquila (0/6), SaaS |
| Excel obra | CO / ES | 155 / 100 | — | **Contratista en Números**, Círculo Profesional (2/8), Plugcad (software), Limpieza Digital; ES = SaaS |
| plantilla inmobiliaria | CO / ES | 15 / 20 | — | Claridad y Acción, Academia Contable, CRMs |
| Excel contadores | CO / ES | 54 / 17 | — | software contable, Aprende con Guias Profesionales (238 activos, todo ≤ 1,5 d en los 50 más nuevos) |
| Notion arquitectos | CO / ES | 5 / 6 | — | solo Claridad y Acción |
| `planillas obra` (sonda destino) | MX | — | 681 | Contratista en Números, Obra Rentable, Zakao, Oficina Lucrativa, Ebooks Planet (steel frame 11,99 USD) |
| `preventivo excel` | IT | — | 2.732 | Mauro Colombo, Alessandro Ferrini, Mirco Gasparotto, SaaS |
| `deviz excel` | RO | — | 94 | molde ya traducido (Recuerdo a Recuerdo), Nova Skills, Metodika, Deviz Încasat, Devizul Gata |
| `devis chantier` | FR | — | 53.244 | servicios y SaaS BTP |
| `devis excel` | FR·BE·CH | — | 3.381 | SaaS, Luna di Cromo, Recuerdo a Recuerdo (FR, 1,2 d) |
| `orçamento obra` | PT | — | 11.709 | constructoras, remodelaciones, SaaS; ningún vendedor de planillas |

Páginas contadas (fuera de las de la shortlist): Expediente Familiar 1329206656950818 (CO 9/13 · ES 9/15, 36,6 d,
«el archivo que me ayudó a ganar la custodia»); Majosbook 110747532047237 (CO 14/41 · ES 14/37, 408 d, productividad
«No es pereza: es tu patrón», formato desconocido; fuera del subnicho); Dragon Fire Method 163589696835008 (ES ≥38/50
· CO 19/33, 76 d; ya tuvo tarjeta EN el 2026-11-09); Mis Finanzas Pro 9/23; Organizando Tu Vida CO 9/19 (tarjeta ES
del 30-11); Academia Contable CO 7/40; Mateo Rivas 6/11; Sunday Budget ES 8/8 (una fecha); Psicoideas CO 0/13;
Grulla ES 3/3 (1.055 d); Imperio Digital CO 24/24 sin ads en 30 d (posible zombi, títulos vacíos).

Trampas nuevas: `Notion` + oficio en el hispano solo trae a Claridad y Acción (el resto es SaaS, cursos o cero);
`segundo cerebro` = novelas (2.000+); `Notion freelancer` CO = tiendas genéricas; `Excel inventario` / `CRM Notion` =
software. Las que rinden: `Excel obra`, `planificador docente Excel`, `registro de notas plantilla`,
`plantilla Google Sheets`.

Nodos nuevos propuestos para la cola (hijos de `productividad/plantillas-notion-oficios`): `salud-consultorio`,
`docentes`, `emprendedoras-freelancers`, `excel-sheets-negocio`, `estudiantes-oposiciones`,
`profesiones-obra-legal` (este con la tarjeta).

## Lo que no se pudo verificar
- Embudo, precio y formato de Contratista en Números (la API no trajo URL ni cuerpo; búsqueda web vacía).
- Si Sin Enredos Tools vende planilla o software.
- Si algún creativo de Contratista en Números usa una cara real.
- Cohorte de Contratista en Números separada por país dentro del hispano (los ids se entregan en todos).
