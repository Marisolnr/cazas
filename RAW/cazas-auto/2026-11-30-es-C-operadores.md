# Caza automática — ES · C operadores · operadores ES con re-medición vencida o de esta semana — 2026-11-30

Corrida de la mañana (lunes → C operadores, columna ES de «Rotación vigente»). Mercado CO + ES (prompt ES, decisión
de Marisol del 17-11). 39 page_ids medidos con `page_ids` + `countries` (CO y ES por separado, ACTIVE, limit 50; ALL
en los que dieron 0), en 3 subagentes de lectura + re-conteo propio de las 2 tarjetas. La API solo devolvió
`ad_creative_link_title`, fechas, moneda y snapshot: sin cuerpo del creativo, sin precios ni URLs de landing, así que
ningún embudo se pudo verificar desde la nube. Cohorte = inicio de entrega ≤ 2026-11-23 (UTC). Cuando la API devuelve
50 de un estimado mayor, muestra los 50 más nuevos: la cohorte es piso.

## Shortlist

### 1. Sofía Ramírez (221534091045377) · «Artesanía en Chaquira: 8 guías con 200+ proyectos» — CO
- Ads Library CO: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=221534091045377&search_type=page&media_type=all
- Cohorte/activos (re-conteo propio, `page_ids` + CO + `search_terms: chaquira`): **50/50 visibles, 54 estimados (piso)**.
  11 fechas de inicio: 27-08 (1), 02-09 (2), 27-10 (11), 28-10 (2), 14-11 (4), 17-11 (11), 18-11 (3), 19-11 (11),
  20-11 (3), 21-11 (1), 22-11 (1). Ad más viejo: 1358141759721905 (27-08, 95 d); siguen 4621984248122391 y
  1018501784554487 (02-09, 89 d). Ningún ad de chaquira apagado entre los 54.
- Título «Aprende a Crear Hermosas Artesanías en Chaquira Desde Cero ✨» ×49 + «Artesanía en Chaquira: 8 guías con 200+
  proyectos» ×1. USD. ES: 0 activos (la página no pauta en España).
- Página: nombre de persona, pero comodín multinicho: la misma página corre una línea nueva de crianza (≥50 ads del
  28-30/11: «Enseñar a los niños habilidades para la vida real», «Las Leyes de Murphy + 3 Bonos») y antes dinámicas
  bíblicas. Ningún título con persona ni «yo»: se juzga fantasma con nombre inventado (verificar cara en la PC).
- Operador vivo (ads creados hoy). Filtro de zombis por API: pasa (11 fechas, última tanda de chaquira el 22-11).
- Miyuki: la búsqueda `miyuki` sobre la página da 0 en ACTIVE y ALL (el SKU «Joyas Miyuki desde cero» del 21-11 no
  quedó).
- Destino: **Portugal**. `missangas padrões` PT con ALL: 18 en total, solo Amuletos de Missanga (5 ads, todos del
  16-10, ninguno nuevo) y Miyuki Rentável (1 ad, 29-09): hueco con dos jugadores débiles. Italia no: `perline schemi`
  IT con ALL trae 272, con Incanto Creativo (EUR, miyuki + videotutorial, tandas diarias) y Soluzioni con Elena
  («Più di 65 modelli 3D di perline», 6+ tandas en noviembre).
- Embudo: no verificado desde la nube. Score 3/4 (cohorte ≥50, longevidad 95 d, duplicación ×49; embudo sin ver).

### 2. Atelio Guides (1363006713573237) · carpeta/guía «Que tu familia sepa qué hacer» — ES
- Ads Library ES: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1363006713573237&search_type=page&media_type=all
- Cohorte/activos (re-conteo propio): **34/50 visibles, 54 estimados**. 9 fechas: 13-11 (5), 15-11 (1), 16-11 (9),
  17-11 (1), 19-11 (16), 22-11 (1), 23-11 (1), 25-11 (13), 26-11 (3). Más viejos: 1842444326958457,
  1840171507173090, 1486309943690636 (13-11, 17 d). CO: 0.
- Del 20-11 (0/≥50, 67 est.) al 30-11 (34 en cohorte): la tanda del 13 al 19-11 no se apagó. Ya no corre las otras
  líneas de la fábrica (razas de perro, crianza): el arsenal ES es 100 % la carpeta familiar.
- Títulos: «Que tu familia sepa qué hacer» ×41, «Lo que el testamento no dice» ×2, «No fallaste tú. Falló el
  cuaderno.» ×2, «Rellénala con tus padres», «¿Qué va en la carpeta?», «Lo que pasa con tu cuenta», «El mapa para
  encontrarlo todo», «Que tu familia sepa qué hay». USD. Página fantasma.
- Ya localizó a PT: «Para a sua família saber o que fazer» (1169302528772650, 23-11).
- Gate: el formato (PDF rellenable vs. cuaderno impreso) no se ve por API; «Rellénala» y «Falló el cuaderno» apuntan
  a plantilla para completar. El dolor se resuelve con la plantilla: aunque se envíe impresa, se modela en PDF.
- Destino: el molde ya está ocupado en IT (Tutto in Ordine 1492687953919618 «La tua famiglia saprà cosa fare»;
  Carte di Casa 1474880719042706 «Non è colpa tua: è la pagina bianca»; Eternitylibro) y en PT (The Kinfold
  1414501678416126, The Hoord 1285641221308955, Atelio PT). La sesión EN ya propuso **México** para Lamorial
  (26-11). Sondas de ALL en MX y RO con frase larga = ruido (short-dramas): hueco **sin confirmar**. Sugerido: México
  (validado, mismo idioma, sin reescribir), a confirmar en la PC con `carpeta familiar` / `testamento guía` MX.
- Embudo: no verificado desde la nube. Score 2/4 (cohorte 34, duplicación ×41; longevidad 17 d; destino sin hueco
  confirmado).

## Veredicto provisorio
- Sofía Ramírez chaquira: ENTRAR → Portugal (hueco con ALL, 2 jugadores débiles). Observar Italia (ocupada).
- Atelio Guides: ENTRAR → México a confirmar; IT y PT ya tomados por el mismo molde.

## Cobertura (operadores medidos)

| Operador · page_id | CO (cohorte/activos) | ES (cohorte/activos) | Qué cambió |
|---|---|---|---|
| Maku · 104858508591025 | 0/≥50 (72) | 6/≥50 (62) | relanzó 22-27 ads el 25 y 28-11; lo viejo quedó tras el tope; sigue «DESCARGA TU GUÍA AQUÍ» |
| Estudia Sencillo · 113453315134646 | 4/≥50 (162) | 11/≥50 (149) | **SKU nuevo** «Guía de Urgencias y Emergencias para Enfermería» (28-11); cohorte lavada |
| Cuaderno de Medicina · 1372929795909878 | 38/≥50 (184) | 0 | oferta pasa de 26 a **37 materias** (29-11) |
| Mapasyresumenes · 234866809700963 | 0 (ALL: último 11-11, «Pack de Historia» US$7) | 0 (ALL: «Policía Nacional 2027 · 12,90 €» 27-28/11) | apagó Procuraduría; prueba oposiciones ES |
| Atril Estudio · 1282575998279080 | 0/≥50 (250) | 0/≥50 (287) | 3 ads «Aprende a soldar en casa» (nicho excluido); todo lo visible es del 26-30/11 |
| Rachel Bennett · 280579905138659 | 15/25 | 14/≥50 (81) | bajó de $9.90 a **$5**; suma CZ |
| Atelio Guides · 1363006713573237 | 0 | **34/≥50 (54)** | tarjeta |
| Master Educativo MegaPacks · 109636082179917 | 0/≥50 (62) | 0/≥50 (60) | todo «⭐ 4.6 Calificación», producto invisible |
| Opo Lumio · 1287418131132351 | 0 | 0/3 | ADIF, BRL; lejos |
| LaOfi · 101087078492489 | 0 | 0 (ALL: «El kit original» 27-29/11) | ¿pausa o falla del filtro ACTIVE? re-medir |
| Agendas Imprimibles · 637552659437337 | 27/30 | 24/26 | Club Imprimible (25-11), 3x2 agendas 2027 (28-11) |
| Halftone Lab · 584549238084111 | 34/34 | 12/12 | sin ads nuevos desde 04-11 |
| PlantillasPremium · 706886615847222 | 12/33 | 12/33 | +«Planos + moldes + videos + 4 bonos», +«+750 moldes navideños» |
| Elena Río · 1389863360871936 | 16/44 | 11/39 | +17 ads 26-27/11, títulos «⭐ 4.8/5.0» |
| Cofre de cursos · 1274791699050244 | 11/14 | 16/19 | igual |
| Mundo de La Costura · 1349247861598328 | 33/33 | 33/33 | sin ads nuevos desde 18-11 |
| Academia Técnica Online · 826697910518461 | 30/35 | 30/33 | +5/+3 ads del 30-11 |
| Emprender y elevarse · 1618144998331693 | 0 | 0 | **apagó todo** después del 28-11 (297 en ALL) |
| Jarvis 3D · 760327487162106 | 13/25 | 13/25 | títulos vacíos; nuevos en USD |
| Sofía Ramírez · 221534091045377 | chaquira **50/50 (54)**; página ≥50 (141) | 0 | tarjeta; línea nueva de crianza |
| Neutral Nature · 919376131265589 | 10/10 | ≥44/≥50 (65) | 6 ads nuevos en ES el 30-11 |
| Crea&emprende online · 613506495180789 | 15/15 | 15/15 | WA sin oferta («Chatea con nosotros») |
| Estilismo Con Propósito · 1341320769058929 | 3/12 | 3/12 | igual |
| Scrapbooking · 1174682919065149 | 9/14 | 9/14 | a 1 de la vara |
| Clara - Loncheras Saludables · 1112878781915559 | **≥32/≥50 (130)** | **≥27/≥50 (152)** | ~8 fechas (12-28/11): ya pasa el filtro de zombis |
| Bellas Oraciones · 1230701833461285 | 0/15 | 0 | rehízo todo el 27-11 |
| Alma con Fe · 1252447024629943 | 12/13 | 0 | WA |
| Emprende con Alma · 707148429148795 | ≥30/≥50 (51) | 0 | «Descárgalos ahora», producto invisible |
| Impulsar Digital · 1282636054941712 | 0 | 0 | ALL: último 25-11 (yoga + pilates); activos fuera de CO/ES |
| La botánica de Angélica · 1158654217340196 | 7/16 | 7/17 | bajó |
| Energía Rentable · 656438854200927 | ≥45/≥50 (72) | ≥46/≥50 (70) | «MANUAL» 25-11; producto invisible |
| Bendiciones creativas · 1128535147014509 | 4/≥50 (51) | 2/14 | rota a diario |
| Silvia Menéndez · 111642171338135 | 40/44 | 39/43 | 184 d; probable marca personal (sin verificar) |
| Puntada Maestra · 1314855495043139 | 0 | 0/13 | SKU nuevo «21 animales» (25-26/11) |
| Natália Silva · 652416421282293 | 0 | 0 | ALL: SKU nuevo «+300 Fichas de Fisioterapia · 5 €» (26-28/11) |
| Navidad Tejida con Amor · 1366445196561838 | 0 | 0 | ALL: último 19-11 |
| Lily Morgan · 1371444832719050 | 0 | 0 | pasó a NL (tejido) y PL (fichas de fisio) |
| Tejido con Amor · 1519915451199028 | 0 | 0 | ALL: último 20-11 («200 patrones de bolsos») |
| Lana y Magia · 805922165929749 | 0 | 0 | ALL: último 26-11, mismo SKU de bolsos |
| `habilidades perdidas` (búsqueda) | 134 est. | 116 est. | las 50 más nuevas = short-dramas; los clones (Maestro del Oficio, Mauricio Rios, Jime Bauer, Lucas Rossi) no aparecen; sin page_ids no se pueden contar |

Sondas de destino (ALL): `perline schemi` IT (272, ocupado) · `missangas padrões` PT (18, hueco) · `quaderno famiglia
testamento` IT (535; Tutto in Ordine, Carte di Casa) · `caderno testamento família` PT (302; The Kinfold, The Hoord,
Atelio PT) · `família saiba o que fazer` PT, `familia să știe ce să facă` RO, `que tu familia sepa qué hacer` MX =
ruido de short-dramas (frases largas no sirven).

Trampas nuevas: frases largas de copy como keyword en PT/RO/MX traen solo short-dramas.
Nodos nuevos propuestos para la cola: ninguno.

## Lo que no se pudo verificar
- Ningún embudo ni precio: la API no devolvió cuerpo del creativo ni URLs.
- Atelio: formato (PDF vs. impreso) y hueco en MX.
- Sofía Ramírez: cara en los creativos (marca personal) y si «8 guías» es PDF.
- LaOfi y Mapasyresumenes: 0 ACTIVE con ads creados el 27-29/11 en ALL: ¿pausa o falla del filtro?
- Clones de `habilidades perdidas`: sin page_id.
- Cohortes de Maku, Estudia Sencillo, Atril y Master Educativo quedaron detrás del tope de 50.

## Decisiones por default (sesión desatendida)
- Mercado CO + ES según el prompt ES (CLAUDE.md lista más países; manda el prompt de sesión, decisión del 17-11).
- Clara - Loncheras pasa la vara, pero quedó tercera (cohorte de 18 d contra 95 d de chaquira y 34 de Atelio sin
  tarjeta previa en el nicho hispano): va como señal, candidata para la próxima corrida.
