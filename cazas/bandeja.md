# Bandeja — los ganadores del día, en tarjetas

Salida del programa de caza ([[automatizar-la-caza-de-winners]]). **Cada sesión deja acá como máximo
2 tarjetas por día**, una por producto ganador. Diez líneas cada una, nada más. La evidencia
completa (keywords, conteos, descartes) queda en `RAW/cazas-auto/` y **no se le muestra a Marisol**
salvo que la pida.

> **Regla:** «pocos infoproductos ganadores por día y por mercado, por qué es ganador, qué se puede hacer
> con él, y el link de su biblioteca de anuncios. Nada de informes largos.» Si un día no sale ninguno que
> cumpla la vara, se escribe **una línea** («XX <fecha>: nada que pase la vara; se barrió X, Y, Z») —
> **nunca se rellena el podio**.

**Vara para tener tarjeta:** pasa el gate (no marca personal + embudo verificado o WhatsApp con la oferta
en el copy) **y** además cohorte de **10 o más** ads con 7+ días activos de un solo page_id. No se suman fanpages hermanas ni se compensa el volumen con la
longevidad de un ad suelto. Lo que pasa el gate pero no llega a la vara va como una línea de *señal*, no
como tarjeta.

**Cómo se revisa:** Claude muestra las tarjetas en el chat y **Marisol decide con palabras** — `Idea`
(se crea la ficha del producto) · `tirar` (a `descartados.md` con su motivo) · `re-cazar <fecha>` ·
`profundizar` (vuelve a [[cola]]). Nadie edita este archivo a mano. Las tarjetas decididas bajan al
histórico.

---

## Pendientes de revisión

<!-- TARJETAS-EN: la sesión EN inserta sus tarjetas del día justo debajo de esta línea -->

### 🎯 Kit imprimible visual para armar el reclamo de discapacidad ante la VA («Print It. Bring It. 30 Sheets.», «Simple, Visual. Step by step») — The VA Claim Map US · `negocios/plantillas-reclamos-veteranos` → `va-claims-plantillas` · 2026-11-30 (tarde) · sesión EN
- **Qué es:** un kit digital de 30-38 hojas imprimibles que lleva al veterano paso a paso por su reclamo de discapacidad: qué formulario va, cómo se suma el rating, cómo prepararse para el examen C&P y qué evidencia pide cada condición. Los ángulos son por condición (PTSD, tinnitus, rodilla, espalda, apnea, Agent Orange, burn pits), por la plata («60 % vs 70 %: The Pay Difference») y por el familiar que ayuda («Helping Your Dad With His Claim?»). En USD; la API no muestra el precio.
- **Por qué es ganador:** **≥10 en cohorte sobre 242 activos en US** (piso). La página crea ~50 ads por día y la API muestra primero los nuevos, así que la cohorte se destapó con 8 sondas sobre la página. Los sobrevivientes son del 12-11 (18,8 d), 18-11 y 22-11, y hay ads nuevos todos los días del 25 al 29-11: operador vivo, escalando. Es una marca sin persona. Parte de los ads se factura en BRL: probablemente un operador brasileño vendiendo a EE.UU. El competidor directo, VA Claims Mastery (plantillas a $4.95), relanzó todo y está en 0/44.
- **Qué hacer:** modelar el formato «mapa visual del reclamo en hojas imprimibles, una hoja por paso», reescrito para el sistema de otro país (no se traduce: cambian las leyes y los formularios). Destino sugerido **Australia** (reclamos ante DVA): con ALL, `DVA claim` y `veterans claim` traen solo clínicas, abogados y ruido, ningún vendedor de guías (2 keywords, provisorio). Segunda opción **Canadá** (VAC), pero ahí Tuformulaexactashop ya prueba la versión VAC del mismo mapa desde el 28-11 (4 ads): la ventana se abre para otro. Ángulo: «no presentes tu reclamo a ciegas».
- **Ads Library:** [The VA Claim Map US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1425126127352803&search_type=page&media_type=all) · creativos: [«Don't File a PTSD Claim Blind» (18,8 d)](https://www.facebook.com/ads/library/?id=1563794662448386) · [«The PTSD Form Most Veterans Rush» (18,8 d)](https://www.facebook.com/ads/library/?id=4698942530342468) · [«Simple, Visual. Step by step✅»](https://www.facebook.com/ads/library/?id=29671850792446735)
- **Landing:** el embudo no se verificó desde la nube (la API no trae la URL). Antes de decidir, verificar en la PC el precio, si es PDF o impreso, el checkout y si hay upsell.
- Score 1/4 (④ AU hueco con ALL, provisorio; ① 18,8 d, no 45 · ② piso 10, no 50 · ③ «The PTSD Form Most Veterans Rush» ×6 y «Simple, Visual» ×6, pero casi todos fuera de la cohorte) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

Señales del día EN (tarde, 2026-11-30; B perforar `negocios/plantillas-reclamos-veteranos`, 6 subnichos):
- VA Claims Mastery (1488454677677110): 0/44 en US. Relanzó todo otra vez (el 23-11 era 0/28). Vende «VA Claim Roadmap» y plantillas de nexus letter a $4.95. Re-medir el 2026-12-07.
- Tuformulaexactashop (1332330876634506, CA, USD): 0/4, ads del 28-11 con la versión canadiense (VAC) del mapa de The VA Claim Map. Re-medir el 2026-12-07.
- The Family Folder (487465484456721): 5/20 en US, 27 d, organizador familiar de cuentas, pólizas y contraseñas («If I go first, would she know where anything is?»). Encaja en `hogar/kit-sucesion-familia`. Observar.
- Legacy Family Planning (1112988778560204): 3/11 en US con «Veterans Funeral Kit». Observar.
- Discapacidad civil (SSDI US, PIP/ESA GB), cartas de reclamo y reclamos de seguros: solo servicios, abogados y arbitraje. `PIP tribunal` GB con ALL es un cementerio de servicios PIP.

### 🎯 Bibliotecas visuales técnicas por oficio («6 Volumes + 5 Bonuses» / «Professional Edition») — Smart Digital + Central Pack US · GB · `oficios/bibliotecas-visuales-tecnicas-en` · 2026-11-30 · sesión EN
- **Qué es:** bibliotecas digitales de referencia visual por oficio técnico, en 6 volúmenes + 5 bonos («Professional Edition»). Los temas que sobreviven 7+ días son ingeniería naval, solar fotovoltaica, subestaciones, diseño de barcos, fibra/telecom, afinación de pianos, eléctrica naval, automatización de edificios, iluminación de escenario, minería a cielo abierto, geotecnia, heladería y aceite de oliva. En USD; la API no muestra el precio.
- **Por qué es ganador:** es un solo operador (las dos páginas apuntan a `shopsmartdigital.com`) y **cada página pasa la vara sola**. Smart Digital tiene **≥22 en cohorte** (13/≥50 US, 14/≥50 GB, más 9 que aparecieron con sondas), 9 fechas de creación y **47 días** de longevidad (Solar PV). Central Pack tiene **≥27 en cohorte** (11/≥50 US, 15/≥50 GB, más sondas), 7 fechas y 15 días. Las dos son pisos. Hay 0 personas en los anuncios. Prueba un oficio por día y apaga rápido: ~90 % y ~72 % de sus ads ya están apagados. Lo que sigue vivo es lo que vende. Smart Digital tenía 0 en cohorte el 14-11.
- **Qué hacer:** modelar el formato «biblioteca visual de un oficio en volúmenes + bonos», un PDF por oficio, con el ángulo «entendé cada componente con dibujos, sin adivinar». **Solo con oficios no excluidos** (solar, marina, subestaciones, piano, telecom, heladería). Climatización, sistemas de seguridad y fundición/CNC quedan afuera por ser nichos excluidos o pegados a uno. Destino sugerido **Rumania**: con ALL, `ghid vizual fotovoltaic` RO da 0. Segunda opción **México**: con ALL, `volúmenes visuales bonos` no trae ninguna biblioteca técnica. Son una keyword por país: provisorio. **Italia no**, porque ya está el clon «Tecnica Visiva» con FV desde el 16-11. El operador ya entrega sus ads en inglés en esos países, así que la ventana está en el idioma.
- **Ads Library:** [Smart Digital US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1383014634885117&search_type=page&media_type=all) · [Smart Digital GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1383014634885117&search_type=page&media_type=all) · [Central Pack US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1178523422005192&search_type=page&media_type=all) · [Central Pack GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1178523422005192&search_type=page&media_type=all) · creativos: [«Marine Engineering 6 Volumes + 5 Bonuses»](https://www.facebook.com/ads/library/?id=1878557903164017) · [ídem](https://www.facebook.com/ads/library/?id=1431579005843636) · [«Marine Electrical Professional Edition»](https://www.facebook.com/ads/library/?id=1682009666790398)
- **Landing:** el embudo no se verificó desde la nube. `security.`, `warehouse.` y `piano.shopsmartdigital.com` no se pudieron leer. Antes de decidir, verificar en la PC el precio, si es PDF o acceso online, el checkout y la garantía.
- Score 2/4 (① 47 d · ③ «Marine Engineering 6V+5B» ×4, «Marine Electrical PE» ×4, «Piano Tuning» ×4; ② pisos ≥22/≥27, no 50 · ④ provisorio, RO en 0 con una sola keyword) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

Señales del día EN (mañana, 2026-11-30; A huella con 15 huellas × US/GB):
- Practical Accounting Kit (1329811246889008, tarjeta pendiente del 09-11): bajó de 35/46 (25-11) a 22/42 en GB, todavía vivo (15 fechas, 32 d). En US sigue en 0.
- Dragon Fire Method (163589696835008, ya tarjeta): 15/≥50 en GB. Relanzó todo en US (0/≥50, piso) y suma SKUs: 300 SOPs, políticas contables y packs para vendedores de eBay y Poshmark.
- Rosie Crochet (1219724157896197): 10/13 en US y 5/8 en GB con «5,000+ Patterns $11.99» y «449 Christmas Patterns $7.99». Llega a 10, pero con solo 2 fechas de creación no pasa el filtro de operador vivo. Re-medir el 2026-12-07.
- Everskill (1170032949535240): 7/38 en US y 7/28 en GB con «212 Visual Cocktail Maps» (un PDF imprimible). Observar.
- Emily Carter (1303902172815446, BRL, persona probablemente inventada): 7/25 en US con packs de 70 worksheets a $19.90.
- Catálogos de guías ilustradas que relanzaron todo y ocultaron su cohorte: Fenix Library (~230 ads por país), Smarter Guides HQ (exámenes US, 29-11), Notorio Media y Original Tongue Bibles.

EN 2026-11-29: domingo de lint de la cola, sin caza ni tarjetas. Hay 57 tarjetas EN pendientes de revisión (la tabla «Revisiones» sigue vacía). Se re-fecharon 43 re-mediciones EN vencidas; 10 páginas sin page_id en Operadores llevan 3 C sin medirse. Detalle en `RAW/cazas-auto/2026-11-29-en-lint-cola.md`.

### 🎯 Tienda de bundles SVG temáticos + membresía «diseños nuevos cada semana» («Fresh SVG Bundles Every Week», «Pro Lifetime») — Creative Meadow US · GB · `manualidades/svg-cricut-laser` · 2026-11-28 (tarde) · sesión EN
- **Qué es:** una tienda de archivos SVG de descarga inmediata para Cricut y láser. Vende bundles temáticos chicos, por ejemplo «90's Retro Ornaments – 65 SVG», «Dog Lovers Christmas Ornaments – 170 SVG» y «Christian Ornaments – 52 SVG», más «Laser-Ready SVG Bundles». Encima tiene una membresía Pro sobre un catálogo de «26,000+ SVG designs», que esta temporada ofrece por primera vez en versión de por vida («FIRST TIME EVER: Pro Lifetime!»). En USD; la API no muestra el precio.
- **Por qué es ganador:** **29/31 en cohorte en US** (re-conteo propio, con la página entera visible) y 10/10 en GB. Tiene 14 fechas de creación entre el 27-04 y el 22-11; el ad más viejo lleva **215 días** y el operador sigue vivo (ads del 20 y del 22-11). Es una página de marca, sin persona. El 25-11 tenía 20/34. A diferencia de los megapacks de 150 mil o 1 millón de archivos de reventa (Craftify, CraftFiles), vende colecciones chicas y propias, con un flujo semanal.
- **Qué hacer:** modelar el formato, no los diseños: una tienda de bundles temáticos de 50-170 SVG (adornos navideños, mascotas, fe, retro) más una membresía «nuevos cada semana» con opción de por vida, con el ángulo «dejá de buscar archivos que no cortan bien». Los diseños tienen que ser propios o con licencia comercial clara. Destino sugerido **Rumania**: con ALL, `fisiere svg` RO trae solo 3 ads en total, todos de octubre y de un clon de la red «Read this if you own a Cricut» (una sola keyword, provisorio). **Italia y México no**: Italia ya tiene guías de Design Space y el clon «Leggimi se hai una Cricut», y México está lleno de megapacks láser y del clon «Lee esto si tienes una Cricut».
- **Ads Library:** [Creative Meadow US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=107032392305750&search_type=page&media_type=all) · [Creative Meadow GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=107032392305750&search_type=page&media_type=all) · creativos: [«Browse 26,000+ SVG designs» (215 d)](https://www.facebook.com/ads/library/?id=804424942427467) · [«Fresh SVG Bundles Every Week» (215 d)](https://www.facebook.com/ads/library/?id=1439259857497560) · [«Pro Lifetime!»](https://www.facebook.com/ads/library/?id=1144808198005267)
- **Landing:** embudo no verificado desde la nube (creativemeadow.com no se pudo leer): verificar en la PC el precio de los bundles y del Pro Lifetime y la licencia antes de decidir.
- Score 2/4 (① 215 d · ③ «Pro Lifetime!» ×6, «Laser-Ready SVG Bundles» ×4, «Fresh SVG Bundles Every Week» ×4; ② 29, no 50 · ④ provisorio con RO casi vacío en una sonda) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

Señales del día EN (tarde, 2026-11-28; B perforar `manualidades/svg-cricut-laser`):
- Red «150,000 Cricut Designs For $27» (Melanie Smith 786416427898945 45/56 US · Craftify 1155312000997594 34/45 US, 93 d · Craft By Melanie Smith 30/48; GB 0): es un solo operador (títulos y segundos de creación idénticos). Craftify pasa la vara sola, pero es un megapack de reventa de 150 mil diseños: riesgo de derechos.
- Emily Makes (969941379528103): 35/≥50 en US (100 estimados) y 32/32 en GB, «70% OFF Lifetime SVG Access». La red tiene nombres de persona inventados (Sarah Johnson, Anna Makes). El molde ya está traducido en IT (Sofía Romano), MX (Vórtice Digital, 28-11) y RO (Sofia Art and Craft, oct).
- CraftFiles Art (1057125354149168): 29/32 en US y GB, 137 d, «1,000,000+ Ready-to-Cut Laser Files». Megapack: riesgo de derechos.
- Familia «130+ guías visuales para Cricut Design Space» (Creative Library BRL, Creative Factory IT, CreativitiParty DE, Inspiracion Studio FR): es el mismo SKU en 4 idiomas y ninguna página llega a 10 (la mejor, 6/9). Observar.
- Crafty Cat SVG (103509925864789): 19/19 en US y GB, pero anuncia cierre de tienda («Last Day to Buy: Nov 30»). Guías Vitales (1117746198099832): 17/52 en US, multiproducto (calendarios 2027 imprimibles, guías de la misa).
- Cementerios con ALL: `cricut cheat sheet` (US y GB), `cricut projects ebook` GB, `shadow box svg` (US y GB), `tumbler sublimation templates` GB y `cricut side hustle` GB.

### 🎯 Plantillas 1:1 de cerámica japonesa a mano («40+ Japanese Pottery Templates») — The Clay Blueprints GB · US · `manualidades/plantillas-ceramica` · 2026-11-28 · sesión EN
- **Qué es:** un pack digital de más de 40 plantillas de papel a escala 1:1 para hacer cerámica japonesa a mano (con placas, sin torno), en GBP. Gancho dominante: «Stop Guessing. Start Building.». Esta semana sumó dos SKUs: «Ceramic Animals Without Designing From Scratch» y «Japanese Pottery Without Designing From Scratch». La API no muestra el precio.
- **Por qué es ganador:** **≥20/50 en cohorte en GB** (77 estimados, re-conteo propio; piso, porque los ads más viejos no entran en los 50 visibles) y los mismos ads en US (80 estimados). El 26-11 eran ≥12. Tiene 8 o más fechas de creación seguidas (20 al 28-11, operador vivo) y «Stop Guessing. Start Building.» ×33 de 50. Sin persona. **El molde ya se clonó con el hook traducido** en PT, MX, FR, RO, HU e IT y en el anglo secundario (ClayAtlas, Pottery Atlas): la ventana se está cerrando.
- **Qué hacer:** modelarlo tal cual como PDF imprimible de plantillas 1:1 (tazas, cuencos, platos, tapas que calzan), con el ángulo «basta de adivinar medidas: imprimí, recortá, armá». Destino sugerido **Grecia**: con ALL, `πρότυπα κεραμικής` en GR/CY no trae a nadie (una sola keyword, provisorio). Segunda opción **Polonia**: `szablony ceramika` solo trae un curso local y una página con el producto invisible. Entrar ya o no entrar.
- **Ads Library:** [The Clay Blueprints GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1343302345522178&search_type=page&media_type=all) · [The Clay Blueprints US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1343302345522178&search_type=page&media_type=all) · creativos: [2404238670411111](https://www.facebook.com/ads/library/?id=2404238670411111), [1455514350051964](https://www.facebook.com/ads/library/?id=1455514350051964)
- **Landing:** embudo no verificado desde la nube (la API no trajo URL): verificar precio y formato en la PC antes de decidir.
- Score 2/4 (③ «Stop Guessing. Start Building.» ×33 · ④ provisorio con GR en 0; ① ~30 d ② ≥20 visibles) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

Señales del día EN (mañana, 2026-11-28; C agenda sobre ~75 operadores):
- RMKLY (468755899654132): pasó la vara con 16/≥50 en US (108 estimados) con plantillas reMarkable («11,000+ Downloads» ×8 desde el 03-11, «Get your time back» ×8 desde el 28-09, 61 d), más 34 ads de Black Friday. Es el mismo producto que Methodyco (tarjeta del 24-11), que hoy relanzó todo y quedó en 0/50: refuerza ese nicho, no es tarjeta nueva.
- Visual Skin Library (1405096586011507): 14/≥50 en US con «The Ultimate Skin Care Guide Library», pero toda la cohorte nació justo el 21-11. Re-medir el 2026-12-01.
- Excelbychris (316333711567922): ≥35/≥50 en US con un solo título, «300 Excel Templates 95% OFF». En GB está apagado desde abril. La página lleva nombre de persona: verificar la cara en la PC.
- Molde dry mix (Claudia Williams, tarjeta del 18-11): Graceshopfinds explotó a 389 activos con el título de Claudia, todos del 27-11. Mary Simmons y Darlene Fisk (Amish) no crean ads hace más de 30 días: posibles zombis.
- Bienestar Consciente (453014791222606): 13/18 en US con el mismo PsychAtlas de Zentra Digital (tarjeta del 26-11). Es una segunda página del mismo SKU.
- Apagados: Build The Past, Kinfold ×2, las tres páginas de capillas marianas y The Savvy Mama. The art of tarot rotó toda su cohorte (GB 0/31, US 0/50 de 222).
- Stitch Well: 435 activos creados en un solo día (26-11), con cohorte en 0. Re-medir el 2026-12-03.
- Smart Kitchen Lab: 11/21 en US y 11/28 en GB, pero el producto sigue invisible por API. ICE Box Shop: 19/19 en US con solo 3 fechas y formato sin ver (¿físico?).

### 🎯 Libro de estética facial para esteticistas principiantes («Become a More Confident Estie for just $89», ebook + impreso) — Esthetician Mentorship US · `salud-profesional/atlas-esteticos` → `papeleria-negocio-belleza` · 2026-11-27 (tarde) · sesión EN
- **Qué es:** un libro de estética facial para esteticistas recién recibidas, a $89 (con variantes de $69,99), que se vende como ebook y como libro impreso. Ganchos: «Advance as an Estie», «Stop Guessing. Start Booking Clients.», «Trusted by 7000+ Estheticians». Las reseñas de Trustpilot lo llaman «Facial Esthetic Book» y «digital e book».
- **Por qué es ganador:** **40/≥50 en US** (re-conteo propio, 64 estimados) con una sola oferta y el precio en el título. Tiene 8 tandas escalonadas entre el 22-10 y el 26-11, la última ayer. El ad más viejo tiene 36 días, pero el operador vende desde al menos mayo de 2025 (reseñas). Página de marca sin cara. En GB no pauta.
- **Qué hacer:** modelarlo como ebook digital (sin la parte impresa, que es la que trae quejas de envío): «el libro que toda cosmetóloga debería tener», con protocolos faciales, análisis de piel y cómo conseguir clientas. Destino sugerido **México**: en una sonda con ALL solo aparecen academias, marcas personales y un ebook chico (Eudermia). **Italia ya está tomada** por un clon nacido esta semana (Education Lab, «Il libro che ogni estetista dovrebbe avere», ~16 ads del 22 y 24-11).
- **Ads Library:** [Esthetician Mentorship US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=181206005079792&search_type=page&media_type=all) · [Esthetician Mentorship GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=181206005079792&search_type=page&media_type=all) · [clon Education Lab IT](https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=IT&view_all_page_id=1405916889271217&search_type=page&media_type=all) · creativos: [«Stop Guessing» (36 d)](https://www.facebook.com/ads/library/?id=1024930177302681) · [«Confident Estie $89» (36 d)](https://www.facebook.com/ads/library/?id=1652418849751775) · [«ONLY $69.99»](https://www.facebook.com/ads/library/?id=2182599075996619) · [«Advance as an Estie $89»](https://www.facebook.com/ads/library/?id=1433829351536712)
- **Landing:** embudo no verificado desde la nube (estheticianmentorship.com no se pudo leer): verificar en la PC antes de decidir. [Trustpilot](https://nz.trustpilot.com/review/estheticianmentorship.com): 3,4/5, 6 reseñas; una de nov-2026 dice que no llegó el impreso.
- Score 2/4 (③ «Become a More Confident Estie for $89» ×12 en cohorte · ④ provisorio con una sonda MX; ① 36 d ② 40, no 50) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (formato confirmado solo por reseñas de Trustpilot).

Señales del día EN (tarde, 2026-11-27):
- The Aesthetic Vault (100754179588674): 35/≥50 en US con plantillas de redes para inyectores («The Go-To Content Club for Aesthetic Injectors»). Es un club de suscripción mensual, con solo 3 fechas y el ad más viejo de 19 días. Re-medir el 2026-12-04.
- Ultimate Life OS (tarjeta del 21-11): 36/≥50 en US y GB con un kit para esteticistas en Canva (fichas de ingreso, consentimiento, cuidados posteriores, factura: «Intake To Invoice In One Download»). Es otro SKU de la misma fábrica.
- Visual Skin Library (1405096586011507): 0/≥50 en US con «120+ Visual Skin Guides» para esteticistas, todo relanzado entre el 20 y el 26-11. Si sostiene, pasa la vara el 2026-11-30.
- Browpmupro (1281197045072827): 0/≥50 en US con «4 Brow PMU Manuals + 5 Bonuses» (PDF). Rota creativos sin parar. Re-medir el 2026-12-04.
- Aesthetic Atlas (señal del 19-11) bajó de 7/14 a 2/16: murieron los ads viejos y relanzó 13 nuevos.
- Le Visage (339242839262497): 20/30 en US y 17/30 en GB, 59 días, moneda BRL, ads en 5 idiomas que solo muestran el botón. Probable masaje facial digital: ver la oferta en la PC.
- Med Spa Documents Kit (1318045718067882): 0/8, nació el 25-11 con guías visuales para la cabina. Re-medir el 2026-12-03.

### 🎯 Planilla de boda todo-en-uno (Google Sheets/Excel: presupuesto, invitados, proveedores, checklist) — The Forever Planner + Your Wedding Mate US · GB · `productividad/planillas-vida` → `sheets-eventos-vida` · 2026-11-27 · sesión EN
- **Qué es:** una planilla de casamiento en un solo archivo, de descarga digital («All-In-One Wedding Planning Spreadsheet» / «The All-In-One Wedding Dashboard», «No Spreadsheet Skills Needed», «Plan Your Whole Wedding In One Tab»). Precio no visible: el formato se vende a $17-39 en Payhip.
- **Por qué es ganador:** dos operadores, sin cara, con la misma oferta. **The Forever Planner** tiene **45/≥50 en US** (re-conteo propio) y **45/48 en GB**: una sola oferta, tandas del 23-04, 25-05, 07-09 y 14/19/25-11, y el ad más viejo de **217 días**. **Your Wedding Mate** tiene **42/≥50 en US y GB**, con 17 tandas casi semanales desde el 01-09 (87 d). Hooks de novia y de madre, en primera persona.
- **Qué hacer:** modelar tal cual en Google Sheets, con video de configuración. Ángulo: «toda tu boda en una pestaña», «te ahorrás el wedding planner» y «el mejor regalo para tu hija». Destino sugerido **Hungría**: en una sonda con ALL no hay vendedor de planilla, solo una app y un planner gratis. El molde ya se está clonando: Polonia tomada (Spokojny Plan, 49 zł), Rumania con un clon de los hooks de Your Wedding Mate desde el 14-11, Italia con testers nacidos el 25-26/11.
- **Ads Library:** [The Forever Planner US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=664735763399792&search_type=page&media_type=all) · [The Forever Planner GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=664735763399792&search_type=page&media_type=all) · [Your Wedding Mate US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=348541655001056&search_type=page&media_type=all) · [Your Wedding Mate GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=348541655001056&search_type=page&media_type=all) · creativos: [217 d](https://www.facebook.com/ads/library/?id=1565960191864029) · [186 d](https://www.facebook.com/ads/library/?id=1613087136426273) · [«you don't need me»](https://www.facebook.com/ads/library/?id=1396633879206176) · [«my daughter»](https://www.facebook.com/ads/library/?id=1738638997436578)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Posible match por título: [Hotmart «All-In-One Wedding Planner Spreadsheet»](https://hotmart.com/en/marketplace/products/all-in-one-wedding-planner-spreadsheet/T102387864A), sin vendedor ni precio visibles.
- Score 3/4 (① 217 d · ③ mismo título ×45 en cohorte · ④ provisorio con una sonda HU; ② 45, no 50) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

Señales del día EN (mañana, 2026-11-27):
- Excelbychris (316333711567922): ≥35/≥50 en US con «Get 300 Excel Templates (95% OFF)», tanda grande del 14-11 (en la bandeja del 12-11 estaba 0/38). Pasa la vara en número, pero la página lleva nombre de persona: verificar la cara en la PC.
- Small Business Bundle (tarjeta del 19-11) creció a 39/43 US y 38/41 GB.
- Cosmo Studio (tarjeta del 12-11): la planilla bajó a 18 en cohorte (US y GB). Abrió un SKU de pinceles de Procreate (15 ads del 25-11).
- Ultimate Task Tracker (442345805628326): 12/26 US, 12/24 GB, planilla de tareas de 11 pestañas. Tiene solo 2 fechas de creación (02-09 y 22-11): re-medir 2026-12-04.
- Her Notion Planner 17/17, Templation.io 22/22 y Organized Me 19/19 (AUD): sin ads nuevos en 30 días, posibles zombis.
- Cementerios: `investment tracker template` GB (Maticdigital, Spreadsheets Crafter, Xltemplate y From Zero to Hero, todos apagados), `macro calculator spreadsheet`, `weight loss tracker template` GB.

### 🎯 Planner guiado «lo que tu familia va a necesitar saber» («End of Life Planner & Journal», 83 páginas) — Lamorial US · GB · `hogar/kit-sucesion-familia` → `legacy-binder` · 2026-11-26 (tarde) · sesión EN
- **Qué es:** un planner de 83 páginas que dice qué escribir en cada una: contraseña del teléfono, cadena de 2FA, cuentas, papeles y deseos («Every page tells you what to write.», «Not another blank planner.»). Es **físico** (anillado, envío gratis), con promo 2×1 al 50 % y 15 % de Black Friday. Precio no visible.
- **Por qué es ganador:** cohorte 7+/activos **39/≥50 en US** en re-conteo propio (51 estimados) y **10/12 en GB**. Tiene 13 tandas escalonadas entre el 14-10 y el 17-11 y otras 11 nuevas entre el 20 y el 25-11. El ad más viejo tiene 44 días. Página de marca sin cara que vende con un advertorial de un «funeral director». Ya pauta en CA/AU/NZ/IE. Hay 3 páginas más con sus mismos hooks (Helen Cartwright, Modern Planning, Anna Reid).
- **Qué hacer:** pasarlo a digital: el mismo planner guiado en PDF imprimible o rellenable, con los trámites del país (bancos, seguros, herencia, cuentas digitales). Ángulo: «tu familia no va a tener que adivinar» y «cada página te dice qué escribir». Destino sugerido **México**, después Italia o Rumania. El anglo secundario ya está tomado. En IT y MX una sonda con ALL solo trajo ruido: el hueco no está confirmado.
- **Ads Library:** [Lamorial US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1377422908778640&search_type=page&media_type=all) · [Lamorial GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1377422908778640&search_type=page&media_type=all) · creativos: [«Read this if your family would have no idea where to start 👆» ×6](https://www.facebook.com/ads/library/?id=1111655581670973) · [«Everything They'll Need. In One Place.» (44 d)](https://www.facebook.com/ads/library/?id=1396603568870170)
- **Landing:** [advertorial lamorial.com](https://lamorial.com/pages/advertorial-funeral-director) (leído por WebFetch: planner físico de 83 p., BOGO 50 %, sin precio en número). trylamorial.com no cargó: verificar el checkout y el precio en la PC.
- Score 1/4 (④ provisorio, sin hueco confirmado; ① 44 d ② 39, no 50 ③ ningún título ×10 en cohorte) · Decisión: —
- Evidencia: API; embudo verificado por WebFetch (advertorial), snapshot y checkout no verificados desde la nube.

Señales del día EN (tarde, 2026-11-26):
- Trust Guard (309841585552351): 28/28 en US, 84 d, 4 tandas. Vende «1 Will Kit. 5 Essential Planning Resources.» y «Veterans: Plan for Your Family». Tiene el patrón del will kit gratis que capta leads de seguros (igual que My LifeGuard). Verificar en la PC antes de cualquier tarjeta.
- Thejourney.ie (438194642710874): 20/22 en GB, 68 d. Es una carpeta física de cuero sintético, creada por una abogada con nombre propio (Filtro A dudoso). Mismo molde que My Estate Kit; en IE ya hay clones de 3 d (Kinfold).
- My Estate Kit (tarjeta del 12-11), re-medido en GB: bajó de ≥50/50 a **27/27** y no sube ads desde el 31-10. Está frenando.
- Legaciesbydesign (822519780933943): 10/10 en US, 177 d, «Legacy Blueprint Binder System» para mujeres negras. Pasa la vara en número, pero el formato es desconocido. Verificar en la PC.
- LifeTrove: 46/49 en GB, pero es un «Life Book» físico de ticket alto. Noble Estate Guide (≥35/≥50 en US) y Estate Law Insider (≥40/≥50) venden un libro físico de living trust a $39.95. No se traen.
- Left Tidy (1222206180986857): 10/20 en US, pero en solo 2 fechas (no pasa el filtro de zombis). Corre en inglés y en español para hispanos de US. Re-medir el 2026-12-03.

### 🎯 Atlas visual de psicopatología en fichas («PsychAtlas™: 210 Visual Study Sheets») — Zentra Digital GB · US · `educacion-profesional/atlas-psicopatologia` · 2026-11-26 · sesión EN
- **Qué es:** 210 fichas visuales de psicopatología en PDF, para imprimir o estudiar en el celular. Son 21 capítulos y 40 comparaciones lado a lado entre trastornos que se confunden («OCD or OCPD? Know the clue», «Bipolar II or BPD?», «Schizophrenia vs Schizoaffective»). El público es estudiantes de psicología. Precio no visible por API.
- **Por qué es ganador:** cohorte 7+/activos **25/49 en GB** (re-conteo propio, los 49 visibles) y **≥17/≥50 en US**. Tiene 8 tandas escalonadas, ads de 14, 13, 11 y 7 días en cohorte y una tanda nueva hoy. La página no muestra cara y ya tiene un clon propio (Bienestar Consciente, 8/18 US). Desde hace menos de 7 días lo copian en todos los idiomas: Psyacademy y Labdigital (EN), Mental Pro Cr (ES), Visiva (IT), Atlas Visuel de Psychopathologie y Camille Laurent (FR), Atlas Studenta (PL), De Stoornissenwijzer (NL) y Bookbay (UA).
- **Qué hacer:** modelarlo tal cual: una ficha por trastorno, con criterios, la «pista» que lo distingue del parecido y un caso breve, en PDF. Ángulo: «un trastorno = una página» y «la pista que los separa». Es una ventana que se cierra en días. Destino sugerido **Rumania**, y si no **Grecia** o **Hungría**, traducido: con `DSM-5` y ALL en RO/HU/GR/CZ/TR no aparece ningún vendedor local. Hispano, IT, FR y PL ya están tomados.
- **Ads Library:** [Zentra Digital GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1105623172639006&search_type=page&media_type=all) · [Zentra Digital US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1105623172639006&search_type=page&media_type=all) · creativos: [«210 Visual Psychopathology Study Sheets» (14 d)](https://www.facebook.com/ads/library/?id=1473387354729092) · [ídem](https://www.facebook.com/ads/library/?id=4006213696198709)
- **Landing:** no visible por API; verificar en la PC.
- Score 1/4 (③ «210 Visual…» ×~40; ① solo 14 d ② 25, no 50 ④ hispano/IT/FR/PL ya ocupados) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

### 🎯 Año entero de actividades de preescolar «hecho» + SEL («All 12 Months Done for You», «SEL Done For You!», packs del mes) — Planning Playtime US · `educacion/preescolar-curriculo-anual` · 2026-11-26 · sesión EN
- **Qué es:** packs en PDF de actividades y planes para preescolar. Tiene un bundle anual («All 12 Months Done for You», «80% Off 1000+ Pages»), un pack de habilidades socioemocionales («SEL Done For You!») y packs temáticos con descuento (diciembre al 80 %, galletas de jengibre al 63 %). Precio no visible por API.
- **Por qué es ganador:** cohorte 7+/activos **40/40 en US** (re-conteo propio: todo lo que tiene activo lleva 7+ días). Tiene 7 tandas desde el 29-09 y un ad de 57 días («SEL Done For You!») sigue vivo. El 20-11 estaba en 5/38, así que la cohorte creció. La última tanda es del 19-11 y la página es una marca sin cara. En GB no pauta.
- **Qué hacer:** no modelar el pack suelto, que está lleno en todos lados. Modelar el ángulo: «el año entero de preescolar ya planificado, mes por mes» más el módulo SEL como bono o como producto de entrada. Destino sugerido **Portugal** o **Rumania**, traducido, sin sondear todavía. En IT (`attività scuola infanzia`: Rachel Bennett, «+500 Attività… 5 €») y en MX (`planeaciones preescolar`: 6+ vendedores) el pack ya existe, pero ninguno vende el año completo ni SEL.
- **Ads Library:** [Planning Playtime US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=118807798323655&search_type=page&media_type=all) · creativos: [«Save 63% on Gingerbread Fun» ×14](https://www.facebook.com/ads/library/?id=1125366720316486) · [«SEL Done For You!» (57 d)](https://www.facebook.com/ads/library/?id=1807244550714023)
- **Landing:** no visible por API; verificar en la PC.
- Score 2/4 (① 57 d ③ Gingerbread ×14; ② 40, no 50 ④ sin hueco confirmado con ALL) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

Señales del día EN (mañana, 2026-11-26):
- Sarah Whitfield, «Gift Basket Formula» a $27 (re-medición del nodo): ≥13/≥50 en US (35 d) y 10/≥50 en GB, con 50+ ads relanzados el 25-11. Pasa la vara en número, pero no va como tarjeta: nombre de persona, copia en primera persona y testimonios; ver la cara en el snapshot desde la PC.
- Quilt With Emma, «100 Quilt Patterns for Just $14.99»: ≥30/≥50 en GB y ≥20/≥50 en US, 16 d. Es el segundo operador del molde de quilting (Pattern Quilt Studio, tarjeta del 16-11).
- Smart Kitchen Lab: 16/28 en US y 16/33 en GB, 76 d, pero solo muestra títulos «⭐5/5» y el producto no se ve por API. Re-medir el 2026-12-03 con el snapshot.
- The Clay Blueprints, plantillas de cerámica japonesa: ≥12/≥50 en GB, 28 d. Una tanda de unos 37 ads del 20-11 entra en cohorte mañana. Nodo nuevo; re-medir el 2026-12-03.
- Simple Planner Co, planners GoodNotes: 11/15 en US y GB, pero usa la marca «Stardew Valley» (riesgo de IP). No se trae.
- Los catálogos de manuales ilustrados (Linework Books 136, Fenix Library 197, Atlas Media Group 98, Charles Whitmore 243, Fluency Mapped 110) relanzaron todo entre el 24 y el 26-11: cohorte oculta.

### 🎯 Manual de políticas para iglesias («12 Policy Areas in One Manual», pago único) — Church Policy US · GB · `religion/papeleria-cristiana-reventa` → `iglesia-ministerio` · 2026-11-25 (tarde) · sesión EN
- **Qué es:** un kit de plantillas editables para que una iglesia escriba sus políticas: 12 áreas (voluntarios, conflictos, licencias del pastor, traspaso de tareas, etc.), «One Price. No Renewals.». Landing probable (búsqueda web): «The Church Policy Toolkit» en Gumroad, **$39**, 12 plantillas editables. Formato no dicho.
- **Por qué es ganador:** cohorte 7+/activos **25/51 en US** en re-conteo propio (50 de 51 visibles) y **26/43 en GB**. Ocho tandas escalonadas: hay ads de 45, 38, 15, 12 y 8 días en cohorte, y subió una tanda nueva hace 2,6 días. Página sin cara, con títulos-historia («It All Lived in Her Head», «Six Weeks Without Her», «Let Your Pastor Actually Rest»). Opera en EUR y ya llega a CA, AU, IE y NZ con la misma pauta. Es el único operador del ángulo.
- **Qué hacer:** modelarlo tal cual: un manual de 12 políticas en Word/Docs + una guía de 1 página para llenarlo. Ángulo: «todo vivía en la cabeza de una sola persona» y «que tu pastor pueda descansar». Destino sugerido **México**, traducido («Manual de políticas para tu iglesia»): `reglamento iglesia` con ALL en MX/CO/AR/PE/CL/GT trae solo ruido. El anglo ya lo cubre la pauta del propio anunciante.
- **Ads Library:** [Church Policy US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=970254406178327&search_type=page&media_type=all) · [Church Policy GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=970254406178327&search_type=page&media_type=all) · creativos: [«One Answer for Everyone»](https://www.facebook.com/ads/library/?id=1754595882282085) · [«Protect Your Church from Conflict»](https://www.facebook.com/ads/library/?id=1368601178410949)
- **Landing:** probable [churchoperations.gumroad.com/l/policytoolkit](https://churchoperations.gumroad.com/l/policytoolkit) ($39, 12 plantillas), encontrada por búsqueda web. **No está confirmado que sea el destino del ad**: verificarlo en la PC.
- Score 2/4 (① cohorte a 45 d ④ hispano vacío con ALL; ② 25, no 50 ③ «One Answer for Everyone» ×4) · Decisión: —
- Evidencia: API; snapshot no verificado desde la nube; embudo no verificado (landing probable por WebFetch, sin confirmar el link del ad).

### 🎯 Pack de plantillas Canva/Photoshop para redes de iglesias («Carousel Package for Churches», +160 / +1.500 plantillas) — Mission Designer US · GB · `religion/papeleria-cristiana-reventa` → `bundles-canva` · 2026-11-25 (tarde) · sesión EN
- **Qué es:** un pack de carruseles y posteos editables en Canva y Photoshop para las redes de la iglesia («Over 160 Editable Templates»; en su historial, «1,500+ / 2,500+ Editable Canva Templates»). Landing probable: «Pack's Church» en Hotmart (+1.500 plantillas, actualizaciones semanales), sin precio visible.
- **Por qué es ganador:** cohorte 7+/activos **15/15 en US** en re-conteo propio y **14/14 en GB**. Todo lo que tiene activo sobrevivió: 5 ads de hace 341 d, 5 de 180 d, 4 de 30 d y 1 de 15 d, en 4 tandas. Página sin cara. Es un operador brasileño (BRL) que exporta el pack al inglés. La tanda más nueva tiene 15 d: está vivo, aunque no sube nada desde hace dos semanas.
- **Qué hacer:** modelarlo tal cual, en Canva: un pack de carruseles y posteos por fecha litúrgica y por ministerio. Ángulo: «las redes de tu parroquia listas en 5 minutos». Destino sugerido **Italia** («template Canva per parrocchie e oratori»): `template chiesa` con ALL en IT, RO y PT da 12 resultados, todos de ruido. Su pauta en inglés ya llega a IT/PT/MX, pero sin traducir. El hispano no sirve: ya está el pack «Artes Editables para Iglesias +2500» en Hotmart ES y Bendiciones creativas.
- **Ads Library:** [Mission Designer US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=568997566291165&search_type=page&media_type=all) · [Mission Designer GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=568997566291165&search_type=page&media_type=all) · creativos: [«Carousel Package for Churches…» (180 d)](https://www.facebook.com/ads/library/?id=2451129981979476) · [ídem](https://www.facebook.com/ads/library/?id=1598297324567126)
- **Landing:** probable [Hotmart «Pack's Church»](https://hotmart.com/en/marketplace/products/pack-s-church/L97291268C) (Luan Magalhães), encontrada por búsqueda web, sin precio. 5 de los 15 ads apuntan a instagram.com. Verificar en la PC el link real y el precio.
- Score 2/4 (① cohorte a 180-341 d ④ IT vacío con ALL; ② 15 ③ «Carousel Package…» ×7) · Decisión: —
- Evidencia: API; snapshot no verificado desde la nube; embudo no verificado (landing probable por WebFetch, sin confirmar el link del ad).

Señales del día EN (tarde, 2026-11-25):
- Shining Light Printables (1007803189074036): 9/13 US y 9/12 GB, a 1 de la vara. Catálogo bíblico infantil y familiar, digital y sin cara, con ≤2 ads por SKU. Re-medir 2026-12-02.
- Flock&Canvas (290590387478390): 19/19 US y 17/17 GB (308 d, GBP), «Stop Drowning In Church Media». Puede ser membresía o servicio: verificar en la PC.
- Christian Craft Paper: 13/15 US con «Women's Ministry Craft = $6/Person». Sigue siendo membresía con trial, ya anotada el 11-11.
- PLR cristiano en US/GB: cementerio. PLR Printables Store y Bizzoso tienen 0 activos (677 y 229 en ALL); Get100XGrowth es zombi (2/2).
- Bev Jessup: ≥45/58 en GB y lanzó 30 ads de «Gratitude First, Then God's Goals $11» en US. Es persona: no se trae.
- Semillas sin cohorte: Divine & Modest «70 Church Media Templates — $39» (0/2, 6,7 d), Amen & Ash «Digital Bundle $29.99» (CAD, 1 ad). Re-medir 2026-12-02.

### 🎯 Capillas de la Virgen para imprimir y armar («120 Printable Chapels of Our Lady») — Mariana Williams Creations US · `fe/capillas-imprimibles` (nuevo) · 2026-11-25 · sesión EN
- **Qué es:** kit imprimible de 120 capillitas marianas de papel («Print, Cut, Fold & Pray», «3 Steps to a Little Chapel», «Your Prayer Corner in 10 Minutes»), una por advocación («12 Titles of Our Lady»). Es descarga instantánea («Instant Download Chapels»). Precio s/d. La misma página vende un segundo SKU, «101 Crochet Doll Dresses to Make & Sell».
- **Por qué es ganador:** cohorte 7+/activos **25/46 en US** en re-conteo propio, con la lista completa. Las capillas tienen ≥10 ads en cohorte (más 6 «Print, Cut, Fold & Give», probablemente del mismo kit). Subió ads en 4 fechas (04, 15, 16 y 18-11) y metió una tanda de 20 ads el 18-11, así que escala. Longevidad corta: el SKU tiene 9 d y la página 21. Hace 4 días tenía otro catálogo (fieltro, 0 en cohorte), así que este SKU sí entró en cohorte. Ya lo copian: Mary's Little Chapels (anglo, BRL) y, en español, Capillas de Nuestra Señora y Carla Catequesis (0-5 d).
- **Qué hacer:** modelarlo tal cual: un PDF de capillitas por advocación + una guía de armado de 1 página + «rincón de oración en 10 minutos». Ángulo: devoción hecha en casa y regalo de catequesis. Destino sugerido **Portugal** («capelinhas de Nossa Senhora para imprimir»: 0 con ALL en PT/IT/PH/PL) e **Italia** (el único tester, «3 pieghe e la cappellina è pronta», hoy tiene 0 activos). El hispano ya se está llenando de clones: le toca a ES.
- **Ads Library:** [Mariana Williams Creations US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1249006671639277&search_type=page&media_type=all) · creativos: [«120 Printable Chapels of Our Lady»](https://www.facebook.com/ads/library/?id=1654190639733996) · [«120 Printable Chapels of Our Lady 💙»](https://www.facebook.com/ads/library/?id=1520771629894163)
- **Landing:** no verificada desde la nube (la API no trae link y la búsqueda web no encontró la tienda). Verificar en la PC el precio y si hay cara: la página usa nombre de persona.
- Score 3/4 (① 25 en cohorte en un page_id ② 4 tandas, operador vivo ④ PT e IT vacíos con ALL) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Método por instrumento «System 365» (cello, kalimba, cajón, clarinete, handpan…) — Music Solved US · `musica/metodo-por-instrumento` (nuevo) · 2026-11-25 · sesión EN
- **Qué es:** un método para retomar un instrumento abandonado, con un SKU por instrumento («Master Your Cello · System 365», «Is Your Kalimba Collecting Dust?», «Bring Your Cello Out of Its Case», «Play Your First Real Tunes»). Ya tiene 14 instrumentos: clarinete, chelo, sintetizador, kalimba, cajón, djembe, congas, bajo, concertina, gaita, handpan, acordeón, marimba y tuba. Formato y precio s/d.
- **Por qué es ganador:** cohorte 7+/activos **23/52 en US** en re-conteo propio (50 de 52 visibles). La cohorte se reparte en 4 tandas (09, 11, 12 y 18-11) y suma instrumentos nuevos casi a diario (19, 20, 21, 24 y 25-11). Hace 9 días tenía ≥15 de una sola tanda. El ad más viejo tiene 16 d. Marca sin rostro. En GB pauta igual, 169 estimados, pero todos de esta semana.
- **Qué hacer:** si es PDF o curso grabado, modelarlo como «Método 365» por instrumento, empezando por los baratos y de regalo (kalimba, ukelele, cajón, handpan). Ángulo: «ese instrumento juntando polvo desde Navidad». Destino sugerido **México** (en MX `kalimba` solo trae conciertos, no métodos) o **Italia**, traducido: su pauta en inglés ya llega a esos países sin adaptar.
- **Ads Library:** [Music Solved US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1465563836630767&search_type=page&media_type=all) · [Music Solved GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1465563836630767&search_type=page&media_type=all) · creativos: [«Master Your Cello · System 365»](https://www.facebook.com/ads/library/?id=1462332446042511) · [«Master Your Kalimba · System 365»](https://www.facebook.com/ads/library/?id=1127043916758004)
- **Landing:** no verificada desde la nube. La búsqueda web apunta a una comunidad Skool «solvemusic»: **puede ser membresía y no un PDF**. Verificar en la PC antes de decidir.
- Score 2/4 (① 23 en cohorte en un page_id ② 9 fechas en 16 d; ③ formato y embudo sin verificar) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

Señales del día EN (mañana, 2026-11-25):
- The Printed Kitchen (tarjeta 18-11): sube a 26/35 en GB (54 d) y abre SKU nuevos, «The Hedgerow Apothecary» (20-11) y «The Mediterranean Plan» (18-11). Sigue en 0 en US.
- Claudia Williams «The Dry Mix Mom» (tarjeta 18-11): ≥50/50 en US (145 est.). Graceshopfinds corre el mismo «Your Pantry Can Replace The Box Aisle» desde el 22-11 (0/50, 283 est.): la fábrica escala a una 2ª página.
- Sproutpals (≥37 US · 34 GB) y Made for Pre-K (≥59 US), las dos con tarjeta del 21-11, siguen creciendo.
- Gridfall Survival (US): abrió una biblioteca «$19.99 once — 257 illustrated field guides» además del Blackout Binder de $9 (6/6).
- Studio Facile (GB): ≥15 en cohorte y temas nuevos «X in Pictures» todos los días. Es la fábrica visual-ilustrada que sigue viva.
- Se apagaron: Honey Home y sus 3 fachadas (molde «Cleaning Planner 139 p.»), HookieNest, The Light Table Kitchen, Smart Library. Darlene Fisk es zombi (≥50 activos, ningún ad nuevo desde el 08-10).
- Sarah Whitfield: «40+ Gift Basket Recipes» $27, 175 estimados sin cohorte visible y con señales de marca personal («the academy», primera persona).
- Capillas imprimibles en español (Capillas de Nuestra Señora 1365797309960134, Carla Catequesis 1410208132182438, 0-5 d): le toca a ES seguirlas.

### 🎯 Bundle de plantillas para tablets e-ink («15 Planners in One Bundle», $39.97) — Methodyco US · `planners-imprimibles-2027/digital-tablet` → `e-ink` · 2026-11-24 (tarde) · sesión EN
- **Qué es:** archivos de plantillas y planners para reMarkable, Kindle Scribe y otras tablets («Own a reMarkable? Now plan on it.», «Your Kindle Scribe planner, built», «Download. Import. Plan.»). Vende un bundle de 15 planners para trabajo y vida, con más de 65 plantillas, a **$39.97** en un solo pago. Hay variantes por uso: notas de reuniones con acciones, trabajo-casa-presupuesto y «Life Bundle $25.97».
- **Por qué es ganador:** cohorte 7+/activos **≥17/101 en US**. Es un piso: la API muestra 50 de 101, y la tanda «Notes. Actions. Follow-up.» del 16-17/11 tiene 14 ads, todos vivos. Creó ads en 7 fechas en 17 días (07, 08-09, 16, 17, 19, 20 y 24-11), así que el operador está vivo y escalando. El ad más viejo tiene **17 días**, o sea, longevidad todavía corta. Marca sin rostro, factura en EUR (operador europeo) y no pauta en GB.
- **Qué hacer:** modelarlo en español como «Kit de planners para tu tablet» (diario, semanal, reuniones→acciones, proyectos, presupuesto), en PDF hipervinculado compatible con reMarkable, Kindle Scribe, iPad y Android. Ángulo: «pagás una vez y tu tablet deja de ser un cuaderno caro». Destino sugerido **México**: con ALL, `plantillas remarkable` en MX/CO/AR/CL/PE trae un solo jugador (Luna Noire, una tanda de septiembre). En inglés no: CA/AU/IE/NZ (RMKLY, SlateFlow, PlanPro) y DE/IT/FR/NL (A2digitalstore, Planner Haus, Bureau Up) están ocupados. Riesgo: en LatAm hay pocas tablets e-ink, por eso conviene abrir el ángulo a cualquier tablet.
- **Ads Library:** [Methodyco US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1513329658523239&search_type=page&media_type=all) · creativos: [«Notes. Actions. Follow-up.» ×14](https://www.facebook.com/ads/library/?id=1122954704067809) · [«Own a Kindle Scribe? Now plan on it.»](https://www.facebook.com/ads/library/?id=1468172495419029)
- **Landing:** no verificada desde la nube: la API no trae link y la búsqueda web no encontró la tienda. Verificar en la PC el precio, el formato (¿PDF?) y si hay upsells.
- Score 2/4 (② 101 activos en 7 fechas · ④ hispano con ALL) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

Señales del día EN (tarde, 2026-11-24):
- The EaseUp Planners (1194131877121706): 50/50 en la muestra de US (122 estimados), todos de 7+ días, pero creados en solo 2 fechas (10 y 15-11). Antes relanzaba todo cada semana: posible zombi o relanzador. Tampoco se sabe si es un planner digital o un cuaderno reutilizable. Re-medir el 2026-12-01 y verificar el formato en la PC.
- Ultimate Life OS (tarjeta del 21-11): ≥26/50 en US y ≥27/50 en GB, 78 días, con un ad nuevo el 24-11. Sigue sumando productos (Notion a $9, kits de Canva).
- Ultimate Notion Planner (425210960671076): 12/15 en US y 11/14 en GB. Bajó desde 27/27 y lleva 28 días, con un ad nuevo el 19-11. Probable hermana de Cosmo Studio (tarjeta del 12-11).
- Posibles zombis: Templation.io (22/22 en US, 58 días, EUR) y Her Notion Planner (17/17 en US y GB). Ninguno subió ads en 30 días o más.
- OnePercent (478000702065896): 12/24 en GB, 69 días, con un «Black Friday Bundle» del 24-11. La API no muestra el producto: verificar en la PC.
- Re-medir PlanPro Template (562195586966402, reMarkable, AUD) el 2026-11-25, cuando 5 de sus ads cumplen 7 días. RMKLY (468755899654132) da ≥8 sobre ~118 en US, con 42 ads de Black Friday.
- Lanzamientos de Black Week sin cohorte: MäksēLife (~180), Softia, Happymondayplanners, VeyloElite y Simple Planner Co (1/15). Simple Planner Co usa fan art de Stardew Valley, lo que es un riesgo de propiedad intelectual.

### 🎯 Sistema de «verse mapping» para estudiar la Biblia (journal $30 / PDF imprimible $12.99) — The James Method US · `planners-imprimibles-2027/fe-oracion` → `escritura-verse-mapping` · 2026-11-24 · sesión EN
- **Qué es:** un método para estudiar la Biblia versículo por versículo («Finally Know How to Study Your Bible», «Understand the Bible, Not Just Read It»). Lo venden como journal de lino con 70 plantillas a **$30** (tachado $40) y como **PDF imprimible a $12.99** (instrucciones + 15 plantillas + hojas de notas + plan «Promises from God»). Los ads empujan el journal.
- **Por qué es ganador:** cohorte 7+/activos **25/25 en US** en re-conteo propio, en 3 tandas que siguen todas vivas: 26-08 (8 ads, **89 d**), 04-10 (7 ads, 50 d) y 26-10 (10 ads, 28 d). Es decir, no apagó nada de lo que subió. Marca sin rostro («Created by a Bible study expert», «Trusted by over 100,000 believers»); un solo operador.
- **Qué hacer:** FÍSICO→PDF: modelar el método como kit imprimible (plantillas de mapeo + guía de 1 página + planes temáticos de 30 días). Ángulo: «dejá de leer la Biblia como una novela: entendé un versículo por día», más la variante madre-hijo adolescente («Teach Them to Study, Not Fill Blanks»). Destino sugerido: **Canadá / Australia** en inglés, sin traducir; con ALL, `verse mapping` en CA/AU/IE/NZ/ZA no tiene a nadie con el método. Segunda opción, **México** («mapeo de versículos»): ahí el estudio bíblico lo corren operadores BR en español, pero ninguno con este formato.
- **Ads Library:** [The James Method US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=106893857806544&search_type=page&media_type=all) · creativos: [«What If Today Is the Day You Finally Start?» ×5](https://www.facebook.com/ads/library/?id=1040513545543043) · [«Start Verse Mapping with Purpose»](https://www.facebook.com/ads/library/?id=2253049572209186)
- **Landing:** [PDF $12.99](https://thejamesmethod.com/products/digital-verse-map-journal-pdf) · [journal $30](https://www.thejamesmethod.com/products/new-colors-verse-map-journal-1) (Shopify; también se vende en retail cristiano). Ojo: el volumen valida sobre todo el journal físico, no el PDF.
- Score 2/4 (① 89 d · ④ CA/AU con ALL) · Decisión: —
- Evidencia: API; embudo verificado por WebFetch (landing hallada por búsqueda web, la API no trae link); snapshot no verificado desde la nube (longevidad por API).

Señales del día EN (mañana, 2026-11-24):
- GraceBased (814288615100841): ≥49/≥50 en US (est. 400 activos), ads de hasta 67 d. Devocional para mujeres «365 Invitations to Rest in God» con ángulo de regalo navideño («The Devotional on Her Nightstand»): casi seguro un libro físico. Pasa el volumen, pero el formato y la landing no se pudieron ver desde la nube: verificar en la PC.
- RootedinFaith (tarjeta del 11-11): ≥17/≥50 en GB (41 d, 14 fechas) y ≥7/≥50 en US, con Black Friday al 62 %. Sigue viva.
- Theresa Callahan (1335822749617721): 50/≥50 en US, pero 37 de los 50 títulos son «American Red Cross» y 13 son «You are reading the Bible wrong..». Página-persona multinicho con el producto invisible.
- Ash & Parchment (597871170067189): 8/20 en US con «Scripture-Based Prayers for Difficult Seasons» (guerra espiritual), 4 fechas en 14 d. Re-medir el 2026-12-01.
- Clase PDF con 8 de cohorte: Bible Dst (Biblia PDF interactiva, 8/21 US, 42 d), Sacred Luminary (guía navideña de 48 p. a $33, 8/11 US) y Printable WITH Lisa («66 libros explicados» a $17.98, 8/33 US · 8/36 GB).
- Adviento en inglés: lo corren operadores BR (Agencia Grow Traffic «Advent Bible Kit desde $9.97», Catholic Essence). `jesse tree printable` en GB ya se apagó (14 ads del 19-10 al 19-11).


### 🎯 «The Artist Management Toolkit» (125+ plantillas para managers de artistas musicales) — SmartistU US·GB · `negocios/guias-management-pdf` → `musica/plantillas-manager-artistas` · 2026-11-23 (tarde) · sesión EN
- **Qué es:** un kit de más de 125 plantillas para gestionar la carrera de un artista o banda («Get 125 Templates For Managing Artists», «Used by 8,000 artists & managers worldwide», «Artist Manager Tools - 2026 Update»), hoy en oferta («On Sale»). El precio y el formato (PDF, Excel o Notion) no se ven en los ads.
- **Por qué es ganador:** cohorte 7+/activos **50/50 en US** en re-conteo propio (es un piso: hay 51 estimados) y **34/34 en GB**. El ad más viejo lleva **255 días** en US (desde el 14-03) y ~400 en GB. Tiene 19 fechas de entrega con cohortes escalonadas a 13 · 17 · 70-80 · 125 · 150-175 · 255 días, y el último ad nuevo es del 10-11. El mismo título se repite 13+ veces · página de marca, sin persona · un solo operador.
- **Qué hacer:** modelarlo en español como «kit del manager musical: 125 plantillas» (contratos de booking, rider, presupuesto de gira, calendario de lanzamiento, press kit, planilla de regalías) para managers y artistas independientes · destino sugerido **México** · ángulo: «manejá la carrera de tu artista como un sello, sin pagar un sello». Con ALL, `manager artistas plantillas` en MX/CO/AR/CL/PE da 1 ad que no es del rubro: hueco. El operador ya llega en inglés a MX/CO/AR (33 ads), lo que muestra demanda.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=487614514671201&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=487614514671201&search_type=page&media_type=all) · creativo más viejo: [ad del 14-03](https://www.facebook.com/ads/library/?id=2102538253920015)
- **Landing:** embudo no verificado desde la nube: verificar en la PC el precio, el formato de entrega y si hay suscripción detrás.
- Score 4/4 (condicionado al embudo) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Packs de gestión de obra («Construction Project Management Bundle», «Construction Bid Estimate Handbook with Template») — Planuppro US·GB · `negocios/guias-management-pdf` → `construccion/plantillas-gestion-obra` · 2026-11-23 (tarde) · sesión EN
- **Qué es:** packs digitales para gestionar obras de construcción: un bundle de gestión de proyectos y un manual de presupuestos con plantilla. Suma un SKU nuevo en cada tanda («Master Construction Project Management», 22-11) y vende con «Grab 80% OFF Before It's Gone!». El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **28/33 en US** en re-conteo propio y **28/28 en GB**. El ad más viejo lleva **100 días** (desde el 15-08) y hay 5 tandas (15-08, 16-10, 04-11, 10-11, 22-11), o sea que el operador está vivo. El mismo título «Grab 80% OFF» se repite 15 veces · página de marca, sin persona · un solo operador (cuenta en EUR).
- **Qué hacer:** modelarlo en italiano («kit gestione cantiere: cronoprogramma, computo e preventivo con modelli») para geómetras, contratistas y pequeñas empresas de obra · destino sugerido **Italia** · ángulo: «el presupuesto de obra que no se te come el margen». Con ALL, `gestione cantiere` en IT solo trae empresas y servicios de obra, ningún infoproducto en los primeros 25: es un hueco provisorio, medido con una keyword. En el mercado hispano NO hay hueco: Perú ya tiene Herramientas PRO, Tienda Digital e IPEI.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=101376582798836&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=101376582798836&search_type=page&media_type=all) · creativo más viejo: [ad del 15-08](https://www.facebook.com/ads/library/?id=1054769600817686)
- **Landing:** embudo no verificado desde la nube: verificar en la PC el precio, el formato (PDF/Excel) y que no sea un curso con tutor.
- Score 3/4 (① 100 d · ③ título ×15 · ④ IT provisorio) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

Señales del día EN (tarde, 2026-11-23):
- Upstream HR Strategies (175322099833028): 17/17 en US y 16/16 en GB, pasa la vara. Vende un toolkit de $27 para managers recién ascendidos y tiene un ad de ~174 d, pero solo 4 fechas y la página es una consultora de RR. HH. (¿servicios detrás?). Quedó afuera por el tope de 2: verificar en la PC.
- Leadership 101 with CLA (305390699552223): ≥27/≥50 en US (~168 d), con cartas «Say THIS, Not THAT» para líderes. No se sabe si son físicas o imprimibles: verificar en la PC.
- Dragon Fire Method (tarjeta del 09-11): ≥25/≥50 en US y ≥23/≥50 en GB. Ahora suma packs de 300 plantillas de gestión (SOPs, HR, compras, finanzas, proyectos, calidad).
- MAX SHEETS (180395578482259): 13/26 en GB y 6/19 en US. Vende plantillas de Excel/Sheets (HR Essentials, Project Command Center).
- Quality4U (1227252717141294): 12/31 en US y 10/23 en GB, pero la cohorte es una sola tanda del 12-10. Kits Lean/SOP en inglés y español, así que el destino hispano ya no está libre.
- Your Consulting Management Guide (tarjeta del 11-11): 0/22 en US y 0/18 en GB. Rota creativos cada 3-7 días (224 inactivos) en red con Business Explained y Dan Hart; ya no tiene cohorte.
- Business Toolkit (1392885367238672): 6/24 en US, nació el 15-11. Vende 39 herramientas de gestión (Pareto, RACI, OKR) a $27. Re-medir el 2026-11-30.

### 🎯 Labs de ciencia imprimibles «sin laboratorio» para docentes («150+ Hands-On Biology Activities», «150+ Chemistry Experiments, No Lab Needed») — Lauren Phillips US · `educacion/labs-ciencia-imprimibles` · 2026-11-23 · sesión EN
- **Qué es:** packs imprimibles de actividades y experimentos de biología y química que se hacen sin laboratorio ni microscopio («One page. One lab. Done.», «Monday's lab, ready before Sunday night»), y también planes para el suplente. Se le vende al docente de secundaria y a homeschool. El precio no se ve.
- **Por qué es ganador:** cohorte 7+/activos **≥28/86 en US** en re-conteo propio (solo se ven 50; el más viejo visible tiene 15 d y hay 36 más viejos sin ver). Tiene 9 fechas de entrega distintas del 08 al 23-11, o sea que sube tandas casi a diario, y vende un SKU por materia. No está en la cola ni en descartados. Hoy apareció un clon que pauta en MXN (Teresa Gomez, «Your science lesson, sorted 🔬», en inglés).
- **Qué hacer:** modelarlo en italiano («laboratori di scienze senza laboratorio», una pagina = un esperimento) para docentes de secundaria. Destino sugerido: **Italia**. Con ALL hoy no corre nadie, pero hubo 3 testers en agosto-septiembre (The Resource Lab, LabsKids, Scienza in Classe) que ya no siguen: hay que testear barato. La alternativa es México (no sondeado).
- **Ads Library:** [Lauren Phillips US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1301771929686425&search_type=page&media_type=all) · creativos: [150+ Biology, 08-11](https://www.facebook.com/ads/library/?id=903290329441946) · [150+ Chemistry, 13-11](https://www.facebook.com/ads/library/?id=1164728199223845) · [Sub Plans, 10-11](https://www.facebook.com/ads/library/?id=1801627524245945)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. En la PC hay que verificar el precio, que se entregue en PDF y que la página no muestre la cara de la dueña (el nombre es de persona y escribe en primera persona).
- Score 2/4 (② 9 fechas, tanda casi diaria · ③ multi-SKU por materia) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Recetario «Cookie Fries» (eBook de galletas en bastones para Thanksgiving y Navidad) — Softbachlab US (+ clon Sasha Michells) · `recetas/ebook-recetas-temporada` · 2026-11-23 · sesión EN
- **Qué es:** un eBook de recetas de «cookie fries», galletas cortadas como papas fritas para mojar. El ángulo es llevar a la fiesta o al cookie exchange algo que nadie vio, o venderlo («Nobody sells these yet 👀», «The treat that sells out first»). Se descarga al instante. El precio no se ve.
- **Por qué es ganador:** cohorte 7+/activos **15/63 en US** en re-conteo propio (el más viejo visible es del 14-11, 9 d). Tiene 6 fechas de entrega del 14 al 21-11 y una segunda fanpage del mismo operador desde el 19-11 (Sasha Michells, que no se suma). Es marca sin persona. **Es estacional:** la ventana se cierra en Navidad.
- **Qué hacer:** modelarlo tal cual: recetario temático corto en PDF, con el ángulo «lo que nadie vende / lo que se agota primero». Destino sugerido: **Italia y México** (`cookie fries` con ALL en IT, MX, FR, RO y PT = 0 anunciantes del rubro: hueco). Solo sirve si sale antes del 05-12; si no, se re-caza en octubre de 2027.
- **Ads Library:** [Softbachlab US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1325372400666248&search_type=page&media_type=all) · [Sasha Michells US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1326658733867606&search_type=page&media_type=all) · creativos: [eBook · Get ready for Christmas, 14-11](https://www.facebook.com/ads/library/?id=2173108046638184) · [Nobody sells these yet, 14-11](https://www.facebook.com/ads/library/?id=1135809865603935)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. En la PC hay que verificar el precio y el formato.
- Score 1/4 (③ dos fanpages del mismo operador) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

Señales del día EN (2026-11-23):
- Music Solved (1465563836630767), re-medición vencida hoy: ≥11/82 en US, con 6 fechas distintas (ya no es una sola tanda como el 16-11). Sigue en observación.
- The art of tarot: ≥17/305 en US, con 10+ fechas. El clon Sarah Johnson (1350148178193046) tiene 10/29 y suma guías de Cricut y holísticas. Ya está en la cola.
- Ultimate Life OS: ≥11/≥50 en US (tarjeta del 21-11). Lanzó tandas nuevas: planner de viajes y kits para terapeutas.
- Alma Oasis: ≥39/94 en US, sigue fuerte. Ya está anotada como red de certificaciones (no PDF), así que no se trae.
- VA Claims Mastery (1488454677677110): 0/28, una sola tanda. Vende un vault de 520 plantillas de reclamos para veteranos a $47, con lead magnet. Re-medir el 2026-11-30.
- Embroidize (649312371599291): 9/9 en GB y 9/9 en US (51 d). Vende una suscripción anual a 18.000 diseños de bordado: no es pago único.

EN 2026-11-22 (tarde): domingo de lint, nada que pase la vara; no se barrió nada (re-chequeo del lint de la mañana: nada cambió en la cola EN, 2 fechas alineadas).

EN 2026-11-22: domingo de lint de la cola, sin caza ni tarjetas. 8 re-mediciones vencidas pasan al miércoles 25-11; hay 40 tarjetas EN pendientes, y 8 de ellas son de páginas que ya se apagaron o cayeron (This & That, Knitting Art Studio, Sewing Lovers, HookieNest, Honey Home, Pattern Quilt Studio, RootedinFaith, Fingerstyle). Detalle en `RAW/cazas-auto/2026-11-22-en-lint-cola.md`.

### 🎯 Sistema de lectura imprimible K-2 («Readers You Print Yourself», 7.000 páginas, 9 niveles) — Sproutpals US·GB · `planners-imprimibles-2027/docente` · 2026-11-21 (tarde) · sesión EN
- **Qué es:** un sistema imprimible para enseñar a leer en K-2: libritos decodificables que se imprimen en casa o en el aula, 9 niveles en una carpeta, 203 pósters de fonética y la «letra de la semana» planificada. Le vende a docentes y a madres homeschool (y a abuelas como regalo). El precio no se ve.
- **Por qué es ganador:** la cohorte 7+/activos es **≥13/131 en US** en re-conteo propio y **≥25** según el subagente. La cohorte está oculta porque la página sube una tanda diaria del 17 al 21-11. Tiene 9+ fechas de creación desde el 03-09 (79 d, visto por subagente) y es una sola oferta. Es marca de producto sin persona. Ya la habíamos visto por huella el 12-11 y el 16-11, y corre en todo el anglo (CA/AU/IE/NZ/ZA).
- **Qué hacer:** modelar tal cual, en italiano: «letture decodificabili da stampare, un livello alla volta», para maestre de primaria y genitori. Destino sugerido: **Italia** (`letture fonetiche` con ALL = 0: hueco). En México no: Valentina Ríos ya tradujo el molde el 16-11 («Lecturas que imprimes tú misma»).
- **Ads Library:** [Sproutpals US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1072404955967252&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1072404955967252&search_type=page&media_type=all) · creativos: [letter of the week ×5, 11-11](https://www.facebook.com/ads/library/?id=1163166316189672) · [More Than Worksheets, 14-11](https://www.facebook.com/ads/library/?id=27175367005494368)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC el precio y que se entregue en PDF.
- Score 2/4 (① 79 d por subagente · ④ hueco IT con ALL) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Planillas de evaluación por objetivo para Pre-K («Checkpoints», color-coded de «Not Yet» a «Exceeding») — Made for Pre-K US · `planners-imprimibles-2027/docente` · 2026-11-21 (tarde) · sesión EN
- **Qué es:** planillas imprimibles para registrar la observación y la evaluación de cada alumno de Pre-K por objetivo («Every Student. Every Objective.», «See Your Gaps on One Page», «Print Once. Use It All Year.»). Sirven para llegar a los checkpoints a tiempo y las puede usar también la auxiliar. Entra con dos lead magnets gratis: plantillas de planificación y una guía de áreas de juego. El precio no se ve.
- **Por qué es ganador:** cohorte 7+/activos **≥42/257 en US** en re-conteo propio (vistos los primeros 50). De esos, **22 son la oferta paga** (tanda del 10-11, 11 d) y 20 son los dos lead magnets (×10 cada uno, 13-11). Subió tandas nuevas el 18 y el 20-11, y tiene ads más viejos con ALL (septiembre-octubre). Página sin persona («Made by a Teacher for Teachers»).
- **Qué hacer:** modelar el kit de planillas de observación/evaluación para la escuela infantil, con lead magnet gratis de planificación. Destino sugerido: **Italia**, para «osservazioni scuola dell'infanzia». Hay un solo tester débil, Atelier Ruba, con 5 ads del 18-11 sobre el mismo ángulo: la ventana está abierta pero se mueve. En México no: `evaluación preescolar` está saturado con packs NEM.
- **Ads Library:** [Made for Pre-K US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=115051053613886&search_type=page&media_type=all) · creativos: [Checkpoints](https://www.facebook.com/ads/library/?id=987992397163015) · [Color-Coded](https://www.facebook.com/ads/library/?id=2080534229285224) · [FREE Lesson Plan Templates ×10](https://www.facebook.com/ads/library/?id=1771357887288241)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC si se vende por pago único o dentro de la membresía «Pre-K Prep Club» que aparece en el historial (Filtro C).
- Score 1/4 (③ lead magnet ×10 en cohorte) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-21)**
- ELA Skill Builder - Jen Goasdone (100967562362249) ≥50/65 US: currículum imprimible de escritura y gramática («Your Whole Year of Writing in One Binder»), 3 tandas desde el 30-10. La página lleva nombre de persona: verificar cara en la PC (Filtro A). Re-medir 2026-11-28.
- My Nerdy Teacher by Alina V (668857513282595) ≥40/~996 US: membresía K-3 con trial de $1 por 7 días y ganchos de conducta y Thanksgiving. Lleva nombre propio y es membresía (Filtros A y C): no es tarjeta.
- Build The Past (1349044041634981) 0/30 US: «12 Print-and-Build History Kits for $27», una sola oferta y todo del 19-11. Re-medir 2026-11-26.
- Pilot Avabelle (842356615617987) 22/37 US: planes de lección editables para instructores de vuelo, empujón de Black Friday con bundles y $99/año; ¿persona? Nicho fuera de docentes escolares.
- Atelier Ruba (1403611569496838) IT, 5 ads del 18-11: «osservazioni» para la scuola dell'infanzia. Es el clon italiano del ángulo de Made for Pre-K. Re-medir 2026-11-25.
- Valentina Ríos (1427649773768661) MX, 2 ads del 16-11: «Lecturas que imprimes tú misma», traducción de Sproutpals al español.

### 🎯 Guía visual ilustrada del Apocalipsis («The Visual Guide to Revelation») — Revelation Unsealed 3D US·GB · `religion/biblia-visual/visual-ilustrada` · 2026-11-21 · sesión EN
- **Qué es:** una guía ilustrada del libro del Apocalipsis (168 páginas según la señal del 11-11) que explica sus visiones con mapas y dibujos. Vende una sola oferta, «🗺️ The Visual Guide to Revelation». El precio no se ve en los títulos.
- **Por qué es ganador:** cohorte 7+/activos **19/30 en US** (vistos todos) y 19/29 en GB, con los mismos ads. El ad más viejo tiene **46 d** (06-10). Tiene 9 fechas de creación y la tanda más grande es del 13-11 (×10). Subió 10 ads más el 19-11 y 2 hoy. Venía de 8/23 el 11-11 y de 9/33 el 14-11, así que escala. Es una página de producto sin persona, con 30 duplicados del mismo título.
- **Qué hacer:** modelar tal cual, en inglés, como guía visual libro por libro empezando por el Apocalipsis («las visiones explicadas con mapas, sin teología pesada»). Destino sugerido: **Canadá y Australia**: el operador no está ahí (0 con ALL) y solo apareció hoy un tester de un ad en IE/NZ (Secrets of the End, «The Book of Revelation as a Mind Map»). México no: «entender la Biblia» está tomado por operadores BR en español («los 66 libros por US$ 6,90»).
- **Ads Library:** [Revelation Unsealed 3D US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1345541285309886&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1345541285309886&search_type=page&media_type=all) · creativos: [el más viejo, 06-10](https://www.facebook.com/ads/library/?id=1570589624279733) · [tanda 13-11](https://www.facebook.com/ads/library/?id=1633766468293285)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC que sea **PDF y no un libro impreso** («3D» en el nombre) y el precio.
- Score 2/4 (④ probable en CA/AU) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Kits de negocio editables en Canva (empresa de limpieza + bundle de 14 kits para coaches y terapeutas) — Ultimate Life OS US·GB · `productividad/planillas-vida` · 2026-11-21 · sesión EN
- **Qué es:** kits de plantillas editables en Canva gratis, de descarga instantánea y pago único. El kit de empresa de limpieza trae flyer, door hanger, lista de precios, presupuesto, contrato, intake, checklist, tarjetas de reseña, posts y páginas web («Look Like A Real Company Fast»). El bundle de coach/terapeuta trae formularios, notas de sesión, hoja de metas, slides para talleres, posts y 6 logos («One Payment Covers All 14 Kits»). Tamaño US Letter y A4. El precio no se ve.
- **Por qué es ganador:** la página tiene cohorte 7+/activos **≥49/50 en US** (106 est., piso) y ≥49/50 en GB (104 est.). Los kits de Canva solos suman **28/28** en una tanda del 24-10 (27 d), todos vivos. La misma página corre un tablero de rutinas infantil en PDF (14/15) y un reading tracker de Excel (7/7). Tiene 3 fechas, la última el 19-11. Es una fábrica sin persona, con un título por ad (creativos dinámicos).
- **Qué hacer:** modelar el kit por oficio, no la fábrica: «tu empresa de limpieza lista en Canva en una tarde» (presupuesto, contrato, flyer, reseñas, posts), en español, con el bundle de otros oficios como upsell. Destino sugerido: **México** (con ALL y `plantillas Canva negocio de limpieza` solo aparecen packs genéricos viejos: hueco) y después **Italia** (`kit Canva impresa di pulizie` con ALL = solo una empresa real: hueco con 1 kw).
- **Ads Library:** [Ultimate Life OS US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=258977330641466&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=258977330641466&search_type=page&media_type=all) · creativos: [Get The Whole Cleaning Kit](https://www.facebook.com/ads/library/?id=2669177620205870) · [All 14 Kits, Pay Once](https://www.facebook.com/ads/library/?id=1454463329978696)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC el precio de cada kit y del bundle, y si se entrega como link de plantilla Canva.
- Score 1/4 (④ hueco probable en MX e IT) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-21)**
- HookieNest (1186261001247864), tarjeta EN de ayer (crochet de regalitos navideños): hoy da **0 activos en US** y con ALL 30 inactivos, el último creado el 07-10. Se apagó: revisar antes de decidir la tarjeta.
- The art of tarot (1395155533680469): creció a ≥30/50 en GB y ≥65 en cohorte en US (248 est., contado con 3 consultas). Sigue siendo el molde de la tarjeta EU Die Kunst des Tarot: no va como tarjeta nueva.
- Darlene Fisk (936567489541384), «Amish Secrets»: ≥50/50 en US, pero sigue sin ads nuevos desde el 08-10 (44 d): posible zombi, no pasa a tarjeta.
- Presence College (553429274518110): ≥26/50 en GB, «Get Instant Access» 17/17 desde el 02-11 más una ola de Black Friday «83% OFF». Vende una certificación de consejería cristiana: gate dudoso (curso).
- Apagados: Calm Home, Home Goods y Hearth & Order (molde Honey Home: 0 activos en US; Hearth & Order filtró una traducción al español en un título), The Custody Keeper (0) y Craft By Melanie Smith (1 ad).
- Cumplen 7 días el 22-11 y conviene contarlos en la tarde o el lunes: The EaseUp Planners (tanda única de 50+ del 15-11, 126 est.) y Excel Sheets Pro (11 del 15-17/11, GB).

### 🎯 Kit de archivos y guías para cortadora láser (2.400+ SVG navideños + proyectos para principiantes) — LaserCurio US·GB · `planners-imprimibles-2027/navidad` · 2026-11-20 (tarde) · sesión EN
- **Qué es:** un paquete digital de descarga inmediata para quien acaba de comprar una cortadora láser. Trae 10 proyectos para principiantes, 8 pruebas de calibración, guías paso a paso por programa (LightBurn, xTool Studio, WeCreat) y más de 2.400 archivos SVG navideños listos para cortar («5 Christmas Gifts From One Laser»: adornos con nombre, etiquetas, posavasos, carteles, arbolitos). Usa el código de descuento BFCURIO. El precio no se ve en los títulos.
- **Por qué es ganador:** cohorte 7+/activos **14/18 en US** (vistos todos) y 14/18 en GB con los mismos ads. Tiene 5 tandas: 07-10 (**44 d**), 17-10, 29-10, 03-11 (10 ads, 17 d) y 16-11. Deja vivo lo viejo y sigue subiendo. Es una página fantasma con nombre de producto y cuenta en EUR. Es la única de ~25 páginas contadas en 6 subnichos navideños que vende un kit con cohorte, más de 10 fechas de vida y sin persona.
- **Qué hacer:** modelar tal cual: guía «tu primera noche con el láser» + archivos por máquina + pack navideño como gancho estacional, con el ángulo «archivos que abren bien a la primera, sin pelear con LightBurn» («Christmas Files That Open Right», «Your Laser's First Night, Sorted»). Destino sugerido: **Italia**. Con ALL y `taglio laser` / `file laser` en IT solo aparecen máquinas (xTool Italia), talleres y servicios, sin ningún vendedor de archivos ni guías. En inglés fuera de US/GB ya entraron testers de hoy (Creative Meadow, The X Laser Files, The Creative Bench con «80+ Visual LightBurn Guides»): AU/CA/IE/NZ se están cerrando.
- **Ads Library:** [LaserCurio US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1304202336090297&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1304202336090297&search_type=page&media_type=all) · creativos: [2,400+ Christmas Laser Files](https://www.facebook.com/ads/library/?id=1149848154362906) · [See What's Inside](https://www.facebook.com/ads/library/?id=1388596860015428)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC el precio, si es checkout directo o tienda, y si el kit es pago único o membresía.
- Score 1/4 (④ hueco en IT) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Patrones de crochet de regalitos navideños, uno por destinatario — HookieNest US · `planners-imprimibles-2027/navidad` · 2026-11-20 (tarde) · sesión EN
- **Qué es:** patrones de crochet sueltos de regalos chicos y rápidos: Papá Noel portacontrol remoto, pulseras «huggers» para la media navideña, muñequitos para los dedos, llaveros «quedate uno, regalá otro», fundas de chocolate para la maestra, renos con bastones de caramelo, pesebre por piezas. El ángulo es «uno para cada nieto» («Wrap One Up for Every Grandkid»). El precio no se ve en los títulos.
- **Por qué es ganador:** cohorte 7+/activos **15/24 en US** (vistos todos), con 10 fechas de creación entre el 03-11 (17 d) y hoy: sube SKUs casi a diario y deja vivos los que venden («Wrap One Up for Every Grandkid» ×4, «Crochet Finger Walkers to Wrap» ×3). Es una página fantasma con nombre de marca. En GB casi no pauta (3/4).
- **Qué hacer:** no copiar el «pack de 50 patrones navideños», que está saturado en todos los destinos medidos (IT, PT, RO y AU/CA/IE/NZ). Hay que modelar el ángulo de HookieNest: **un patrón chico por destinatario** (nietos, maestra, media navideña, amigo invisible), vendido de a uno barato con bump de 3. Destino a probar: **Grecia** o **Hungría**, sin medir todavía. La ventana es corta: hasta mediados de diciembre.
- **Ads Library:** [HookieNest US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1186261001247864&search_type=page&media_type=all) · creativos: [Wrap One Up for Every Grandkid](https://www.facebook.com/ads/library/?id=1812912033087879) · [Build Your Crochet Nativity](https://www.facebook.com/ads/library/?id=1974517543953180)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC que vende el **PDF del patrón** y no la pieza tejida, el precio por patrón y si hay bundle.
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-20)**
- Emily Makes (969941379528103), membresía de diseños SVG para Cricut («BLACK FRIDAY: 70% OFF», «Read this if you own a Cricut»): **≥38/108 en US** y 32/37 en GB, 20 d. Craft By Melanie Smith (1216869441506651), «150,000 Cricut Designs For $27»: **≥35/54 en US**, 76 d y 13 fechas, más su hermana Melanie Smith (786416427898945, ≥7/108). Pasan la vara de sobra, pero las dos llevan nombre de persona y Melanie escribe en primera persona. Verificar las caras en la PC: si no hay cara, son tarjeta. Nodo nuevo `manualidades/svg-cricut-laser`.
- ZeroGluten Chef (929061986954080), ebook «200 Gluten-Free Christmas Bakes»: 10/26 en US y 10/29 en GB, pero los 10 de la cohorte son de una sola tanda (10-11). Re-medir 2026-11-27.
- Recipes From The Bible (1523445677509859) y Cooking With Jesus (1485183781338862) corren el mismo ebook «The Bible's Way to Eat, Heal & Live Longer» con ≥50 activos cada una en US y GB. Usan claims de salud y la cohorte no se ve en la ventana de 50.
- Lanzamientos navideños de 1-8 días, re-medir 2026-11-27: Paper Lunera (1232731696600346, «850+ Christmas Printables for $27», 3/3), ZapiFun (1155998047591905, bundles de $19.99 y $39.99, 5/7 US), Grace Miller (1373135565892286, imprimibles con el nombre del niño, 16 del 19-11), Mariana Williams Creations (1249006671639277, adviento católico, ~228 est. del 19-11).
- El crochet navideño en pack está saturado en los destinos: IT (Natale all'Uncinetto, Amigurumi Natalizi Di Lusso, Puntada Maestra), PT (Ideias que Transformam, Amanda Silva), RO (Christmas Crochet Club, Instant Reads) y AU/CA/IE/NZ (Naomi Cozy Crochet «425+ Patterns»).

### 🎯 Planilla de presupuesto + deudas (bola de nieve y avalancha) a $9, pago único — Ultimate Budget Planner GB·US · `planners-imprimibles-2027/presupuesto` · 2026-11-20 · sesión EN
- **Qué es:** una planilla para Excel y Google Sheets, de descarga instantánea. Tiene dashboard mensual, calendario de facturas, registro de gastos, ahorro y sinking funds, patrimonio neto y retos de ahorro. Incluye un planificador de deudas para hasta 40 deudas que calcula «tu fecha libre de deudas» con los métodos bola de nieve y avalancha. Cuesta **$9** de pago único («40 Debts. 2 Strategies. $9 Once.», «No Formulas. No Subscription.»).
- **Por qué es ganador:** cohorte 7+/activos **23/25 en GB** (vistos todos) y 25/29 en US, con los mismos ads (también 28 activos en AU). Tiene 3 tandas vivas: la del planificador de deudas del 12-09 (**69 d**) y las del planner completo del 04-10 y 07-10. Subió tandas nuevas el 15-11 y el 19-11. Es una página fantasma con nombre de producto y una sola oferta. Es la única de ~20 páginas contadas en 6 subnichos que vende planilla de presupuesto a precio único con cohorte.
- **Qué hacer:** modelar tal cual, con el ángulo «dejá de pagar la app, una planilla que se arma sola» («Set It Once. It Budgets Itself.», «See Your Debt Free Date», «Which Debt First? Now You Know»). Destino sugerido: **Portugal** (con ALL y `planilha orçamento` solo aparece una planilla de obras: hueco) y después **Grecia** (2 testers de un ad cada uno). Ojo: esta semana el mismo molde, con copy calcado, entró en Italia (The Hoord a 9,90 €), Rumania y México, todo con menos de 7 días. Esos tres ya no son hueco.
- **Ads Library:** [Ultimate Budget Planner GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=485276957995076&search_type=page&media_type=all) · [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=485276957995076&search_type=page&media_type=all) · creativos: [40 Debts. 2 Strategies. $9 Once.](https://www.facebook.com/ads/library/?id=1713396137461636) · [Turn Budget Chaos Into Clarity](https://www.facebook.com/ads/library/?id=973230962485087)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC si es checkout directo o tienda (Etsy/Gumroad), si los $9 son por el planner completo o solo por el de deudas, y si hay order bump.
- Score 2/4 (① 69 d · ④ hueco en PT) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-20)**
- Darlene Fisk (936567489541384), «90% OFF: Amish Secrets» (recetas amish baratas, conservas, despensa): tiene **≥50/83 en US** (43-52 d), pero no subió ningún ad desde el 08-10. Es posible zombi por API, la página lleva nombre de persona y el formato y el precio no se ven. Verificar en la PC si es ebook y si hay cara.
- Abby Lawson (134784953366415), programa de presupuesto y deudas («100,183+ happy budgeters»): ≥50/≥50 en US y GB, pero es marca personal (bloguera). Martha Organizes (1458482897353272) copia sus títulos («Let's ditch your debt ASAP!») desde el 19-11: hermana o clon.
- El molde «planilla de presupuesto que se arma sola, pago único» se está traduciendo esta semana. En IT: The Hoord (1285641221308955, 9,90 €), Finanze di Casa (1480805181782819) y Sunday Budget. En RO: Recuerdo a Recuerdo (1380262455173217). En MX: Quincena Ordenada (1363452186861589) y Mes en Orden (1474688472390343). Todos con menos de 7 días: re-medir 2026-11-27.
- Excel Sheets Pro (948639911672809) tiene 0/15 en GB con 2 tandas (15 y 17-11) y sube rápido: re-medir 2026-11-27.
- Cosmo Studio (tarjeta del 12-11) creció a 34/35 US y 33/34 GB, pero 13 de los ads en cohorte son PDFs de crochet. Sobre la planilla quedan 20-21.

### 🎯 Planilla de contabilidad de 7 pestañas a $9, pago único — Small Business Bundle GB · `educacion-profesional/contabilidad-workbooks/pyme-planillas` · 2026-11-19 (tarde) · sesión EN
- **Qué es:** una planilla descargable de contabilidad para freelancers y pequeños negocios. Tiene 7 pestañas, 40 categorías que se configuran una vez, el impuesto calculado en cada línea y el P&L de 12 meses ya armado. Cuesta **$9** de pago único («7 Tabs. $9. Yours Forever.») y trae un video de configuración. La misma página vende una segunda planilla de stock para quienes venden en ferias y mercados.
- **Por qué es ganador:** cohorte 7+/activos **30/39 en GB** (vistos todos) y 30/40 en US con los mismos ads. Siguen vivas 3 tandas: 15 ads de contabilidad del 28-09 (**52 d**), 15 de stock del 09-10 (41 d) y 9 nuevos del 18-11. Son 15 en cohorte sobre la oferta de $9 sola. Es una página fantasma con nombre de producto y títulos sin persona, y la única de 30 páginas barridas que vende planilla contable de pago único.
- **Qué hacer:** modelar tal cual: la planilla de Sheets/Excel + video de configuración, con el ángulo «dejá de pagar la app de contabilidad todos los meses» («3 Reasons A $9 Sheet Beats An App», «From Shoebox Receipts To Books Done»). Destino sugerido: **Australia**, **Irlanda** y **Canadá** en inglés, adaptando GST/IVA. Con ALL y `bookkeeping spreadsheet` en AU/IE/CA/NZ solo aparecen firmas, SaaS y Excelbychris, sin ningún vendedor de planilla a precio único. Después, **México** en español.
- **Ads Library:** [Small Business Bundle GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=653474667854909&search_type=page&media_type=all) · [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=653474667854909&search_type=page&media_type=all) · creativos: [7 Tabs. $9](https://www.facebook.com/ads/library/?id=2013818782658735) · [3 Reasons A $9 Sheet Beats An App](https://www.facebook.com/ads/library/?id=1101580795680529)
- **Landing:** embudo no verificado desde la nube: la API no trajo la URL. Antes de decidir hay que verificar en la PC si es checkout directo, si el «bundle» es una compra o dos, y si hay order bump.
- Score 2/4 (① 52 d · ④ hueco en AU/IE/CA/NZ) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-19)**
- Practical Accounting Kit (1329811246889008), tarjeta pendiente del 09-11, creció de 21/31 a **35/46 en GB**: 13 fechas, una sola oferta «7 workbooks + 300+ exercises for £19.90» y 0 ads en US. Con `debits credits` (GB) devuelve 41 de 50 ads.
- Su molde se está copiando. Julia Bennett (1420325024499818) lanzó el 18-11 «Clear Accounts Kit 2026/27 · 7 workbooks + 8 bonuses» (0/2 GB). Mundo Bonito (1172982479242257, cobra en MXN y escribe en inglés) corre «The exact practice, in 7 workbooks» desde el 11-11 en AU/IE/CA/NZ. La ventana de esos destinos se está cerrando.
- The Bookkeeping Coach UK (836404006212509) tiene **21/22 en GB** y anuncia desde el 21-04 (212 d). La guía de £27 suma 12 ads en cohorte desde el 23-10 y el resto son lead magnets gratis. El gate es dudoso: «Coach» en el nombre y 7 meses de captación sugieren una escalera. Verificar en la PC los creativos (si hay cara) y el back-end.
- Contador en Acción (1418159758044206) vende en US un «Accounting Pack» en inglés: 6 workbooks + 6 bonus de nómina, 1040, W-2 y 1099. Tiene 6/16 y 10 fechas desde el 30-10, y crece: re-medir el 2026-11-26.
- El «mapa visual de impuestos» de Easymaptax (1161672967038413) y The Self-Employed Tax Map (1323318897540495) está en 0/12 y 0/10 en US. Rotan tandas cada pocos días; temporada de impuestos de enero.

EN 2026-11-19 (mañana): nada que pase la vara; se barrió printable tracker, fillable pdf, printable workbook, downloadable guide, handbook pdf, digital guide, $12 pdf, $29 guide, £15 pdf, printable templates, step by step pdf, playbook pdf, worksheet bundle, printable kit (US/GB).

**Señales del día EN (mañana, 2026-11-19)**
- Printable WITH Lisa (106064502120864) refuerza la tarjeta pendiente de RootedinFaith (11-11): su guía «Every book of the Bible broken down simply — all 66 for just $17.98» suma 10 ads en cohorte en US (20/28 la página, 20/29 en GB; 15 d). El 10-11 rotaba todo (0/31). Es una fábrica «90% off» que mezcla 6 ofertas, así que no lleva tarjeta propia; sirve como precio de referencia del molde.
- Sarah Whitfield (1328290737029753), «Gift Basket Formula»: 40+ recetas de canastas de regalo con plantillas imprimibles de caja, etiquetas y tags, a $27 (no $67) + «Launch Kit» gratis; £19.99 en GB. Tiene 9/≥50 en US (65 est.; 27 d) y 5/≥50 en GB: le falta uno para la vara y sube tandas por Black Friday. Re-medir 2026-11-26.
- Aesthetic Atlas (1064483973422918), «64-Page Facial Injection Atlas — $12»: 7/14 en US con un ad de 127 d y 8 fechas. Es chica pero la más estable del día. Re-medir 2026-12-03.
- Barbara Decker / Live Well & Fully (señal del 09-11) siguen: ≥50/≥50 en US y 35/35 en GB (79 d) con «Love Another Way» para madres de hijos adultos con adicción. El formato y el precio siguen invisibles (¿programa o coaching?): verificar en la PC.
- La red Alma Oasis / Efficient Therapist / Rewilded Health (AED/USD, «83% OFF + FREE bonus course»): ≥34, ≥22 y 15 en cohorte, pero vende cursos de certificación online (breathwork), no PDF.
- Dragon Fire Method (ya tarjeta) lanzó el 18-11 un SKU nuevo, «300 finance templates in Word and Excel»; sigue 38/≥50 en US y 37/≥50 en GB.


### 🎯 Método de decluttering habitación por habitación para mujeres de 60+ («The Room-by-Room Method») — The Lighter House US · `hogar/planner-limpieza/declutter-por-habitacion` · 2026-11-18 (tarde) · sesión EN
- **Qué es:** una guía imprimible para ordenar la casa «en el orden correcto» de once habitaciones, con una página por habitación y un capítulo aparte para las fotos y «las cosas que eran de él». Se hace de a 15-20 minutos por día, sentada. Avatar: mujer de 60-65+ que se achica o enviudó («So Your Kids Never Have to Do This»). Cobra en AUD y el precio no se ve; un título dice «Save $20».
- **Por qué es ganador:** cohorte 7+/activos **≥26/68 en US** (piso: la API corta en 50 y con `decluttering` aparecieron 8 más detrás del tope). Hay 6 tandas de 22, 21, 16, 12, 11 y 7 días que siguen prendidas, y sube una tanda nueva casi todos los días (hoy: «Declutter Your Home Before Christmas»). Es una marca sin persona: copy tipo advertorial con anécdotas de terceras. Corre solo en US: 0 en GB, Irlanda, Australia, Nueva Zelanda y Canadá.
- **Qué hacer:** modelarlo en PDF como «El método habitación por habitación para vaciar la casa después de los 60», con una página por ambiente, un capítulo de fotos y recuerdos y la regla de los 15 minutos. Ángulo: «que tus hijos no tengan que hacerlo». Destino sugerido: **Irlanda** y **Nueva Zelanda** tal cual en inglés; después **Italia**, donde con ALL solo hay testers de 2-4 ads (Stopcaos, Marco Rinaldi «Una casa pulita e ordinata»).
- **Ads Library:** [The Lighter House US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1363821166819958&search_type=page&media_type=all) · el más viejo: [27-10](https://www.facebook.com/ads/library/?id=1446600934263115) · más duplicado: [«You know which room.» ×3](https://www.facebook.com/ads/library/?id=940716855528794)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL y la búsqueda web no encontró la tienda). En la PC hay que verificar el precio, que sea PDF y no un libro impreso, y que no haya una cara vendiendo.
- Score 1/4 (④ probable) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-18)**
- El molde de Honey Home («Cleaning Planner System — 139 printable pages») lo corren 4 fachadas con los mismos títulos. Calm Home tiene 20/20 en US y 19/19 en GB (51 d) y Home Goods 10/10 y 10/10 (57 d), pero ninguna creó un ad en 30 días: posibles zombis. Hearth & Order tiene 9/9 en una sola tanda y Honey Home 3/6.
- Kristina Cook (664219280116696), «TidyMinds™ ADHD Cleaning Planner»: 50/≥50 en US con ads de hasta 395 d, pero el más nuevo tiene 134 d: posible zombi. Además tiene nombre de persona y el ™ sugiere que es físico. Verificar en la PC.
- Ultimate Life OS (258977330641466): 50/≥50 en US y GB, pero es una fábrica de plantillas Canva con solo 2 fechas. Sus tarjetas de tareas para chicos en PDF suman 14 en US y 15 en GB, todas de una tanda de 12 d. Re-medir el 2026-11-25.
- The Savvy Mama (100138683061685), planners de mamá a $7 (Reg. $47): 10/35 en US, pero mezcla ofertas y ninguna llega a 10 sola. The Everyday Home Reset: 9/15, con el producto invisible detrás de «Thanksgiving Offer». Re-medir los dos el 2026-11-25.
- The Beauty Crafts (ya tarjeta) suma un SKU de limpieza («155 Cleaning Recipes»): 6 ads en cohorte en US y GB más una tanda del 17-11.
- El TDAH y la limpieza son de las apps (Nudge, Fabulous), de los coil books físicos de dropshipping y de los lead magnets gratis de Dr. Emma C.: no hay infoproducto pago con cohorte.

### 🎯 Plan de cenas de 4 semanas ya armado («Four weeks of dinners, already planned») — The Printed Kitchen GB · `recetas` (operadores) · 2026-11-18 · sesión EN
- **Qué es:** un plan de cenas de cuatro semanas ya resuelto (menú más lista de compras: «One shop. Five dinners. Sorted.»). Desde el 10-11 suma un segundo SKU: «Gluten-free sourdough, step by step». Cobra en GBP. No se ve el formato ni el precio.
- **Por qué es ganador:** cohorte 7+/activos **22/22 en GB** (conteo completo). El ad más viejo tiene **47 días** (02-10) y hay 4 fechas de creación, la última el 10-11. «Four weeks of dinners, already planned» está duplicado **14 veces** dentro de la cohorte: 9 ads del 02-10 siguen prendidos y el 10-11 sumó otra tanda de 5. Página de marca, sin persona. Corre solo en GB: 0 en US con ALL y 0 en Irlanda, Australia, Canadá y Nueva Zelanda.
- **Qué hacer:** modelarlo en PDF como «4 semanas de cenas ya planificadas + lista de compras por semana», con el pan de masa madre sin gluten como bump. Destino sugerido: **Irlanda** y **Australia/Nueva Zelanda**, tal cual en inglés y sin traducir. Son destinos validados y el operador no está ahí. En el mercado hispano el molde exacto no aparece: en MX hay planes de comida genéricos (Despensa de un Año, Sanito Gourmet), pero ninguno de «cenas ya planificadas».
- **Ads Library:** [The Printed Kitchen GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1242454385622632&search_type=page&media_type=all) · el más viejo: [02-10](https://www.facebook.com/ads/library/?id=2576255526134418) · tanda del 10-11: [1432838928465340](https://www.facebook.com/ads/library/?id=1432838928465340) · SKU de masa madre: [2133762943899980](https://www.facebook.com/ads/library/?id=2133762943899980)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL y la búsqueda web no encontró la tienda). En la PC hay que verificar el precio y, sobre todo, que sea PDF: el nombre «Printed» puede indicar un producto impreso. Si es impreso, sirve igual como molde para pasarlo a PDF.
- Score 2/4 (① 47 d · ③ 14 duplicados) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Recetario de mezclas secas caseras y «sabores a la mesa» («Your Pantry Can Replace The Box Aisle») — Mary Simmons + Claudia Williams «The Dry Mix Mom» US · `recetas` (operadores) · 2026-11-18 · sesión EN
- **Qué es:** un recetario para reemplazar las mezclas de caja por mezclas secas caseras («tu despensa puede reemplazar el pasillo de las cajas»). Se vende con líneas por cocina: mediterránea, sin gluten, sureña y, desde el 15-11, «More Protein». Cobra en USD. No se ve el formato ni el precio.
- **Por qué es ganador:** Mary Simmons tiene cohorte 7+/activos **40/40 en US** (conteo completo). Su ad más viejo tiene **33 días** (16-10) y hay 6 fechas de creación. Claudia Williams suma **36/≥50 en US** (piso, 165 estimados, 28 d, 7 fechas). En ella, «Your Pantry Can Replace The Box Aisle» está duplicado **22 veces** dentro de la cohorte. Una tercera página, Graceshopfinds (361 estimados), corre los mismos títulos. Son tres páginas con títulos idénticos: un operador con fachadas, no una marca personal. Ninguna de las tres corre en GB, Irlanda, Australia, Canadá ni Nueva Zelanda.
- **Qué hacer:** modelarlo en PDF como «+100 mezclas secas caseras para dejar de comprar cajas» (tortas, panqueques, condimentos, sopas), con bumps por cocina (mediterránea, sin gluten, proteica). Destino sugerido: **Italia** y después **Portugal**. En MX ya hay testers de 0-6 días sin cohorte (Warehousy «Cuatro pasteles con un solo frasco», Recetas Al Rescate «El sazón que cambia todo»): el hispano empieza a moverse.
- **Ads Library:** [Mary Simmons US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1090803100784042&search_type=page&media_type=all) · [Claudia Williams US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1360700847131953&search_type=page&media_type=all) · [Graceshopfinds US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1225217784003234&search_type=page&media_type=all) · el más viejo: [16-10](https://www.facebook.com/ads/library/?id=2500734220419856) · más duplicado: [Pantry, 20-10](https://www.facebook.com/ads/library/?id=2038246323646277)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL). En la PC hay que verificar tres cosas: el precio, que sea PDF y no un libro impreso o un kit físico, y si las «moms» muestran cara.
- Score 1/4 (③ 22 duplicados) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-18)**
- Presence College (553429274518110): 31/≥50 en GB (56 estimados). Corre un solo título, «Get Instant Access», en 4 tandas, la más vieja de hace 30 d. Desde el 13-11 suma «Black Friday: 80% OFF + FREE ebook» (0/19). El producto no se ve por API (puede ser un curso grabado): verificar en la PC.
- The Beauty Crafts (ya tarjeta del 16-11): primer conteo en US, 42/≥50. Hay una línea capilar suelta («Make Your Own Hair Care at Home») con 11/11 en GB y 10/10 en US: SKU nuevo dentro de la misma tarjeta.
- Se apagaron: This & That Planners, Sewing Lovers (desde el 12-11) y Knitting Art Studio (0 con ALL). Relanzaron todo: Pattern Quilt Studio (0/34, del 17-11) y RootedinFaith (2/39, «God's Word Made Simple» 0/32). Honey Home se cae (2/5).
- Acordes en Claro abrió una oferta en inglés en US («The map of the fretless fingerboard», «226 pages, 92 exercises»): 0/50 visibles de 702 estimados. Re-medir el 2026-11-25.
- Valentina Ríos cambió de producto: ahora vende «Make your own mini Bibles at home», 9/21 en US (BRL). Re-medir el 2026-11-21.
- Al borde de la vara: Illustrated Manuals 9/≥50 (SIE 4/11; abrió USMLE el 16-11) y Revelation Unsealed 3D 8/22 (43 d). HeroeDigitals tiene 29/38, pero los títulos parecen de app y abrió natación: gate de formato abierto.
- Posibles zombis: Soccer Training Pro (22/22, sin ads nuevos en 50 d) y Ultimate Notion Planner (13/13, una sola fecha).

### 🎯 Compendio de rituales para dinero, amor y protección («🕯️ 200+ Rituals For Money, Love, & Protection») — Realifestation US · `esoterismo/tarot-guias-en/rituales-hechizos` · 2026-11-17 (tarde) · sesión EN
- **Qué es:** una colección de más de 200 rituales (dinero, amor, protección y suerte), vendida con un solo título que va rotando entre «200+ Rituals», «100+ Rituals» y «200+ Methods». No se ve el formato ni el precio (cobra en USD). Lo más probable es un compendio en PDF.
- **Por qué es ganador:** cohorte 7+/activos **41/41 en US** (conteo completo: todo lo activo tiene más de 7 días). El ad más viejo tiene **56 días** (22-09) y hay 6 tandas, la última el 10-11. El mismo título está duplicado **25 veces** dentro de la cohorte. La página es una marca sin persona. Puede haber un segundo operador: Emily D tiene 20/32 en US con «🕯️ 100+ Spells For Money, Love, Luck, & Protection» (mismo formato de título), pero la página tiene nombre de persona y habla en primera persona.
- **Qué hacer:** modelarlo como «+200 rituales para dinero, amor y protección» en PDF, organizado por objetivo y con calendario lunar de regalo. Destino sugerido: **Italia**. En `rituali soldi amore` (con ALL) solo hay astrólogas, cartomancia como servicio y short-dramas, ningún compendio. En segundo lugar, Portugal. Rumania ya tiene un tester desde el 05-11 (Biblioteca de Acasă, «200 de ritualuri din bucătăria bunicii»): ahí la ventana se está abriendo. El mercado hispano ya está ocupado (Tienda de Hechizos MX).
- **Ads Library:** [Realifestation US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1345136965345763&search_type=page&media_type=all) · [Emily D US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=992566507281610&search_type=page&media_type=all) · el más viejo: [22-09](https://www.facebook.com/ads/library/?id=1576673903667001) · más duplicado: [tanda 27-10](https://www.facebook.com/ads/library/?id=1679290563767112) · tester en RO: [Biblioteca de Acasă](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=RO&view_all_page_id=1380989605099798&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL). En la PC hay que verificar tres cosas: el precio, que sea PDF y no un libro impreso, y si hay bumps.
- Score 2/4 (④ probable, falta confirmar Italia con más keywords) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-17)**
- The art of tarot (1395155533680469): en GB tiene ≥27 en cohorte de 50 visibles (102 estimados) y en US 135 estimados. Es el mismo molde «leer sin memorizar» que la tarjeta EU de hoy (Die Kunst des Tarot). El prefijo «⭐(4.9/5.0)» se repite en Sarah Johnson, Tarot Primer y Nena Tarot (que ya corre en MX, AR y ES): parece una red que ya está en EN, ES, DE e IT. No va como tarjeta nueva.
- Soul Made Press (290857440783698): 13/28 en US y en GB, pero son varios productos «90% OFF» (Witchy Planner 2027 ×5, 30+ Witchy Resources, Ultimate Tarot Bundle, y un workbook bíblico). Ninguna oferta sola llega a 10.
- Eureka.labs (1093038623903745): 22/25 en US y 21/24 en GB (desde el 26-09). Son bibliotecas imprimibles para terapeutas (péndulo, sanación energética, constelaciones familiares), pero el volumen está repartido y ninguna llega a 10 sola. Puede ser un operador francófono.
- Ola de gráficos de péndulo imprimibles de 1-3 días (Lumera 0/9, Creative Digital Studio 0/7, Labdigital «PENDULUM HEALING SYSTEM™»). Re-medir el 2026-11-24.
- Cementerios: `oracle cards printable` en US y GB (con ALL aparecen ads, el último de octubre). Ruido: `book of shadows`, `spell book`, `shadow work journal` y `crystal guide`.

### 🎯 Libros de postres sin azúcar refinado en bundle («100+ Guilt-Free Desserts in 1 Book», «All 4 of my books, pay for 2») — Elisabeth.says US + Nonna Sweets GB/US · `recetas/postres-sin-azucar/postres-refinado` · 2026-11-17 · sesión EN
- **Qué es:** un recetario de más de 100 postres sin azúcar refinado, vendido como colección de 4 a 7 libros con descuento («All 7 Books, Over 40 % Off», «Buy 4, Pay for 2 — ends Sunday»). El ángulo es «comé postre sin culpa» y «para los que extrañan el pan y el postre». Precio sin ver (cobra en EUR). Nonna Sweets corre la misma oferta con la abuela como fachada y el gancho «el médico me dijo que cortara el azúcar; me quedé con la torta».
- **Por qué es ganador:** Elisabeth.says tiene cohorte 7+/activos **34/42 en US** (conteo completo). Su ad más viejo tiene **67 días** (10-09) y hay 18 fechas de creación, la última hoy. «Stop Choosing Between Healthy and Dessert» está duplicado 10 veces dentro de la cohorte. Nonna Sweets suma **31/50 en GB** y ≥24/50 en US (68 estimados), pero con solo 11 días. Son dos operadores con el mismo gancho («We Owe You an Apology» / «I owe you an apology about dessert»).
- **Qué hacer:** modelarlo en español como «+100 postres sin azúcar refinado» en PDF, con bundle de 4 libros (tortas, galletitas, helados, desayunos dulces) y el gancho «el médico me dijo que cortara el azúcar». Destino sugerido **AR** y después ES. La ventana está abierta pero se mueve: `postres sin azúcar` da 755 activos en AR/ES, casi todos testers de 0-2 días (Antojo de noche «brownie en taza + 29 postres», Rico y Sanito, Valentina Ríos Recetas). Nadie muestra todavía una cohorte.
- **Ads Library:** [Elisabeth.says US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=973401275857984&search_type=page&media_type=all) · [Nonna Sweets GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1519806301205219&search_type=page&media_type=all) · [Nonna Sweets US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1519806301205219&search_type=page&media_type=all) · más duplicado: [Stop Choosing, 29-09](https://www.facebook.com/ads/library/?id=1816943946158949) · [el más viejo, 10-09](https://www.facebook.com/ads/library/?id=1063322126102941) · [Apology, Nonna](https://www.facebook.com/ads/library/?id=1604579664277073)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL). En la PC hay que verificar tres cosas: el precio del bundle, que sea PDF y no libro impreso, y que «Elisabeth» no sea una autora con cara (el copy dice «my books»).
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Recetario antiinflamatorio («Your body is asking for a change… and it starts with what you eat») — Relief On Every Plate US/GB · `recetas/postres-sin-azucar/antiinflamatorio-intestino` · 2026-11-17 · sesión EN
- **Qué es:** un recetario de comida antiinflamatoria con un solo ángulo («tu cuerpo te está pidiendo un cambio, y empieza por lo que comés»). El formato y el precio no se ven (cobra en USD). Por el espejo hispano, parece un recetario digital de un operador latino.
- **Por qué es ganador:** cohorte 7+/activos **37/43 en US** y los mismos 43 en GB (conteo completo). El ad más viejo tiene **77 días** (01-09) y hay 10 tandas, la última el 15-11. Un solo título repetido en los 43 ads: ganó su test interno y lo escala sin cambiarlo. Página sin persona.
- **Qué hacer:** modelarlo en español como «+200 recetas antiinflamatorias para desinflamarte desde el plato», en PDF, con un plan de 21 días como bump. Destino sugerido **ES**, donde el público de menopausia e hinchazón paga en euros. **Atención:** el mismo operador ya prueba la versión en español («Alivio en cada Plato», 2/6) y en AR/ES hay una ola de recetarios antiinflamatorios de 0-3 días (Cocina Sana Cada Día «1001 recetas», Nuvessa, Menú Resuelto, Kefa Digital «menú antiinflamatorio para la menopausia 16,90 €»). La ventana se está cerrando: entrar con un avatar angosto (menopausia, hinchazón, tiroides).
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1191202924084648&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1191202924084648&search_type=page&media_type=all) · el más viejo: [01-09](https://www.facebook.com/ads/library/?id=4451809438414443) · [tanda 04-11](https://www.facebook.com/ads/library/?id=1384513467094488) · espejo hispano: [Alivio en cada Plato](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1157850780754263&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL). En la PC hay que verificar el precio, que sea PDF y si hay bumps.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (2026-11-17)**
- Claudia Williams «The Dry Mix Mom» (1360700847131953): 36/≥50 en US (165 estimados, 28 días). Vende mezclas secas caseras para reemplazar las de caja y comparte títulos con Graceshopfinds (≥10) y Mary Simmons. Tiene nombre de persona y puede ser físico: verificar en la PC.
- Chef Anna Collins (1283746054814175): repostería sin gluten, 15/31 en US (17 días). No se sabe si es curso o ebook, y la página tiene nombre de persona.
- Recipes From The Bible / Cooking With Jesus (1523445677509859 · 1485183781338862): recetario de «comida bíblica» con unos 550 activos estimados en US y GB. La cohorte queda oculta detrás del tope de 50, pero hay ≥25 de 7+ días por filtro. Re-medir el 2026-11-24.
- The Printed Kitchen (1242454385622632): plan de cenas de 4 semanas, 16/22 en GB (46 días, GBP). El nombre sugiere un producto impreso.
- The Cookbook Store (1347654908420844): libro impreso de 100 bakes sin gluten y sin azúcar, 29/44 en GB (46 días). Es físico, pero sirve como molde para pasar a PDF.
- The Light Table Kitchen (1336852769517463): «310 No-Added-Sugar Recipes», lanzado hoy en GB. Re-medir el 2026-11-24.
- Cementerios: `keto recipes ebook` en GB (con ALL aparecen 70 ads, todos apagados) y `anabolic recipes` en GB.

### 🎯 Pack de tablaturas navideñas para guitarra fingerstyle («120 Christmas Guitar Tabs — Just $27») — Fingerstyleguitarschool US/GB · `musica/teoria-workbooks/guitarra` · 2026-11-16 (tarde) · sesión EN
- **Qué es:** un pack de más de 100 tablaturas navideñas para guitarra con los dedos. Son 34 canciones, cada una en tres versiones (completa, fácil y muy fácil). Se descarga al instante en PDF y en Guitar Pro. Se anuncia a $27 con «95 % off». Al lado corre un «Fingerstyle Guitar Starter Kit», que sirve todo el año.
- **Por qué es ganador:** cohorte 7+/activos **33/33 en US y en GB** (conteo completo) · ad más viejo de **44 días** (03-10) · 7 tandas, la última el 09-11 · «Christmas Fingerstyle Tabs – 95 % Off» aparece duplicado 19 veces dentro de la cohorte · página-escuela sin persona en los títulos, cobra en GBP.
- **Qué hacer:** modelarlo en español como «+100 villancicos y clásicos navideños para guitarra, en tres niveles, PDF al instante». Destino sugerido **AR** (con versión de rock nacional para las fiestas) y después ES. Es estacional: hay que lanzarlo antes del 01-12. La ventana se está abriendo: `villancicos guitarra` da 0 activos en AR y en ES, pero Escuela Fingerstyle (AR) lanzó el 14-11 un «kit completo para tocar con los dedos» (2 días).
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=109749731564018&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=109749731564018&search_type=page&media_type=all) · más duplicado: [95 % Off, 06-10](https://www.facebook.com/ads/library/?id=1183464130867568) · [oferta completa $27](https://www.facebook.com/ads/library/?id=2104055546893821) · clon en AR: [Escuela Fingerstyle](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1374902015716886&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL). Verificar en la PC el precio real (en el copy dice $27) y si el «95 % off» lleva a un upsell.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Pack de licks de jazz a $37 («Authentic Jazz Licks for $37 Only») — Kubistra Music US · `musica/teoria-workbooks/teoria-armonia` · 2026-11-16 (tarde) · sesión EN
- **Qué es:** un pack de frases de jazz para sonar «como un profesional» al instante, a $37. No se ve si es un PDF de tablaturas con audio o un video.
- **Por qué es ganador:** cohorte 7+/activos **24/24 en US** (conteo completo, todo lo activo tiene más de 7 días) · ad más viejo de **75 días** (02-09) · 7 tandas, la última el 07-11 · «Authentic Jazz Licks for $37» aparece duplicado 13 veces · página-marca sin persona, cobra en USD.
- **Qué hacer:** modelarlo en español como «100 licks de jazz (y bossa) en tablatura con audio», en PDF. Destino sugerido **ES**: el público de jazz en AR es chico. No hay oferta hispana a la vista y la página no corre en AR ni en ES. Es un nicho angosto: sirve como producto secundario de una tienda de música, no como apuesta principal.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=104428361665998&search_type=page&media_type=all) · más duplicado: [$37, 02-09](https://www.facebook.com/ads/library/?id=3978295202476208) · [tanda nueva 07-11](https://www.facebook.com/ads/library/?id=993254947187184)
- **Landing:** embudo no verificado desde la nube. Verificar en la PC el formato (PDF o video) y que no haya una marca personal detrás.
- Score 3/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-16)**
- Acordes en Claro (1205940002609789): es la ballena del nicho, con unos 80 ads distintos en cohorte en US («226 pages, 92 exercises with answers», teoría musical por instrumento en PDF, desde el 16-10). Pero es un operador hispano que ya corre en AR (44/50) y en ES (50/50, 215 estimados): el destino lo tiene ocupado el mismo dueño.
- Música Sin Vueltas (1276982315507030): «Piano/Guitar Without Detours», PDF de 206-228 páginas, con 33 a 64 ads en cohorte en US. En AR ya tiene 496 activos estimados: destino ocupado. Comparte un título con Acordes en Claro, así que puede ser el mismo operador.
- Music Solved (1465563836630767): método «System 365» por instrumento, ≥15/144 en US, pero los 15 salen de una sola tanda (08-11). Re-medir el 2026-11-23.
- The Keys Coach (1114084528459556): piano por acordes para adultos, 13/18 en US/GB (desde el 27-06). El formato no se ve y la página dice «coach». Verificar en la PC.
- Guitarra Facil (AR, 1394654520402362): cancionero PDF «100 clásicos del rock nacional», ≥22 en cohorte. Es la prueba de que en AR se venden PDFs de guitarra (le toca a la sesión ES).
- Violín en PDF es un cementerio en US/GB: nada activo, pero con ALL aparecen ads de hasta junio.

### 🎯 Ebooks de recetas de cosmética natural casera («452 DIY Body Care Recipes», «155 Cleaning Recipes») — The Beauty Crafts GB · `hogar/cosmetica-natural-recetas` · 2026-11-16 · sesión EN
- **Qué es:** un catálogo de ebooks de recetas para hacer en casa: cremas, mantecas, aceites, mascarillas, cuidado del pelo y limpiadores caseros («Masks, Oils & Serums, Made at Home», «Know Exactly What's in Your Hair Care», «Make Your Own Cleaners for Pennies»). También vende una versión ampliada («Your Recipe Binder, Twice as Thick»). Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **≥35/50 visibles en GB** (73 estimados, así que es un piso) · ad más viejo de **85 días** (23-08) · 9 tandas, la última el 10-11 · «Masks, Oils & Serums» duplicado ×10 en la tanda de agosto, todos vivos · marca sin persona, cobra en EUR.
- **Qué hacer:** modelarlo en español: «+400 recetas de cosmética natural y limpieza casera», PDF con ángulo de ahorro y de saber qué tiene cada frasco · destino sugerido **ES** y después AR · la ventana se está abriendo: en AR/ES aparecieron esta semana clones de 0-2 días que todavía no prueban nada (Valentina Ríos «Más de 450 recetas», La botánica de Angélica, Cosmética Viva).
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=889621137558075&search_type=page&media_type=all) · más duplicado: [Masks, 85 d](https://www.facebook.com/ads/library/?id=3395406710646090) · [452 recetas](https://www.facebook.com/ads/library/?id=1769783510801226) · clon en español: [Valentina Ríos](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1427649773768661&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC el precio, si es PDF y si la versión ampliada es un bump.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Patrones PDF de quilt sueltos (jelly roll, retazos, caminos de mesa navideños) — Pattern Quilt Studio US · `manualidades/patrones-costura-pdf/quilting` · 2026-11-16 · sesión EN
- **Qué es:** una tienda de patrones de quilt en PDF, uno por anuncio: «Jelly Roll Ready. Christmas Confetti Magic», «Your Blue Scraps Are Hiding 16 Stars», caminos de mesa y posavelas navideños, «Sew Her First Quilt». Cada patrón promete aprovechar telas que ya tenés (jelly roll, retazos, cuadrados de 10"). Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **32/44 en US** (conteo completo) · ad más viejo de **75 días** (02-09), todavía vivo · ~26 fechas de creación, una tanda nueva cada 2-4 días · tienda sin persona.
- **Qué hacer:** modelar «patrones de patchwork en PDF con tus retazos»: patrón suelto barato + bundle navideño · destino sugerido **ES** (el patchwork tiene comunidad en España; en AR/ES, `patrones patchwork` no trae ningún vendedor de PDF: hueco), después AR · ángulo: «tus retazos ya son un quilt».
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1218499961347502&search_type=page&media_type=all) · más viejo: [Jelly Roll, 75 d](https://www.facebook.com/ads/library/?id=1083476340838961) · [PDF Pattern](https://www.facebook.com/ads/library/?id=1791092502096531)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC el precio por patrón y si hay bundle.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (2026-11-16)**
- Presence College (553429274518110): 37/48 en GB (68 días), pero vende «Certified Christian Counselor» con «Black Friday 80 % off». Parece una certificación o un curso: verificar en la PC el formato y el precio.
- Nonna Sweets (1519806301205219): postres sin azúcar, 30/47 en GB y ≥24 en US, pero el ad más viejo tiene solo 10 días y la página es una persona de fachada («Nonna»). Re-medir el 2026-11-23.
- The art of tarot (1395155533680469): guía para leer tarot sin memorizar, ≥28 en cohorte de 96 estimados en GB, con 13 días. Re-medir el 2026-11-23.
- Click Agency (1338981272625517): «kit de inicio en Mac» a $19,90, 14/15 en GB (32 días, 4 fechas, BRL). Pasa el volumen, pero la oferta es dudosa (puede ser un curso). Verificar en la PC.
- Laura Puentes (114969284838255): «65 Gourmet Popcorn Recipes That Sell», 19 a 28 en cohorte de 38 en US (23 días). La página tiene nombre de persona.
- SigmaSmart.en (1240702875795368): 31/47 en US, pero reparte el volumen entre muchos SKU de «sistemas de negocio». No es una sola oferta.
- La red «Illustrated + 2 free books» sigue sumando páginas (Diagram Books 305 estimados, Learning Fast 142, Visualia Books), todas con cohorte 0.

EN 2026-11-15 (tarde): nada que pase la vara; domingo de lint, re-chequeo del de la mañana sin cambios (próximo B: `musica/teoria-workbooks`).

EN 2026-11-15: domingo de lint de la cola, sin caza ni tarjetas. Hay 22 tarjetas EN pendientes de revisión y 9 verificaciones que solo se pueden hacer en la PC (lista en `RAW/cazas-auto/2026-11-15-en-lint-cola.md`).

### 🎯 «NCLEX Review Cheat Sheet, 400 pages»: la chuleta que reemplaza al manual de enfermería — My Nurse Notes US · `examenes-ilustrados/enfermeria-nclex` · 2026-11-14 (tarde) · sesión EN
- **Qué es:** un resumen de 400 páginas para el examen de matrícula de enfermería de EE. UU. (NCLEX), vendido contra los manuales («Nursing Textbooks are Scam!», «All the Answers Look Right. That's the Trap.»). Ofrece pagar en cuotas sin interés. Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **34/34 en US** (conteo completo) · ad más viejo de **133 días** (03-07) · 5 tandas (03-07, 16-08, 14-10, 17-10 y 05-11) · marca sin persona, USD. En GB el NCLEX es cementerio (2/2 de 8 días).
- **Qué hacer:** modelar «la chuleta del EIR»: resumen visual por temas + trampas de las preguntas («todas parecen correctas») en PDF a precio bajo · destino sugerido **ES** (en `EIR enfermería` solo hay academias de 300-500 € y un tester BR de 1-2 días, «El Mapa del EIR 2027»), después AR (residencias de enfermería) · ángulo: «el manual tiene 2.000 páginas; el examen pregunta 400». ⚠️ «400 pages» + cuotas puede ser un libro impreso o un ticket alto: confirmarlo antes de decidir.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=107734932379817&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=967067193054353) · tester en ES: [El Mapa del EIR 2027](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1485989934587325&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC el formato (PDF o impreso), el precio y los bumps.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Guía de método para el examen de trabajo social clínico («LCSW Study Guide — The Retaker's Edition») — LCSW Strategy US · `examenes-ilustrados/trabajo-social-salud-mental` · 2026-11-14 (tarde) · sesión EN
- **Qué es:** una guía de estudio para el examen de licencia LCSW, vendida como «sistema de decisión» y no como más contenido («It's Not What You Know», «Four Decision Systems», «Read the first chapter», «50% Off»). Apunta fuerte a quien ya reprobó («For LCSW Retakers», «It Wasn't You»). Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **20/21 en US** (conteo completo) · ad más viejo de **156 días** (11-06) · 13 fechas de creación, la última el 09-11 · marca sin persona, operador europeo (EUR). En GB corrió entre junio y julio y lo apagó: el mercado que funciona es US.
- **Qué hacer:** modelar «el método para el supuesto práctico» de las oposiciones de **trabajo social en ES**: cómo decidir la respuesta que quiere el tribunal, en PDF corto + edición «para quien ya se presentó» · destino sugerido **ES** (en `oposiciones trabajo social` solo hay academias y másters, ninguna guía barata de método) · ángulo: «no te faltó estudiar: te faltó un método para decidir». En AR no hay examen de licencia equivalente.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1071328126064642&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1013684827720597)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC si es ebook o libro, el precio y si la muestra del primer capítulo es un lead magnet.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-14)**
- Studio Facile (1272162682644374): en GB ≥20 en cohorte de 129 estimados, pero el ad más viejo tiene ~10 días y es la misma red «X in Pictures + 2 bonus books». Re-medir el 2026-11-21.
- Medschoolbro (102012419389119): ≥30 en cohorte entre los 50 visibles en US (157 estimados, ≥36 días), guías USMLE/MCAT en CAD. Mezcla Qbank y «Masterclass» y puede tener cara: verificar en la PC.
- Go CDL Pro (1066314876557111): ≥50/57 en US (92 días), pero el último ad es del 06-10 (posible zombi) y puede ser un mazo físico.
- Cerca de la vara, re-medir el 2026-11-21: LCSW Study Notes 7/15 (EUR), PassPath 7/8 (una sola fecha), Med Notes Guide 3/15 (guías de una página a $27-47, AED).
- Fábricas visuales «Illustrated / Visual Explainer + 2 bonus books» (Learning Fast, Fenix Books, Diagram Books, Doitvisual, Visualia, Precise Prep, Illustrated SYP más las 4 conocidas): todas con cohorte 0, abiertas entre el 12 y el 14-11. Ola sin probar.
- NCLEX y ASWB/LCSW en GB: cementerio (solo ads inactivos).

### 🎯 «150 PE Games, Ready to Run»: pack de juegos de educación física — Digital Academy (EF) US·GB · `deportes/planes-practica-entrenadores-en` (operadores) · 2026-11-14 · sesión EN
- **Qué es:** un pack digital de 150 juegos de educación física listos para usar en clase, de descarga inmediata, con 3 bonos de regalo («Plan a PE Class in 5 Minutes», «instant download»). Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **13/25 en US** y **12/21 en GB** (conteo completo, no piso) · ad más viejo de **12 días** · 5 tandas (02, 03, 05, 10 y 13-11), sigue cargando ads · página de producto sin persona.
- **Qué hacer:** modelar «150 juegos de educación física listos, buscados por material y por edad» en PDF con 3 bonos · destino sugerido **ES** (en ES solo hay guías anuales y «curso listo», ningún pack de juegos con 7+ días). ⚠️ En AR ya lo copió **El Bolso del Profe** («150 juegos, 3 regalos, un PDF», creado el 12-11): si se va a AR, entrar ya y con otro ángulo («juegos sin material», «juegos donde nadie hace fila»).
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1340771395780798&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1340771395780798&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2399906830815415) · clon AR: [El Bolso del Profe](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1484471184741332&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC el precio, los bonos y los bumps.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Prácticas ya planeadas por deporte de nicho («96 Youth Practices, Already Planned») — The Ascent Club US·GB · `deportes/planes-practica-entrenadores-en` (operadores) · 2026-11-14 · sesión EN
- **Qué es:** una fábrica de packs digitales de prácticas armadas, uno por deporte de nicho: lucha, atletismo, remo, lacrosse, escalada («90 Wrestling Practices…», «121 Track Practices…», «120 Rowing Practices…», «Print It. Post It.»). El 13-11 abrió packs para clubes que no son deportes: teatro, robótica, scouts y equitación. Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **23/36 en US** y **20/31 en GB** en los ads de prácticas (254 y 236 activos estimados; los 50 más nuevos tapan la cola, así que es un piso) · ad más viejo de **39 días** · 8-9 fechas de creación, la última el 13-11 · sin persona. Hermana probable: Download Studio (7/35, multinicho).
- **Qué hacer:** copiar el molde «una fanpage, un pack por deporte chico» donde nadie le arma la práctica al entrenador voluntario: pádel, balonmano, hockey, rugby infantil · destino sugerido **ES** (pádel y balonmano), después AR (hockey y rugby) · ángulo: «la práctica del martes ya está hecha: imprimila y pegala en el vestuario». Es el mismo nodo que la tarjeta de Basketball Coach Pro (13-11), pero este operador muestra el método para escalar: SKU nuevo cada pocos días.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=102421131594782&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=102421131594782&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1610943924056176)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC el formato (¿PDF o app?), el precio por pack y si hay bundle.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-14)**
- Revelation Unsealed 3D (1345541285309886): 9/33 en US (antes 8/23), ad de 39 días, tandas el 12 y el 13-11. Le falta 1 para la vara.
- Donna Whitfield (1180278161845468): 10/50 en US, pero es una tanda de un solo día al borde, con nombre de persona y producto sin ver (610 activos estimados). Re-medir el 2026-11-17.
- HeroeDigitals (1258628903995580): 15/26 en US, 22 días. Los títulos («Five taps», «Tap nine. Done.») apuntan a una app: verificar en la PC.
- Ultimate Notion Planner (425210960671076): 27/27 en US, pero con 2 fechas solas. Abrió un SKU B2B («One Portal Per Client»). Her Notion Planner: 17/17 sin ads nuevos en 30 días (posible zombi).
- Ya tienen tarjeta y abrieron producto nuevo: Dragon Fire («NIST Incident Response Toolkit», 13-11), The Crochet Nook («1,200+ Granny Squares $8.88», 12-11), Cosmo Studio (invitaciones Canva, todavía fuera de la cohorte). This & That Planners pasó de 10 a 24/40.
- Apagadas o relanzadas, sin cohorte: Growing in Faith, Faith Times y Sewing Lovers (0 activos); EaseUp, Honey Home, Stitch Well y Elsie Brooks (todo relanzado en ≤4 días); clones de CustodyLogs (1/2, 0/5, 0/1).

### 🎯 Registro privado para el juicio de custodia («Get court-ready») — CustodyLogs US · `pareja/custodia-registros/registro-juicio` · 2026-11-13 (tarde) · sesión EN
- **Qué es:** una herramienta para que el padre o la madre en un juicio de custodia anote en privado los incumplimientos, los mensajes y los hechos, y llegue al juzgado con todo ordenado («Get court-ready», «The file that helped me win custody», «Start Documenting Privately»). Hay ads de catálogo, así que probablemente es una tienda. No se sabe si es una app, un archivo descargable o una carpeta, ni el precio.
- **Por qué es ganador:** cohorte 7+/activos **47/47 en US** (conteo completo; 0 en GB) · ad más viejo de **274 días** (desde el 12-02) · unas 20 fechas de creación, la última el 05-11 · página de producto sin persona, operador europeo (EUR). Ya lo copian: The Custody Keeper (mismo título «Get court-ready ->»), Shielded Co-Parenting y AntiAlienate, todos con ads de menos de 7 días. Intentos previos apagados en GB (Plainly Digital «Record Hub $17», Custody Binder, Clear Record Co.).
- **Qué hacer:** si es app, pasarlo a un kit imprimible y planilla: registro diario de cumplimiento del régimen, línea de tiempo de hechos, plantillas de mensajes neutros y checklist «qué llevarle al abogado» · destino sugerido **ES** (custodia compartida y modificación de medidas), después AR (régimen de comunicación) · ángulo: «lo que no está anotado, para el juzgado no pasó». El control en AR·ES (`custodia registro`) solo trajo short-dramas: hueco. Sin promesas legales en el copy.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=959544217247977&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=676539412214936)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL y custodylogs.com no se pudo abrir): verificar en la PC si es app o archivo, el precio y los bumps.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Guía de co-parentalidad con un ex narcisista + «Recovery Set» — Isabella Francis US · `pareja/custodia-registros/ex-narcisista` · 2026-11-13 (tarde) · sesión EN
- **Qué es:** el libro «Co-Parenting After Divorcing a Narcissist» (un título dice Paperback, así que es **impreso**) y un «Recovery Set». Promete cómo criar con un ex manipulador sin pelear y proteger a los hijos. Precio sin ver.
- **Por qué es ganador:** cohorte 7+/activos **31/31 en US** (conteo completo; 0 en GB) · ad más viejo de **91 días** (desde el 15-08) · 5 tandas (15-08, 22-08, 04-10, 21-10 y 05-11) · unos 20 ángulos distintos («The Divorce Ended. The Parenting Didn't.», «Disarm the Narcissist. Protect Your Peace.», «Healing happens in four phases»). ⚠️ La página tiene nombre de persona (¿seudónimo de autora?). Los títulos no hablan en primera persona, pero la cara no se vio: verificar Filtro A en la PC.
- **Qué hacer:** pasarlo a una guía PDF + guiones de respuesta para copiar y pegar («qué contestarle cuando…») + un plan de 4 fases · destino sugerido **AR**, después ES · ángulo: «el divorcio terminó, la guerra no: cómo criar con él sin caer en sus juegos». En AR·ES (`ex narcisista hijos`) solo hay 1 ad, de una psicóloga con nombre propio: hueco.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=201865639680760&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=935282975527917)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC el formato (¿libro físico o también digital?), el precio y qué trae el Recovery Set.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-13)**
- Anthony Bompiani (603230363139284): ≥47/51 en US y 6/6 en GB, 120 días, «Beat The Narcissist In Court». Es marca personal («Judge Anthony») con una IA a USD 1: no es modelable.
- Dads Law School (116224934730171): 4/5 en US, con un ad de 339 días («Get The Book», «Show Up Ready for Court»). No llega a 10.
- Clones de CustodyLogs que arrancaron esta semana: The Custody Keeper (EUR), Shielded Co-Parenting (AUD) y AntiAlienate, todos 0/4-5. Re-medir el 2026-11-20.
- Cementerio en GB (`pro se custody`, `narcissist ex guide` solo con ALL): Plainly Digital «Solo Co-Parent Record Hub [$17]», Custody Binder, Clear Record Co., Readwellia.
- `divorce` + binder/planner/checklist/organizer y `custody court`/`family court`: short-dramas y novelas, sin señal.

### 🎯 Pack de prácticas de básquet «Today only: $14.90» — Basketball Coach Pro US · `deportes/planes-practica-entrenadores-en/basquet` · 2026-11-13 · sesión EN
- **Qué es:** un pack digital de entrenamiento para entrenadores de básquet a **USD 14,90** con «oferta solo por hoy». El mismo operador corre la plantilla en fútbol (Soccer Training Pro, USD 9,90-14,90). Contenido exacto y formato sin ver.
- **Por qué es ganador:** cohorte 7+/activos **27/27 en US** · ad más viejo de **39 días** (desde el 05-10) · 5 tandas escalonadas (04, 09, 13, 24 y 26-10), la última hace 17 días · el mismo título en los 27 ads · página de producto sin persona. La hermana Soccer Training Pro tiene 22/22 en US y GB con ads de 87 días, pero sin ads nuevos en 45 días (posible zombi). Probable operador brasileño.
- **Qué hacer:** modelar un pack de prácticas armadas por deporte («la práctica de mañana, ya planeada»: sesiones por edad, ejercicios con diagrama, plan de temporada) con precio de oferta del día y una fanpage por deporte · destino sugerido **ES** (en AR ya vende Biblioteca Digital, la tarjeta ES del 11-11) · ángulo: «el entrenador voluntario que no sabe qué hacer en la práctica de hoy». ⚠️ En ES ya prueban Manuales Listos («189 sesiones», ads de menos de 7 días) y Miguel Torres (BRL).
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1373186709203115&search_type=page&media_type=all) · hermana [Soccer Training Pro US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1234094106455284&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1643780760776504)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL): verificar en la PC qué trae el pack, el formato y los bumps.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-13)**
- Digital Academy (1340771395780798) «150 PE games + 3 bonuses» para docentes de educación física: 12/24 en US y 11/20 en GB, pero el ad más viejo tiene 11 días. En español ya corren Orbis Atlas (ES), EFácil, YTeducativo e Ideasjugadas (ARS). Re-medir el 2026-11-20.
- Orbis Atlas (1386049191263743) «Whole PE Year, Planned»: 10/31 en US, todo de una sola tanda. Ya vende en español en ES.
- HeroeDigitals (1258628903995580), planes de práctica de varios deportes: ≥19 en US (84 estimados, 21 días). Un título habla de una «app»: verificar en la PC.
- The Ascent Club: ningún SKU llega a 10 en cohorte (el máximo es 8: lucha, atletismo, lacrosse, patinaje). Es una fábrica de «N prácticas ya planeadas» para cualquier actividad.
- EBasketballCoach (20/20, 633 días) y American Coaching Academy (41/41): catálogos con lead magnet gratis. EBasketballCoach no tiene ads nuevos en 30 días (posible zombi).
- Cementerios en GB: `basketball drills pdf` (75 ads, todos inactivos), `rugby coaching drills` y `volleyball drills pdf`.

### 🎯 Enciclopedia «200 habilidades perdidas» (autosuficiencia, en un solo libro) — The Lost Skills of Independence US·GB · `hogar/preparacion-emergencias/habilidades-perdidas` · 2026-11-12 (tarde) · sesión EN
- **Qué es:** un libro de 200 guías ilustradas de oficios y habilidades que «ya no se enseñan»: conservar comida, remedios caseros, huerta, prepararse para emergencias. Cada guía trae los materiales y las herramientas. Es **FÍSICO**: tapa dura espiralada de 262 páginas a **USD 39**, con promo «76% Off» en los ads. El autor es Claude Davis («The Lost Ways»).
- **Por qué es ganador:** cohorte 7+/activos **≥50/604 en US y ≥50/233 en GB** (pisos: los 50 visibles ya tienen 7+ días) · ad más viejo visto de **31 días** (desde el 12-10) · operador vivo, con ads nuevos esta semana · página de producto sin cara · el mismo título repetido en toda la cohorte.
- **Qué hacer:** pasarlo a PDF: fichas ilustradas por oficio, organizadas por tema (cocina y conservas, casa, huerta, remedios, cortes de luz) · destino sugerido **AR**, después ES · ángulo: «lo que sabían hacer tus abuelos, en un solo manual». ⚠️ Esta semana arrancó en AR/ES una ola de clones en español: Maestro del Oficio («234 habilidades de los abuelos · Hoy 7x1», ARS), Mauricio Rios, Jime Bauer y Lucas Rossi. Todos con ads de 0-2 días, así que todavía no tienen cohorte y la ventana se está cerrando.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=984264748113661&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=984264748113661&search_type=page&media_type=all)
- **Landing:** el producto está verificado en la tienda del distribuidor (store.motherearthnews.com/products/the-lost-skills-of-independence: físico, USD 39, 262 páginas). La landing del ad no se abrió: verificar en la PC si hay versión digital u order bumps.
- Score 2/4 · Decisión: —
- Evidencia: API; producto verificado por WebFetch (tienda del distribuidor), snapshot y landing del ad no verificados desde la nube (longevidad por API).

### 🎯 Plan de emergencia hecho para tu dirección, para imprimir — Fallback Book GB · `hogar/preparacion-emergencias/plan-familiar-personalizado` · 2026-11-12 (tarde) · sesión EN
- **Qué es:** un plan de emergencia del hogar armado para tu dirección: qué hacer en los primeros 10 minutos, dónde se encuentra la familia, cómo llegar a pie a lo de tus padres, agua segura sin canilla, checklists de una página y la fuente de cada dato. Llega por mail en un día y se usa en papel («works with no battery»). No se sabe si es un PDF personalizado o un libro impreso, ni el precio.
- **Por qué es ganador:** cohorte 7+/activos **18/18 en GB** · el ad más viejo tiene **12 días** (desde el 31-10) · 3 fechas de creación, sin ads nuevos desde el 02-11 · página de producto sin persona · un solo operador. Atrás viene una ola de planes de apagón de 72 h en US, todos de esta semana: The Smart Library, Handled Simply, Grid Down Plan y Gridfall Survival con su «$9 Blackout Binder».
- **Qué hacer:** modelar un plan de emergencia familiar en PDF personalizado por ciudad o barrio (punto de encuentro, rutas a pie, agua, checklist de 72 h, contactos) · destino sugerido **ES** (el apagón del 28-04-2025 y la recomendación de la UE de tener un kit de 72 h), después AR · ángulo: «linterna, radio y agua ya tenés: ahora falta el plan». En ES solo hay testers de 1-2 días (Apagón Total, Charlotte Whitmore) y nadie personaliza el plan.
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1388539597681148&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2059902624712166)
- **Landing:** embudo no verificado desde la nube (no se encontró el dominio): verificar en la PC el formato, el precio y cómo personaliza.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-12)**
- Ola de planes de apagón y de 72 h en US, todos creados el 10-12/11 y con cohorte 0: The Smart Library 0/12 («blackout plan in 3 books»), Handled Simply 0/7, Grid Down Plan, Gridfall Survival y READY Household Crisis Manual (GB). Re-medir el 2026-11-19.
- 50 Blackout Hacks (1436057402930089): imprimible facturado en **ARS**. Es un operador argentino testeando en US (0/2).
- Prepared American 14/20 y Homefront Ready 14/26 en US pasan el volumen, pero son advertoriales de la familia American Ready, que vende un kit sanitario físico. No es infoproducto.
- Food Storage Tips (724248187440810): ≥17/273 en US (piso) y 8/8 en GB con ads de 394 días. Es un advertorial «#1 Food Storage Hack» y el producto no se ve: verificar en la PC.
- Bug in Guide (319949591203932): ≥18/635 en US (piso), «A Navy Seal's Bug-In Guide». ¿Libro físico o PDF? Verificar en la PC.
- The Amish Ways (385207881346032): 250 estimados con cohorte oculta. Mezcla preppers con tinturas y «parasite flush» (suplementos).

### 🎯 Kit digital «qué hacer cuando no estés» (sucesión y papeles de la familia) — My Estate Kit GB · `hogar/kit-sucesion-familia` · 2026-11-12 · sesión EN
- **Qué es:** un kit digital para dejarle a la familia todo ordenado: cuentas, pólizas, contraseñas y los pasos de la sucesión («A will says who inherits. Not what to do.», «The binder that guides your family»). Llega por mail para completar en la compu o imprimir. Precio cerca de **£29** (dato de una reseña). Trustpilot: 4,6 con 264 reseñas.
- **Por qué es ganador:** cohorte 7+/activos **≥50/50 en GB** (54 estimados: los 50 visibles tienen 12+ días) · el ad más viejo tiene **115 días** (desde el 20-07) · 16 fechas de creación y 41 ads nuevos en los últimos 30 días (operador vivo) · página de producto sin persona · un solo operador; atrás entran Atlas Media «The Kept Folder», Just In Case Papers y LifeTrove.
- **Qué hacer:** modelar un kit PDF/planilla «lo que tu familia va a necesitar saber» con los trámites del país (declaratoria de herederos, bancos, seguros, contraseñas) · destino sugerido **ES**, después AR · ángulo: «un testamento dice quién hereda, no qué hacer», con historias en primera persona de hijos que encontraron todo en minutos.
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1091977304009213&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1823982462257708)
- **Landing:** myestatekit.co.uk (no abierta). El formato digital sale de Trustpilot: «access is sent by email so you can start straight away». Verificar en la PC el precio y qué trae el kit.
- Score 3/4 · Decisión: —
- Evidencia: API; formato verificado por WebFetch (Trustpilot), landing y snapshot no verificados desde la nube (longevidad por API).

### 🎯 Planilla todo-en-uno de vida y finanzas a USD 9 («70+ tabs») — Cosmo Studio US·GB · `productividad/planillas-vida` · 2026-11-12 · sesión EN
- **Qué es:** una planilla descargable con más de 70 pestañas: ingresos y gastos, deudas, 12 metas, rachas de hábitos y 107 tareas con kanban y gantt. Se paga **USD 9** una sola vez («Was $297», «No App, No Monthly Fee, Just $9», «Trusted By 160,000+ Organizers»).
- **Por qué es ganador:** cohorte 7+/activos **22/28 en US** y 21/25 en GB · el ad más viejo tiene **72 días** (desde el 31-08), y siguen activos los 16 ads creados ese día · 4 fechas de creación, la última hoy (abrió un SKU nuevo: invitación de casamiento en Canva) · página fantasma · el mismo estilo de títulos aparece en Her Notion Planner y Ultimate Notion Planner (probablemente el mismo operador; no se suman).
- **Qué hacer:** modelar una planilla de Google Sheets/Excel «reemplazá 5 apps por una planilla», con finanzas personales en pesos o euros, hábitos y metas · destino sugerido **AR**, después ES · ángulo: «olvidarme de pagar me costó $X, esto cuesta $Y», pago único, sin suscripción.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=209343218938190&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=209343218938190&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2379209239494027)
- **Landing:** embudo no verificado desde la nube: verificar en la PC dónde se compra y qué formato tiene la planilla (Sheets o Excel).
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-12)**
- The Ascent Club (102421131594782): planes de práctica listos para entrenadores de más de 10 deportes y actividades, **≥58 en cohorte en US** (contados con sondeos; 228 estimados, cohorte oculta), ad más viejo de 35 días. Es multi-SKU: contar por deporte. Hermana con el mismo copy: Download Studio.
- CustodyLogs (959544217247977): **44/49 en US**, 21 fechas, ad de 272 días («Get court-ready», registros para juicios de custodia). Puede ser una app y no un PDF: verificar en la PC.
- Goodreadsnow (103734905086194): 18/21 en US, workbooks de PTSD complejo y regulación somática (PDF, EUR), ad de 33 días.
- PLR Printables Store (106571978807489): 30/35 en US y GB, imprimibles con derechos de reventa. Vende un negocio, no un producto final.
- Ultimate Notion Planner (27/27 US) y Her Notion Planner (18/18 GB): planners de Notion a USD 9, pero cada uno con ads de solo 2 fechas.
- Excelbychris (316333711567922): 0/38, «300 Excel Templates 95% OFF». 26 ads cumplen 7 días el 13-11: re-medir.

### 🎯 Guía «Step by Step Guide to Understand the Bible» / «God's Word Made Simple» — RootedinFaith GB·US · `religion/biblia-visual/estudio-biblico-guias` · 2026-11-11 (tarde) · sesión EN
- **Qué es:** una guía paso a paso para entender la Biblia («God's Word Made Simple», «Discover The True Meaning»), con promo «62% Off This Week Only». La API no muestra el precio ni el formato: no se sabe si es PDF o libro impreso.
- **Por qué es ganador:** cohorte 7+/activos **30/45 en GB y 28/≥50 en US** (52 estimados) · el ad más viejo tiene **33 días** (desde el 06-10) · 10-11 fechas de creación y una tanda nueva el 10/11-11 (operador vivo) · casi toda la cohorte repite un solo título · página fantasma · un solo operador.
- **Qué hacer:** modelar una guía PDF para entender la Biblia libro por libro, con resúmenes visuales · destino sugerido **ES**, después AR · ojo: en español este ángulo ya lo corren varios operadores brasileños con páginas de nombre de persona («Descubre la Biblia Libro por Libro», «Por Fin Vas a Entender la Biblia», «66 Libros de la Biblia»), así que el diferencial tiene que estar en el formato (mapas, una página por libro) o en el avatar. Todavía no se contó la cohorte de esos operadores.
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1339338722596915&search_type=page&media_type=all) · [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1339338722596915&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2107206247336170)
- **Landing:** embudo no verificado desde la nube: verificar en la PC si la guía es digital, cuánto cuesta y qué trae.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (tarde, 2026-11-11)**
- Valentina Ríos (1280761195116636): **17/26 en US** con «Crea y ofrece tu propia papelería cristiana» (kit para revender, copy en español, BRL, ad de 25 días). Pasa la vara, pero ya corre en AR/ES junto con Elixir de Vida y Papelería Cristiana: el destino está ocupado.
- Revelation Unsealed 3D (1345541285309886): **8/23 en US**, ad de 36 días, «The Visual Guide to Revelation» (168 páginas ilustradas). Hay 4 ads que cumplen 7 días en horas: re-medir el 14-11 y ver si es PDF o libro.
- Catholic Roots (1246058108601925): 25/25 en US y 19/19 en GB («All 73 books explained, 857 pages», para imprimir), pero no crea ads desde hace 31 días: posible zombi.
- Shining Light Printables (1007803189074036): 12/12 en US y GB (juegos y guías bíblicas para imprimir, ad de 111 días), sin ads nuevos en 30 días: posible zombi.
- Growing in Faith (1329678806897080): 18/27 en US con advertorial («If you have a child read this ☝️»), solo 3 fechas y el ad más viejo de 9 días. No se ve el producto: verificar en la PC y que no sea neurokids.
- Christian Knowledge (538851202636965): 275 estimados con «Revelation, Explained Verse by Verse» en varios idiomas; la cohorte está oculta, re-medir.

### 🎯 Guías PDF de management y consultoría «Instant PDF Download» — Your Consulting Management Guide US·GB · `negocios/guias-management-pdf` · 2026-11-11 · sesión EN
- **Qué es:** guías PDF de gestión empresarial y consultoría con descarga inmediata («Instant PDF Download»). Esta semana suma una promo de Black Friday con 40% OFF sobre títulos como «Corporate Governance Explained» y «Solve Any Business Problem». El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **41/46 en US y 34/38 en GB** · el ad más viejo lleva **144 días** (desde el 20-06) · 14 fechas de creación y un ad nuevo el 10-11 (operador vivo) · el mismo título repetido 40 veces en la cohorte durante 5 meses · página fantasma · un solo operador.
- **Qué hacer:** modelar una colección de guías PDF cortas de gestión para pymes («resolvé cualquier problema de tu negocio», gobierno corporativo, procesos) · destino sugerido **ES**, después AR · ángulo: «la consultora que no podés pagar, en PDF». En AR/ES no apareció nada así: con `consultoría PDF` solo salen consultoras con nombre de persona y Estrategia Clara (2 ads). Es un hueco provisorio, medido con una sola keyword.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1097413493462052&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1097413493462052&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1693173465103660)
- **Landing:** embudo no verificado desde la nube: verificar en la PC qué PDF es, cuánto cuesta y si es una guía suelta o una biblioteca.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Patrones PDF de bolsos y neceseres a USD 9,99 — Sewing Lovers US (+GB) · `manualidades/patrones-costura-pdf/bolsos` · 2026-11-11 · sesión EN
- **Qué es:** patrones PDF de costura para bolsos, totes acolchados y neceseres con cierre, en 3 a 5 talles («One Pattern, Three Sizes», «1 Pattern, 5 Sizes», «Quilted Tote PDF Pattern»), a **USD 9,99** («Now $9.99 (Was $19.99)»). Tiene un ángulo para vender lo que cosés: «Make It. Fill It. Sell It.», «One Sale Can Pay for the Pattern».
- **Por qué es ganador:** cohorte 7+/activos **19/50 en US** (piso, 85 estimados; ayer 20/50) y 8/37 en GB · 7 fechas de creación entre el 01-11 y el 10-11 · el ad más viejo tiene 9 días en US y 30 días en GB · página fantasma · un solo operador. Es joven: pasa la vara por volumen, no por longevidad.
- **Qué hacer:** modelar un patrón PDF de neceser o tote multitalle a precio bajo, con el ángulo «cosé uno y vendelo» · destino sugerido **AR** · ojo: en español ya hay moldes de bolsos (Dulce Irene, 12 bolsos de crochet; El Arsenal Del Marroquinero, 500 moldes de cuero), así que el diferencial es la costura con tela y el ángulo de reventa.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1341379315722832&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1341379315722832&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2023485678336598)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir.
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-11)**
- This & That Planners (tarjeta del 09-11) creció de 10/50 a **25/41 en US**: entró en la cohorte la tanda del 29-10.
- The Crochet Nook (tarjeta del 10-11): apareció la cohorte de US, **28/50** buscando «Granny Square», con un ad de 88 días.
- Knitting Art Studio (tarjeta del 10-11): **44/50 en US** (ayer 40/50); la oferta de $27 tiene 14 ads en la cohorte. En GB nunca corrió (0 con ALL).
- Heroic Husband sigue con 44/47 en US y 39/39 en GB, pero no crea ads desde el 07-11 en US y desde el 17-10 en GB. Planner Lovers (29/29) tampoco crea ads nuevos desde el 01-11. Vigilar si frenan.
- Sarah Mitchell (244418568758034): 14/45 en GB, «+500 crochet patterns organized in one place». La página tiene nombre de persona: verificar en la PC si hay cara.
- Patterns Zone (101105212312996): 12/39 en US, «Only $3 (Was $13)». No se sabe qué producto vende.
- Cohortes ocultas que siguen sin verse: Donna Whitfield (558 estimados), Stitch Well y Elsie Brooks (433 y 318, con los mismos títulos), The EaseUp Planners (130, «70% Off»), Visual Guide Lab e In pictures books (116 y 395). Todos rehacen sus ads a diario.

### 🎯 Bundle de patrones de costura para mascotas «100+ Pet Sewing Patterns» — Knitting Art Studio US · `manualidades/patrones-costura-pdf` · 2026-11-10 (tarde) · sesión EN
- **Qué es:** pack digital de más de 100 patrones de costura para mascotas (ropa, accesorios para perro: «Turn Your Fabric Into Something Your Pet Can Actually Use») a **USD 27**, con una guía de costura gratis como lead magnet («FREE Sewing Guide», «Sewing Made Simple — FREE», «1,000+ Sewing Projects — FREE»).
- **Por qué es ganador:** cohorte 7+/activos **40/50 en US** (piso, 142 estimados), de los cuales **10 son de la oferta paga de $27** y unos 30 del lead magnet · 12 fechas de creación entre el 28-09 y el 06-11 · ad más viejo de 43 días · tanda nueva el 06-11 (operador vivo) · página fantasma (nombre de estudio) · un solo operador; Wag & Stitch ($21, 15 ads de 6,9 días) y PawPattern están copiando el mismo ángulo.
- **Qué hacer:** modelar un pack «+100 moldes para coser ropa y accesorios para tu perro» en PDF con tabla de talles («tu perro en 3 medidas»), más una guía de costura gratis para captar leads · destino sugerido **ES**, después AR · hook: «Con la tela que tenés en casa». En esta corrida no apareció nada así en español, pero el control AR/ES no se corrió.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=852298534641160&search_type=page&media_type=all) · creativo más viejo de la oferta paga: [ad](https://www.facebook.com/ads/library/?id=1058376573863736) · lead magnet más viejo: [ad](https://www.facebook.com/ads/library/?id=1812099636496745)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir si la guía gratis lleva al bundle de $27 y si los patrones son PDF.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Bundles de crochet «800+ Granny Squares» / «800 Flower Patterns» — The Crochet Nook GB (+US) · `manualidades/patrones-costura-pdf` · 2026-11-10 (tarde) · sesión EN
- **Qué es:** packs PDF de patrones de crochet: 800+ granny squares (+20 de regalo), 800 flores («Turn Yarn into Bouquets»), 135 llaveros amigurumi, 350 amigurumis y una manta de flores 6 en 1 («Instant PDF»). Cobra en USD y EUR; el precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **44/50 en GB** (75 estimados) · unas 7 fechas de creación · ad más viejo de 44 días · en US tiene 189 estimados con los 50 visibles de hoy (cohorte oculta, operador vivo) · página fantasma · un solo operador.
- **Qué hacer:** modelar el formato de megapack temático («800 flores», «800 cuadrados») traducido y ordenado por técnica · destino sugerido **AR**, después ES · ángulo: «un año de proyectos en un solo PDF». Ojo: el crochet ya tiene oferta hispana (Crea y Emprende, Sofía Ramírez), así que el diferencial es el megapack de flores y granny squares, no el amigurumi.
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=534358449768435&search_type=page&media_type=all) · [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=534358449768435&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2245105816269921)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio).
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API; el conteo de GB lo hizo un subagente).

**Señales del día EN (tarde, 2026-11-10)**
- Knitting Memories (111213628297241): 23/27 en US y GB con un ad de 92 días, pero vende patrones de tejido infantil sueltos con «90% Off», tipo tienda de Etsy (la red «X Memories» incluye Sewing Memories).
- Sewing Lovers (1341379315722832): 20/50 en US (piso) y 8/37 en GB; patrones PDF de bolsos y neceseres a USD 9,99. Es un operador a seguir.
- Sarah Mitchell (244418568758034): 14/44 en GB con «+500 crochet patterns organized in one place»; la página tiene nombre de persona, verificar si hay cara.
- Patterns Zone (101105212312996): 12/34 en US y 12/29 en GB con un solo título, «Only $3 (Was $13)»; no se sabe qué producto es.
- Cohortes ocultas, re-medir desde el 2026-11-17: Stitch Well (409 estimados, ads de hasta 69 días por keyword), All Knittings (≈520) y The Knitter's Treasure Chest (5.200 patrones, unos 45 ads cumplen 7 días el 11-11).
- Emma Clarke 24/32 y Online Skills 10/31: bolsos en plastic canvas contados en primera persona, probable marca personal.

### 🎯 «Salvá tu matrimonio» para el marido rechazado — Heroic Husband + Linda Harrison US·GB · `pareja/reconquista-matrimonio` · 2026-11-10 · sesión EN
- **Qué es:** guía/libro para el hombre cuya esposa se enfrió o pide el divorcio («How Successful Men Save Their Marriage For Good», «$8 Book | Successful Men Stop Divorce Today», «Wife stopped wanting you?», «Miss the Woman you married?»); Heroic Husband lo vende a **USD 8** y agrega una «7 Day Trial»; el precio de Linda (cobra en EUR) no se ve.
- **Por qué es ganador:** cohorte 7+/activos **Heroic Husband 47/53 en US (piso) y 45/45 en GB**, **Linda Harrison 43/55 en US (piso) y 17/20 en GB** · ads vivos de 71 días (Heroic) y de 105 días (Linda) · 8 y más de 10 fechas de creación, con tandas de esta semana (operadores vivos) · dos operadores con el mismo dolor · Heroic es página de marca.
- **Qué hacer:** modelar una guía PDF corta para el hombre («por qué ella se apagó y qué hacer en los próximos 30 días»), a USD 7-9, con hook «¿Tu mujer ya no te busca?» · destino sugerido **AR** primero y después ES: ninguno de los dos corre ahí, y en AR la oferta que hay (Cerca de Nuevo, de hoy) le habla a ella, no a él.
- **Ads Library:** Heroic Husband [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=234796816378250&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=234796816378250&search_type=page&media_type=all) · Linda Harrison [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=778821148649074&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=778821148649074&search_type=page&media_type=all) · creativos más viejos: [Heroic](https://www.facebook.com/ads/library/?id=1052153710756130) · [Linda](https://www.facebook.com/ads/library/?id=2327726454633290)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir si el «$8 Book» es ebook o libro físico, qué es la prueba de 7 días, y si la cara de Linda Harrison vende (página con nombre de persona).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (mañana, 2026-11-10)**
- Sarah Couples Therapist (991798834020896): «Normally $99 — $9.97 today», 6/10 en US y GB (los otros 4 cumplen 7 días hoy); página con nombre de terapeuta, verificar la cara.
- Donna Whitfield (1180278161845468): 553 ads estimados en US con un solo título, los 50 visibles del 06-11: cohorte oculta, re-medir desde el 17-11.
- Printable WITH Lisa (106064502120864) y Heal & Focus (531767666678981): fábrica de workbooks digitales «90% off» (pareja, Biblia, sistema nervioso), 31 y 46 activos pero ninguno con 7 días: rota todo cada semana.
- Kinley's Lane (10/10, todos del 20-10) y Calm sphere (16/16 INR, todos de agosto): posibles zombis.
- Michelle Mays (17/17) y Fierce Marriage (15/15): traición y pareja cristiana tienen demanda, pero son autoras con libros impresos.

### 🎯 Planner digital perpetuo «una descarga, todos los años» — This & That Planners US · `planners-imprimibles-2027/digital-tablet` · 2026-11-09 (tarde) · sesión EN
- **Qué es:** planner digital que se abre en una app de notas gratis en tablet, teléfono o PC («One Download. Every Year», «Pay Once. 2027 Already Inside», «Works On Android Too»); precio no visible en los ads.
- **Por qué es ganador:** cohorte 7+/activos **10/50 en US** (piso, 66 estimados) · ad más viejo de 11 días en US y de 38 días en GB · 3 fechas de creación, tanda de 22 ads nuevos hoy (operador vivo) · página fantasma · un solo operador.
- **Qué hacer:** modelar el ángulo «el último planner que vas a comprar» (perpetuo, no vence en diciembre, sirve sin iPad) · destino sugerido **ES**, después AR · hook: «10 planners de papel o 1 digital». En AR/ES ya venden planners digitales (Planner Lovers, NorthPlanner, Papelia), pero ninguno con el ángulo perpetuo.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1007996855726476&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1007996855726476&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1092920840246723)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio y confirmar que es descarga y no suscripción).
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Planner Digital 2027 con 45 portadas + 4 regalos — Planner Lovers US·GB (+AR·ES·MX) · `planners-imprimibles-2027/digital-tablet` · 2026-11-09 (tarde) · sesión EN
- **Qué es:** planner digital 2027 para tablet, «45 portadas, un solo planner», «cada área de tu vida, una pestaña», con 4 regalos; cobra en USD; precio no visible.
- **Por qué es ganador:** cohorte 7+/activos **28/28 en US** (vistos todos) y 9/9 en GB · «Plan Your Whole Year in One Tap» ×10 en la cohorte · 3 fechas de creación, la última de hace 8 días · página fantasma · un solo operador.
- **Qué hacer:** ojo: es un operador **hispano** que ya corre en AR/ES/MX (20 activos, mismas fechas): no hay hueco, es el competidor a vencer y el molde. Si se entra, a **ES** con diferencial (perpetuo, por profesión o para estudiantes, «De la universidad a la vida personal»). Sirve más como operador a seguir por la sesión ES.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=128972030308501&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=128972030308501&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=128972030308501&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1851011136055769)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales EN, tarde (2026-11-09)**
- The EaseUp Planners (1194131877121706): planner digital, 140 ads estimados en US, pero relanzó todo el 06/07-11 y los 50 visibles tienen menos de 7 días; re-medir desde el 16-11.
- My Digital Prayers (1256866034188045): planner de oración digital, 8/8 en US con ads de 24 días, pero todos creados el mismo día (posible zombi).
- Commit30 (497100157108794): 10/14 en US con un ad de 484 días, pero vende planners de metas físicos.
- Presupuesto y Navidad en PDF (Winter Wren $3.99, Litepaper Publisher, Simplify Her Life, Family Fun Printables $12.95): muchos testers y ninguno llega a 7 días; mirar de nuevo antes del 30-11.

EN 2026-11-09 (mañana): nada que pase la vara; se barrió workbook pdf, study guide pdf, printable pages, digital planner, canva templates, checklist pdf, mini course, ebook download, $37 guide, $9 pdf, £9.99 pdf, £19 guide, template bundle, exercises answers (US y GB).

**Señales del día EN (mañana, 2026-11-09)**
- Linda Harrison (778821148649074): «Wife stopped wanting you?» / «Miss the man you married?», 44/≥50 en cohorte en US con ads de hasta 104 días y tandas nuevas hoy; cobra en EUR. No va como tarjeta porque la página tiene nombre de persona y no se ve si vende guía o coaching: verificar en la PC, es lo más fuerte del día.
- Tonic Site Shop (302255036552164): plantillas web para Showit, 29/35 en US con ads de hasta 237 días, pero cuestan USD 1.495: no es bajo ticket.
- Fallback Book (GB, 1388539597681148): plan de emergencia «para tu dirección», 12/18 en cohorte; puede ser personalizado o libro impreso.
- Hearth & Order (1471930582665074): clon nuevo del planner de limpieza de Honey Home (139 y 36 páginas), ads de hoy: la ventana del nicho se está llenando.
- Teoría musical y costura en PDF (Acordes en Claro, Music Solved, Sewing Lovers, All Knittings): cientos de ads activos pero la API solo muestra los 50 de hoy; volver a mirar desde el 16-11.

### 🎯 Megapaquete de plantillas NIST / ciberseguridad — Dragon Fire Method GB·US · `ciberseguridad/plantillas-nist` · 2026-11-09 (2ª corrida) · sesión EN
- **Qué es:** paquetes digitales de plantillas de seguridad de la información («125 NIST templates + 500 more», toolkit de evaluación de riesgos NIST 800-30, 30 plantillas de respuesta a incidentes); cobra en EUR y el precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **30/≥50 en GB** (piso) y ≥9/≥50 en US con los 50 más nuevos · tandas de 8 a 60 días · 16 fechas de creación y una tanda nueva de ayer · un solo operador que domina NIST/ISO/IR en las dos plazas.
- **Qué hacer:** modelar tal cual en español (ENS + ISO 27001 + NIST CSF para pymes y consultores) · destino sugerido **ES**, después AR · ángulo: «500 plantillas listas para tu auditoría». En AR/ES el único par es Quality4U (planilla de ciberseguridad en Excel).
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=163589696835008&search_type=page&media_type=all) · [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=163589696835008&search_type=page&media_type=all) · creativo: [ad](https://www.facebook.com/ads/library/?id=1150905517887550)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. ⚠️ Dos ads dicen «Buy direct from me»: hay que confirmar que los creativos no dependen de una cara (marca personal).
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales EN, 2ª corrida (2026-11-09)**
- Your Consulting Management Guide (1097413493462052): 47/50 en US y 43/46 en GB, con ads de hasta 141 días y «Instant PDF Download» en el título, pero no dice qué vende; verificar en la PC.
- ISO 27001: dos vendedores de kits (ISO 27001 PRO LLC y Stratovik, «$99») solo tienen ads inactivos; es un cementerio.
- LawMother (101019127920427): kit de planificación sucesoria al 60 % OFF, 25/45 en US; puede ser un estudio de abogados.

### 🎯 Cleaning Planner System (printable) — Honey Home US·GB · `hogar/planner-limpieza` · 2026-11-09 · sesión EN
- **Qué es:** planner de limpieza imprimible, «sistema» de 139 páginas + versión «room by room» de 36 páginas; precio no visible en los ads.
- **Por qué es ganador:** cohorte 7+/activos **15/25 en US** y **13/23 en GB** · tandas a 11-12 d y 32-33 d · 4 fechas de creación, la última del 08-11 (operador vivo) · página fantasma · un solo operador.
- **Qué hacer:** modelar tal cual en español («tu casa en orden, habitación por habitación») · destino sugerido **ES** · ángulo: sistema completo vs. lista suelta. En AR/ES ya testean Casa en Calma y Casa al Día con ads de menos de 7 días: la ventana se está cerrando.
- **Ads Library:** [US](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&view_all_page_id=1334135786448993&search_type=page&media_type=all) · [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1334135786448993&search_type=page&media_type=all) · creativo más duplicado: [ad](https://www.facebook.com/ads/library/?id=4562502697396507)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio).
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Kit de contabilidad práctica: 7 workbooks + 300 ejercicios — Practical Accounting Kit GB · `educacion-profesional/contabilidad-workbooks` · 2026-11-09 · sesión EN
- **Qué es:** 7 cuadernos de ejercicios de contabilidad con más de 300 ejercicios, digital, **£19.90** (precio del título del ad).
- **Por qué es ganador:** cohorte 7+/activos **21/31 en GB** (vistos todos los ads) · tandas a 8·9·10·12·13 d · 8 fechas de creación distintas · página fantasma con una sola oferta · no corre en US.
- **Qué hacer:** modelar adaptado al plan contable de cada país (PGC en ES) · destino sugerido **ES** · ángulo: «la práctica que la carrera no te da». En AR ya hay 4 testers con ads de menos de 7 días (Contabilidad Sin Vueltas, Ediciones Vertice…).
- **Ads Library:** [GB](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GB&view_all_page_id=1329811246889008&search_type=page&media_type=all) · creativo: [ad](https://www.facebook.com/ads/library/?id=991757703286904)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir.
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día EN (2026-11-09)**
- Dragon Fire Method (GB, 163589696835008): plantillas NIST de ciberseguridad, 30/≥50 en cohorte con tandas de 8 a 53 días; podría ser marca personal («buy direct from me») y no se ve el precio.
- Live Well & Fully (447372159049335) / Barbara Decker (2025115757540683): «método» para madres de hijos adultos con adicciones, 45/≥50 en US; parece un programa o coaching y no se ve el formato.
- Haircare Guide (101757929032411): 49/≥50 en US y 50/≥50 en GB, «Get Your Thick Hair Back!»; parece un advertorial de suplemento.
- Libros ilustrados para exámenes (Visual Guide Lab, In pictures books, Illustrated Manuals): mucho volumen pero ningún ad llega a 7 días; volver a mirar desde el 16-11.

<!-- TARJETAS-BR: la sesión BR inserta sus tarjetas del día justo debajo de esta línea -->

### 🎯 «Manual de Pinagem na Bancada» + «ECU Diesel PRO» + «Curso de Reparo de Painéis» (mecatrónica: reparar módulos y tableros en la bancada) — Loja Mecatronica Power On BR · `automotivo/guias-pintura-mecanica` → `mecatronica-reparo-modulos` · 2026-11-30 (tarde) · sesión BR
- **Qué es:** una tienda de material técnico de mecatrónica para el reparador. Vende el «Manual de Pinagem na Bancada» y el «ECU Diesel PRO», un PDF que los ads citan por página («Gol G5: +15 no pino 11. Pág. 7», «ECU Diesel PRO: página 12»). También vende guías por centralita (Bosch EDC15 Sprinter/Master, Marelli Ducato, Volvo D13A), «3 apostilas + 3 bônus», un «Script UPA 2026 com mais de 4 GB» y un «Curso Completo de Reparo de Painéis Automotivos», con tableros de auto y de moto (CG, XRE, Adventure). El precio no se ve por API.
- **Por qué es ganador:** cohorte 7+/activos **19/68 en BR**, piso: el re-conteo propio vio 54 de 68, porque la sonda `painel bancada` destapó 4 ads viejos. Son **15 sin contar los 4 de «Chave Pantográfica»**, que es llave de auto, pegado a cerrajería (excluido). El ad más viejo tiene **24,5 d** (el Curso de Painéis) y el Manual de Pinagem tiene 17 d. Está escalonado en **8 fechas** (06-11 → 30-11), con ads nuevos hoy. Duplica lo que vende: Manual de Pinagem ×7, Curso de Painéis ×6. Página de tienda, sin cara.
- **Qué hacer:** modelar «el manual de pinagem y reparo de módulos en la bancada», un PDF por centralita o tablero con páginas de referencia, sin la parte de llaves. Destino sugerido **Portugal** (validado, mismo idioma). Con ALL, `reparação módulos` en PT solo trae talleres y formación presencial, y `pinagem centralina` solo un megapack de «80 000 manuais por 24 €». Son dos keywords: provisorio. **Italia no:** con ALL ya está «Bianca» (BRL) con «+100 schede visive centraline ECU» desde el 25-11. Ángulo: «o pino certo, na página certa: repare o módulo sem adivinhar».
- **Ads Library:** [BR · Loja Mecatronica Power On](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=100521292847916&search_type=page&media_type=all) · [Curso Painéis 24,5 d](https://www.facebook.com/ads/library/?id=1759108428518071) · [Manual de Pinagem 17 d](https://www.facebook.com/ads/library/?id=1125540206522291) · [Pinagem CG/Fan/Bros 17 d](https://www.facebook.com/ads/library/?id=1943440459970025)
- **Landing:** embudo no verificado desde la nube (la API no da la URL ni el copy). En la PC hay que verificar el precio, si es PDF, curso grabado o acceso, y la escalera.
- Score 2/4 (longevidad 24,5 d, no 30; volumen 15-19, no 30; duplicados ×7/×6 ✓; hueco PT con ALL ✓) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-30, tarde · guias-pintura-mecanica)**
- Buno Tavares Reparo em Scooters Elétricas (1281088825095471): 28/55 (piso), 5 fechas, pero el ad más viejo tiene solo 9,4 d. Los 50 ads son el mismo «✅ACESSE AQUI ⭐4.9/5» (USD), con nombre de persona y producto invisible. Verificar en la PC; re-medir 2026-12-07.
- Fernanda Alves (598422696695734): 50/50 (piso), ~50 d, todo «Fale comigo!» por WhatsApp, sin oferta en el copy: no pasa el test del copy. Verificar en la PC qué vende.
- Rota de Estudo (1387960597728034): «+45 Defeitos de Pintura Automotiva» en 8/12, no llega a 10 (página 11/25). Se mantiene la re-medición del 2026-12-05.
- Oficina Lucrativa (1144887012051677, USD): est. 283 activos, pero los 50 visibles son de 26-27/11 (orçamento para mecánico); la cohorte queda oculta. Re-medir con sondas el 2026-12-07.
- Molde ya traducido: «Bianca» (BRL) vende «+100 schede visive centraline ECU» en IT desde el 25-11.
- Pintura/funilaria, estética automotiva, perito/vistoria y gestión de taller: solo servicios, concesionarias, SaaS y mentorías (Oficina Forte 9/9 es imán + mentoría). Los vendedores multinicho de PDFs (Camila R, Especialistavilhena, Fernanda Ribeiro) suben un SKU auto por día, sin cohorte.

### 🎯 «Manual de Costura Ilustrado» («a sua colinha de costura») — Costureira Prática BR · `oficios/manuais-visuais-oficios` → `costura-industrial` · 2026-11-30 · sesión BR
- **Qué es:** manual o apostila ilustrada de costura para principiantes, la «colinha» para consultar en medio de la costura. Rota 6 títulos del mismo producto: «Manual visual de costura», «Apostila ilustrada pra aulas de costura», «O fim das dúvidas no meio da costura». Es costura general, no industrial. Formato probable PDF; el precio no se ve por API.
- **Por qué es ganador:** cohorte 7+/activos **18/23 en BR**, completa (re-conteo propio). El ad más viejo tiene **83 d**. Está escalonado en 5 fechas (08-09 → 24-11), con 10 ads en los últimos 30 d: el operador duplica los ganadores y no apaga los de septiembre. Página de marca, sin cara. El mismo operador ya abrió una hermana en español, Costurera Práctica (806871852519923, BRL, ads del 19 y 24-11).
- **Qué hacer:** modelar el «manual visual de costura para consultar mientras cosés» como PDF ilustrado de bajo ticket. Destino sugerido **Italia** (validado): con ALL, `manuale cucito` en IT solo trae un curso con cara a 127 € y productos físicos, ningún PDF. Portugal ya no: con ALL aparece Luna di Cromo («140 páginas de costura por 17,90 €», ads del 22-11). Ángulo: «basta dubbi a metà cucitura».
- **Ads Library:** [BR · Costureira Prática](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=417289674801361&search_type=page&media_type=all) · [83 d](https://www.facebook.com/ads/library/?id=1387343746284957) · [83 d «Manual visual»](https://www.facebook.com/ads/library/?id=1089004713665778) · [~70 d](https://www.facebook.com/ads/library/?id=1063149026512891)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). En la PC hay que verificar el precio, si es PDF y la escalera.
- Score 2/4 (longevidad 83 d; escalonado en 5 fechas; volumen 18, bajo 30; hueco IT con ALL) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «<Oficio> Visual 2026» (Máquinas Pesadas, Diesel, Florestal, Elétrica Auto, Implementos Agrícolas) — AprovaMais BR · `oficios/manuais-visuais-oficios` → `operador-maquinas` · 2026-11-30 · sesión BR
- **Qué es:** una línea de manuales visuales por oficio de mecánica pesada y agro, «Clique em Saiba Mais e veja tudo que está incluso no Máquinas Pesadas Visual 2026». El SKU que más sostiene es Máquinas Pesadas, seguido por Diesel Visual. El formato (PDF, mapas o app) y el precio no se ven por API. Pauta en USD.
- **Por qué es ganador:** cohorte 7+/activos **15/38 en BR**, completa (re-conteo propio). El ad más viejo tiene **72 d** (Diesel Visual, 19-09). Está escalonado en **11 fechas** (19-09 → 28-11), con 34 ads en los últimos 30 d: lanza un oficio nuevo cada pocos días (Florestal, Elétrica Auto e Implementos Agrícolas el 25-26/11). Página de marca, sin cara. Mismo molde que Ideias Práticas (tarjeta del 28-11), pero en maquinaria.
- **Qué hacer:** modelar «el manual visual de la máquina que operás o reparás», empezando por maquinaria pesada y diésel. Destino sugerido **Portugal** (validado): con ALL, `máquinas pesadas visual` en PT no trae ningún vendedor. México solo si se entra ya: con ALL ya hay clones en español de 0-5 d («Sistema Visual de Maquinaria Pesada y Diésel», dos páginas en USD; Oficio Agro y OficioPlus «+2.200 manuales técnicos en tu celular»).
- **Ads Library:** [BR · AprovaMais](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1301323986387464&search_type=page&media_type=all) · [Diesel 72 d](https://www.facebook.com/ads/library/?id=1470642131541790) · [Máq. Pesadas 32 d](https://www.facebook.com/ads/library/?id=29777681111834878) · [Máq. Pesadas 12 d](https://www.facebook.com/ads/library/?id=1693568998739685)
- **Landing:** embudo no verificado desde la nube (la API no da la URL ni el body; muchos títulos son «Saiba Mais»). En la PC hay que verificar qué es (PDF, app o mapas), el precio y si «AprovaMais» apunta a exámenes.
- Score 2/4 (longevidad 72 d; escalonado en 11 fechas; volumen 15; hueco PT con ALL, MX cerrándose) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-30, mañana · manuais-visuais-oficios)**
- Ideias Práticas (1456766554178326): ya tiene tarjeta (28-11). Sigue ≥50 activos; Fôrma e Ferragem 8/8 en cohorte, Caminhoneiro 5; Gestor de Frota a R$ 47,90 y el resto a R$ 37,90; pauta en USD.
- Mecânica da Costura (105362332468339): 35/35, 74,7 d, pero el producto es invisible («Aprenda a cuidar da sua máquina de costura»): ¿PDF, curso o servicio? Verificar en la PC; re-medir 2026-12-07.
- Bento (307710515766763): ≥35/≥50, «Apostilas Práticas + Videoaulas», oficio y precio invisibles. Verificar en la PC; re-medir 2026-12-07.
- Henrique lopes (1331880310005826): 10/42 drywall «+200 projetos + videoaulas R$ 9,90», 10 fechas; página con nombre de persona. Re-medir 2026-12-07.
- Farmácia Mapeada (105693778467803): ya tiene tarjeta (12-11); sigue creciendo, ≥28/≥50 (est. 172).
- Ola del molde «Mapas/Guias Visuais de <X>» de 0-3 d sin cohorte: Central do Engenheiro 0/39, Engenharia do Orçamento 0/34 (kits en planilla R$ 19,90-47), Gestão de obra 0/22, Obra boa 0/15, Mapas de Colorimetria 0/6, Marcos Do Áudio 0/7, Mapas Visuais 0/5. Re-medir 2026-12-07.
- Operador de máquinas (empilhadeira, torno) y oficios de servicio (porteiro, zelador, cuidador, jardineiro): solo escuelas, empleo y servicios; ningún PDF.

BR 2026-11-29: domingo de lint de la cola, sin caza ni tarjetas. Hay 55 tarjetas BR pendientes de revisión (la tabla «Revisiones» sigue vacía). Se re-fecharon 39 re-mediciones BR vencidas; Caeli y Sinapse Visual dieron 0 con ALL el 27-11 (página desaparecida). Detalle en `RAW/cazas-auto/2026-11-29-br-lint-cola.md`.

### 🎯 «Manual Visual do <oficio> · R$ 37,90» (fábrica de manuales visuales por oficio: gestor de flota, costura industrial, encofrado y armadura, instalador solar, camionero) — Ideias Práticas BR · `oficios/manual-eletricista-residencial` → `energia-solar` · 2026-11-28 (tarde) · sesión BR
- **Qué es:** un mismo molde, «Manual Visual do <oficio>», vendido a R$ 37,90 (Gestor de Frota a R$ 47,90), con el precio en el título del ad. Hoy corre 5 SKUs de oficios: Gestor de Frota, Regulagem da Costura Industrial, Fôrma e Ferragem, Instalador de Energia Solar y Caminhoneiro. Formato digital (manual visual); el contenido exacto no se ve por API.
- **Por qué es ganador:** cohorte 7+/activos **34/≥50 en BR** (56 est., re-conteo propio); 27 en SKUs que se trabajan (un SKU de rubro excluido no se cuenta). Gestor de Frota tiene **10 en cohorte con el mismo título** en una sola tanda, y Costura Industrial 8. Escalonado en 6 fechas, del 14-11 al 26-11, con tanda nueva de solar hace 3 d: operador vivo que lanza un oficio nuevo cada pocos días. Página de marca, sin cara. Cohorte joven: el ad más viejo tiene 14,7 d.
- **Qué hacer:** modelar la fábrica, no un SKU: «el manual visual de tu oficio» a precio de impulso, empezando por gestor de flota y costura industrial, que son los que más sostiene. Destino sugerido **Portugal** (validado, mismo idioma: se pasa a PT-PT y euros). Con ALL, `gestor de frota` en PT solo trae software y alquiler, ningún manual. México queda para después y sin el solar: con ALL ya hay operadores BR vendiendo solar en español (Instalador Solar, Atril Estudio). Ángulo: «todo lo que tu oficio pide, en un manual que se entiende de un vistazo».
- **Ads Library:** [BR · Ideias Práticas](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1456766554178326&search_type=page&media_type=all) · [Costura Industrial 14,7 d](https://www.facebook.com/ads/library/?id=2667112087076425) · [Gestor de Frota 10,7 d](https://www.facebook.com/ads/library/?id=29414363144864230) · [Solar 12 d](https://www.facebook.com/ads/library/?id=2089219948394136)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). En la PC hay que verificar el checkout, qué trae cada manual (PDF o app) y la escalera.
- Score 1/4 (volumen ≥50; longevidad 14,7 d; 10 ads con el mismo título; hueco PT confirmado solo en gestor de flota) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-28, tarde · manual-eletricista-residencial)**
- Mapaclpladder (1253942927808210): en BR 25/26 («CLP e Ladder Visual 2026™ — +200 Mapas Visuais», R$ 37), 62,7 d, 7 fechas, sigue lanzando. Ya tiene tarjeta ES del 16-11: el mismo producto corre también en Brasil.
- Edgar Projetos (888334494352521): 10/35, justo en la vara, pero 30 títulos son «👉 Acesse agora»: oferta y precio invisibles (esquemas y comandos eléctricos). Rota y sostiene ~10 desde el 11-11. Verificar en la PC; re-medir 2026-12-05.
- Tudo para Eletricista (777047315485573): 9/41, «ACESSO VITALÍCIO», 8 fechas, 30 d: a 1 de la vara y sin oferta visible. Re-medir 2026-12-05.
- Francisco Eletricista (1020999811104129): 18/18 con 219 d y 9 fechas, pero «6300+ Alunos» y «Bônus Grátis»: probable persona o curso. Ver el snapshot en la PC.
- Antônio Ferreira (1258204817383298): 20/≥50, app de presupuesto por audio (R$ 97 → R$ 37): SaaS, no PDF.
- Packs & Moldes Pro (1227856100409706): 26/26 sin ads nuevos en ~75 d: zombi confirmado.
- Marina cardozo (1019209551268731): 3/27, «Off Grid: 101 Projetos Práticos»; 20 ads cumplen 7 d mañana. Re-medir 2026-12-01.
- Ola de lanzamientos de electricidad de 0-4 d sin cohorte: Elétrica Residencial PRO, André Eletricista (R$ 19,90), Academia do Eletricista, Estude Visual, Mariana Ferreira, Roberto Ferreira, Comando Destravado.

### 🎯 «Ensine seu filho a participar do culto» (kit de actividades para que el niño acompañe el culto) — Pedagogia Com Cristo BR · `educacao/atividades-prontas-professores/datas-e-escola-dominical/devocional-culto-infantil` · 2026-11-28 · sesión BR
- **Qué es:** kit de actividades para que los hijos participen del culto, sin distraerse. La misma página vende «Ensine disciplina usando a Bíblia» y acaba de lanzar «Organize sua vida». Sondas por página: `atividades` 12, `pdf` 0. El formato (imprimible o físico) y el precio no se ven por API.
- **Por qué es ganador:** cohorte 7+/activos **14/18 en BR**, completa (re-conteo propio). La oferta del culto tiene **12 en cohorte con el mismo título**, en tandas del 07-11 (21 d) y del 14-11 (14 d), y no apagó nada. Hay 4 ads nuevos del 27-28/11 (operador vivo). Página de marca, sin cara. Cohorte joven: el ad más viejo tiene 21 d.
- **Qué hacer:** modelar «tu hijo atento en la iglesia» como PDF de actividades por edad. Destino sugerido **México** (validado), con ángulo también para misa católica: con ALL, `niños culto` y `hijo culto` en MX son puro ruido, y entre lo útil hay dos operadores brasileños con material bíblico infantil general en español (Pequeños Discípulos, Missionária Flávia, ads de hoy). Ninguno usa el ángulo «culto», pero la ventana se está abriendo: entrar rápido. Portugal no se pudo medir (el control no filtró).
- **Ads Library:** [BR · Pedagogia Com Cristo](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=207814182412958&search_type=page&media_type=all) · [21 d](https://www.facebook.com/ads/library/?id=1730560885311823) · [21 d](https://www.facebook.com/ads/library/?id=4553251564915161) · [14 d](https://www.facebook.com/ads/library/?id=4721190754806546)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). En la PC hay que verificar el formato (PDF o kit físico), el precio y la escalera.
- Score 1/4 (12 ads con el mismo título; longevidad 21 d; volumen 14; hueco MX sin confirmar) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-28, mañana · huella)**
- Mapas Visuais & ilustrados (1316538911539485): crece a ≥33/≥50 (151 est.; era ≥22 y 117 el 12-11), 73 ads con «pdf», títulos de solo estrellas: sigue sin verse qué vende. Verificar en la PC.
- Packs & Moldes Pro (1227856100409706): 28/28 con «Manual do Eletricista Residencial» (93 d, USD), pero ningún ad nuevo en ~77 d: posible zombi.
- Viamétodo (304927962710808): 20/≥50, dominado por la «Mesa Sistêmica 3D» (constelação online y presencial: objeto o servicio); los protocolos en PDF suman ~6.
- Rota de Estudo (1387960597728034): 12/29 en dos productos; «+45 Defeitos de Pintura Automotiva» tiene 9 en cohorte (18 d). Re-medir 2026-12-05.
- BookClassic (483238694882861): 9/16, ebooks de ocultismo («Os 72 Daemons»), 80 d y 7 fechas en cohorte: a 1 de la vara. Re-medir 2026-12-05.
- Tudo sobre unhas ≥28/≥50 y BrinqueEdu 12/16: siguen como catálogo de 3 ads por producto; ninguna oferta llega a 10.

### 🎯 «Guia Anual – Sequências para o Ano Todo» (secuencias didácticas para todo el año, acceso vitalicio y pago único) — Alana Educa BR · `educacao/atividades-prontas-professores/planos-de-aula` → `sequencias-didaticas` · 2026-11-27 (tarde) · sesión BR
- **Qué es:** guía anual de secuencias didácticas listas para profesoras de infantil y primeros años. Se vende con «acceso vitalicio, actualizaciones gratis, pago único». La misma marca vende la «Coleção Inglês na Rotina» (cards ilustrados) y «Recursos Lúdicos» para padres y profes. El precio no se ve por API; antes corrió un «50% OFF».
- **Por qué es ganador:** cohorte 7+/activos **32/32 en BR**, completa (re-conteo propio). Está escalonado en 5 tandas: 30-10 (~14 ads, 28 d), 02-11 (~12), 10-11, 12-11 y 13-11. No apagó nada: todo lo que lanzó sigue vivo. Tiene 9 ads con el mismo título «acesso vitalício e pagamento único». Es una página de marca, sin cara, con dominio propio. El último ad es del 13-11, así que no hubo tanda en 14 días.
- **Qué hacer:** modelar «el año entero de secuencias listo para usar» como PDF por grado. El molde ya lo clona una red de testers de 0-30 días en Italia, Rumania y Francia (por ejemplo, «Planificarea anuală, gata făcută» y «L'Année Prête Maternelle»), y en México se venden planeaciones por WhatsApp. El propio Alana lo probó en Portugal y está apagado (0 activos). Destino sugerido: **Grecia o Hungría** (validados, sin sondear en esta corrida: confirmar el hueco con ALL en la PC). Ángulo: «tu año entero planificado, pagás una vez y lo tenés para siempre».
- **Ads Library:** [BR · Alana Educa](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=531839286685764&search_type=page&media_type=all) · [«acesso vitalício e pagamento único»](https://www.facebook.com/ads/library/?id=4588981154708818) · [«Guia Anual» 30-10](https://www.facebook.com/ads/library/?id=1863608648012711) · [«Guia Anual»](https://www.facebook.com/ads/library/?id=1828742291696030)
- **Landing:** alanaeduca.com.br. El embudo no se verificó desde la nube (WebFetch quedó bloqueado). En la PC hay que verificar el precio, el checkout, el formato y que no tenga contenido de inclusión o TEA.
- Score 0/4 (longevidad 28 d; volumen 32; 9 ads con el mismo título; el hueco de destino no está confirmado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-27, tarde · planos-de-aula)**
- Materiais Pedagógicos (759619130561032): 20/21, 410 d, ~18 fechas, sigue lanzando; cierra por WhatsApp y la oferta no se ve por API: verificar en la PC.
- Segredos da Carla (778768491992375): 12/37, multi-SKU (berçário pronta ×6, «Mãe, estimule seu bebê» ×9, un «app»), nombre de persona; ninguna oferta llega a 10. Re-medir 2026-12-04.
- Prof. Jaci Recursos Pedagógicos 9/10 (49 d, persona) y Ana Luiza Barbosa 9/9 («180 Aulas de Ensino Religioso», una sola fecha): a 1 de la vara. Re-medir 2026-12-04.
- Educação Física além da bola (110729704860273): 0/20, toda la tanda de los últimos 2 días; re-medir 2026-12-04.
- Posibles zombis (sin ads en 30 d): Theia Didáticos 11/11 (planner Ciências 2027, 129 d), MateriaCiencia 10/10 (80 d). Naturalmente Química 15/15 es marca personal.
- Ya con tarjeta: EdHumanas 24/24 y Mariane da Silva 36/≥50 confirman los números de hoy; Na Sala da Prô 41/45 (multi-SKU de coordinación).
- Ola de planners 2027 sin cohorte (Profe Camila 0/28, Aprenda Brincando 5/18, Camila Rocha 0/9, Salva Aula): mirar la semana que viene.

### 🎯 «Kit Estimula Bebê™» (actividades de estimulación para el primer año, digital) — Método Ninho Seguro BR · operadores BR · 2026-11-27 · sesión BR
- **Qué es:** kit digital de actividades de estimulación para el bebé, más un SKU chico, «Biblioteca de Primeiros Cuidados do RN». Sondas por página: `PDF` 26/27 y `frete` 0, así que no es físico. El precio no se ve por API.
- **Por qué es ganador:** cohorte 7+/activos **23/27 en BR**, completa (re-conteo propio). El Kit tiene 21 ads en cohorte, todos con el mismo título. Está escalonado en **20 fechas**, del 19-08 al 23-11, con tandas casi semanales: el ad más viejo tiene **99 d** y hubo 7 ads nuevos en 30 d (operador vivo). Página de marca, sin cara. El 25-11 era señal por la duda de si el kit era físico; ya está resuelta.
- **Qué hacer:** modelar «actividades de estimulación mes a mes, 0-12 meses» en PDF. Destino sugerido **Italia** (validado): con ALL, `attività neonato` solo trae juguetes físicos, servicios y puericultoras con cara, y ningún kit digital. El hispano no conviene: el mismo operador ya abrió un clon en español («Kit Estimula Bebé», 131 actividades, 4 ads de hoy), y hay otros dos testers BR. Ángulo: «el primer año de tu bebé, una actividad por día, sin juguetes caros».
- **Ads Library:** [BR · Método Ninho Seguro](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=720454961156565&search_type=page&media_type=all) · [99 d](https://www.facebook.com/ads/library/?id=1810595030313155) · [95 d](https://www.facebook.com/ads/library/?id=1444359821075581) · [94 d](https://www.facebook.com/ads/library/?id=2116347873092994) · [clon en español (MX)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=953528471181361&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). Verificar en la PC el precio, el formato (PDF o área de miembros) y la escalera.
- Score 3/4 (longevidad 99 d, 25 ads con el mismo título, hueco IT; volumen 21) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «+1000 Slides PPTX» (slides listos para dar clase) — Mariane da Silva BR · operadores BR · 2026-11-27 · sesión BR
- **Qué es:** pack de más de 1.000 slides de PowerPoint editables para profesores (sonda `professor` 29). Descarga digital, una sola oferta (sonda `slides` 89 de 96). El precio no se ve; la cuenta paga en USD.
- **Por qué es ganador:** cohorte 7+/activos **≥36/≥50 en BR**. Es un piso: hay 96 activos estimados (re-conteo propio). Tiene un bloque de 33 ads del 17-18/10 con el mismo título «⭐4.9/5.0» que sigue vivo a ~40 d, más ads del 16-10 y del 04-11, y una tanda de 14 el 23-11. El 20-11 se lo marcó «posible zombi», pero revivió. La página lleva nombre de persona y ningún título la usa: es probable que sea una fachada.
- **Qué hacer:** subnicho, no copia: el molde «+300 slides por materia» ya salió de Brasil a Portugal, Italia y México (≥12 clones, a 5 € / US$5-27 €). Destino sugerido **Francia** (validado): con ALL, `diapositives prêtes` da 91 resultados y nada fuerte (Lucas Andrade a 5,90 €, Classroom Atlas). La oferta sería «slides prêtes à projeter» por materia de collège/lycée.
- **Ads Library:** [BR · Mariane da Silva](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=845386025334212&search_type=page&media_type=all) · [16-10](https://www.facebook.com/ads/library/?id=2313649676116488) · [16-10](https://www.facebook.com/ads/library/?id=2911998645663819) · [«4.9/5.0» 17-10](https://www.facebook.com/ads/library/?id=1085831054321805)
- **Landing:** embudo no verificado desde la nube. Verificar en la PC el precio, si «TESTE GRATIS HOJE» es una suscripción y si hay cara en los creativos.
- Score 2/4 (duplicación: 33 ads con el mismo título; hueco FR; volumen ≥36 es piso; longevidad ~40 d) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-27)**
- Ya con tarjeta, siguen vivos: Arquivos que encantam 20/29 (sube; ahora «comenta eu quero»), Arsenal Católico 19/22, 52 Estudos 27/37, Sosseguinho 35/47, Kit da Mamãe 36/40, Giovanna Maria 16/≥50 (escala: 42 ads del 18-26/11 y una variante WA a R$15), Prof. Juliana Costa ≥25/≥50, Tia Juliana 16/≥50 (Radiologia 10).
- Ya con tarjeta, caen o se apagan: Caeli 0 activos y 0 con ALL (la página desapareció), Edufisicavisual 0/11 (cayó la generación vieja), Ana Julia 4/35, Domine a Nutrição 11/27, Notion Estudos sin ads nuevos desde el 19-11. También desaparecieron Pequenos com Propósito y Sinapse Visual (0 con ALL).
- Pasan la vara pero sin tarjeta: Guias e Apostilas (1326756047187372) 26/26, 58 d, y Biblioteca do Corte (1273210592538710) 33/33, 67 d, tienen el producto invisible por API. Segredo de Mãe (104281642605477) 34/35, 44 d, también («80% OFF», bebé). Estrelinha do Saber (779245358596900) 39/47 no muestra oferta. Los cuatro, a ver en la PC.
- Educação Infantil Ativa (251422708065072): 41/48, «128 brincadeiras por idade» a R$29,90, 25 d, USD. Dos creativos dicen «inspiradas na neurociência», que roza el excluido neurokids: no se tarjetea; verificar en la PC.
- RH Performa (102841215847833): 21/21, 128 d, pero en solo 2 fechas (22-07 y 11-11), así que no cumple la regla de ≥3 fechas. Re-medir 2026-12-11.
- Dicas da Mila (1512650155261575): 27/40, WA de lembrancinhas y calendarios imprimibles (lembrancinha 13), USD, el más viejo de 16 d. Es estacional: re-medir 2026-12-04.
- Rotaron todo y quedaron sin cohorte: Fé Adventista 0/30 (antes 26/35), Mariana Fonseca 0/16, Clube do Devocional 0/9. Livingbooksbr cerró su lanzamiento (30/30, sin ads nuevos en 11 d).

### 🎯 Juegos de matemática para imprimir (bingos, quiz y STOP por tema) — Matemaginando BR · `educacao/atividades-prontas-professores/matematica` · 2026-11-26 (tarde) · sesión BR
- **Qué es:** tienda propia (lojamatemaginando.com.br) de juegos de matemática en PDF para jugar en el aula. Hay un SKU por tema del currículo: «Tabuada Premiada – Bingo da Tabuada», «Quiz Frações – 48 problemas em PDF», Bingo das Representações de Frações, Super Quiz Operações Básicas, STOP da Porcentagem, Bingo de unidades de medida, trilhas de decimales y «Eu tenho, quem tem?». Ahora suma un pack de enigmas de Navidad. El precio no figura en los títulos.
- **Por qué es ganador:** cohorte 7+/activos **≥45/69 en BR**. Es un piso, porque 19 ads quedan detrás del tope de la API. Está escalonado en ≥19 fechas, del 12-08 al 25-11: el ad más viejo tiene **112 d** y el Bingo da Tabuada, 93 d. Hubo 20 ads nuevos en los últimos 30 días, así que el operador está vivo. Es una página de marca sin cara, con un catálogo grande pero todo de la misma familia (juego matemático imprimible). Ya le salió un clon: Matemática em Jogo lanzó hoy «216 jogos de matemática para imprimir».
- **Qué hacer:** modelar el formato «un juego imprimible por tema de matemática (tabuada, frações, porcentagem, medidas)» + combo anual. Destino sugerido **Portugal** (validado): con ALL, `bingo tabuada` en PT da 15 resultados, con un solo tester («+120 Jogos de Multiplicação e Tabuada», 7 ads de una fecha) y un lanzamiento de hoy. Nadie vende un catálogo por tema. Italia y el hispano no sirven: ya corren Didattica Pratica, Laura (tabelline), Alana Educa y Maria Cessilia.
- **Ads Library:** [BR · Matemaginando](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=364563700062708&search_type=page&media_type=all) · [112 d](https://www.facebook.com/ads/library/?id=1007570518765327) · [Bingo da Tabuada](https://www.facebook.com/ads/library/?id=2494382151069830) · [Quiz Frações PDF](https://www.facebook.com/ads/library/?id=4381186348878159)
- **Landing:** lojamatemaginando.com.br, que no se pudo leer desde la nube. Verificar en la PC los precios, el combo y cuál SKU más vende.
- Score 2/4 (longevidad 112 d y hueco PT; volumen ≥45 es piso y es catálogo, sin duplicación visible) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «442 Simulados SAEB · 2º ao 9º Ano · Prontos para Imprimir» — Fabiana Rezende BR · `educacao/atividades-prontas-professores/matematica` · 2026-11-26 (tarde) · sesión BR
- **Qué es:** pack de 442 simulados de la prueba nacional SAEB (Matemática y Português), del 2º al 9º año, en PDF para imprimir. Es una sola oferta y el precio no figura.
- **Por qué es ganador:** cohorte 7+/activos **15/15 en BR**, completa (re-conteo propio). Está escalonado en 5 tandas: 89, 87, 85, 69 y 22 d. La tanda del 04-11 trajo 8 ads, así que el operador está vivo. Un solo producto, sin otros SKU. La página lleva nombre de persona y la cuenta paga en USD, pero ningún título usa a la persona: es probable que sea una fachada.
- **Qué hacer:** modelar tal cual, cambiando SAEB por la prueba nacional del destino. Destino sugerido **Portugal** (validado), con «provas de aferição / testes prontos por ano»: con ALL, `provas aferição` en PT da 6 resultados y nadie vende. Ojo, esta semana abrieron Edulabs Resources y Trade Pro Kit con «ano letivo inteiro pronto». Italia queda en segundo plano con «simulazioni INVALSI»: hay editoriales y un solo tester de 4 d (Clear Guides). México no, porque `exámenes trimestrales` ya está lleno de operadores locales.
- **Ads Library:** [BR · Fabiana Rezende](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=744946348696895&search_type=page&media_type=all) · [89 d](https://www.facebook.com/ads/library/?id=1759967201886226) · [87 d](https://www.facebook.com/ads/library/?id=1261157002751307)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). Verificar en la PC el precio, si hay cara en los creativos y qué materias trae.
- Score 2/4 (longevidad 89 d y hueco PT; volumen 15) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (tarde, 2026-11-26)**
- Prof. Carol Matemática (905081642699001): 21/21, «+60 Atividades Visuais de Equações 6º-9º», 48 d, pero ningún ad nuevo hace 38 d: posible zombi, no pasa a tarjeta.
- BrinqueEdu (1139182199281031): 18/21, catálogo infantil rotativo (Matemática Natalina, Desafio Matemático, Leitura em Sequência +10 PDFs), 3 ads por SKU, el más viejo de 23 d. Pasa la vara en número, pero ningún SKU suelto llega a 10: re-medir 2026-12-03.
- Didatxis (705037449355545): ya entró en cohorte, 13/21 (Missão SAEB 2027, Quarteto 9º Mat/LP). La re-medición de la mañana se adelantó. Es multimateria y lo más viejo tiene 7 d: re-medir 2026-12-03.
- Junior Cadima (1869562506628777) 13/14 (persona; «Tabuada na Prática» solo 5), revendido por las fábricas multinicho Tudo sobre unhas y Especialistavilhena.
- Tudo Sala de Aula (544913618715070) 9/12 a 205 d (Cadernos de Reforço 1º-9º, multimateria) y Clarice Ribeiro (692923643910316) 10/10 con el producto invisible (USD): verificar en la PC.
- Nuevos sin cohorte: Matemática em Jogo «216 jogos para imprimir» (clon de Matemaginando), Pequeno Gênio 0/9, Missão Pequeno Explorador 3/24 (colorear resolviendo cuentas): re-medir 2026-12-03.

### 🎯 Maquetes y combos de Humanas «para imprimir» (Historia, Geografía, Ciencias + aulas de LP prontas) — EdHumanas BR · `educacao/atividades-prontas-professores/portugues-fund2` · 2026-11-26 · sesión BR
- **Qué es:** tienda propia (edhumanas.com.br) de materiales listos para profesores de Fundamental II: maquetes y triorama para imprimir y armar en clase (Feudo, Engenho de Açúcar, Camadas da Terra, Ciclo da Água), combos por tema del currículo (Grécia Antiga, Segunda Guerra, regiones de Brasil, sistemas del cuerpo, Consciência Negra) y «Aulas de Língua Portuguesa 100% prontas!». Los ads son de catálogo y el precio no figura.
- **Por qué es ganador:** cohorte 7+/activos **27/27 en BR**, completa (re-conteo propio). Escalonado en **19 fechas**, del 13-02 al 18-11. El ad más viejo tiene **286 d**, y hubo tandas el 16 y el 18-11 (operador vivo); con ALL hay ads desde 2024. Página de marca sin cara. Es multi-SKU, pero todo del mismo nicho (material de aula FII); la línea de LP tiene 4 ads de 184 d.
- **Qué hacer:** modelar el formato «maqueta del tema de la semana, lista para imprimir y armar» + combo por tema de Historia y Geografía. Destino sugerido **México** (validado): con ALL, `maquetas imprimibles` en MX, CO, AR, PE y CL da 5 resultados en total y ninguno vende eso. Portugal en segundo plano: `maquete imprimir` da 10 con ALL y nada vivo, pero hoy abrió Acervo Educa con «aula de História em modo cinema» (tester de 0 d).
- **Ads Library:** [BR · EdHumanas](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=121666711034496&search_type=page&media_type=all) · [286 d](https://www.facebook.com/ads/library/?id=2349685185498568) · [Maquete Feudalismo](https://www.facebook.com/ads/library/?id=2031836430861272) · [Aulas de LP, 184 d](https://www.facebook.com/ads/library/?id=3027677864095680)
- **Landing:** edhumanas.com.br, no se pudo leer desde la nube. Verificar en la PC el precio, que las maquetes sean PDF (la sonda `imprimir` sobre la página matchea «Maquete Feudalismo») y cuál es el SKU que más vende.
- Score 2/4 (longevidad 286 d y hueco MX; volumen 27, sin duplicación por ser catálogo) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-26)**
- Ju.Alfabetização (1028480757004933): 46/46, 275 d, «Avaliações Bimestrais e Simulados SAEB» (35) + «Kit 267 modelos editáveis» (10), pero ningún ad nuevo desde el 08-03: posible zombi, no pasa a tarjeta.
- Ajuda com as letras (103196524711258) 0/40 y Didatxis (705037449355545) 0/17: LP de 9º año gamificado (descritores SAEB, SPAECE). Crean ads a la misma hora (¿mismo operador?). Su tanda del 19-11 cumple 7 d hoy a la tarde (~22 y ~13): re-medir 2026-11-28.
- Prof. Mariana Oliveira (1080842931788422): ≥50/~123, persona «Prof.» (tarjeta 09-11); estrenó «100 casos de gramática do 6º ao 9º ano» (3 ads, < 1 d).
- Acervo Português (1231737126697165): 6/11, 47 d, «+2.000 Provas e Atividades Prontas – Português, Literatura e Redação», fantasma: re-medir 2026-12-03.
- Camila Medeiros - Psicopedagoga (110338607317917) 9/32 «Kit Interpretar para Evoluir 2.0» (página-persona) y Lúdica Mente (1000096223190267) 8/30 (gêneros textuais): a 1-2 de la vara.
- Ola de interpretación y producción textual del 25-26/11 (Dicas da Anna «300 casos», Paloma Fernandez «100 Missões», Diário LP Pronto «320 aulas» R$14,90, Kit Atividades BNCC): todo < 7 d, re-medir 2026-12-03. La red «Tudo isso por 10» (Prof. Debora 6/10, Fernanda 3/7, Pamela 3/6) es un operador en 3 páginas: no pasa por page_id.

### 🎯 Método de sueño «Seu bebê dormindo bem em 10 dias (sem rotinas rígidas)» — Sosseguinho BR · `maternidade/guias-bebe/sono-rotina-bebe` · 2026-11-25 (tarde) · sesión BR
- **Qué es:** método digital para que el bebé duerma bien en 10 días, sin rutinas rígidas. Esta semana corre al lado un combo «Black Sosseguinho: 13 Cursos!». El precio no figura en los títulos.
- **Por qué es ganador:** cohorte 7+/activos **38/44 en BR**, completa (re-conteo propio). Escalonado en **19 fechas**, del 07-02 al 24-11. El ad más viejo tiene **291 d**, y hubo tandas nuevas el 12, el 14 y el 24-11 (operador vivo). Un solo operador, página de marca sin cara. No corre fuera de BR: 0 ads en PT, MX, IT, FR, RO, ES, AR, CO y US, con ALL.
- **Qué hacer:** modelar tal cual: un método corto de sueño por edades, con el ángulo «sin llorar y sin rutina rígida» y un combo de upsell. Destino sugerido **Portugal** (validado), casi sin traducir. Con ALL, `sono do bebé` y `bebé dormir a noite toda` en PT solo traen mini-dramas doblados: nadie vende un método. Italia, Francia, Rumania y Grecia no, porque ya están Metodo Dolce Sonno (24,90 €), Mami Doarme y «Le Manuel du sommeil de bébé» de Terapeuta Ale Gabayet, un operador que corre en varios idiomas.
- **Ads Library:** [BR · Sosseguinho](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=122649551106387&search_type=page&media_type=all) · [291 d](https://www.facebook.com/ads/library/?id=1451150436607482) · [Black 13 cursos](https://www.facebook.com/ads/library/?id=1644044223928414)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). Verificar en la PC el precio, el formato (¿PDF, videoaulas o app?) y si los «13 cursos» son grabados.
- Score 3/4 (volumen 38, longevidad 291 d y hueco PT; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Recetario «Kit da Mamãe: 500 Receitas (6 a 24m)» — Kit da Mamãe BR · `maternidade/guias-bebe/introducao-alimentar` · 2026-11-25 (tarde) · sesión BR
- **Qué es:** recetario digital de 500 recetas para bebés de 6 a 24 meses, ordenado por edad. Los títulos venden con «⭐ 4,98/5». El precio no figura.
- **Por qué es ganador:** cohorte 7+/activos **36/39 en BR**, completa (re-conteo propio). Escalonado en **4 fechas**: 16-10, 01-11, 09-11 y 22-11. El ad más viejo tiene **40 d**, y hubo una tanda nueva el 22-11. Un solo operador, página de marca sin cara. Hoy abrió una página hermana con el mismo producto (0/7, no se suma). El molde «500 recetas» ya cruzó al hispano: Lucía Hernández lo vende en MX a US$6, con cuenta en BRL.
- **Qué hacer:** modelar un recetario por edad (6-8, 9-12 y 12-24 meses) con lista de compras y menú semanal. Destino sugerido **Grecia** (validado): con ALL, `συνταγές για μωρά` da 13 resultados y nada vivo; el último fue protakoutalakia.com, apagado desde el 06-09. Italia, México, Rumania, Francia y Portugal no: ya hay recetarios de 105 a 450 recetas, varios de operadores brasileños (Lafreidoralista, Recettes Bebe Chef, Meniul Bebelușului), y Manual da Criança Feliz ya corre en PT.
- **Ads Library:** [BR · Kit da Mamãe](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=895646973641976&search_type=page&media_type=all) · [40 d](https://www.facebook.com/ads/library/?id=1800080581185983) · [cohorte 01-11](https://www.facebook.com/ads/library/?id=4741866292807270)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). Verificar en la PC el precio y el formato (¿PDF o app?).
- Score 2/4 (volumen 36 y hueco GR; longevidad 40 d; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-25, tarde)**
- Método Ninho Seguro (720454961156565): 23/28, 98 d, 19 fechas, «Kit Estimula Bebê™» + «Biblioteca de Primeiros Cuidados do RN». Pasa la vara, pero «Kit» puede ser físico: verificar en la PC; re-medir 2026-12-02.
- Segredo de Mãe (104281642605477): sigue en 33/35, 42 d y 5 fechas, sin ningún ad nuevo desde el 18-11. El producto sigue sin verse: los 4 ads que matchean `guia`/`planner` son la línea «80% OFF».
- Educação Infantil Ativa (251422708065072): 36/45, 24 d, «128 brincadeiras por idade», en USD y con copy que suena a PT-PT. Florescer Montessori (946222895240283): 22/23, 58 d, producto no visible. Los dos, a verificar en la PC.
- Manual do Recém-Nascido (1753378231566500): 10/30, 90 d, 11 fechas (sueño + lactancia, quiz). Justo en la vara; quedó atrás de Sosseguinho, que vende lo mismo con 4 veces más volumen.
- Manual da Criança Feliz (413332225208136): 11/13, 198 d, recetario BLW con embudo «Comenta EU QUERO», ya corre en PT.
- Milagre do Soninho (1348816181658785): 0/30 en 3 días (USD), escalando rápido: re-medir 2026-12-02.

### 🎯 Guía ilustrada «+70 manobras para aliviar a dor com massagem» — Massagem TopCorpus BR · `bem-estar/massagem-manobras-ilustradas` · 2026-11-25 · sesión BR
- **Qué es:** guía digital ilustrada con más de 70 maniobras de masaje para aliviar dolores. Todos los ads llevan el mismo título y el precio no figura. La página corre al lado un «100% Online e Gratuito» (12 ads que nombran un «curso»), que parece un mini-curso gratis para captar contactos.
- **Por qué es ganador:** cohorte 7+/activos **25/≥50 en BR**. Es un piso: hay 87 activos con «manobras» y la API muestra 50. Escalonado en **7 fechas** (29-10 → 15-11). El ad más viejo tiene **26 d**, y hubo tandas nuevas el 22, 23 y 24-11 (operador vivo). Un solo operador, página de marca sin cara. Ya lo clonó él mismo al español con «Masaje TopCorpus» (14 activos en MX desde el 04-11).
- **Qué hacer:** modelar tal cual: guía ilustrada de maniobras por zona de dolor (cuello, espalda, piernas), con ángulo «alivio en casa». Destino sugerido **Francia** (validado): con ALL, `massages illustrés` en FR da 8 resultados, y el único jugador es «Massages à Deux» (masaje en pareja, 4 ads de octubre). Hispano no, porque el dueño ya está en MX. Italia tampoco: Edu Digital testeó «Oltre 70 massaggi illustrati» el 15-11 y ya no lo corre.
- **Ads Library:** [BR · Massagem TopCorpus](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=114997297035897&search_type=page&media_type=all) · [MX · Masaje TopCorpus](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=107657668829741&search_type=page&media_type=all) · [26 d](https://www.facebook.com/ads/library/?id=1032003163249079) · [cohorte 08-11](https://www.facebook.com/ads/library/?id=1692241049144499)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). Verificar en la PC el precio, el formato (¿PDF, área de membros o app?) y qué es el «gratuito».
- Score 2/4 (volumen 25+ y hueco FR; longevidad corta de 26 d; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Mandalas para colorear, para imprimir — 1Mandala.Arte BR · `arteterapia/mandalas-colorir` · 2026-11-25 · sesión BR
- **Qué es:** pack de mandalas para colorear e imprimir en casa (16 de los 23 ads dicen «imprimir»). Los títulos vienen vacíos y el copy no da precio.
- **Por qué es ganador:** cohorte 7+/activos **17/23 en BR**, completa (re-conteo propio). Escalonado en **5 fechas** (03-09, 07-09, 29-10, 04-11, 11-11). El ad más viejo tiene **83 d**, y hoy subió 6 ads nuevos: es un operador vivo que sube tanda cada 1-2 semanas. Un solo operador, página de marca sin cara. El molde ya cruzó: otro operador brasileño, **Mandala.ArteZen**, lo corre en italiano desde dic-2025 (61 ads en ALL; la última tanda es del 13-11).
- **Qué hacer:** modelar un pack de mandalas antiestrés para adultos, por temas (naturaleza, Navidad, espiritual), con landing y combo. Destino sugerido **Rumania** (validado): con ALL, `mandale de colorat` en RO da 55 resultados, todos de GoPublish (un curso de libros KDP); nadie vende el pack. Italia no, porque Mandala.ArteZen ya está ahí. Francia tiene a ProfessionalHub con «84 ateliers mandalas» para residencias de mayores: es otro avatar.
- **Ads Library:** [BR · 1Mandala.Arte](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=826151070571559&search_type=page&media_type=all) · [83 d](https://www.facebook.com/ads/library/?id=1303407735074410) · [80 d](https://www.facebook.com/ads/library/?id=28211969395154879) · [IT · Mandala.ArteZen](https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=IT&view_all_page_id=927067690483249&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no da la URL). Verificar en la PC si es un PDF imprimible o un libro físico, y el precio.
- Score 2/4 (longevidad 83 d y hueco RO; volumen justo en 17; formato sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-25, mañana)**
- Segredo de Mãe (104281642605477): 34/34, 42 d y 5 fechas. Pasa el volumen, pero desde la nube no se ve qué vende. Todo el copy es de bebé y 4 ads dicen «planner» + «introdução alimentar»; no hay ningún ad nuevo desde el 18-11. Mirar en la PC; re-medir 2026-12-02.
- Dra. Rô Terapias (1132884673243956): sigue en ≥35/96 con el «Baralho da Constelação Familiar» (ya fue señal el 11-11). Siguen las mismas dudas: lleva «Dra.» y puede ser un mazo físico.
- Educação e Pedagogia (115225554796809): 30/38, 34 d. Es un catálogo de kits escolares editables y ningún kit pasa de 5.
- Criador de Apostila Visual (956694480868642): 9/17, 76 d, 6 fechas. Le falta 1 para la vara, y es una herramienta para que el profesor arme apostilas, no un PDF para el consumidor final.
- Dicas da Mila (1512650155261575): 72 activos, 44 de hoy, recuerdos y calendarios 2027 por WhatsApp. La cohorte queda escondida detrás del tope (≥6); re-medir.
- Huella que rindió: `manual ilustrado` (612 resultados, limpia; de ahí salió TopCorpus). Trampas: `versão digital`, `tabela pronta`, `agenda 2026 pdf`.

### 🎯 Paneles interactivos y actividades temáticas por fecha para la sala de infantil, en PDF («O Natal do Carteiro», «Casinha Doce de Natal», línea África) — Prof. Juliana Costa BR · `educacao/atividades-prontas-professores/educacao-infantil` · 2026-11-24 (tarde) · sesión BR
- **Qué es:** PDF imprimibles para que la maestra de infantil arme la puerta o la pared de la sala según la fecha. Vende «Painel Interativo – O Natal do Carteiro», «Casinha Doce de Natal» y una línea de Consciência Negra (panel «A África que você fala…», cuadritos de la sabana y de turbantes, mandalas de grafismo africano). Ahora suma fin de año: «Formandos ABC», «Pezinhos nas Férias» y «Advento de Natal». El precio no figura en el texto.
- **Por qué es ganador:** cohorte 7+/activos **28/49 en BR**, completa (re-conteo propio). Es escalonado en **5 fechas** de cohorte: 21-10 (**33 d**), 27-10 ×12, 29-10, 31-10 ×11 y 13-11. Hay tandas nuevas el 19 y el 23/24-11 (operador vivo, cambiando de fecha a fecha). La cohorte es de la línea, no de un SKU: Natal do Carteiro 9, Casinha 7, línea África 10. Es un solo operador. La página es «Prof.» + nombre: **mirar la cara en la PC**.
- **Qué hacer:** modelar el molde, no la fecha: «el panel de la puerta de la sala, listo para imprimir», uno por fecha del calendario escolar, con landing y combo anual. Destino sugerido **Italia** (validado), como «pannello interattivo per la porta della classe» (Natale, fine anno, carnevale). Con ALL, `cartellone classe` en IT solo trae carteles de ortografía para primaria (Klovana, 19,90 €) y lectura, nadie con paneles temáticos de infanzia. México no: `periódico mural` ya tiene a Miss Zuley, Mtra. Fernanda y dos operadores brasileños («Mural Navideño»). Ventana estacional: lo de Navidad hay que lanzarlo en días; si no, abrir con fin de año o carnaval.
- **Ads Library:** [BR · Prof. Juliana Costa](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=388933970975607&search_type=page&media_type=all) · [Natal do Carteiro 33 d](https://www.facebook.com/ads/library/?id=1821440712313581) · [Casinha 25 d](https://www.facebook.com/ads/library/?id=1354300603307700) · [África 29 d](https://www.facebook.com/ads/library/?id=1443992781009854)
- **Landing:** embudo no verificado desde la nube (la API no da la URL): verificar en la PC el precio, el formato (¿A4 para armar?) y si hay combo.
- Score 1/4 (hueco IT; longevidad 33 d; volumen 28; ningún creativo llega a 10 en cohorte) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-24, tarde)**
- Prof. Ana Oliveira (722520550953147): 14/30, 32,7 d, 7 fechas en cohorte, «+200 Atividades passo a passo» a R$10. Pasa la vara, pero quedó afuera porque no hay destino: el pack genérico ya lo clonó la red Rachel Bennett / Joacă și Învață («+500 actividades» a 5 € o 29,99 lei, ads de hoy) en IT, PT y RO.
- Lição Kids (715156778343037): 15/29, 41,8 d, pero todos los títulos son «Comenta: eu quero» y no hay oferta visible: verificar en la PC.
- Relatório Pronto (1448798631647585): ≥11/51, el más viejo de 8,9 d. Vende pareceres descriptivos de fin de año, en plena ola estacional (Segredos da Carla, Parecer Pronto y Sala Leve, todos de ≤ 6 d; hay apps de IA mezcladas). Re-medir el 2026-12-01.
- Na ponta do lápis (257470374109985): «Folhinhas de conceito» 7/7 a 66-155 d, y 38 «Kit sala» con personajes licenciados (Toy Story, Stitch, Mônica) creados ayer. No pasa, y los personajes no se pueden modelar.
- Alfabetizando (1314996251705083): 11/11 a 49 d, pero solo 2 fechas y ningún ad nuevo en 30 d: posible zombi.
- Prof. Jaci Recursos Pedagógicos (1129227410281432): 9/9 a 46,7 d, «🟢 ONLINE» por WA en USD, sin oferta visible.

### 🎯 Ebooks de apologética católica en PDF («Não seja um Católico de IBGE», «Resposta Católica») — Editora Arsenal Católico BR · `fe/biblia-mapeada` (operadores) · 2026-11-24 · sesión BR
- **Qué es:** libros digitales para que el católico de a pie sepa defender su fe: «Não seja um Católico de IBGE» y «Resposta Católica – aprenda a responder os ataques protestantes com clareza». Las sondas de copy dan `PDF` 20/20 y `frete` 0, así que es digital, no impreso. El precio no figura en el texto.
- **Por qué es ganador:** cohorte 7+/activos **14/20 en BR**, completa (re-conteo propio). Es escalonado en **5 fechas**: 25-09 (**59,7 d**), 06-10, 08-10, 27-10 y 06-11, con tandas nuevas el 18 y el 19-11 (operador vivo). Usa 2 creativos: «Católico de IBGE» ×15 (10 en cohorte) y «Resposta Católica» ×5 (4). La página es una «Editora», no una persona. Es un solo operador.
- **Qué hacer:** modelar el ángulo «el católico que no sabe responder» como pack PDF (apologética básica + respuestas a las 20 objeciones protestantes más comunes), con landing a 3-4× el piso. Destino sugerido **México** (validado): con ALL, `apologética católica` en MX/CO/AR/PE/CL no trae ningún ebook de apologética, solo un curso de teología con cara (Julia alves) y advertoriales («Si eres católico y tienes hijos»). Segunda opción **Italia**: `apologetica cattolica` trae solo una persona (Matteo Castagna) y advertoriales, ningún PDF.
- **Ads Library:** [BR · Arsenal Católico](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=710012945518350&search_type=page&media_type=all) · [59,7 d](https://www.facebook.com/ads/library/?id=1103483022404347) · [Resposta Católica 48,6 d](https://www.facebook.com/ads/library/?id=2285845418880091)
- **Landing:** embudo no verificado desde la nube (la API no da la URL): verificar en la PC el precio, cuántos libros trae y la escalera antes de decidir.
- Score 3/4 (longevidad 59,7 d en 5 fechas; duplicación ×15; hueco MX; volumen moderado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «52 Estudos Bíblicos Prontos» para hombres en PDF (uno por semana del año) — 52 Estudos Bíblicos para Homens BR · `fe/biblia-mapeada/pregacao-estudos-prontos` (operadores) · 2026-11-24 · sesión BR
- **Qué es:** 52 estudios bíblicos listos para usar, pensados para hombres (grupo de varones, célula, estudio personal): uno por semana del año. La sonda `PDF` da 29/29. El precio no figura en el texto.
- **Por qué es ganador:** cohorte 7+/activos **27/29 en BR**, completa (re-conteo propio). Arrancó el 07-11 (**17,3 d**) y escaló en **6 fechas** (07, 09, 10, 12, 13 y 15-11), con 2 ads nuevos el 20-11: tandas de 3-6, operador vivo. Es un solo creativo duplicado ×29. La página tiene nombre de producto, no de persona. **Ya lo clonó él mismo al español** («52 Estudios Bíblicos para Hombres», ~30 ads en MX·CO·AR·PE·CL·GT desde el 18-11): señal de que en BR le rinde.
- **Qué hacer:** modelar el formato «52 estudios listos, uno por semana» para un público acotado (hombres). Destino sugerido **Portugal** (validado): con ALL, `estudos bíblicos homens` en PT no trae a nadie con estudios para hombres, solo iglesias, un PDF de los 66 libros y embudos de WhatsApp. El hispano no: ya está el clon del propio operador. Después se clona por público (mujeres, parejas, jóvenes).
- **Ads Library:** [BR · 52 Estudos](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1365624093309422&search_type=page&media_type=all) · [17,3 d](https://www.facebook.com/ads/library/?id=1129563206363990) · [clon en español](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1516399538213219&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (la API no da la URL): verificar en la PC el precio, el formato de cada estudio y si hay bonos.
- Score 2/4 (duplicación ×29 en 6 fechas; hueco PT; longevidad solo 17 d; volumen moderado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-24)**
- Fé Adventista (1364603320075996): 26/35, 25,9 d, 3 fechas, título único «BAIXE AGORA!». Sondas: `sermões` 35/35 y `PDF` 0, así que vende sermones listos en un formato no confirmado. Pasa la vara y quedó afuera por el tope de 2: candidato del próximo C.
- Facilitaê Digital (1171932599334530): ≥38/60 en 7 fechas (USD), un catálogo de moldes PDF a R$3,99-5,90. La cohorte está repartida y ningún SKU llega a 10.
- Biblioteca do Corte (1273210592538710): ≥42/50, 65 d, 8 fechas, pero el título es solo «⭐ 4.9/5.0» y el producto no se ve: verificar en la PC.
- Revistinhas Lucrativas (948495681689857): 20/20 a 74,6 d, pero sin ads nuevos en 27 d: va camino a zombi.
- Mariane da Silva (845386025334212): ≥43/90 y con ads de hoy: revivió, ya no es posible zombi.
- Bajaron de la vara: Professora Giovanna Maria 5/19 (tarjeta del 23-11) y Tia Juliana 9/24. Clube do Devocional relanzó todo (0/19, «Cantata de Natal Pronta» por WA).

### 🎯 «Aprenda a memorizar a Bíblia»: método/curso grabado para memorizar la Biblia — Bíblia Memorização BR · `fe/biblia-mapeada` · 2026-11-23 (tarde) · sesión BR
- **Qué es:** un método para memorizar la Biblia («de um jeito fácil»). Las sondas de copy dan `método` 46/57 y `curso` 43/57, con `PDF`, `ebook`, `aplicativo`, `aulas` y `ao vivo` en 0: pinta mini-curso grabado. El precio no está en el texto; vende por «Saiba mais» → landing.
- **Por qué es ganador:** cohorte 7+/activos **42/50 en BR** (57 est.; tope de 50 = piso; re-conteo propio). Arrancó el 01-10 (**53 d**, 7 ads siguen vivos), escaló con 35 ads el 11-11 y sumó 8 el 17-11: 3 fechas, operador vivo. Es un solo creativo duplicado ×43. La página tiene nombre de producto, no de persona. Es un solo operador en BR.
- **Qué hacer:** modelar el método («memorizá un versículo por día en 5 minutos») como mini-curso grabado + PDF de tarjetas. Destino sugerido **México** (validado): con ALL, `memorizar la Biblia` y `memorizar versículos` en MX/CO/AR/PE/CL no traen ningún especialista, solo granjas y advertoriales. Segunda opción **Portugal** (sin especialista en `memorizar a bíblia`). Italia no: ya hay un clon de esta semana («Memorizza la Bibbia – Il Codice Biblico», cuenta en BRL).
- **Ads Library:** [BR · Bíblia Memorização](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=566901007033163&search_type=page&media_type=all) · [53 d](https://www.facebook.com/ads/library/?id=1620998576228747) · [tanda 11-11](https://www.facebook.com/ads/library/?id=1607556290517748)
- **Landing:** embudo no verificado desde la nube (la API no da la URL): verificar en la PC el formato, el precio y si hay cara antes de decidir.
- Score 2/4 (volumen 42 en 3 fechas; longevidad 53 d; producto y precio n/e; embudo n/e) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «Bíblia explicada» en PDF a R$12,90 por WhatsApp, «paga después de recibir» — Conexão Diária BR · `fe/biblia-mapeada` · 2026-11-23 (tarde) · sesión BR
- **Qué es:** la Biblia explicada libro por libro en PDF, a **R$12,90-15,90** (piso, del título del ad). Se entrega primero por WhatsApp y se paga después de recibir.
- **Por qué es ganador:** cohorte 7+/activos **21/21 en BR**, completa (re-conteo propio). Es escalonado en **8 fechas**: 09-09 (**75 d**), 11, 13, 18, 22, 23 y 24-09, y 30-10. Sin tandas en noviembre: vivo pero sin acelerar. Las sondas de copy dan `bíblia` 21/21, `PDF` 20 y `explicada` 20. La página es una marca, no una persona. Es un solo operador.
- **Qué hacer:** arbitraje de embudo + mercado: el mismo PDF con el gancho «recibilo primero, pagá después», o con landing a 3-4× el piso. Destino sugerido **Rumania** (validado), en versión de 66 libros: con ALL, `Biblia explicată` en RO/MD solo trae a Biblia 73 (versión católica de 73 libros, desde el 21-11). **La ventana se cierra rápido:** el hispano está saturado de clones brasileños (Isabel Martínez a US$6,90, Martha Silva), Italia se llenó en 4 días (Biblia 73, Bibbia in Chiaro, Bibbia Chiara, Amanda Silva «La Mappa della Bibbia» a 19,90 €) y Portugal ya tiene a Jornada da Palavra.
- **Ads Library:** [BR · Conexão Diária](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1188729467664138&search_type=page&media_type=all) · [75 d, R$12,90](https://www.facebook.com/ads/library/?id=2092939224929461) · [R$15,90](https://www.facebook.com/ads/library/?id=1112701941190847)
- **Landing:** WA, ficha reconstruida: vende la Biblia explicada en PDF · precio dicho R$12,90-15,90 (piso) · pago contra entrega por WhatsApp · no se sabe: páginas, bonos, escalera ni cuántos pagan después de recibir.
- Score 3/4 (longevidad 75 d en 8 fechas; precio en copy; volumen moderado; embudo n/e) · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-23, tarde)**
- Arsenal Católico (710012945518350): 14/20, 59 d, 7 fechas, ebooks de apologética católica («Não seja um Católico de IBGE»). Pasa la vara y quedó afuera por el tope de 2: candidato de la próxima corrida.
- 52 Estudos Bíblicos para Homens (1365624093309422): 29/32, 8 fechas, pero el ad más viejo tiene 16 d. Re-medir el 2026-11-30.
- Fé Adventista (1364603320075996): 26/32 desde el 29-10, «BAIXE AGORA!» (sermones). El producto no está confirmado: verificar en la PC.
- Bíbliateca Mapeada (145732585284487): ≥14/54, el más viejo de 9 d, y 30 ads nuevos hoy. El producto sigue tapado por «BÔNUS LIBERADO!». Re-medir el 2026-11-30.
- Roberta Perez (153517974517313) ≥42/50 (194 est.) + Roberto Freitas 7/45: advertorial «Se você tem filhos, leia isto» en USD, el mismo molde que Linkia (PT), Marco Rossi (IT) y Samuel Ortega (hispano). Persona inventada, producto invisible: verificar en la PC.
- Re-cazar ~03-12: João – Livros Digitais (1086305591238947) 0/27 «O mapa da Bíblia, 66 livros em 66 páginas», Amanda Freitas 1/38 (diario de oración por WA), Pastor's Sermon Library 0/16, Materiaiscatolicos.com.br 0/50 (254 est.).

### 🎯 «Dinâmicas bíblicas» en PDF a R$10 para escuela dominical / ministerio infantil — Professora Giovanna Maria BR · `educacao/atividades-prontas-professores/datas-e-escola-dominical` · 2026-11-23 · sesión BR
- **Qué es:** un PDF de dinámicas bíblicas para chicos (escuela dominical, culto infantil), a **R$10** (piso, del título del ad). Se compra comentando «EU QUERO» y llega por DM automático.
- **Por qué es ganador:** cohorte 7+/activos **11/22 en BR**, sin tope (re-conteo propio). Es **un solo creativo duplicado ×22** con tandas escalonadas: 08-10 (**46 d**), 13-10, 23-10, 06-11 ×3 y 15-11 ×5, más tandas del 18 y 20-11 (5 fechas en cohorte, operador vivo). Las sondas de copy dan `PDF`, `dinâmicas` y `bíblicas` en 22/22, y `meu` 0 (no habla en primera persona). La página es «Professora» + nombre: **mirar la cara en la PC**. Es un solo operador.
- **Qué hacer:** arbitraje de embudo + mercado: el mismo pack («+100 dinâmicas bíblicas listas para usar») con landing y checkout, a 3-4× (≈ 7-9 €). Destino sugerido **Portugal** (validado): con ALL, `dinâmicas bíblicas` en PT solo trae clones brasileños **en español** (Hijos del Rey, Sofía Ramírez, Universo del Saber, Escuela Dominical Creativa), nadie en portugués europeo. Segunda opción **Italia** como «dinamiche per il catechismo»: Prima la Storia y Edulabs son testers de una semana. El hispano no: está saturado de clones brasileños. Ángulo: «la clase del domingo lista en 5 minutos, sin improvisar».
- **Ads Library:** [BR · Professora Giovanna Maria](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1055696140970465&search_type=page&media_type=all) · [46 d](https://www.facebook.com/ads/library/?id=2299288417504610) · [41 d](https://www.facebook.com/ads/library/?id=1101905922814937)
- **Landing:** no hay: cierra por comentario y DM. Ficha reconstruida: vende un PDF de dinámicas bíblicas infantiles · precio dicho R$10 (piso) · no se sabe: cuántas dinámicas trae, bonos, garantía ni escalera.
- Score 2/4 (duplicación ×22; longevidad 46 d escalonada; volumen justo en la vara; embudo n/e) · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Kits de presentación de Navidad para la escuela (guion, jogral, canciones y bonequinhos en PDF) — Alfabeteca ABC BR · `educacao/atividades-prontas-professores/datas-e-escola-dominical` · 2026-11-23 · sesión BR
- **Qué es:** kits en PDF para que la maestra arme el acto de Navidad: «Kit Apresentação Nasceu Jesus», «Natal Iluminado», «Toca, Sininho!», «Jogral A História do Natal», «Bonequinhos de Natal» y un «Combo 3 Kits». El precio no figura en el texto; cierra por comentario «EU QUERO» → DM.
- **Por qué es ganador:** cohorte 7+/activos **11/30 en BR**, sin tope (re-conteo propio). Es escalonado en **8 fechas**: 19-10 (**34 d**), 21-10, 27-10, 30-10, 31-10, 02-11, 04-11 y 12-11, y hay tandas nuevas del 18 al 22-11 (operador vivo, acelerando hacia la fecha). Las sondas de copy dan `PDF` en 30/30 y `natal` en 25/30 (8 de los 11 en cohorte). La página es una marca, no una persona. Hay un segundo operador débil con el mismo molde: Rebeca Inés – Fácil Painéis, 2/7.
- **Qué hacer:** modelar el molde, no la fecha: «el acto escolar listo» (guion + jogral + canciones + personajes para imprimir), con landing a 3-4× el piso. Destino sugerido **México** (validado), como «festival navideño escolar listo»: con ALL, `festival navideño` en MX solo trae eventos, disfraces y tiendas, ningún kit digital. Después se clona por fecha (Día de las Madres, fin de curso, Independencia). Italia (`recita Natale`) ya tiene 2-3 testers (Silvia Moretti a 6,90 €, Maestra Elena, Schede Scatto). Ventana estacional: lanzar en días o dejarlo armado para noviembre de 2027.
- **Ads Library:** [BR · Alfabeteca ABC](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=101185633028753&search_type=page&media_type=all) · [34 d](https://www.facebook.com/ads/library/?id=1693716718947940) · [27 d](https://www.facebook.com/ads/library/?id=1826634201866675) · [combo nuevo](https://www.facebook.com/ads/library/?id=1114817771551375)
- **Landing:** no hay: cierra por comentario y DM. Ficha reconstruida: vende kits PDF de presentación navideña escolar · precio n/e · no se sabe: precio, qué trae cada kit, si hay audio de las canciones, ni la escalera.
- Score 2/4 (escalonamiento en 8 fechas; operador vivo; volumen justo en la vara; precio y embudo n/e) · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-23)**
- Estrelinha do Saber (779245358596900): ≥31/50 (tope), pero los títulos son «DE GRAÇA!» ×38 más «+50 Proyectos Biblicos» **en español** ×12 (46 d) desde una cuenta en BRL. Es un gancho gratis sin oferta visible: verificar en la PC.
- Kadosh Ministério Infantil (1012844268570892): 12/15, 48 d, 9 fechas. Vende «Calendário do Advento» y «Tótens grandes para decoração», y la sonda `PDF` da 0: pinta tienda física; verificar.
- Bíbliateca Mapeada (145732585284487): 17/81 «BÔNUS LIBERADO!», Biblia mapeada para adultos, fuera del nodo. Entra a la cola como nodo `fe/biblia-mapeada` (virgen).
- Pequenos com Propósito (1202885042918793): 8/13 «+100/150 Atividades Bíblicas», 46 d. Re-medir 2026-11-30.
- Tia Ceci (1140831552437520): ≥18/55, toda la cohorte de una sola fecha (16-11). Decoração Sem Complicação (1157534970781745): 10/11 con corte -03, painéis a R$5,99-10. Re-medir los dos el 2026-11-30.
- Ola de Natal sin cohorte (18-23/11): Pronto pra Imprimir 0/34, Tarefinhas Divertidas 0/23, Deus é Amor 0/20, Mariana Ferraz 0/14. Wesley Moreira 0/79 es marca personal (suscripción R$297/año).

BR 2026-11-22 (tarde): domingo de lint, sin caza ni tarjetas; nada cambió en la cola BR desde la mañana.

BR 2026-11-22: domingo de lint de la cola, sin caza ni tarjetas. Hay 36 tarjetas BR pendientes de revisión (la tabla «Revisiones» sigue vacía) y 9 re-mediciones BR vencidas pasaron al C del martes 24-11 (lista en `RAW/cazas-auto/2026-11-22-br-lint-cola.md`).

### 🎯 «Pasta Sanitária para <rubro>»: carpeta de documentos editables para la inspección sanitaria, clonada por tipo de negocio — Bruno Costa BR · `qualidade/kits-documentos-editaveis` · 2026-11-21 (tarde) · sesión BR
- **Qué es:** una carpeta digital con la documentación que pide la vigilancia sanitaria (POPs, manual de buenas prácticas, planillas de control), armada **por rubro**: CME, ILPI, ambulancia, sala de inyectables, veterinaria, estética, farmacia, panadería, restaurante, lácteos, guardería, condominio, podología y unos 30 más. Se vende como «Documentação Profissional Completa» con «certificado incluido + 6 bonos». El precio no se ve desde la nube.
- **Por qué es ganador:** cohorte 7+/activos **50/≥50 en BR** (172 estimados; re-conteo propio, los 50 visibles son todos cohorte). Son 44 del mismo molde, más 3 del gancho «certificado + 6 bônus» y 3 de POP para odontología. Es escalonado: 20 ads del 01-07 (**143 d**), 8 de 104-106 d, 10 de 60 d, y tandas de 15, 12 y 11 días. Son 7 fechas y hay tandas de noviembre, así que el operador está vivo. El nombre de página es una persona genérica; los títulos solo nombran el producto, sin «mentoria» ni primera persona. Hay un segundo operador con el mismo nombre de producto: Ester Caiafa, 34/≥50, 74 d. Casi todos sus títulos están vacíos y pinta a consultora, así que no se cuenta.
- **Qué hacer:** modelar el molde, no un rubro: «carpeta sanitaria lista para la inspección» por giro, en Word + PDF, a precio de impulso y con certificado + bonos. Destino sugerido **México** (validado), como «carpeta COFEPRIS / aviso de funcionamiento por giro» (consultorio, farmacia, estética, guardería, restaurante, panadería, veterinaria). Con ALL, `COFEPRIS documentos` dio gestores, abogados y SaaS más un solo tester («Consultorio al Día», 1/14), y `carpeta sanitaria` en MX/CO/PE/CL/AR dio 3-4 testers de 0-30 d: nadie clona por giro. Portugal ya no conviene: Clear Guides lanzó el 19-21/11 un «Dossier HACCP para Restaurante» a 17,90 € con el mismo gancho «certificado + 6 bónus» (ese es el precio de referencia). Italia está ocupada (`manuale HACCP`: 776 resultados con ALL). Ángulo: «llega la inspección: tenés todo en la carpeta» y «evitá la multa y la clausura».
- **Ads Library:** [BR · Bruno Costa](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=306101315929904&search_type=page&media_type=all) · los más viejos: [143 d ILPI](https://www.facebook.com/ads/library/?id=2840613426323665) · [143 d Ambulância](https://www.facebook.com/ads/library/?id=2778016075932123) · [143 d certificado + 6 bônus](https://www.facebook.com/ads/library/?id=1609778070486071) · [BR · Ester Caiafa](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=466547576553131&search_type=page&media_type=all)
- **Landing:** los ads no traen la URL. En Hotmart hay pastas sanitárias por rubro de otros vendedores, pero no se pudo ligar el ad a ninguna. Embudo no verificado desde la nube: **verificar en la PC** el checkout, el precio, qué trae la carpeta y que no haya una cara vendiendo.
- Score 2/4 (longevidad 143 d; duplicación por rubro, hasta ×5; volumen ≥47 del molde detrás del tope; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-21, tarde)**
- RH Performa (102841215847833): **21/21** con un solo SKU («KIT RH Performa: herramientas listas para estructurar tu RH»), ~121 d, pero en 2 fechas (22-07 y 11-11): no pasa el filtro de 3 fechas. Re-medir 2026-11-28.
- SabrinaMechise (689169284284330): «6 manuales + 20 documentos listos para editar», 29 en cohorte (58 d). Es una página de persona y tiene «Inscrição Aberta»: probable marca personal.
- DrthiagoNascimento (1225615893972259): «28 documentos editables para tu clínica de estética», **11/14**, pero el más viejo tiene 9 d y la página es «Dr» + nombre: mirar la cara en la PC.
- Docedentista (432219163846603): ≥28/59 (94 d), con títulos vacíos: desde la nube no se ve qué vende.
- Clear Guides (1311440805395222): fábrica multi-SKU que lanzó el 19-21/11 en PT e IT. Incluye el «Dossier HACCP» a 17,90 € y lectura infantil «60 storie in 30 tappe» a 17,90 €. Re-medir 2026-11-28.
- Lanzamientos sin cohorte, re-medir 2026-11-28: HOF em Ordem 0/38 (40+ documentos de HOF, R$ 47), Regularize Health 0/20 (684 POPs en Word), Psi.se 0/11 (Kit NR-01 con 250+ documentos), QMS Brasil 0/24.

### 🎯 «120 Mapas Visuais» para servidores y gestores municipales (un PDF por tema de gestión pública) — Ana Julia BR · huella `material didático` → `gestao-publica/mapas-visuais-servidores` · 2026-11-21 · sesión BR
- **Qué es:** packs en PDF de «120 mapas visuales» para funcionarios municipales, uno por tema: control público, controladoría, FUNDEB, enmiendas parlamentarias/«Emenda PIX», rendición de cuentas de OSCs, requerimientos del tribunal de cuentas, SUS, Conselho Tutelar y patrimonio público. Cada pack trae bonos y cuesta «a partir de R$ 12,90» (precio sacado del título del ad).
- **Por qué es ganador:** cohorte 7+/activos **16/41 en BR**, sin tope (re-conteo propio). Sin la línea «Escape Room Educativo», que roza el nicho excluido de misterio, quedan **13** del mismo molde: los más viejos tienen **20 d** (Controle Público Visual) y hay tandas vivas a 17, 11 y 7 días. Son ~9 fechas de creación y hay 25 ads de esta semana con temas nuevos (SUS, Conselho Tutelar, Patrimônio): el operador está vivo y escala el molde clonándolo por tema. La página usa un nombre de persona genérico, sin método propio. Es un solo operador.
- **Qué hacer:** modelar el molde, no un tema: «120 mapas visuales» por tema de gestión municipal, a precio de impulso. Destino sugerido **México**: con ALL, `mapas visuales municipio` dio 1 ad (un operador de derecho procesal) y `guía visual servidores públicos` solo ruido, así que nadie vende esto. Temas para México: cuenta pública/CONAC, Ley de Disciplina Financiera, Ramo 33/FAIS, transparencia, cabildo. De segundo, **Portugal**: `mapas visuais autarquias` dio 0 con ALL (SNC-AP, contratação pública). Ángulo: «Secretario, revisalo antes de firmar» y «saber qué hacer en cada situación sin pagar consultoría».
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1296281160245173&search_type=page&media_type=all) · los más viejos: [20 d](https://www.facebook.com/ads/library/?id=3628804610612530) · [19 d](https://www.facebook.com/ads/library/?id=1478547667493978) · [17 d](https://www.facebook.com/ads/library/?id=961965273282874)
- **Landing:** los ads no traen la URL. Embudo no verificado desde la nube: **verificar en la PC** antes de decidir (checkout, precio real, bonos, y que no haya una cara vendiendo).
- Score 2/4 (volumen 13-16 ≥ 10 y escalonado; hueco MX/PT; longevidad corta, 20 d; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-21)**
- Valéria Moura (129359930258750): **12/44** (12 d, 6 fechas), pero la cohorte mezcla 3 SKUs B2B: kit NSP de seguridad del paciente con «73 archivos editables», kit de gobernanza de IA y documentación de laboratorio. Ninguno llega a 10. Los hooks van en primera persona («Eu fingia que entendia»): mirar la cara en la PC. Re-medir 2026-11-28.
- Mariane da Silva (845386025334212): «+1000 Slides PPTX», **50/≥50** (79 est., 46 d), pero todo salió de 2 tandas del 18-19/10 y no hay ad nuevo en 30 días: **posible zombi**, no pasa a tarjeta. Verificar el snapshot en la PC.
- O Segredo da Alfabetização (1118563191337252): 10/10 a 113 d, pero son 3 fechas y ninguna en 30 días: posible zombi. Re-medir 2026-11-28.
- Enferya Resumos (117704771424540): 8/10 con un ad de 216 d, resúmenes de enfermería. Durable pero chico.
- EJ Editora (642249208963420): «el edital en 200 mapas» por concurso, 0/≥50 visibles (79 est.). Quedan 29 ads detrás del tope: re-medir cuando baje de 50.
- Lanzamientos sin cohorte, re-medir 2026-11-28: Visualiza Estudos 5/14 (atlas visuales en PDF a R$ 19,90), Espaço Astaxantina 0/≥50 (apostila de dulces), red «200 saberes dos nossos avós» (Nick Chad 0/21, más 2 páginas hermanas), Prof Gislaine 1/21 («todo por R$ 9,90»), Paulo Pintor 0/15.

### 🎯 «NutriPack»: resúmenes listos para estudiantes y profesionales de nutrición — Domine a Nutrição BR · `saude/cartoes-consulta-enfermagem/outras-carreiras` · 2026-11-20 (tarde) · sesión BR
- **Qué es:** un pack de e-books con resúmenes de la carrera de nutrición (nutrición funcional, metabolismo, patologías, evaluación nutricional, dietoterapia), vendido en Hotmart como «Domine a Nutrição: Material Didático para Estudantes e Profissionais». El precio no se pudo leer desde la nube. Ahora corre con una campaña «Black Perfeita: o maior desconto do ano».
- **Por qué es ganador:** cohorte 7+/activos **16/49 en BR** (sin tope; re-conteo propio). Es escalonado: siguen vivas tandas de **72 d** (09-09, 5 ads), 57-59 d (5), 50 d, 16 d y 10-11 d, más 35 ads nuevos del 16 al 20-11. Son 13 fechas distintas y hay ads de hoy, así que el operador está vivo. Es una página de marca, sin nombre de persona. Ningún otro operador vende con el nombre «NutriPack».
- **Qué hacer:** modelarlo tal cual: «resumos prontos de toda a faculdade de nutrição» en PDF, con bonos por materia. Destino sugerido **Portugal** (mismo idioma; `nutrição resumos` con ALL solo trae a Amo Resumos derramando desde BR y una academia de eventos) e **Italia** (`dispense nutrizione` con ALL: un máster ECM y un operador BR de logopedia testeando en BRL, ningún pack de estudiante). Ángulo: «toda la carrera resumida para aprobar y para consultar en el consultorio».
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=108554400704041&search_type=page&media_type=all) · los más viejos: [72 d](https://www.facebook.com/ads/library/?id=1403459641888107) · [72 d](https://www.facebook.com/ads/library/?id=1635504294965732) · [72 d](https://www.facebook.com/ads/library/?id=1610745503908426)
- **Landing:** el ad no trae la URL. Por búsqueda web: [Hotmart · Domine a Nutrição](https://hotmart.com/pt-br/marketplace/produtos/domine-a-nutricao-material-didatico-para-estudantes-e-profissionais/F105838859L) (formato e-books; precio, cantidad de materiales y bonos cargan con JS y no se leyeron). **Antes de decidir:** confirmar en la PC que el ad lleva a ese producto, el precio y que no hay cara en los creativos.
- Score 2/4 (longevidad 72 d, hueco PT/IT; volumen 16 < 50, duplicación no verificable) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API; producto Hotmart encontrado por WebSearch, no desde el ad).

**Señales del día BR (2026-11-20, tarde)**
- Guias e Apostilas (1326756047187372): **21/33** (51 d, 9 fechas), pero todos los títulos son «Clique em Ver detalhes» y la oferta no se ve desde la nube. Sale en medicina, anatomía, fisio, nutri, odonto y enfermería: verificar en la PC.
- Giu Campos (1165824919950245): **40/48** (29 d), WA/Messenger «Me chama!» sin oferta en el título y con nombre de persona: verificar en la PC.
- CognitivaMente (104772557623140): 11/22 «Estimulação Cognitiva». No se sabe si es para adultos/idosos o infantil (roza neurokids): verificar antes de tratarlo.
- Amo Resumos (109673104683776): sube a ≥19/51 (12/40 el 13-11), pero es un catálogo de manuales médicos (Nutrologia 7, menopausa 4) y ningún SKU llega a 10. Ya pauta en PT.
- Tia Juliana (1332936713226815), tarjeta del 14-11: 10/24. La tanda del 30-10 sigue viva y las 14 nuevas son «100 Cartões de **Radiologia**»: clona el formato a otra profesión.
- Farmácia Mapeada (105693778467803), tarjeta del 12-11: ≥33/134, con un SKU nuevo («Guia Prático da Dispensação de Controlados 2ª ed. 2026»). Mapa Concursos: 39 en los 50 visibles (~67 activos).
- Projeto Corpo Ativo (1197528780099375): 17/17 de una sola tanda del 09-11 (USD, título solo «⭐4.8/5.0»), en «cuidadores idosos material»: re-medir 2026-11-27. Testers de 0-7 d en UTI/medicación (Nexmed, Camila Furtado, Enfa Ka, Dicas do Dia): re-medir 2026-11-30.

### 🎯 Pack de +150 «revistinhas» editables para niños a R$10 — Arquivos que encantam BR · operadores BR (modo C) · 2026-11-20 · sesión BR
- **Qué es:** un pack de más de 150 «revistinhas» editables: libritos infantiles de actividades y para colorear, que se personalizan e imprimen (en BR se venden como recuerdo o «lembrancinha» de cumpleaños). Cuesta **R$10**. Los ads nuevos cierran con «comentá "eu quero" y te lo mando» (de comentario a DM).
- **Por qué es ganador:** cohorte 7+/activos **13/24 en BR**. Los 13 de la cohorte son «🚨Apenas R$10🚨» y la sonda `revistinhas` sobre la página los devuelve a todos (15 activos), así que el producto es este. El ad más viejo tiene **35,8 días** y hay una tanda viva de 9 ads a ~30 días y otra a 21. Son 8 fechas de creación, con ads nuevos el 14, 18 y 20-11: operador vivo. La página es de marca, sin persona, y la sonda `autismo` da 0 con ALL (no es neurokids). En BR el molde es viejo: Revistinhas Lucrativas y Revistinha Lucrativa lo venden como «renda extra» desde agosto.
- **Qué hacer:** modelarlo como «+150 livrinhos de atividades personalizáveis» (PDF/Canva editable con el nombre del niño) a EUR 4-6, más un upsell de temas (Navidad, cumpleaños por personaje genérico). Destino sugerido **Portugal**: `revistinhas editáveis` da 0 con ALL y `livros de atividades personalizados` da 10, todos imprentas y eventos físicos. En MX el ángulo «imprimibles de fiesta» ya lo corre Imprime y Crea (USD); en IT hay un tester BR (Katie McDow, BRL) con el producto sin ver.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=216603914872916&search_type=page&media_type=all) · el más viejo: [35,8 d](https://www.facebook.com/ads/library/?id=1673455084516172) · típico: [30 d](https://www.facebook.com/ads/library/?id=1692483525800854) · con el producto en el título: [3 d](https://www.facebook.com/ads/library/?id=1411132814125733)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL; los ads nuevos piden comentar para recibir el link). **Antes de decidir:** abrir el snapshot y confirmar que el entregable es un archivo editable (PDF/Canva) y no un impreso, y que los personajes no son de marca registrada.
- Score 3/4 (longevidad 36 d, duplicación del título ×13, hueco en PT; volumen 24 < 50) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API; producto por sonda `search_terms` sobre la página).

**Señales del día BR (2026-11-20)**
- ComportaMente (479332898595798), tarjeta del 14-11: **40/41** (Kit NR-1 16/16 + escala 5x2 18/19), con precio de Black Friday hasta el 30-11.
- Ana Beatriz (500613633701984): baja a 26/41 (≥48/50 el 17-11). Sigue la duda de la persona: verificar en la PC.
- Diagramação Express (1350262598172109), tarjeta del 16-11: sube a **42/48** («Passo a passo simples» ×48). Sigue sin saberse si es PDF o servicio.
- NeuroKit Clínico: la hermana (883009701566343) ya tiene **FR 23/33 y ES 16/28**, así que FR y ES están tomados. TI em Mapas: ES 35/35, AR 19/19, MX 19/19, así que el hispano está cerrado.
- Essência viva (1436395682884516): BR 33/36. Prueba en español desde el 28-10 (AR 4, MX 4, ES 7 con ALL), todavía sin cohorte.
- Creartool (325627053956826): 21/30. Abrió el 19-11 «Planeje seu mistério antes do capítulo 1», un planner para escribir una novela (herramienta de escritura, no el nicho excluido).
- Cozinhanoprato (1143346648872228): 14/14, sin ads nuevos desde el 20-10 → posible zombi. Mestre da Madeira y Mamãe que fez: 0 con ALL en BR.
- Facilitaê Digital (1171932599334530): ≥43/50, pero son ~8 SKUs de ~5 ads cada uno y ninguna oferta suelta llega a 10.

### 🎯 Secuencias didácticas listas sobre libros infantiles (PDF para maestras) — Notebook da Profª BR · `educacao/atividades-prontas-professores/alfabetizacao` · 2026-11-19 (tarde) · sesión BR
- **Qué es:** «sequências didáticas» listas, cada una sobre un libro infantil conocido: «O Piquenique do Gildo», «O Pequeno Príncipe Preto», «O Natal do Carteiro», «Na Loja do José Tem», más un «Projeto Correio de Natal». Son para maestras de alfabetización. El link va a una ficha de tienda propia («SD … - Notebook da Prof»). La API no muestra el precio: n/e.
- **Por qué es ganador:** cohorte 7+/activos **12/12 en BR** (vistos todos). El ad más viejo tiene **95 días** (16-08) y hay tandas vivas a 94, 40 (5 ads del 10-10) y 16-17 días (Navidad). Son 5 fechas de creación y el último ad nuevo es del 03-11: el operador está vivo. Un solo operador. Hay otra página con el mismo formato, sala.interativa (9/9), pero sin ads nuevos desde hace un año.
- **Qué hacer:** modelar el formato «una secuencia por libro» como PDF (lectura guiada, fichas, escritura, proyecto de aula) a EUR 5-9 cada una, con un combo de temporada (Navidad) como upsell. Destino sugerido **Italia** («percorso didattico sull'albo illustrato»): `albo illustrato attività` con ALL da 211 ads, todos de maestras con cara y librerías, y ningún pack sin cara. **México** después (`secuencia didáctica cuento` con ALL = 12, nadie con volumen). Usar libros de dominio público o solo la actividad, sin reproducir el texto del libro.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=125996334592649&search_type=page&media_type=all) · el más viejo: [95 d](https://www.facebook.com/ads/library/?id=959518957174542) · típico: [40 d](https://www.facebook.com/ads/library/?id=1641889177478694)
- **Landing:** embudo no verificado desde la nube (la API no trae la URL; el título apunta a una ficha de tienda). **Antes de decidir:** abrir el snapshot y ver si vende una profesora con cara (la página se llama «Profª»: riesgo de marca personal) y cuánto cuesta cada secuencia.
- Score 2/4 (longevidad 95 d y hueco en IT; volumen 12 < 50; duplicación sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API; copy por sondas `search_terms`: `sequência didática` y `alfabetização` en 8 de 12).

**Señales del día BR (2026-11-19, tarde)**
- Alfabetização Fácil (511728418697833): 12/12 en BR, ad de 147 d, 8 fechas, último ad nuevo del 28-10. Son actividades y juegos para que los padres enseñen a leer y escribir («⭐ 14.480 Avaliações»). Pasa la vara, pero 3 de los 12 ads nombran autismo, TDAH y dislexia (roza neurokids), y en el destino ya hay clones: IT (Imparo a Leggere Giocando, Giulia Romano), RO («Învață-l să citească acasă», mismo molde) y PT. No va como tarjeta: decidir en la PC.
- Atividades fonicas (960591340479506): 10/10, pero todo del 06-07/03 y ni un ad en 30 días: posible zombi.
- Atividades infantil (265589206630616, operador): ≥16/127 (destapada con sondas), ad más viejo de 30 d, crea ads a diario; producto «80 frases» sin ver y cierra por mensajes.
- Pais e filhos (673085592562946) 9/16 y Método Glúteos Brasilenos (110018661823764) 2/25 usan el mismo gancho «+20.000 famílias»: probablemente es un solo operador, y no se suman.
- En silábicas y caligrafía todos los fantasmas son de 0-5 d (Passo Prático R$19,90, Lápis Mágico R$12,90, Ler Brincando, Núcleo da Pedagogia), por la ola de Black Friday y Navidad. Caligrafía cursiva la domina una persona (Prof. Bruna Ferraz, ≥50 ads de 18-19/11). Re-medir 2026-12-03.
- EJA/adultos en BR: solo apps gratis de arbitraje y escuelas; no hay infoproducto.

### 🎯 Curso de carpintería para principiantes + apostila, por WhatsApp — Ricardo Artesanato BR · `oficios/moldes-marcenaria-pdf/marceneiro-iniciante` · 2026-11-19 · sesión BR
- **Qué es:** curso de marcenaria para iniciantes con apostila y projetos, que se sigue «pelo celular». Cierra por WhatsApp («Chama no whats»). El copy trae el precio en R$, pero la API no deja leer el monto (precio n/e). No hay sede, cupos ni envío: es digital.
- **Por qué es ganador:** cohorte 7+/activos **≥44/~224 en BR** (piso: la API solo muestra los 50 más nuevos, y 44 de esos ya pasan los 7 días). Escalonado: sigue prendido un ad de **101 días** y hay tandas vivas a 98, 83, 76, 71, 69, 33, 27, 15, 14 y 8 días. El último ad nuevo es del 13-11. Un solo operador.
- **Qué hacer:** modelarlo como «Carpintería desde cero con el celular»: mini-curso grabado + apostila PDF + 30 proyectos con medidas, con landing a USD 12-17 (WA → landing). Destino sugerido **Rumania**: `curs tâmplărie` con ALL da hueco (solo un makerspace gratis y presencial). No ir al hispano: ahí ya hay cursos con persona (Muebleando, Carpintería Para No Carpinteros).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=913699531818972&search_type=page&media_type=all) · el más viejo: [101 d](https://www.facebook.com/ads/library/?id=1427154622558454) · típico: [8 d](https://www.facebook.com/ads/library/?id=1450236909803235)
- **Landing:** WA: oferta reconstruida con sondas de palabras sobre el copy (marcenaria, curso, apostila, projetos, celular, iniciantes, R$; da cero en presencial, vagas, frete y pdf). **Antes de decidir:** abrir el snapshot y ver si hay una cara vendiendo («Ricardo» es nombre de persona) y el monto del precio. La cuenta paga en USD.
- Score 2/4 (longevidad 101 d, hueco en RO; volumen > 50 sin demostrar, duplicación sin ver) · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API; copy por sondas `search_terms`).

### 🎯 PDF de proyectos con sobras de madera y palets para fabricar y vender — Manual da Sobra Lucrativa BR · `oficios/moldes-marcenaria-pdf/paletes` · 2026-11-19 · sesión BR
- **Qué es:** un PDF de proyectos para hacer con sobras de madera y palets y venderlos. Cierra por WhatsApp («CONVERSE CONOSCO»). Solo 6 ads traen precio en R$ (monto no legible): precio n/e.
- **Por qué es ganador:** cohorte 7+/activos **47/54 en BR** (vi 50 de 54). Hay tandas vivas a **51, 50, 49, 48, 46, 41 y 28 días**, y una nueva del 17-11: son 9 fechas de creación, con un operador vivo. Página fantasma, sin persona en el nombre. Hay una hermana, Segredo da Sobra Lucrativa (6/9), que no se suma.
- **Qué hacer:** modelar el ángulo, no el pack genérico: «60 proyectos con retazos que se venden en ferias», con hoja de costos y precio de venta sugerido por pieza, en PDF a EUR 7-9. Destino sugerido **Alemania**: los testers de esta semana venden «Holzprojekte mit Bauplan» y nadie usa el ángulo de reventa. Ojo, la ventana se cierra: el ángulo «retazos/sobras» ya corre en el hispano, IT y PT, y la ola de packs de madera tiene ads de 0-7 días en 7 países.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1413790768477215&search_type=page&media_type=all) · el más viejo: [51 d](https://www.facebook.com/ads/library/?id=1123642000190243) · típico: [45 d](https://www.facebook.com/ads/library/?id=1329241469233749)
- **Landing:** WA: oferta reconstruida con sondas de palabras sobre el copy (madeira, projetos, sobras, vender, paletes y pdf en 51 de 54; da cero en curso, apostila y grátis). **Antes de decidir:** abrir el snapshot y ver el precio y si es PDF o la oferta de un taller.
- Score 1/4 (longevidad 51 d; volumen 47 < 50; hueco ✘; duplicación sin ver) · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API; copy por sondas `search_terms`).

**Señales del día BR (2026-11-19)**
- Biblioteca do Corte (1273210592538710): 25 en cohorte de 50 vistos (72 activos), archivos para corte láser; joven (más viejo ~13 d). Producto y precio sin ver. Re-medir 2026-11-26.
- Tesouro dos Mestres (1116389191564368): 8/32 a ~31 d, título «4,9/5», probable pack de projetos de marcenaria.
- Maison Solutions (1197117933493198): 12/12 «+82 Moldes de Natal em Madeira», todo de una sola fecha (30-10): posible tanda única; estacional.
- Mestre da Madeira (1240001732528839, tarjeta del 11-11): 0 activos y 0 con ALL en BR; página borrada o page_id cambiado.
- Ola global de «packs de proyectos de madera» (DE, IT, FR, PL, RO, PT, hispano), todos con ads de 0-7 d: el pack genérico ya no tiene hueco; hay que diferenciar por ángulo.

### 🎯 Papelería de casamiento editable en Canva (invitaciones, combo de 5 piezas) — Canva Para Noivas BR · `design-digital/packs-stories-templates/festa-papelaria-editavel` · 2026-11-18 (tarde) · sesión BR
- **Qué es:** plantillas de papelería de boda para que la novia las edite en Canva desde el celular: invitaciones (incluidas «convites digitais interativos»), y el resto de la papelería «todo combinando». Precios en los títulos: invitación digital R$47, «Combo Black: 5 produtos» R$127.
- **Por qué es ganador:** cohorte 7+/activos **36/47 en BR** (vistos todos, sin tope). Corre desde junio (ad más viejo de **149 días**) y renueva cada semana: más de 15 fechas de creación, con ads nuevos hoy. El combo de Black Friday ya tiene 15/15 a 8 días. Es una página de marca, sin persona en el nombre, y un solo operador. Ojo: es ticket medio (R$47-127), no R$10.
- **Qué hacer:** modelar el «kit de papelería de boda en Canva» (invitación digital animada + save the date + menú + carteles de mesa + agradecimientos) a EUR 15-19, con el combo completo como upsell. Destino sugerido **Italia**: `partecipazioni matrimonio canva` con ALL da 4 ads en IT/PT (Bloom.designlab, de agosto), hueco. **Portugal** va tal cual por el idioma. México después: ahí ya hay 3 testers en USD (Pack de Plantillas, Mega Plantillas Digitales, Creativa Pack Studio).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=663864766819174&search_type=page&media_type=all) · creativo más viejo: [149 d](https://www.facebook.com/ads/library/?id=1672079437333623) · combo: [8 d](https://www.facebook.com/ads/library/?id=1912450886748021)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** abrir el snapshot y ver si hay una cara (diseñadora) vendiendo, qué entrega (link de plantilla de Canva) y el precio real.
- Score 3/4 (volumen 36, longevidad 149 d con renovación semanal, hueco en IT/PT; falla el ticket bajo: R$47-127) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Kit de fiesta imprimible a R$3,99 + «20 mil topos de bolo» a R$1,49 — Pack sublimação BR · `design-digital/packs-stories-templates/festa-papelaria-editavel` · 2026-11-18 (tarde) · sesión BR
- **Qué es:** packs gigantes de archivos para imprimir y armar fiestas en casa: «Kit Festa na Mesa a partir de R$3,99» (moldes de cajitas, toppers y decoración de mesa) y «20 Mil Topos de Bolo por R$1,49». También rota «+3.000 Moldes de Festas por R$3,99». Es el molde de «pack enorme a precio ridículo» (mismo que Templates - Pack de artes).
- **Por qué es ganador:** cohorte 7+/activos **22/29 en BR** (vistos todos). Dos ofertas pasan los 10 por sí solas: **Kit Festa na Mesa 10/10** (tandas del 08-11 y 11-11) y **Topos de Bolo 10/10**, con 3 ads de **91 días** y 2 de 79 que siguen vivos. 8 fechas de creación y ads nuevos hoy. Creció desde la huella del 11-11 (5/23). Página de marca, sin persona, un solo operador.
- **Qué hacer:** modelar tal cual: «mega kit de fiestas para imprimir» (temas infantiles + toppers de torta) a EUR 3-5 como front de bajo ticket, con order bump de topos de bolo y upsell de temas extra. Destino sugerido **Italia y Portugal**: `kit festa stampabile` con ALL solo trae a Gratitud Para Tu Vida («Kit Festa Magica», tandas de febrero-marzo ya apagadas), hoy no hay nadie. El hispano está ocupado (DecoraKit, Fiesta de Revista, Papel y Fiesta plantillas MX, Kit Fiesta Mágica…).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=288216651031190&search_type=page&media_type=all) · topos más viejo: [91 d](https://www.facebook.com/ads/library/?id=1579502953724620) · kit festa: [10 d](https://www.facebook.com/ads/library/?id=4724295871131874)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** abrir el snapshot y confirmar que es descarga (no kit impreso), el upsell detrás de los R$3,99 y si los temas infantiles usan personajes con licencia (no modelable así).
- Score 3/4 (volumen 22, dos SKU con 10 c/u, 91 d; falla el hueco hispano: el destino es IT/PT) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-18, tarde)**
- Carla Figurinhas (973418882530327): ≥42/57 en BR, 10 fechas, ad más viejo 99 d, pero cobra en USD, los títulos vienen vacíos y el nombre es de persona: oferta y cara sin ver, verificar en la PC.
- THCFY Digital (1064145613459214): 12/23, «Pack Premium de Figurinhas para Stories» R$4,99 (~85 d); mismo molde que Templates - Pack de artes (tarjeta del 11-11).
- Camomila Criativa (1084641051723281): 12/16, cardápios editáveis para confeitaria, título «5.0/5.0 (+105 Avaliações)»: producto sin ver; re-medir 2026-11-25.
- Designer Gráfico, renombrada «King Hero Global Artes» (646621685191029): 32/33, pero 32 ads de julio de 2025 en 2 fechas y el nuevo vende otra cosa: posible zombi o página revendida.
- Fazendo a Nossa Festa (441512225926135): 12/12 a 15 d, «topos de bolo personalizados em minutos»: puede ser app; verificar.
- Packs Profissionais (460694420464881): 248 activos estimados con los 50 visibles de < 7 d (cohorte detrás del tope); re-medir 2026-11-25.

### 🎯 Calendário escolar 2027 y grade de horários en Excel para coordinación — Na Sala da Prô BR · `educacao/gestao-escolar-planilhas` · 2026-11-18 · sesión BR
- **Qué es:** planillas de Excel y plantillas de Canva para coordinadoras y directoras de escuela. Lo que más corre: «Calendário Escolar 2027 em Excel» (cuenta los días lectivos y se arma con las fechas de cada escuela) y «Grade de horários» (eligés la materia y aparece el profesor, ves quién está libre en cada hora, sale lista para imprimir). Alrededor: Jornal da Equipe 2027 en Canva, paneles de Navidad, Agenda Digital da Coordenação. Cobra en BRL; el precio no se ve.
- **Por qué es ganador:** cohorte 7+/activos **≥43/50 en BR**, sobre unos 68 estimados (es un piso). Dos ofertas pasan la vara solas: **grade de horários 14/14** (02-03/11, 15 d) y **calendário 2027 10/10** (26-27/10, 22 d); ninguna tanda perdió un ad. Tiene 8 fechas de creación y sube ads nuevos cada semana. Es una página de marca, sin persona, y un solo operador. Ojo: también empuja un «Clube» en Black Friday; puede que los SKU sueltos sean la puerta a una membresía.
- **Qué hacer:** modelar el «kit de la coordinación escolar 2027» (calendario escolar en Excel con días hábiles + horario de profesores + agenda de coordinación) a USD 9-12, con un upsell de plantillas Canva para comunicados. Destino sugerido **Argentina y Chile**: el año escolar va de marzo a diciembre, igual que en Brasil, así que el calendario 2027 se vende ahora. **México** después, en junio-julio, porque su ciclo arranca en agosto. El molde está vacío en el hispano: `calendario escolar excel` con ALL da 1 ad (un SaaS) en MX/CO/AR/PE/CL, y Na Sala da Prô tiene 0 fuera de Brasil.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=108550775468031&search_type=page&media_type=all) · calendario más viejo: [22 d](https://www.facebook.com/ads/library/?id=1481814197203363) · grade: [15 d](https://www.facebook.com/ads/library/?id=1329330845891371)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** abrir el snapshot y ver el precio de cada planilla y si lo que se vende de verdad es el «Clube».
- Score 3/4 (volumen ≥43, dos SKU con ≥10 cada uno, hueco hispano confirmado con ALL; falla la longevidad: 22 d) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Capelinhas de Nossa Senhora para imprimir y armar — Caeli - Editora Católica BR · `fe/capelinhas-imprimir` · 2026-11-18 · sesión BR
- **Qué es:** «capelinhas», pequeños oratorios de papel de la Virgen para imprimir y armar en casa, en variantes por advocación (Nossa Senhora das Graças, Aparecida, Santa Teresinha, «3 Devoções Marianas»). Los títulos dicen «BAIXE AGORA», o sea que es un descargable. Cobra en BRL; el precio no se ve.
- **Por qué es ganador:** cohorte 7+/activos **36/46 en BR** (los 46 vistos). La tanda del 28-10 sigue entera: **18 ads, 20,7 días**. Después vinieron tandas el 01-11 (5), 09-11 (12), 12-11 (6) y 17-11 (4), así que el operador está vivo y escala. «BAIXE AGORA AS CAPELINHAS DE NOSSA SENHORA DAS GRAÇAS» se repite 24 veces. Es una página de marca («Editora Católica»), sin persona, y un solo operador.
- **Qué hacer:** modelar tal cual: pack de capillitas/oratorios de la Virgen en PDF para imprimir y armar, con 10-20 advocaciones y un bono de oraciones, a USD 5-7. Destino sugerido **México**, que está validado y es el mercado mariano más grande; alternativa **Polonia**. Ojo, la ventana se está cerrando: en el hispano ya hay testers de 0-2 días, *Capillas de Nuestra Señora* («120 Capillitas de la Virgen María», USD) y Fabíola Verreti (BRL). En Italia y Portugal corren *Little Big Scientist* (7 d) y *What Would Jesus Do?* (3 d). Ninguno tiene cohorte todavía: hay que entrar antes del 8 de diciembre (Inmaculada) y el 12 (Guadalupe).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1111029515430471&search_type=page&media_type=all) · creativo más viejo: [20,7 d](https://www.facebook.com/ads/library/?id=2137708410471551) · tester MX: [Capillas de Nuestra Señora](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1365797309960134&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** abrir el snapshot y confirmar que es un PDF y no un kit impreso que se manda por correo, y cuánto cuesta.
- Score 3/4 (volumen 36, duplicación ×24, 5 tandas escalonadas; falla el hueco: ya hay testers en el hispano y en IT) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-18)**
- Facilitaê Digital (1171932599334530): 28/≥50 (62 est.) con 11 fechas, pero es un catálogo de PDFs a R$3,99-5,90 (geleias de banho, velas, Vila de Natal de papel) y ninguna oferta suelta llega a 10.
- Biblioteca do Corte (1273210592538710): 25/≥50 (72 est.), todos los títulos son «⭐ 4.9/5.0» y el nicho no se ve por API: verificar en la PC.
- Packs para Empreendedoras (108230422168514): 15/23 (el 11-11 tenía 9/24), packs de Canva por profesión (nutri, vet, contabilidad, advogados). Crece: re-medir 2026-11-25.
- Pack para Empreendedores (307180532467124): 12/26, kits imprimibles para terapeutas (chakras R$49,90, masoterapia), pero repartidos en varios SKU.
- Seu Clube do Agro (1216416161562086): 9/28, «Hidroponia Fácil Sem Bomba» ×22, 36 d. Falta saber si es un PDF o un kit físico.
- Citius (1516912008579966): 22/47 en sondeo, pero es curso o membresía con «inscrições abertas até 22/11»: queda afuera por Filtro C.

### 🎯 «Caderno do acadêmico de <carrera>»: cuaderno digital por carrera universitaria — Notion Estudos BR · `produtividade/planner-rotina-estudos/universitario` · 2026-11-17 (tarde) · sesión BR
- **Qué es:** un cuaderno o plantilla digital armado para cada carrera universitaria. Los títulos son del tipo «ESTUDANTES DE PSICOLOGIA — CADERNO DO ACADÊMICO DE PSICOLOGIA». Por el nombre de la página, parece una plantilla de Notion, pero no está confirmado. Se cobra en BRL y el precio no se ve.
- **Por qué es ganador:** cohorte 7+/activos **≥50 en BR**, sobre unos 247 activos estimados (es un piso). Contado tanda por tanda: Terapia Ocupacional 10/10 (12,9 d), Gastronomia 10/10 (11,1 d), Física 10/10 (8,9 d), Psicologia 10/10 y Educação Física 10/10 (7,8-7,9 d). Hoy corren 5 carreras más que todavía no llegan a los 7 días. Cada carrera tiene 10 ads con el mismo título y ninguna tanda perdió un ad. Es una página de marca, sin persona, y un solo operador. **Ojo:** la página arrancó hace unos 13 días, así que es una escala rápida, no una longevidad probada.
- **Qué hacer:** modelar el «cuaderno del universitario» por carrera, en plantilla de Notion más PDF imprimible, a EUR/USD 7-9. Conviene abrir con las carreras de salud y humanas y sumar una carrera nueva por tanda, como hace él. Destino sugerido **Portugal**, que va tal cual porque es el mismo idioma, y después **México**. En el hispano el molde está vacío: `plantilla Notion estudiantes` da 4 ads con ALL y Notion Estudos tiene 0 fuera de Brasil.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=128822573650748&search_type=page&media_type=all) · tanda más vieja: [Terapia Ocupacional, 12,9 d](https://www.facebook.com/ads/library/?id=1851606812546576) · [Gastronomia, 11 d](https://www.facebook.com/ads/library/?id=2210848403123692)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** abrir el snapshot y confirmar si es una plantilla de Notion, un PDF o una suscripción, y cuánto cuesta.
- Score 3/4 (volumen ≥50, duplicación ×10 por tanda, hueco en PT/hispano; falla la longevidad: 13 d) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-17, tarde)**
- Planner Lovers (128972030308501), tarjeta EN del 09-11: en Brasil también está **44/44**, con 10 fechas y un ad de 93 días («Seu Semestre Organizado em 1 Clique» ×8, cobrado en USD). Ya corre en AR/ES/MX, así que el hispano está ocupado.
- Daily Routine Club (671948206009244), tarjeta del 09-11: **17/22**, con 8 fechas y un ad de 42 días. «Sua rotina tá uma bagunça?» se repite 18 veces. Sigue vivo y creciendo.
- Moldes & Artes Digitais (125664903959736): 6/9, con «Planner Prosperar» y «Planner Financeiro». Renueva creativos cada ~30 días desde el 19-09 (59 d).
- Guia dos Desorganizados (1468944306295036): 3/10. «Guia de Organização para Pessoas Extremamente Desorganizadas» ya tiene 4 fechas en 9 días: re-medir 2026-11-24.
- Cohortes invisibles: eleja.se («Planner'27», unos 260 estimados) y Notion Estudos (por página solo se ven las tandas de hoy). Lanzamientos sin cohorte: Papeliê 0/10 (planner familiar), Planilhas Fáceis 0/9, Cursos Digitais Prontos 0/14 y Rota ENEM 0/3.

### 🎯 «Apostila Completa + Aplicativo de Questões» para concursos — Trilha do Estudo BR · `concursos/material-estudo/por-avatar-professor-saude` · 2026-11-17 · sesión BR
- **Qué es:** una apostila completa de concurso público que viene con una app de preguntas («Apostila Completa + Aplicativo de Questões»; también corre «Aplicativo de Estudos»). Se cobra en USD y el precio no se ve por API. Duda abierta: ¿el núcleo es la apostila en PDF con la app de regalo, o una suscripción a la app?
- **Por qué es ganador:** cohorte 7+/activos **50/50 en BR**, sobre los 50 devueltos (es un piso: hay 61 estimados). Crece de una medición a la otra: ≥40 el 10-11, ≥40 el 13-11, ≥50 hoy. Tiene 14 fechas de creación entre el 28-09 y el 10-11, y el ad más viejo lleva **49,5 días**. **43 de los 50 en cohorte repiten el mismo título.** Es una página de marca, sin nombre de persona, y un solo operador.
- **Qué hacer:** si es PDF, modelarlo para España como «temario resumido + banco de tests» de una oposición puntual (Correos, auxiliar administrativo, celador) a EUR 9-15. Si en la PC resulta ser una APP: pasarlo a PDF con tests imprimibles, más un Excel de autocorrección. Destino sugerido **ES**; AR no tiene un mercado de concursos parecido. En `temario oposiciones test` (ES) el tope lo ocupan academias y OpositaTest, y ya entró **Opo Lumio**, que paga en BRL y corre oposiciones de ADIF: un operador brasileño probando el molde en España.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=641390105728644&search_type=page&media_type=all) · creativo más viejo: [49 d](https://www.facebook.com/ads/library/?id=2294195771328510) · tester en ES: [Opo Lumio](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1287418131132351&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** abrir el snapshot y confirmar si se cobra un PDF o una suscripción, y cuánto.
- Score 2/4 (longevidad 49 d, duplicación ×43) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «+200 Ferramentas Práticas» / «Kit Completo» para terapeutas — Caixa do Terapeuta BR · `esoterismo/radiestesia-mapas` · 2026-11-17 · sesión BR
- **Qué es:** un kit descargable de más de 200 herramientas prácticas para terapeutas, del tipo fichas, dinámicas y recursos de sesión («Baixe Agora +200 Ferramentas Práticas», «Acesse Agora seu Kit Completo»). Se cobra en BRL y el precio no se ve. Desde el 12-11 la página también empuja un «Sistema de Numerologia Automática», que es probable planilla o software: eso no se trae.
- **Por qué es ganador:** cohorte 7+/activos **23 en BR**, sobre los 50 devueltos (es un piso: hay 82 estimados). Es el mismo número que el 16-11, o sea que sostiene. Hay dos tandas que siguen enteras: la del 07-10 (11 ads, **40 días**) y la del 21-10 (12 ads). Cada tanda tiene un solo título, repetido 11-12 veces. Es una página de marca, sin nombre de persona, y un solo operador.
- **Qué hacer:** modelar «kit de +200 recursos para terapeutas» (fichas imprimibles, dinámicas y guías de sesión) en PDF a USD 7-10, con un upsell de kit temático. Destino sugerido **AR**, después ES. Ojo, la ventana se está cerrando: en el hispano ya corren testers brasileños de este molde, de 0-1 días, cobrando en BRL. Son Luciana Ramos («+200 RECURSOS PARA TERAPEUTAS»), Lúcia Garcia (recursos para adolescentes) y Lucía Dias Lopez (Kit de Reiki).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=469875186209972&search_type=page&media_type=all) · creativo más viejo: [40 d](https://www.facebook.com/ads/library/?id=2215114689385623) · tester hispano: [Luciana Ramos](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=515910701613917&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** ver en la PC qué trae el kit (¿terapia holística o psicología?) y el precio, y confirmar que no sea una membresía.
- Score 2/4 (longevidad 40 d, duplicación por tanda) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-17)**
- Ana Beatriz (500613633701984): **≥48/50** en BR (68 estimados), ad más viejo de 50 días, en USD, con «LUCRE COM MEUS MOLDES» y moldes + videoaula. Es lo más fuerte de los operadores, pero tiene nombre de persona y habla en primera persona: verificar en la PC si hay cara antes de tarjetearla.
- ComportaMente (479332898595798), tarjeta del 14-11: pasa de 15/16 a **41/49**. «5x2 na Prática» tiene 13 en cohorte, el Kit NR-1 15 y «Novembro Azul» 9.
- TI em Mapas (1171375182736345), tarjeta del 12-11: la versión en español ya tiene **19/40** en AR/ES/MX (desde el 29-10), así que el destino hispano está ocupado.
- Essência viva (1436395682884516), tarjeta del 16-11: lanzó hoy «Kit Radiestesia en la Práctica» en AR/ES/MX (4 ads, 0 en cohorte). En BR está 14/37.
- Ponto Certo App (1037269729466043), tarjeta del 13-11: crece de 7/21 a 17/25. El avental tiene 11 en cohorte, el chinelo 3 y el cesto baleia 3.
- Farmácia Mapeada (105693778467803): el SKU nuevo «Guia Prático da Dispensação de Controlados 2026» ya tiene ~15 en cohorte, pero es normativa Anvisa, específica de Brasil.
- Arquivos que encantam (216603914872916): 13/20, y por fin se ve qué vende: «+150 Revistinhas Editáveis por R$10» (los ads con el producto en el título tienen < 7 días).
- Embudos WA sin oferta en el título: Receitas Emagrecedoras ≥23/50, Saúde em Forma ≥20/50 y Criativizando 27/38. No pasan el test del copy.
- Brinca e Aprende 10/39: los 10 son de un solo día (09-11) y la tanda anterior se apagó, así que rota y no acumula. Edufisicavisual baja de 26 a 13 y Tia Juliana de 11 a 3. Mamãe que fez desapareció (0 con ALL). Pequenos Leitores sigue apagada.
- Cohortes invisibles: los 50 devueltos son todos de esta semana, así que no se puede medir la cohorte en Atividades infantil (278 estimados), Lacuna Concursos (76), Marcelomapas (126, SKU nuevo «Oficial de Justiça TJSP R$97»), Sr. SMS (641) y Prof. Mariana Oliveira (123, de nuevo en USD).

### 🎯 «Passo a passo simples» para diagramar tu propio libro — Diagramação Express BR · `escrita-criativa/autopublicacao` · 2026-11-16 (tarde) · sesión BR
- **Qué es:** por el nombre de la página, un paso a paso para que el autor diagrame solo su libro (para Amazon o imprenta). Puede ser guía, mini-curso grabado o plantillas. El producto y el precio **no se ven por API**: todos los ads llevan el mismo título, «Passo a passo simples» (BRL).
- **Por qué es ganador:** cohorte 7+/activos **22/44 en BR** (vistos los 44). Son dos tandas de 11 ads (08-11 y 09-11, de 8 a 9 días) que siguen todas vivas, y después tandas nuevas el 10 y el 11-11: 4 fechas y el operador vivo. Página de marca, sin nombre de persona, un solo operador. Es joven: la cohorte más vieja tiene 8 días.
- **Qué hacer:** si en la PC se confirma que vende el método y no el servicio, modelar «diagramá tu libro para Amazon KDP en una tarde» (guía PDF + plantillas de Word/Canva) a USD 9-12. Destino sugerido **ES**, después AR: en el control hispano (`estructuras narrativas`, `escribir novela`, `crear personajes`) nadie vende autopublicación. Volver a medir el 2026-11-23 para ver si la cohorte aguanta.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1350262598172109&search_type=page&media_type=all) · creativos más viejos: [08-11](https://www.facebook.com/ads/library/?id=1459481796113257) · [08-11 (2)](https://www.facebook.com/ads/library/?id=29175687838782812)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL y la marca no aparece en la web). **Antes de decidir:** abrir el snapshot y ver si es un PDF o curso o un servicio de diagramación hecho por ellos (el servicio no se trae), y el precio.
- Score 0/4 (cohorte de 8 días, una sola creatividad) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-16, tarde)**
- Creartool (325627053956826), tarjeta del 09-11: 21/21, todos con «10 Estruturas Narrativas» (el más viejo, del 01-06). Los SKU nuevos («30 Estruturas», arquetipos, «101 fatos») ya no tienen ads activos y el último ad es del 18-10.
- Livingbooksbr (109699682175872): 12/30 por entrega, en un lanzamiento con cuenta regresiva («Vendas abertas», «É hoje!»). El producto no se ve, probablemente un curso: verificar en la PC.
- Narralab (1392023417322143) corre «¿Molde equivocado para tu historia?» en el hispano, 2/2 a 15 días (USD): un tester del molde de Creartool en el destino.
- Casa Folha (38/58 en «escrever») y Escrita Criativa (lanzamiento «2ª aula») son cursos con autora estrella o por lanzamiento: no se traen.
- Autor.ia (11/15, USD) escribe el libro con IA: es SaaS o servicio, no se trae. Meu Livro Pronto, 8/8 a 76 días por «R$ 97»: probable servicio, verificar.
- Guion, personajes/mundos, fanfic y plantillas de escritor no tienen cohorte en BR: son escuelas, RPG y spam de webnovel.

### 🎯 «Kit Radiestesia na Prática · 60 gráficos em PDF» — Essência viva BR · `esoterismo/radiestesia-mapas` · 2026-11-16 · sesión BR
- **Qué es:** un kit de 60 gráficos de radiestesia en PDF para imprimir y usar con el péndulo en las sesiones, a **R$27**. Hay una versión mayor, «Kit Atendimento Completo», a R$47, y hoy empezó a probar un SKU nuevo («Mesa de Reconexão com Vidas Passadas · método em PDF»). El público es la terapeuta que ya tiene el péndulo y no tiene el material.
- **Por qué es ganador:** cohorte 7+/activos **13/38 en BR** (vistos los 38, sin tope). Tiene 3 ads de **40,7 días** (06-10) con el título «⭐⭐⭐⭐⭐ 4.83/5», 8 ads de 20 días (27-10) y tandas nuevas todos los días entre el 12 y el 15-11: 8 fechas y el operador vivo. Es una página de marca, sin cara en el nombre, y un solo operador. Los ángulos que sobreviven son «Imprima hoje. Atenda amanhã.» y «Você já tem o pêndulo. Falta o material.».
- **Qué hacer:** modelar «carpeta de gráficos de radiestesia para tus sesiones» en PDF a USD 7-9, con un upsell de «kit de atención completo» (fichas de consultante, informe para la clienta). Destino sugerido **ES**, después AR. Ojo, la ventana se está cerrando: el mismo operador ya corre «Kit Radiestesia en la Práctica» en español (7 ads en el hispano con ALL), y esta semana aparecieron testers de 1-2 días (EnergiaAfla, Código de Luz, FIT Planner). Esto encaja con el ángulo que la tarjeta ES de Regarte (14-11) dejó propuesto: péndulo más tablas imprimibles.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1436395682884516&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=ES&view_all_page_id=1436395682884516&search_type=page&media_type=all) · creativos más viejos: [40 d](https://www.facebook.com/ads/library/?id=1382484153619420) · [20 d «Você já tem o pêndulo»](https://www.facebook.com/ads/library/?id=1134012069159171)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). Antes de decidir hay que ver en la PC que el checkout cobre R$27 por un PDF y qué trae el kit de R$47.
- Score 1/4 (duplicación por título; el hueco hispano ya tiene testers) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «Mesas & Gráficos 2026» (ebook de mesas radiónicas y gráficos) — Sama Terapias BR · `esoterismo/radiestesia-mapas` · 2026-11-16 · sesión BR
- **Qué es:** un ebook o pack de mesas radiónicas y gráficos para terapeutas holísticos. Ahora corre la versión de Black Friday («Mesas & Gráficos 2026»). La misma página vende también algo con inscripción («Clique em saiba mais e inscreva-se!»), que puede ser un curso. El precio no se ve (BRL).
- **Por qué es ganador:** volumen y longevidad: **37 en cohorte de 50 devueltos (piso; 58 estimados) en BR**. Por título, la cohorte se reparte así: «Oferta por tempo limitado» 25 (20 de la tanda del 08-11 y 5 de **79 días**), «garanta seu ebook» 5 (52-77 días) y «inscreva-se» 7 (hasta **79,5 días**). Hay unas 11 fechas y el operador está vivo. Es una página de marca, sin nombre de persona, y un solo operador.
- **Qué hacer:** si en la PC se confirma que la oferta grande es el ebook, modelar «mesas radiónicas listas para imprimir + manual de activación» en PDF a USD 9-12. Destino sugerido **ES**, después AR. En el hispano Sama no corre (0 con ALL) y en `mesa radiónica` solo hay un operador con algo de cohorte (Ámate Conscientemente, mesa + manual, 9-25 días); el resto son centros y cursos.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=370972230119772&search_type=page&media_type=all) · creativos más viejos: [79 d (oferta)](https://www.facebook.com/ads/library/?id=1060627956611446) · [77 d (ebook)](https://www.facebook.com/ads/library/?id=2076195966316912)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). **Antes de decidir:** ver qué vende «Oferta por tempo limitado», el precio, si «inscreva-se» es un curso en vivo (eso no se trae) y que no haya una terapeuta con cara en los creativos.
- Score 2/4 (longevidad 45+, hueco hispano) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La cohorte es un piso: la API corta en 50.

**Señales del día BR (2026-11-16)**
- Fe Alves (105784057830847): ≥34 en cohorte con la sonda «Grimório» (79 d, 216 activos est.), pero el nombre es de persona y mezcla el «Grimório Proibido» R$39,90 con amarres y pareja («Doce Obsessão», «Método Anti-Separação»): no va como tarjeta.
- Caixa do Terapeuta (469875186209972): ≥23/≥50 (82 est.), «+200 Ferramentas Práticas» para terapeutas y «Sistema de Numerologia Automática»; ese sistema corre además en 3 páginas nuevas sin cohorte (Reescrevendo seu Caminho, Coleção Terapêutica Premium, la versión en español): re-medir 2026-11-23.
- Guia do Tarot (1280118968507279) 17/17 a 114 d y Mapa Astral (689639197570424) 10/10 a 108 d, pero ninguno con ads en 30 días: posibles zombis.
- Radiestesia Terapêutica (100428381926033): lanzamiento «Pendulado Friday» el 18-11 con 273 activos est., todos nuevos; re-medir 2026-11-25.
- Mirra Mattos (1264875876874665) 21/27 a 182 d con «Tarot do zero R$49»: marca personal (Tarot Livre®), no se trae.
- Campo Vibracional sigue sin cohorte (0/≥50, ningún ad de más de 6 días): re-medir 2026-11-21 sigue en pie.

BR 2026-11-15 (tarde): domingo de lint, nada que pase la vara; no se barrió nada (re-chequeo del lint de la mañana, sin cambios).

BR 2026-11-15: domingo de lint de la cola, sin caza ni tarjetas. Hay 19 tarjetas BR pendientes de revisión y 8 operadores que solo se pueden verificar en la PC (lista en `RAW/cazas-auto/2026-11-15-br-lint-cola.md`).

### 🎯 «Kit NR-1 pronto para usar» (riesgos psicosociales) — ComportaMente BR · `seguranca-trabalho/cartilhas-sst/nr1-psicossocial` · 2026-11-14 (tarde) · sesión BR
- **Qué es:** un kit listo para cumplir la NR-1 nueva de Brasil, la que desde 2026 obliga a las empresas a evaluar los riesgos psicosociales dentro del PGR. Por el nombre de la página apunta a psicólogos y RR. HH. Los 16 ads tienen un solo título, así que es una sola oferta. El precio no se ve en los ads (moneda BRL).
- **Por qué es ganador:** cohorte 7+/activos **15/16 en BR** (vistos todos, sin tope). La primera tanda es de 12 ads del 23-10 (**22 días**) y siguen vivos todos; después lanzó 3 el 28-10 y 1 el 11-11. Hay 3 fechas y el operador está vivo. Página de marca, un solo operador. Es regulación nueva, así que la demanda es reciente. En el subnicho asoman clones (Vivendo de Psicologia, Cláudia Russo «Kit NR1», Gestão de SST na Prática), todos de menos de 7 días.
- **Qué hacer:** modelar «kit de evaluación de riesgos psicosociales listo para usar»: cuestionario, matriz de riesgos, informe y plan de acción editables, a USD 9-15. Destino sugerido **ES**, donde la evaluación psicosocial ya es obligatoria por la ley de prevención de riesgos laborales (adaptarlo a ese método), después AR. En el hispano está casi vacío: `riesgos psicosociales kit` da 2 ads en ES/AR, uno es un tester BR en español de hace 2 días (Seguridad Industrial Pro), y ComportaMente da 0 en AR/ES/MX con ALL.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=479332898595798&search_type=page&media_type=all) · creativos más viejos: [22 d](https://www.facebook.com/ads/library/?id=1834175684253111) · [22 d](https://www.facebook.com/ads/library/?id=1158666846839195)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). Antes de decidir hay que ver en la PC el precio, si es un kit descargable o una consultoría o software, y que no haya una psicóloga con cara vendiendo en los creativos.
- Score 2/4 (duplicación por título, hueco hispano) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «Combo SR. SMS — Segurança do Trabalho 2026» (documentos y treinamentos de SST) — Sr. SMS BR · `seguranca-trabalho/cartilhas-sst/documentos-planilhas` · 2026-11-14 (tarde) · sesión BR
- **Qué es:** un combo de material para técnicos de seguridad del trabajo: modelos de PGR y AEP, gestión de SST, cartillas y treinamentos. La oferta de Black Friday es «10 Produtos de SST» con acceso vitalicio. Uno de los productos se llama «IA de Segurança do Trabalho — Especialista em NR-01», que puede ser un asistente y no un archivo. El precio no se ve (moneda de la cuenta USD).
- **Por qué es ganador:** volumen enorme: **619 activos estimados en BR**. Con la sonda `Black Friday` sobre la página conté **36 en cohorte de 50 devueltos (piso; 143 estimados)**, tandas del 04-11 y 05-11. Otro subagente sumó **≥74 en cohorte** entre varias sondas, con un ad de PGR de **54 días** (20-09). Hay más de 7 fechas y ads nuevos todos los días: el operador está vivo y escalando. «Sr. SMS» es un personaje, no un nombre de persona; un solo operador.
- **Qué hacer:** modelar un «combo del técnico en higiene y seguridad»: modelos editables (relevamiento de riesgos, permisos de trabajo, checklists de inspección, capacitaciones en PowerPoint), a USD 9-15 con upsell del combo completo. Destino sugerido **AR** (técnicos y licenciados en Higiene y Seguridad, adaptado a la normativa local), después ES (técnicos de prevención). En el hispano no hay nadie: `seguridad higiene plantillas` en AR/ES da 15 ads de escuelas y consultoras, y Sr. SMS da 0 en AR/ES/MX con ALL.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=134265803944064&search_type=page&media_type=all) · creativos: [54 d (PGR)](https://www.facebook.com/ads/library/?id=1392827052428869) · [10 d (combo)](https://www.facebook.com/ads/library/?id=1316276687246997)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL y muchos tienen el título vacío). Antes de decidir hay que ver en la PC el precio, qué trae el combo, si la «IA» es una suscripción y si hay cara en los creativos.
- Score 2/4 (volumen, hueco hispano) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La cohorte es un piso: la API corta en 50.

**Señales del día BR (2026-11-14, tarde)**
- SST Online Gold (155956234265597): 13/17 en BR (37 d, 3 fechas), títulos «Acesso Imediato» y «Comente "Eu Quero" que te envio» (comentario → DM): el producto no se ve; mirar en la PC.
- Escola da Prevenção (663744763723231): 14/18 (8 fechas) pero vende un pendrive de SST con envío (físico) y «365 DDS» de R$97 a R$47: ver en la PC si hay versión digital.
- Grupoisesmt (111072448532138): 18/28, «+115 cursos de SST prontos, fature com sua marca» (reventa de cursos, 2 fechas); no es bajo ticket.
- Mundo do Aço (1306672945868585) 8/8, «100 DDS Visuais» para limpieza y facilities, y Segurança dos Trabalhos (184703358066141) 8/8, «Drive SST +100 mil arquivos» (R$25, ad de 479 d): a 2 de la vara, re-medir el 21-11.
- Fernanda Ribeiro (844848748719291): «As 38 NRs por R$11,99» 8/8 (8 d) dentro de una página multinicho (≥29/≥50); nombre de persona.
- SSTreta (450774674794986): slides de NRs + «1.000 DDS», 6/6 de una sola fecha (13-06) sin ads nuevos: posible zombi.
- Ola de esta semana con cohorte 0: PS Serviços de SST 0/30 (slides de las 38 NRs), Vibe Digital 0/15, Ederson Deda 0/8 (APR y PT en Word), Camila R (NR-17, dentro de 281 multinicho), Ricardo Montenegro (+490 slides), Mapeou Tudo (36 mapas de NRs R$12,90): re-medir el 21-11.

### 🎯 «100 Cartões de Enfermagem para consultar em 3 segundos» — Tia Juliana BR · `saude/cartoes-consulta-enfermagem` · 2026-11-14 · sesión BR
- **Qué es:** 100 tarjetas de consulta rápida para enfermería (fichas de bolsillo en PDF para el turno: medicación, valores, procedimientos). El título se repite en los 35 ads, así que es una sola oferta. El precio no se ve en los ads (moneda BRL).
- **Por qué es ganador:** cohorte 7+/activos **11/35 en BR** (vistos todos, sin tope). La primera tanda es del 30-10: **10 ads a 15 días** siguen vivos todos, más 1 del 07-11. Después lanzó 5 el 11-11, 2 el 12-11, 10 el 13-11 y 7 hoy, o sea que está escalando la misma oferta. Hay 7 fechas de inicio y el operador está vivo. La página tiene nombre de apodo («Tia Juliana»), no de autoridad; un solo operador.
- **Qué hacer:** modelar tal cual: «100 fichas de enfermería para consultar en 3 segundos», PDF imprimible y para el celular, a USD 5-7. Ángulo: «la respuesta en el turno, sin buscar en el libro». Destino sugerido **AR** (escuelas de enfermería y turnos largos), después ES (adaptando nombres de fármacos). En el hispano hay un solo tester: Doctor PDF («100 fichas de consulta rápida», MXN) con 1/6 en AR y ES, el mismo molde todavía sin cohorte. La ventana está abierta pero alguien ya entró.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1332936713226815&search_type=page&media_type=all) · creativos más viejos: [15 d](https://www.facebook.com/ads/library/?id=1670969617766162) · [15 d](https://www.facebook.com/ads/library/?id=1002861112872161) · tester hispano: [Doctor PDF AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=114914206902993&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). Antes de decidir hay que ver en la PC el precio, si es PDF o tarjetas impresas y que no haya una cara de enfermera vendiendo en los creativos.
- Score 2/4 (duplicación por título, hueco hispano) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Joven (15 d): conviene re-medirlo el 21-11.

**Señales del día BR (2026-11-14)**
- Mariana Fonseca (948970524969940): 12/37 en BR (16 d, 7 fechas), todos «✅BAIXE AGORA» y 33 de 37 mencionan «apostila»; no se ve qué apostila vende y la página lleva nombre de persona: mirar en la PC.
- Mundo da pedagogia (1039269859262453): 10/25 pero mezclado; la oferta más fuerte es «Consciência Negra sem perder tempo!» con 8 en cohorte (estacional, vence el 20-11).
- Sinapse Visual (1312003592005982): «Oratória em Mapas» 7/39 (USD) más mapas de Navidad y de Transpetro; misma familia que TI em Mapas: re-medir el 21-11.
- Mais Você (133188449874410): 7/23 con ads de 99 días, todos «CHAME AGORA NO ZAP!» sin oferta visible; lanzó hoy 16 de «1000 Adesivos».
- Riscos para Bordar (396283016894466): riscos de bordado, 7/16 con títulos de prueba social («+1000 vendas», «4.9/5»); a 3 de la vara: re-medir el 21-11.
- Sr. SMS (134265803944064): combo de seguridad del trabajo (PGR, AEP, cartilla), ≥4 en cohorte con 613 activos estimados, en USD; cohorte detrás del tope, no se sabe si es plantilla o software.
- Ola de esta semana con cohorte 0: Campo Vibracional 0/32 (radiestesia), Ana dias 0/24 (300 simulados SARESP R$10), Alan Projetos 0/16 (100 casas R$10), Lucro Na Mesa 0/10 (R$37), Sabrina Paiva 0/7 (300 planillas de obra R$37): re-medir el 21-11.

### 🎯 «Molde do Avental Japonês Viral em PDF» + videoaula — Ponto Certo App BR · `costura/moldes-pdf-br/casa-avental-mesa-posta` · 2026-11-13 (tarde) · sesión BR
- **Qué es:** el molde en PDF del delantal japonés (el cruzado, sin botones ni lazos), con una videoaula de costura. Los títulos muestran entre 748 y 848 reseñas en estrellas. El precio no se ve en los ads. La página también probó otros moldes sueltos esta semana: Cesto Baleia y Chinelo de Tecido.
- **Por qué es ganador:** cohorte 7+/activos **10/24 en BR** (vistos todos), y los 10 son del delantal. El ad más viejo tiene **113,6 días**. Las tandas son del 23-07, 25-07, 23-08, 24-09, 03-10 y 06-11, y no apaga lo viejo. Hay 11 fechas de creación y 14 ads nuevos en la última semana, así que el operador está vivo. Es una página de marca, sin persona, y un solo operador.
- **Qué hacer:** modelar «molde del delantal japonés en PDF + video paso a paso», en talles, a USD 5-7, con el ángulo «cosé tu delantal en una tarde y vendelo». Destino sugerido **AR**, después ES. En el hispano está vacío: `molde delantal` da 8 ads en AR/ES/MX/CO, casi todo ruido. En `moldes costura` solo entran testers brasileños y latinos en USD, todos con menos de 4 días.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1037269729466043&search_type=page&media_type=all) · creativos más viejos: [114 d](https://www.facebook.com/ads/library/?id=1337414954780602) · [111 d](https://www.facebook.com/ads/library/?id=1340572048291672)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). Antes de decidir hay que ver en la PC el precio, qué trae la videoaula y si el «App» del nombre es una suscripción en vez de un PDF.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). El 11-11 estaba en 9/22: entró a la vara con el ad del 06-11.

### 🎯 Proyectos de costura (naninha de ursinho, boneco de neve) «Por Apenas R$17,00» — Mamãe que fez BR · `costura/moldes-pdf-br/infantil-bebe-bonecas` · 2026-11-13 (tarde) · sesión BR
- **Qué es:** proyectos de costura en formato digital para mamás: «Projeto Naninha de Ursinho» (el muñeco de apego del bebé) y ahora «Projeto Boneco de Neve» para Navidad, a **R$ 17** según el título. No se ve si es solo el molde o molde más video.
- **Por qué es ganador:** cohorte 7+/activos **11/17 en BR** (vistos todos): 7 ads de «Por Apenas R$17,00» (01-11 al 04-11) y 4 de la naninha (05/06-11). El ad más viejo tiene **11,8 días**. Hay 8 fechas de creación y lanza un SKU nuevo por semana. Es una página fantasma y un solo operador.
- **Qué hacer:** modelar «muñeco de apego / naninha en PDF + paso a paso» a USD 5-7, con un proyecto estacional por mes (Navidad ya). Destino sugerido **ES**, donde el «doudou» es conocido, después AR. No se midió competencia de este proyecto en español.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1104742249386376&search_type=page&media_type=all) · creativos más viejos: [12 d](https://www.facebook.com/ads/library/?id=1067310256353522) · [12 d](https://www.facebook.com/ads/library/?id=1743437906733139)
- **Landing:** embudo no verificado desde la nube (los ads no traen URL). Antes de decidir hay que ver en la PC qué incluye el proyecto y que no haya una cara en los creativos.
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Es joven: conviene re-medirlo el 20-11 antes de producir.

**Señales del día BR (2026-11-13, tarde)**
- Ana Beatriz (500613633701984): **≥30/≥50** en BR (66 est.), moldes infantiles y de babador + curso («MOLDES+VIDEOAULA», «LUCRE COM MEUS MOLDES»), USD, ad de 47-56 días. Es lo más fuerte del nodo, pero la página es un nombre de persona y el copy va en primera persona: verificar en la PC si hay cara antes de tarjetearla.
- Silvia Mello (1147193731812287): ≥30/164 en BR con «Clique em saiba mais», 29 días; aparece por mesa posta y ropita, pero el producto no se ve. Verificar en la PC.
- Boracosturar (631200920077769): 11/24, pero los 11 son un solo creativo («Pague 2 e Leve 3 Moldes»): tienda de moldes sueltos desde R$2,50, 50 días.
- Raquel Barros (1271130002749095) 10/17 y Carolina Vieira Moldes (1335926382943346) 10/10: los dos justo en el piso, con el producto invisible; Carolina en USD con «Últimas unidades!» (¿físico?).
- Cerca de la vara: Costura com Jéssica Lais 9/10 (necessaires, persona), Pixelverso 9/10 («4,8/5», ¿pet?), Avila Moldes 8/12 (moldes PDF por pieza, 52 días). Re-medir 2026-11-20.
- En el hispano los moldes de costura ya tienen testers sin cohorte: Angela Moldes, Isabela Costurera, Patrones en PDF («+120 patrones infantiles»), Thaise Costura (BRL, «recíbelo primero y paga después»).

### 🎯 Mapas visuales de cinesiología para educación física — Edufisicavisual BR · `mapas-visuais-r10/saude` · 2026-11-13 · sesión BR
- **Qué es:** material visual (mapas) de cinesiología para estudiantes y profes de educación física. Es la única oferta de la página: los 29 ads activos mencionan «cinesiologia» en el texto. Los títulos son solo estrellas («⭐⭐⭐⭐⭐ 4.9/5») y el precio no se ve en los ads; desde el 05-11 la cuenta paga en USD (antes en BRL).
- **Por qué es ganador:** cohorte 7+/activos **26/29 en BR** (vistos todos). El ad más viejo tiene **12,7 días** y hay 4 fechas de creación (31-10 ×16, 05-11 ×5, 06-11 ×5, 10-11 ×3): de la primera tanda siguen vivos los 16. Es una página fantasma (marca «Edufisicavisual», sin persona) y un solo operador. El 12-11 estaba en 21/29; lo marcamos para re-medir y pasó la vara antes de la fecha.
- **Qué hacer:** modelar «cinesiología / anatomía del movimiento en mapas» en PDF a USD 7-10, para el profe de educación física y el estudiante del profesorado (no para kinesiólogos: ese ángulo ya está lleno). Destino sugerido **AR**, después ES. Ojo: en el hispano ya hay testers brasileños de esta semana con 0-2 días: Kine de Bolsillo («300 mapas de kinesiología», $12.900 ARS), Sofia Martins y Laura Menezes («+150 mapas de anatomía»), CMDigital, Luna Celeste, Camila González. En educación física hay pocos: Simplifica Educación Física («+60 mapas de periodización», ad de 27 días) y Lucia Ortiz (mismo título de estrellas, en BRL, ¿la versión en español de este operador?).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1293268003864355&search_type=page&media_type=all) · creativos más viejos: [13 d](https://www.facebook.com/ads/library/?id=1160515229823998) · [13 d](https://www.facebook.com/ads/library/?id=1123997510133945)
- **Landing:** embudo no verificado desde la nube (sin URL en los ads). Antes de decidir hay que ver en la PC el precio, cuántos mapas trae, si hay cara en los creativos y si Lucia Ortiz es el mismo operador.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, tema por `page_ids` + `search_terms: cinesiologia` 29/29). Es joven: conviene re-medirlo el 20-11 antes de producir.

**Señales del día BR (2026-11-13, mañana)**
- TI em Mapas (1171375182736345), tarjeta del 12-11: la versión en español ya entró en cohorte: **AR 19/19, MX 19/19, ES 18/34** («+300 Mapas Mentales de TI», ad de 14,7 días). La ventana de AR/ES se está cerrando; BR sigue en 33/41.
- NeuroKit Clínico (964287390098744), tarjeta del 11-11: sube a 45/66 en BR. La hermana (883009701566343) corre en AR/ES con el creativo francés (12-13 en cohorte) y lanzó «90 fichas de TCC listas para la sesión» en español el 08-11: entra en cohorte el 15-11. Nuevo SKU: EMDR.
- Nova Era (114755404813290), tarjeta del 11-11: sube a 35/42; «Planner Psi» entró en cohorte con 8 ads («pague una vez, recibí todos los años»). «Metáforas terapêuticas» tiene 6 de 4 días.
- Hadassa Fit (769240466269366) sube de 14/26 a 18/26; Daily Routine Club (671948206009244) sube a 17/32. Cozinhanoprato (1143346648872228) sigue 14/14 sin ads nuevos desde el 20-10.
- Lacuna Concursos (1173569735845788): pasa la vara con «📥 Baixe Agora» **20/34**, ad de 38 días, 11 fechas; 26 de los 34 dicen «apostila» y ninguno «grátis». No se ve qué concurso ni el precio: verificar en la PC.
- Arquivos que encantam (216603914872916): 22/28 con «🚨Apenas R$10🚨», ad de 30 días y 6 nuevos hoy. Sigue sin verse qué vende: verificar en la PC.
- Trilha do Estudo (641390105728644): «Apostila Completa + Aplicativo de Questões» ≥34/50 (41 días, USD). Pasa el volumen, pero falta saber si es PDF o suscripción a la app.
- Mestre da Madeira (1240001732528839), tarjeta del 11-11: **reinició la página**. Tiene 0/10 y todo es de 1 día; sube el precio a R$ 14,90.
- Brinca e Aprende (942354795618344): «inglés para niños con monstruitos» llega justo a 10/10 en cohorte, pero los 10 son de un solo día (04-11). Lanzó 3 SKU nuevos; volver a medir el 18-11.
- Receitas Emagrecedoras (≥32/≥50) y Saúde em Forma (≥23/≥50) siguen en WhatsApp sin la oferta en el título. Clube do Devocional baja de ≥43 a 15/33 (WA). Prof. Mariana Oliveira (1080842931788422) ya no tiene ads activos en BR. Creartool (325627053956826) esconde la cohorte detrás de 136 ads nuevos de Black Friday.

### 🎯 Ebook de recetas fit para airfryer — Hadassa Fit BR · `receitas/ebooks-fit/airfryer-fit` · 2026-11-12 (tarde) · sesión BR
- **Qué es:** un ebook digital de recetas para airfryer en clave fit; algunos creativos también hablan de bolos fit. Es la única oferta de la página. Los títulos son solo estrellas («⭐⭐⭐⭐⭐ 4.9/5.0») y el precio no se ve en los ads; el tema sale de que 23 de los 26 ads activos mencionan «receitas airfryer» en el texto.
- **Por qué es ganador:** cohorte 7+/activos **14/26 en BR** (vistos todos); 12 de esos 14 son de la oferta airfryer. El ad más viejo tiene **103,6 días** (tanda del 01-08). Lanza tandas cada 2-4 semanas (01-08, 30-09, 01-11, 05-11 y 11-11) y en los últimos 30 días creó 16 ads: el operador está vivo y no apaga lo viejo. Es una página fantasma (marca) y un solo operador. Alrededor hay subnicho: Chef Mari ≥18, Chef Pierre 17/24, Fernanda Rocha ≥15 (todas personas-chef de fantasía) y Cozinhanoprato 14.
- **Qué hacer:** modelar «recetas fit para airfryer» en PDF a USD 5-9, con el ángulo «comé liviano sin ensuciar ollas». Destino sugerido **AR**, después ES. Ojo: el destino ya está caliente. En AR/ES `recetas airfryer` da 177 ads, todos de menos de 2 días, de unos 12 testers (Cocina Argentina en AirFryer, Pasos que crean bienestar, Renata Sampaio en BRL, This Short Life - Digital, Cena Resuelta en EUR). Nadie tiene cohorte todavía, pero el ángulo «cocina argentina» ya está tomado: entrar por «fit / liviano».
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=769240466269366&search_type=page&media_type=all) · creativos más viejos: [104 d](https://www.facebook.com/ads/library/?id=27777610458561601) · [104 d](https://www.facebook.com/ads/library/?id=1518590072785529)
- **Landing:** embudo no verificado desde la nube (sin URL en los ads). Antes de decidir hay que verificar en la PC el precio, cuántas recetas trae y que no haya cara en los creativos.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, tema por `page_ids` + `search_terms`).

### 🎯 «4 E-books, Infinitos Momentos» (colección de ebooks de recetas) — Cozinhanoprato BR · `receitas/ebooks-fit/colecoes-packs` · 2026-11-12 (tarde) · sesión BR
- **Qué es:** una colección de 4 ebooks de recetas, que se vende desde `cozinhanoprato.com.br/colecao`. Aparece al buscar «receitas airfryer fit». El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **14/14 en BR**: todo lo que corre sigue vivo. El ad más viejo tiene **31,7 días**, hay 3 fechas de creación y 13 ads nuevos en 30 días. Es una página fantasma (marca) con dominio propio y un solo operador. Es la única «colección» con cohorte en el nicho: el resto de las keywords de colección trae renda extra y personas.
- **Qué hacer:** modelar un «pack de 4 recetarios» (por ejemplo airfryer, viandas, dulces fit y panes) en PDF a USD 7-12, con el ángulo de regalo y «momentos» (familia, fin de año). Destino sugerido **AR**, después ES. En AR ya hay mega-packs de recetas con bonos (This Short Life - Digital, Recetas de la abu, Vida Saludable «120 Recetas + 5 Bonos»), todos de menos de 2 días. Es más joven que Hadassa: conviene volver a medirlo el 19-11 antes de producir.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1143346648872228&search_type=page&media_type=all) · creativos más viejos: [32 d](https://www.facebook.com/ads/library/?id=1047784384900326) · [32 d](https://www.facebook.com/ads/library/?id=1646586723916844)
- **Landing:** `cozinhanoprato.com.br/colecao`, no verificada: WebFetch no se pudo correr en esta sesión desatendida. Antes de decidir hay que ver en la PC el precio, el checkout y de qué tratan los 4 ebooks.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

**Señales del día BR (2026-11-12, tarde)**
- Receitas Emagrecedoras (1036943289509621): ≥42/≥50 (76 estimados), ad de ≥55 días, 41 nuevos en 30 días, pero es embudo WhatsApp «RECEBA NO WHATSAPP» sin la oferta en el título: verificar en la PC.
- Saúde em Forma (788979120968843): ≥29/≥50 (80 estimados), el mismo molde WhatsApp de recetas para desinchar; la cohorte queda detrás del tope.
- Chef Mari (1124610190743998, ≥18/≥50), Chef Pierre (901522396387905, 17/24, USD) y Fernanda Rocha (1138521512675924, ≥15/≥50, USD): pasan el volumen con recetas de airfryer, pero son personas-chef con «Pegue as Receitas»: verificar en la PC si hay cara.
- FitFlow (1205760639286319, 17/17, 121 días) y Comida Saudável (1211982808660456, 15/15, 108 días): siguen sin ningún ad nuevo en 30 días (posible zombi, igual que el 11-11).
- «200 Sobremesas Zero Açúcar» corre en 5 páginas a la vez (BG Digital, Vórtex y otras) con 0-1 en cohorte, y Luana Oliveira rota unos 750 ads de marmitas congeladas sin cohorte visible: olas, no ganadores.

### 🎯 «TI em Mapas: +300 Mapas Mentais de TI para Concursos» — TI em Mapas BR · `mapas-visuais-r10/tecnologia-exatas` · 2026-11-12 · sesión BR
- **Qué es:** un pack digital de más de 300 mapas mentales de informática para concursos públicos: modelos de desarrollo de software, niveles de prueba, bases de datos y BI, APIs REST, fundamentos de DevOps. Es la única oferta de la página. El precio no se ve en los ads y la cuenta paga en USD.
- **Por qué es ganador:** cohorte 7+/activos **41/49 en BR** (vistos todos). El ad más viejo tiene **77,7 días** y hay 11 fechas de creación, del 26-08 al 10-11, todas con el mismo título. Hubo 12 ads nuevos en los últimos 30 días, así que el operador está vivo. Es una página fantasma (marca, sin persona) y un solo operador. Las páginas «Clube do X» que venden mapas de TI a R$ 10 no llegan a 10 en ninguna página.
- **Qué hacer:** modelar «+300 mapas mentales de informática» en PDF a USD 7-10, para quien estudia programación o rinde certificaciones (bases de datos, redes, ciberseguridad, cloud), porque en AR/ES los concursos públicos de TI pesan menos que en Brasil. Destino sugerido **AR**, después ES. Ojo: el propio operador lanzó la versión en español el 10-11 («+300 Mapas Mentales de TI», ≥15 ads con menos de 2 días). La ventana está abierta, pero él mismo la está cerrando.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1171375182736345&search_type=page&media_type=all) · creativos más viejos: [77 d](https://www.facebook.com/ads/library/?id=1802904447810419) · [76 d](https://www.facebook.com/ads/library/?id=1380184964240700)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC el precio, qué temas trae el pack y si en español es el mismo producto traducido.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

### 🎯 «Aprenda Farmacologia Sem Enrolação» (farmacología ilustrada) — Farmácia Mapeada BR · `mapas-visuais-r10/saude` · 2026-11-12 · sesión BR
- **Qué es:** material visual de farmacología para estudiantes y profesionales de farmacia y enfermería, con los ganchos «Farmacologia ilustrada», «Farmacologia visual e direto ao ponto» y «Entenda, não decore». La página vende también una «Guia Prático da Dispensação de Controlados» y tiene un ángulo de concurso (EBSERH). El precio no se ve en los ads. Hay un ad titulado «Digital ou Impresso?», así que puede existir una versión impresa.
- **Por qué es ganador:** solo la oferta de farmacología tiene **15/20 en cohorte**, con 3 ads de **78 días** (del 25-08) y tandas del 02, 03 y 05-11 que siguen vivas. La página entera tiene ≥32/≥50 en cohorte (112 estimados, es un piso). Lanzó una tanda nueva ayer: el operador está vivo. Es una página fantasma (marca «Farmácia Mapeada») y un solo operador.
- **Qué hacer:** modelar «Farmacología ilustrada / entendé, no memorices» en PDF a USD 7-12, para estudiantes de enfermería y farmacia. Destino sugerido **AR**, después ES. En AR/ES nadie tiene cohorte (`farmacología mapas` da 110 ads, todos de menos de 2 días), pero ya hay testers brasileños: El Mapa del EIR 2027 y El Mapa del FIR 2027 apuntan a las residencias españolas, más Simone Longo y Aula de Enfermería. En ES el ángulo residencia ya está tomado.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=105693778467803&search_type=page&media_type=all) · creativos más viejos: [78 d](https://www.facebook.com/ads/library/?id=1006963029025645) · [78 d](https://www.facebook.com/ads/library/?id=4067009663432041)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC el precio, si lo que corre es el PDF o el libro impreso, y cuántas páginas y temas trae.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

**Señales del día BR (2026-11-12, mañana)**
- Marcelomapas (100945228762390): «Direito Constitucional Ilustrado: 163 páginas por R$ 17» y «Exame da Ordem: 16 disciplinas por R$ 97», con ≥22 en cohorte (143 estimados) y un ad de 79,5 días. Pasa la vara, pero el nombre puede ser de persona y el eje es concursos y OAB: verificar la cara en la PC.
- Mapas Visuais & ilustrados (1316538911539485): ≥22/50 (117 estimados), con títulos de solo estrellas («9.8/10») y tandas del 31-10 al 12-11. No se ve qué vende: verificar en la PC.
- Edufisicavisual (1293268003864355): mapas de cinesiología y educación física, 21/29, pero el ad más viejo tiene 11,7 días (4 fechas) y los títulos son de solo estrellas. Volver a medir el 19-11.
- La red «Clube do X» a R$ 10 (Clube dos Mapas, que antes se llamaba «Clube da AWS», 5/17; Clube da Enhenharia de Software 5/5; Clube do Cálculo 0/23; Club do Devops 0/14; Clube da CYBER 0/8) lanza todos los días y no deja correr nada: no hay ganador.
- Bovino Ilustrado (839795209227100, 6/16, ad de 60 días) y Universo Laboratorial (1367688956422784, 4/10), ambos a R$ 10: el eje veterinaria/laboratorio tiene oferta, pero chica.

### 🎯 «90 fichas de TCC prontas para a sessão» para psicólogos — NeuroKit Clínico + Terapia Cognitiva Online BR · `psicologia/materiais-psicanalise/ferramentas-clinicas-tcc` · 2026-11-11 (tarde) · sesión BR
- **Qué es:** packs digitales de fichas de terapia cognitivo-conductual listas para usar en sesión y para que el paciente se lleve a casa («90 fichas de TCC prontas», «88 técnicas de TCC prontas para usar», «85 fichas prontas para o paciente»). NeuroKit además vende la misma línea por enfoque: TCC infantil, manejo psicoanalítico, duelo, EMDR. El precio no se ve en los ads; el mercado anda en R$ 19,90-37.
- **Por qué es ganador:** NeuroKit Clínico tiene **34/50 en cohorte** (61 estimados, es un piso), con tandas vivas a los 8 y 22 días; la oferta madre tiene **el mismo título ×10 a los 22 días**, y detrás del tope hay ads de 27-34 días. Terapia Cognitiva Online corre el mismo molde con **19/33**, en 8 tandas de 9 a 45 días. Son dos páginas fantasma (marca, sin persona) con la misma oferta, y hay 3 anunciantes más con el mismo molde (Magda San Martins, manualdasemocoes, Terapia de Verdade).
- **Qué hacer:** modelarlo en español con un avatar más angosto que «fichas TCC» genérico, por ejemplo fichas por motivo de consulta (ansiedad, duelo, pareja) o el kit para la psicóloga recién recibida, en PDF a USD 7-12. Destino sugerido **AR**, después ES. Ojo: los propios brasileños ya lo están llevando al español esta semana (NeuroKit en español, «Fichas TCC» en EUR, Evolução sem Fronteiras, Pedro Henrique, Clínica del vínculo, todos con ads de menos de 7 días). La ventana está abierta pero se está cerrando.
- **Ads Library:** [NeuroKit BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=964287390098744&search_type=page&media_type=all) · [Terapia Cognitiva Online BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=836423469737678&search_type=page&media_type=all) · creativos más viejos: [NeuroKit 22 d](https://www.facebook.com/ads/library/?id=1484300833590727) · [TCO 45 d](https://www.facebook.com/ads/library/?id=1702945517465769)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC el precio, si «ficha que o paciente preenche no celular» es app o PDF, y que «TCC infantil» no sea material de neurodivergencia (nicho excluido).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

### 🎯 «Cadernos de Bolso» de terapia infantil, adolescentes y orientación parental — Nova Era Recursos Terapêuticos BR · `psicologia/materiais-psicanalise/psicoterapia-infantil` · 2026-11-11 (tarde) · sesión BR
- **Qué es:** una línea de cuadernos y recursos digitales para terapeutas: «Caderno de Bolso da Terapia Infantil», «…com Adolescentes», «…da Orientação Parental», «Apostila de Técnicas Criativas para Crianças», «Meu Caderno Mágico de Fim de Ano», «Guia Terapêutico de Reflexão e Progresso». Lo nuevo de esta semana es «Planner Psi + Caderno de Prontuários» y «Metáforas terapêuticas para adultos». El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **25/42 en BR** (vistos todos), con escalonamiento de 13 fechas de creación: tandas vivas a los 14, 15, 16, 24, 25, 30, 38, 48 y 53 días, y 35 ads nuevos en 30 días. Es una página fantasma (marca «Nova Era») y un solo operador. Es una línea, no un SKU: ningún cuaderno solo llega a 10 (el más fuerte, «Caderno Mágico de Fim de Ano», tiene 6).
- **Qué hacer:** modelar el formato «cuaderno de bolsillo» para terapeutas en español (uno por público: infancia, adolescentes, orientación a padres), en PDF a USD 7-10, con un bundle de los tres. Destino sugerido **AR**, después ES. En AR/ES hay testers de hoy (Universo Terapéutico Digital cobrando en BRL, «Kit Terapéutico Infantil» de Bienestar Emocional en USD), nadie con cohorte.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=114755404813290&search_type=page&media_type=all) · creativos más viejos: [53 d](https://www.facebook.com/ads/library/?id=1623694402481432) · [53 d](https://www.facebook.com/ads/library/?id=4513829768893068)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC el precio, el contenido de cada cuaderno y que el material infantil no sea de neurodivergencia (nicho excluido).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

**Señales del día BR (2026-11-11, tarde)**
- Estante da Psicologia (1032687959933493): «+150 Materiais de Psicanálise Organizados» baja a 6/25 (ayer 8/19), pero tiene 3 ads que cumplen 7 días mañana y 10 de hoy; volver a medir el 18-11.
- Mariana Costa (1197064566833260): mapas de Klein/Winnicott, Lacan y Freud a R$ 37, 11/14 con ads de hasta 50 días, pero cobra en USD y es persona de fachada («a psicóloga traduziu»); verificar la cara en la PC.
- Dra. Rô Terapias (1132884673243956): ≥62/165 con «Baralho Constelação Familiar» y «+120 Atividades do Nervo Vagal»; holístico, con «Dra.», y puede ser un mazo físico: verificar en la PC.
- Psiflow.clin (934437693093616): «Documentos clínicos prontos» para psicólogos, ≥18/81 (destapado con `search_terms`); Valesca Romão (376309695576775), prontuários editáveis, 17/21 con ads de 132 días, nombre de persona.
- La oferta «recursos terapêuticos prontos por R$ 9,99» se está clonando en páginas nuevas (Helena Duarte 0/10, Ludicare 0/5, Terapia Infantil na Prática 0/7); Magda San Martins «Kit TCC +200 fichas R$ 19,90» lanzó Black November (4/35). Volver a medir el 18-11.

### 🎯 «+ de 10 mil figurinhas para stories» a R$ 3,99 — Templates - Pack de artes BR · `design-digital/packs-stories-templates` · 2026-11-11 · sesión BR
- **Qué es:** un pack digital de más de 10.000 stickers para las historias de Instagram, a **R$ 3,99**. Es el producto estrella de una tienda-catálogo que también vende otros packs a R$ 1,49-3,99 (mini site, feed profesional, STL, sublimación de tazas).
- **Por qué es ganador:** la página tiene ≥37/50 en cohorte (67 estimados, es un piso). Solo esta oferta tiene **27/27 ads en cohorte, con el mismo título repetido 27 veces**. Son 10 tandas, de 217 a 293 días (del 21-01 al 07-04), y siguen vivas. Es una página fantasma, sin persona, y un solo operador. La página sigue creando ads de otros SKU (≥31 en 30 días).
- **Qué hacer:** modelarlo tal cual en español: «+10.000 stickers para tus historias de Instagram», a USD 2-4 o como order bump de otro pack. Destino sugerido **AR**, después ES. Ángulo: historias que no aburren, para el emprendedor que publica todos los días. En AR/ES no hay oferta fuerte: `stickers historias` da 65 ads, casi todo físico, más un tester brasileño en español (Stickers empreendedoras, BRL, ads de 2-4 días). El hueco está abierto, pero ya lo están probando.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=123045347437517&search_type=page&media_type=all) · creativos más viejos: [293 d](https://www.facebook.com/ads/library/?id=929442639749702) · [282 d](https://www.facebook.com/ads/library/?id=904431729205167)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC el precio en el checkout, si el pack es reventa de material ajeno (licencias) y qué upsell tiene.
- Score 3/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

### 🎯 «+100 Moldes em PDF» de carpintería a R$ 12,90 — Mestre da Madeira BR · `oficios/moldes-marcenaria-pdf` · 2026-11-11 · sesión BR
- **Qué es:** un pack PDF de más de 100 moldes y proyectos de madera para hacer en casa, a **R$ 12,90**. Es la única oferta de la página: los 50 ads tienen el mismo título.
- **Por qué es ganador:** cohorte 7+/activos **11/50 en BR** (es un piso: hay 51 estimados). Hay tandas vivas a los 8, 23, 25 y 43 días, de 7 fechas de creación distintas, y 48 ads creados en los últimos 30 días, 21 de ellos hoy: está escalando. Es una página fantasma (marca «Mestre da Madeira») y un solo operador.
- **Qué hacer:** modelarlo en español, pero con un avatar más angosto que el genérico, por ejemplo juguetes de madera, muebles de palet o cajas y organizadores, en PDF a USD 7-10. Destino sugerido **AR**, después ES. Ojo: en AR/ES ya hay testers de esta semana (Carpinteria que Vende, «140 planos con moldes 1:1 en PDF», USD, ads de 1 día; Tablero Studio; y el brasileño Fórmula Projetos Lucrativos corriendo en español). La ventana se está cerrando.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1240001732528839&search_type=page&media_type=all) · creativos más viejos: [43 d](https://www.facebook.com/ads/library/?id=1881010266594511) · [43 d](https://www.facebook.com/ads/library/?id=1099696853049626)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC qué proyectos trae el pack y si los moldes son a tamaño real.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

**Señales del día BR (2026-11-11, mañana)**
- Clube do Devocional (1333933036463024): tiene ≥43/50, pero 40 de esos ads se crearon el mismo día (hace 7 días). Cierra por WhatsApp sin la oferta en el título («PEDE AQUI PELO ZAP»). Lo nuevo de hoy es «Cantata de Natal Pronta para Crianças», en USD. Verificar en la PC y volver a medir el 18-11.
- Arquivos que encantam (216603914872916): 25/33, con tandas a 7, 11, 18, 20 y 26 días, todas con el título «🚨Apenas R$10🚨». No se ve qué vende: verificar en la PC.
- Ponto Certo App (1037269729466043): «Molde do Avental Japonês Viral em PDF», 9/22, con ads de 39 a 111 días; le falta 1 para la vara. Esta semana lanzó moldes de chinelo de tecido y de un cesto.
- Amo Resumos (109673104683776): manuales médicos en PDF (reumatología a R$ 39,90, geriatría, menopausia), 12/40. Son varios productos distintos y 9 de esos 12 ads tienen solo 7-8 días.
- FitFlow (1205760639286319, 17/17, ebook de recetas fit) y Comida Saudável (1211982808660456, 15/15, 29 apostilas de recetas): tienen ads de 61 a 119 días, pero ninguno nuevo en 30 días (posible zombi).
- Ateliê Próspero (1265947236593095, crochê, 0/37) y Brinca e Aprende (942354795618344, inglés infantil imprimible, 0/30): lanzaron todo esta semana; volver a medir el 18-11.

### 🎯 «+ de 120 Mapas Mentais de Enfermagem» — Mapa Concursos BR · `concursos/material-estudo/resumos-mapas-mentais` · 2026-11-10 (tarde) · sesión BR
- **Qué es:** pack digital de más de 120 mapas mentales de enfermería, para estudiar el concurso o la carrera («+ de 120 Mapas Mentais de Enfermagem», «Receba Agora Mesmo», «Aperte AQUI! E Receba Agora Mesmo»). El precio no se ve en los ads y el operador paga con dos cuentas, una en BRL y otra en USD.
- **Por qué es ganador:** cohorte 7+/activos **39/50 en BR** (es un piso: hay 68 activos estimados). Hay tandas que siguen vivas a los 19, 22, 25, 28, 31, 36, 45, 48 y 51 días, de 14 fechas de creación distintas, y 30 ads creados en los últimos 30 días, así que el operador sigue activo. Es una página fantasma (marca «Mapa Concursos») y un solo operador.
- **Qué hacer:** modelarlo en español como «+120 mapas mentales de enfermería», PDF para estudiantes y para el examen de residencia o de oposición, por USD 7-10. Destino sugerido: **AR** primero (estudiantes de enfermería) y después ES (oposición de enfermería del SAS / EIR). Ojo: en AR y ES ya venden material de enfermería con esquemas (Aula de Enfermería, Enfermería Digital, y Simone Longo, que paga sus ads en BRL), todos con ads de esta semana. La ventana se está cerrando, y el diferencial tendría que ser el formato de mapa mental.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=113788658419021&search_type=page&media_type=all) · creativos más viejos: [51 d](https://www.facebook.com/ads/library/?id=2168533343878194) · [48 d](https://www.facebook.com/ads/library/?id=1740592963830079)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC el precio y si los ads «Receba Agora Mesmo» venden el mismo pack u otros mapas para concursos.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «Protocolo» de simulados + cronograma por concurso a R$ 27,90 — 123passei BR · `concursos/material-estudo/questoes-simulados` · 2026-11-10 (tarde) · sesión BR
- **Qué es:** kit de último tramo para un concurso puntual: simulados de la banca, más un cronograma de 40 o 60 días, más un «Desafio Final». Ejemplos: «Protocolo TRT — R$ 27,90», «Protocolo TJ-SP — R$27,90», «Desafio Final PC-BA por R$27,90», «Do Zero ao TRT 4: cronograma de 60 dias», «5 simulados FCC para o Banestes». Precio único de **R$ 27,90**.
- **Por qué es ganador:** cohorte 7+/activos **18/34 en BR** (se vieron todos). Hay tandas vivas a los 162, 124, 77, 61, 60, 20 y 12 días; el «Protocolo TRT» lleva 162 días corriendo y tiene 7 ads en la cohorte. Son 13 fechas de creación distintas, con ads nuevos hoy. Es una página fantasma (marca «123passei») y un solo operador. Vende por sitio, no por WhatsApp.
- **Qué hacer:** modelar el molde, no el contenido: «Protocolo final <oposición>», con simulacros tipo test de la convocatoria, un plan de 40 o 60 días y un reto final, en PDF a 9-12 €. Destino sugerido **ES**, que tiene un mercado de oposiciones enorme: `simulacros oposiciones` da 648 ads y `temario oposiciones` 867, pero casi todo son academias y cursos online (MasterD, Benempol, Informe Español), no un PDF de bajo ticket por convocatoria. En AR los concursos casi no tienen ads (`concurso docente` da 2). Cada SKU vence con su convocatoria.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=109322741722198&search_type=page&media_type=all) · creativos más viejos: [162 d](https://www.facebook.com/ads/library/?id=1754908135878377) · [124 d](https://www.facebook.com/ads/library/?id=1808707840294748)
- **Landing:** embudo no verificado desde la nube. Antes de decidir hay que verificar en la PC qué trae el «Protocolo» (¿PDF o acceso a una plataforma?) y si tiene upsell.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día BR (2026-11-10, tarde)**
- Aprovaconcursobb (1067637653109051): vende una apostila por edital a R$ 29,90-37,90, ≥21/50 (piso, 255 estimados). También pasa la vara, pero queda en tercer lugar porque cada SKU está atado a una sola convocatoria.
- Trilha do Estudo (641390105728644): ≥40/50 (67 estimados), con ads de hasta 39 días. Vende apostila más una app de preguntas: ver en la PC si es un PDF o una suscripción.
- ConcursoPM (125472794229668): apostila de la PM-SP, 26/33, con un ad de 285 días, pero solo 7 ads nuevos en 30 días: escala vieja que se va apagando.
- Gabaritei (870903229450408): plan «Estude em 30 dias» por concurso, 14/37, con ads de 50 días. Mismo molde que 123passei.
- MeuPreparatório (109109610803813): 49/50 con ads de hasta 333 días, pero solo 1 ad nuevo en 30 días (casi congelada).
- Felipe Resumão (759042973953984): «Resumão» por cargo a R$ 19,90, ≥15/50 (391 estimados). El nombre de la página es de una persona: ver en la PC si hay una cara.
- Isaque Concursos (106498559158243, 16/36) y Enfermagem Resumida (101093207914538, ≥14): tienen volumen, pero una es persona con «Imersão» y la otra usa una aula gratis como carnada de un curso (Filtro C).

BR 2026-11-10 (mañana): nada que pase la vara; se barrieron los 7 operadores BR de la cola (Creartool, Daily Routine Club, Prof. Mariana Oliveira, Criativizando e Educando, Loja das Profs, Prof Jaque Mendes, Pequenos Leitores) más Atividades infantil, Lacuna Concursos y Estante da Psicologia.

**Señales del día BR (2026-11-10, mañana)**
- Creartool (325627053956826), tarjeta del 09-11: la cohorte sigue en 23 y ahora se ve completa (23/79). Desde el 09-11 lanzó 3 productos nuevos sobre el manual: «30 Estruturas» (16 ads), un mazo de arquetipos de personajes (17) y «101 fatos reais para transformar em ficção» (7). Ninguno tiene 7 días todavía, pero muestran que el manual ya tiene una escalera de upsells para modelar.
- Daily Routine Club (671948206009244), tarjeta del 09-11: estable en 14/24, sin productos nuevos.
- Prof. Mariana Oliveira (1080842931788422), tarjeta del 09-11: estable en 19/49 y publica una tanda casi todos los días. Todos los ads viejos están firmados «Dra.» y los nuevos «Prof.».
- Atividades infantil (265589206630616): la cohorte ya se ve y pasa la vara (≥27/233, ad de 42 días, 15 fechas), pero cierra por mensajes («Clique Aqui 👉», «Converse conosco») sin la oferta en el título. Verificar en la PC qué vende y que no sea neurokids.
- Criativizando e Educando (430307330169512): subió a 16/32, con un ad de 84 días, y pasa el volumen. Sigue cerrando por WhatsApp sin oferta visible: verificar en la PC.
- Pequenos Leitores, ahora «Leitura Descomplicada» (1196621566868514): se apagó. Le quedan 4 activos, todos del 01-09, y no crea ads hace 70 días (posible zombi).
- Prof Jaque Mendes + Loja das Profs (105209655117919 / 1002633749601439): lanzaron unos 150 ads de «Black das Profs» desde el 07-11. Por página tienen ≥6 y 7 en cohorte; no se suman.
- Lacuna Concursos (1173569735845788): bajó a ≥4 visibles (piso, máximo 10 días); sigue sin verse si es pago o lead magnet. Estante da Psicologia (1032687959933493): bajó de 11 a 8/19.

### 🎯 Manual «Estruturas Narrativas para fugir da Jornada do Herói» — Creartool BR · `escrita-criativa/estruturas-narrativas` · 2026-11-09 · sesión BR
- **Qué es:** manual digital para escritores y guionistas con 10 estructuras narrativas alternativas a la Jornada del Héroe (desde hoy prueba una versión de 30); precio no visible en los ads.
- **Por qué es ganador:** cohorte 7+/activos **23/48 en BR** (vistos todos) · tandas a 21-24·49·56-63·105-124·160 días · 13 fechas de creación, tanda nueva hoy · página fantasma (marca «Creartool») · un solo operador.
- **Qué hacer:** modelar tal cual en español («10 estructuras para escapar del Viaje del Héroe») · destino sugerido **ES**, después AR · ángulo: anti-cliché para el que escribe. En español solo hay cursos de guion y una app (Narralab), ningún manual.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=325627053956826&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2207165410123850)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio).
- Score 3/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

### 🎯 Planner de rutina y estudios — Daily Routine Club BR · `produtividade/planner-rotina-estudos` · 2026-11-09 · sesión BR
- **Qué es:** planner digital de rutina y de estudios («Sua rotina tá uma bagunça?», «Chega de bagunça nos estudos»); precio no visible en los ads.
- **Por qué es ganador:** cohorte 7+/activos **14/22 en BR** (vistos todos) · tandas a 23·33-34·46 días · 6 fechas de creación, la última hoy · página fantasma · un solo operador · el mismo título 11 veces en la cohorte.
- **Qué hacer:** modelar tal cual en español («tu rutina es un caos?») · destino sugerido **AR**, después ES · ángulo: orden para estudiar, para estudiante y opositor. En AR/ES no hay ningún planner de estudios con ads (control `planner estudios`).
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=671948206009244&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1033189223026405)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio y el formato exacto).
- Score 3/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, duplicación por título).

**Señales del día BR (2026-11-09)**
- Pequenos Leitores (ex Leitura Descomplicada, 1196621566868514): actividades de gramática y lectura crítica listas para docentes, 12/35 con ads de hasta 94 días, pero con un hueco de 2 meses sin ads nuevos: parece reactivación.
- Lacuna Concursos (1173569735845788): material para concursos «Baixe Agora», ≥15/≥50; no se ve si es pago o lead magnet.
- Estante da Psicologia (1032687959933493): «+150 materiais de psicanálise», 11/19 con ads de hasta 33 días; sin re-verificar.
- Red de mapas visuales a R$10 («Clube dos Mapas» 8/25, Clube do Cálculo, Club do Devops, Leg Educação): mismo molde en varias páginas, ninguna llega a 10.
- Atividades infantil (265589206630616): 170 activos, pero los 50 más nuevos son de ≤ 3 días y la cohorte no se ve; re-medir.

### 🎯 «Atividades Investigativas» para Fundamental 1 y 2 — Prof. Mariana Oliveira BR · `educacao/atividades-prontas-professores` · 2026-11-09 (tarde) · sesión BR
- **Qué es:** pack digital de actividades listas para docentes («Atividades Investigativas Fundamental 1 e 2»), vendido con prueba social «⭐⭐⭐⭐⭐ (4,9)» en casi todos los títulos; precio no visible en los ads.
- **Por qué es ganador:** cohorte 7+/activos **19/48 en BR** (vistos todos) · tandas a 8·10·14·18·27·29 días · ~13 fechas de creación, tanda nueva hoy · un solo operador, que paga en USD.
- **Qué hacer:** modelar el molde en español («actividades investigativas listas para primaria y secundaria») · destino sugerido **AR**, después ES · ángulo: «tu clase de ciencias lista en 5 minutos». Ojo: operadores brasileños ya corren lo mismo en español (Laura Martínez con «⭐4,5», Actividades de Ciencias Naturales con «+1.250 actividades»): el hueco está parcialmente tomado.
- **Ads Library:** [BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1080842931788422&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1661224902264569)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio y el contenido). ⚠️ La página tiene nombre de persona y el 03-11 pasó de «Dra.» a «Prof.»: parece una fachada, pero hay que confirmar que no venda una cara.
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, sin cuerpo ni URL en la respuesta).

**Señales BR, 2ª corrida (2026-11-09)**
- Criativizando e Educando (430307330169512): 14/32 en cohorte con un ad de 84 días y 8 fechas de creación, pero cierra por WhatsApp sin oferta visible en los títulos; ver en la PC qué vende.
- Prof. Luana Rodrigues (812621601932503): apostilas de alfabetización y producción de texto, 38/50 en cohorte, pero tiene nombre de persona y el combo cuesta R$197.
- Prof Jaque Mendes + Loja das Profs (105209655117919 / 1002633749601439): mismo operador, ≥13 + 7 en cohorte y 187 activos estimados; la cohorte real queda detrás del tope de 50.
- Prof Juliana (836987269503104): 50/54, pero todos los ads son del mismo día (19-10) y cierra por WhatsApp; no pasa el filtro de fechas distintas.
- Pequenos Leitores (1196621566868514): cayó de 12/35 a 8/17 en el día; la reactivación se está apagando.

<!-- TARJETAS-ES: la sesión ES inserta sus tarjetas del día justo debajo de esta línea -->

### 🎯 Plantilla de costeo «Calcula el costo real de tus velas / postres / manualidades…» — Organizando Tu Vida CO · `oficios-digitales/guias-cricut/negocio-con-maquina` → `precios-costeo` · 2026-11-30 · sesión ES
- **Qué es:** plantilla de costo de producción y precio de venta para emprendedoras («Plantilla Costo de Producción»). Corre un anuncio por oficio: velas, postres, arreglos florales, manualidades, platos, prendas y jabones. Cobra en PEN (el operador parece peruano y pauta en CO y MX). La API no muestra el precio ni el formato (Excel, Sheets o PDF).
- **Por qué es ganador:** cohorte 7+/activos **CO 19/19** (re-conteo propio, no es piso) en un solo page_id, y el mismo arsenal en MX. Son 3 tandas (14-10, 19-11 y 20-11) y no apagó ninguna. El ad más viejo lleva **47 d**. Con ALL, la página pauta esta oferta desde el 02-07 y la relanza por tandas. La página es fantasma: nombre genérico y ningún título con persona. «Calcula el costo real de tus <oficio>» aparece ×10 y «Calcula tus costos…» ×9.
- **Qué hacer:** modelar tal cual: plantilla de costeo con ads por oficio y el ángulo «cobra como profesional, no regales tu trabajo». Destino sugerido: **Italia** (validado). Las sondas con ALL no muestran ningún vendedor de plantillas de costeo, pero eran keywords anchas, así que el hueco es provisorio. Portugal como segunda opción: ya entró un tester, Ecom Digitais («Descubra o preço certo dos seus produtos», 2 ads del 24-25/11).
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=344489875424147&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=344489875424147&search_type=page&media_type=all) · los más viejos: [14-10](https://www.facebook.com/ads/library/?id=1983968078962360) · [14-10](https://www.facebook.com/ads/library/?id=1842381233624732) · [14-10](https://www.facebook.com/ads/library/?id=1413400560916469)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, el formato y la escalera, y confirmar que no hay una cara en los creativos.
- Score 2/4 (longevidad 47 d, hueco IT provisorio; cohorte 19, sin creativo ×10 idéntico) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-30, tarde · B perforar `negocio-con-maquina`)**
- Papelería Creativa y personalizados (113682448264319): **10/23 CO · 10/19 ES**, justo en la vara, con «CURSO ONLINE» ×13 y una «Masterclass GRATUITA | Domina tu Cameo desde Cero» ×6 del 25-11. Puede ser un curso en vivo con embudo de webinar: no pasa el gate sin ver el snapshot. Re-medir 2026-12-07.
- Art & Colors (1031958186676508): **CO 15/15**, 7 fechas (12 al 19-11), «✅ RECIBELO GRATIS HOY» ×15. El producto no se ve: ver snapshot en la PC.
- Academia Creativa (600663839792480): CO 24/24 · ES 18/18 (276 d), pero el copy es solo «Chatea con nosotros» (WhatsApp, curso de sublimación). Cae en el test del copy. Crea&emprende online sigue 15/15 en CO=ES, también sin oferta legible.
- Lanzamientos del nodo sin cohorte (0-2 d): Mundo Smart 0/30 («50 Patrones de Muñequitas Católicas para Crear y Vender»), Pack 360 Láser Pro 0/25, Academia Sofia f 0/12, Craft Library 0/8 («155 proyectos para ampliar tu catálogo»). Re-medir 2026-12-07.
- Manualidades para Regalar y Decorar (101231322509479) abrió el 28-11 el ángulo «Descubre cuánto cobrar por cada manualidad» (×9, 2/12): es el mismo molde de costeo. Re-medir 2026-12-07.
- Cementerios en CO/ES: `costeo emprendedoras` (Universal de dulces 2025, Latinas Together hasta oct-2026), `planchas stickers` ES (Vida de Fé y sus stickers católicos digitales) y `vinil textil negocio` ES (cursos de sublimación apagados).

### 🎯 «Artesanía en Chaquira: 8 guías con 200+ proyectos» — Sofía Ramírez CO · `manualidades/patrones-pdf/macrame-bisuteria/mostacilla-miyuki` · 2026-11-30 · sesión ES
- **Qué es:** guías de artesanías en chaquira (mostacilla) «desde cero»: 8 guías con más de 200 proyectos. Cobra en USD. La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 50/50 visibles (54 estimados, piso)** en la oferta de chaquira, un solo page_id (re-conteo propio). Son 11 tandas entre el 27-08 y el 22-11 y no apagó ninguna. El ad más viejo lleva **95 d**. «Aprende a Crear Hermosas Artesanías en Chaquira Desde Cero ✨» se repite ×49. Operador vivo: creó ads hoy. El 21-11 tenía la cohorte oculta detrás del tope; hoy la búsqueda sobre la página la destapa entera.
- **Qué hacer:** modelar tal cual: pack PDF de proyectos de mostacilla para principiantes (pulseras, aretes, figuras), con el ángulo «hermosas artesanías desde cero». Destino sugerido: **Portugal** (validado). Con `missangas padrões` PT en ALL hay 18 ads en total: Amuletos de Missanga (5 ads, todos del 16-10) y Miyuki Rentável (1 ad). Hueco con dos jugadores débiles. Italia no: ahí corren Incanto Creativo y Soluzioni con Elena con tandas diarias.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=221534091045377&search_type=page&media_type=all) · los más viejos: [27-08](https://www.facebook.com/ads/library/?id=1358141759721905) · [02-09](https://www.facebook.com/ads/library/?id=4621984248122391) · [02-09](https://www.facebook.com/ads/library/?id=1018501784554487)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio y el formato de las 8 guías. Falta confirmar que no es marca personal: la página lleva nombre de persona, pero es comodín (también corre crianza y dinámicas bíblicas) y ningún título muestra a una persona.
- Score 3/4 (cohorte ≥50, longevidad 95 d, título ×49; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 Carpeta familiar «Que tu familia sepa qué hacer» (papeles, cuentas y últimas voluntades) — Atelio Guides ES · `hogar/kit-sucesion-familia` · 2026-11-30 · sesión ES
- **Qué es:** guía o carpeta para completar con los padres, con todo lo que la familia necesita saber: papeles, cuentas, testamento y dónde está cada cosa. Títulos: «Lo que el testamento no dice», «Rellénala con tus padres», «¿Qué va en la carpeta?». Cobra en USD. La API no muestra el precio ni el formato.
- **Por qué es ganador:** cohorte 7+/activos **ES 34/50 (54 estimados)** en un solo page_id (re-conteo propio). Son 9 tandas entre el 13 y el 26-11. El 20-11 estaba en 0/≥50 y no apagó nada desde entonces. El ad más viejo lleva 17 d. «Que tu familia sepa qué hacer» se repite ×41. Página fantasma. Ya está en portugués («Para a sua família saber o que fazer», 23-11). Es el mismo molde que Lamorial (tarjeta EN del 26-11), ahora en español.
- **Qué hacer:** modelar como plantilla PDF rellenable para completar con los padres, con el ángulo «no fallaste tú, falló el cuaderno». Destino sugerido: **México** (validado; mismo idioma, sin traducir), con el hueco **sin confirmar**: la sonda de ALL en MX con la frase larga solo trajo short-dramas. Probar `carpeta familiar` y `testamento guía` en MX desde la PC. Italia y Portugal no: el molde ya corre ahí (Tutto in Ordine y Carte di Casa en IT; The Kinfold, The Hoord y la propia Atelio en PT).
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1363006713573237&search_type=page&media_type=all) · los más viejos: [13-11](https://www.facebook.com/ads/library/?id=1842444326958457) · [13-11](https://www.facebook.com/ads/library/?id=1840171507173090) · [13-11](https://www.facebook.com/ads/library/?id=1486309943690636)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio y saber si entrega PDF rellenable o cuaderno impreso (si es impreso, el contenido igual se modela en PDF).
- Score 2/4 (cohorte 34, título ×41; longevidad 17 d; destino sin hueco confirmado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-30, mañana · C operadores)**
- Clara - Loncheras Saludables (1112878781915559): **CO ≥32/≥50 (130 est.) · ES ≥27/≥50 (152)**, unas 8 tandas del 12 al 28-11, «¡Recetas nutritivas para niños!» ×100 %. Ya pasa la vara y el filtro de zombis; quedó tercera hoy por el tope de 2. Candidata para la próxima corrida.
- Cuaderno de Medicina - APP (1372929795909878): CO 38/≥50 (184 est.). La oferta pasó de 26 a **37 materias** (título nuevo del 29-11). Ya tuvo tarjeta.
- Estudia Sencillo (113453315134646): **SKU nuevo, «Guía de Urgencias y Emergencias para Enfermería»** (28-11). La cohorte visible cayó a ES 11 · CO 4 porque los 50 más nuevos tapan lo viejo (149/162 estimados). Ya tuvo tarjeta.
- Agendas Imprimibles (637552659437337): CO 27/30 · ES 24/26 (98 d). Abrió el **Club Imprimible** (25-11) y un 3x2 en agendas 2027 (28-11). Ya tuvo tarjeta.
- Rachel Bennett (280579905138659): bajó el precio de **$9.90 a $5** en español (26-11) y abrió checo (129 Kč). CO 15/25 · ES 14/≥50. Ya tuvo tarjeta.
- Apagones: Emprender y elevarse (PACK LÁMPARAS 3D™, tarjeta del 28-11) quedó en **0 activos** en todos los países después del 28-11. Mapasyresumenes y LaOfi dan 0 ACTIVE en CO/ES, pero en ALL tienen ads creados el 27-29/11 (Policía Nacional 2027 a 12,90 €; «El kit original»): re-medir antes de dar por muertas.
- Sin oferta legible y con volumen: Energía Rentable CO ≥45 · ES ≥46 (52 d, «Comenta "Yo Quiero"» + «MANUAL»), Emprende con Alma CO ≥30/≥50 («Descárgalos ahora»), Crea&emprende online 15/15 (WA, «Chatea con nosotros»), Jarvis 3D 13/25 (títulos vacíos). Ver snapshots en la PC.
- Molde de fichas de fisioterapia: Natália Silva («+300 Fichas de Fisioterapia | 5 €») y Lily Morgan (PL) pasaron del tejido a la fisio el 26-28/11, fuera de CO/ES.

ES 2026-11-29: domingo de lint de la cola, nada que pase la vara; no se barrió nada. Hay 45 tarjetas ES pendientes de revisión; 20 re-mediciones vencidas (25-28/11): 5 re-fechadas al 07/10-12, 5 operadores fuera de CO/ES o apagados a mensual (26/27-12), el resto al C del lunes 30-11 (detalle en `RAW/cazas-auto/2026-11-29-es-lint-cola.md`).

ES 2026-11-28 (tarde · B perforar `oficios-digitales/guias-cricut/tarjetas-popup-papeleria`): nada que pase la vara; se barrió tarjetas pop-up / 3D, tarjetas de felicitación imprimibles, scrapbooking, origami y sobres, lettering y caligrafía, flores y decoración de papel (30 kw × CO/ES + ALL en 8 ceros).

**Señales del día ES (2026-11-28, tarde · B perforar `tarjetas-popup-papeleria`)**
- Neutral Nature (919376131265589): ES **50/50 visibles (60 est., piso)**, 8 fechas (31-10 → 19-11) · CO 11/11; «300 tarjetas pop-up para imprimir» en el 100 % de los títulos. Sin ads nuevos desde el 19-11. Ya tuvo tarjeta (10-11); sigue sin rival en el nodo.
- Cofre de cursos (1274791699050244): creció a **ES 16/19 · CO 11/14** (5 y 4 fechas, 30-10 → 24-11), «Borda en papel desde hoy» ×14. Ya tuvo tarjeta (26-11, → FR).
- Scrapbooking (1174682919065149): **8/17** CO=ES (re-conteo propio), 8 fechas (04-11 → 27-11), «30 proyectos para imprimir», «El álbum de la familia», USD, voseo. Escalando, a 2 de la vara: re-medir 2026-12-03.
- Papelia Digital (1317507958101998): «160+ Agendas 2027 en un solo pack, desde US$14,99, acceso al instante», reventa sin inventario. 9/9 CO=ES pero una sola fecha (01-11): posible zombi.
- Lanzamientos navideños sin cohorte: Blessedc-co ES 0/22 (desde 23-11), «Dulce Navidad: 53 moldes para imprimir» (Recetas, CO 0/5, de hoy), Creativa Store CO 0/7.
- Hueco de vendedor en CO/ES: origami en PDF (`origami PDF` 1/1, `origami diagramas` 0 con ALL) y flores de papel como plantilla (las keywords están tomadas por short-dramas).

### 🎯 «+2.000 Planos de Cajas Acústicas» para armar parlantes, subwoofers y cine en casa — Academia Técnica Online CO·ES·MX · `oficios-digitales/guias-cricut/laser-cnc-archivos` → `carpinteria-planos` · 2026-11-28 · sesión ES
- **Qué es:** biblioteca digital de planos de cajas acústicas («+2.000 Planos de Cajas Acústicas»). Desde el 20-11 lo vende también por avatar, con un título por cada uno: cajas para auto, gabinetes para bajo, monitores de estudio, cine en casa, torres de sala, cajas portátiles, PA, «Planos para Carpinteros» y «Tu Primer Proyecto de Audio». Cobra en USD. La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 30/30** (re-conteo propio) en un solo page_id, y el mismo arsenal en ES y MX (30/30). Son 3 tandas escalonadas (03, 13 y 20-11) y no apagó ninguna. El ad más viejo lleva 25 d. «+2.000 Planos de Cajas Acústicas» se repite ×20. La página es fantasma (nombre de academia, ningún título con persona). Operador vivo: creó ads el 20-11.
- **Qué hacer:** modelar el pack de planos de audio en PDF, con la misma apertura por avatar (auto, bajo, estudio, cine en casa). Destino sugerido: **Portugal** (validado). Con `caixas acústicas projetos` PT da 0 incluso con ALL: hueco. Italia, Francia y Rumania no: el molde «40 proyectos de cajas» ya entró ahí esta semana. Lo trajeron Croba (fábrica de clones, 27-11) en IT/FR y Újra Mi en RO.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=826697910518461&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=826697910518461&search_type=page&media_type=all) · los más viejos: [03-11](https://www.facebook.com/ads/library/?id=1051176187964418) · [03-11](https://www.facebook.com/ads/library/?id=2371523443618233) · [13-11](https://www.facebook.com/ads/library/?id=3982013501975551)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, el formato (PDF, DWG o SketchUp) y si los planos son propios o recopilados (derechos). También si «Academia» esconde un curso detrás.
- Score 2/4 (duplicación: título ×20; hueco PT con ALL; longevidad 25 d y volumen 30 no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 «PACK LÁMPARAS 3D™ — Convierte tu impresora 3D en una máquina de vender» — Emprender y elevarse CO·ES · `oficios-digitales/guias-cricut/laser-cnc-archivos` → `impresion-3d-stl` · 2026-11-28 · sesión ES
- **Qué es:** pack para dueños de impresora 3D: por el título, son archivos de lámparas para imprimir y revender. La página corre además un PACK MACETAS 3D™ y moldes de ropa para mascotas. Cobra en USD. La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 17/28 en la oferta de lámparas** (re-conteo propio), en un solo page_id. La página entera da 27/38 en CO y 27/39 en ES. Los 17 ads del 10-11 siguen todos prendidos (18 d) y sumó tandas nuevas el 23, 24 y 25-11, 11 ads más: está escalando. El título de lámparas se repite ×17 dentro de la cohorte. Página fantasma, con 6 fechas de creación.
- **Qué hacer:** modelar tal cual: pack de archivos STL de lámparas con el ángulo «tu impresora 3D, una máquina de vender». Destino sugerido: **Italia** (validado). Con `lampade 3D` IT en ALL solo aparecen lámparas físicas y tiendas, ningún pack de archivos. Los packs STL que corren en IT son genéricos y en inglés (Printodd, kreatyx). México no: la misma página ya pauta ahí.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1618144998331693&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1618144998331693&search_type=page&media_type=all) · los más viejos: [10-11](https://www.facebook.com/ads/library/?id=1138978028625745) · [10-11](https://www.facebook.com/ads/library/?id=948397911476770) · [10-11](https://www.facebook.com/ads/library/?id=1158019273412447)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta confirmar que vende archivos (STL) y no la lámpara física. También el precio, cuántos modelos trae y si incluye licencia comercial.
- Score 2/4 (duplicación: título ×17 en cohorte; hueco IT con ALL; longevidad 18 d y volumen 17 no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-28, mañana · B perforar `laser-cnc-archivos`)**
- Jarvis 3D (760327487162106): CO=ES 12/21, 8 tandas entre el 12 y el 26-11. Todos los títulos vienen vacíos (cuenta ARS), así que la oferta no se ve. Ver un snapshot en la PC: si vende archivos 3D, pasa la vara.
- Pack de Plantillas (108486535276295): 18/31, 8 fechas. Es multipack: el pack láser/MDF («TOCA AQUI PARA ACCEDER AL PACK» y su versión en inglés) llega a unos 10 en cohorte, y el producto no se lee.
- The Leather Blueprint (1111361138727626): bajó de 40/44 (23-11) a **32/≥50 CO · 32/≥50 ES**, en inglés y con el «Black Friday 50% Off». Ya fue señal; sigue sin destino libre.
- Ola de moldes de cuero y planos de carpintería, toda de esta semana: El Molde Maestro de Cuero 0/9 (el mismo creativo en Proyectos Carpinteros), Arsenal del Marroquinero 2/2, Planos & Madera 0/6, Biblioteca Digital 0/10 ES y La Biblia del Maestro Carpinter 0/4. Re-medir el 2026-12-05.
- Croba (550882744784458, IT/FR): fábrica de clones multinicho. Ya llevó el molde de planos de cajas («40 progetti di casse già disegnati», «40 plans de caissons d'enceintes») a IT y FR el 27-11. También corre moscas de pesca, reparación de placas, planners y actividades 0-3. Vigilarla: muestra adónde van los moldes hispanos.
- Grabado láser y CNC: ninguna cohorte. Solo aparecen talleres por encargo, máquinas xTool, clínicas de depilación y megapacks láser de 0-3 d (+300.000/+700.000 archivos). `grabado madera archivos` ES es cementerio con ALL.

ES 2026-11-27 (tarde · B perforar `oficios-digitales/guias-cricut/archivos-svg-corte`): nada que pase la vara; se barrió cajas y empaques para cortar, fiestas y toppers, arte en capas / papel 3D, diseños para vinil y estampado, megapacks SVG y accesorios cortados (aretes, llaveros, moños) (30 kw × CO/ES + ALL en 6 ceros).

**Señales del día ES (2026-11-27, tarde · B perforar `archivos-svg-corte`)**
- Maku (104858508591025): ES 22/≥50 (re-conteo propio, 65 estimados) · CO 14/≥50, 6 tandas entre el 16-09 y el 25-11, 72 d. Pasa en números, pero el 100 % de los títulos dice «DESCARGA TU GUÍA AQUÍ 👉» sin tema ni precio, y en ALL corría «Regístrate ahora» (webinar) en dic-2025. Entró por `decoración fiesta plantillas`. Ver el snapshot 1515709480319839 en la PC: si es una guía de decoración vendida (y no un webinar), es tarjeta.
- PlantillasPremium (706886615847222): creció de 10/34 (25-11) a **20/46 CO · 20/42 ES**, 7 fechas. Sigue siendo megapack «+500.000 diseños para imprimir» + «+750 moldes navideños»: riesgo de derechos. Abrió un clon de corte láser (1434763969725651, «+700.000 archivos», 0/13, de ayer). Re-medir el 2026-12-02, como estaba.
- Pixelpack (116045223625247): CO 40/≥50 · ES 38/48, 118 d, 13 fechas; reactivó el 24-11. Megapack de reventa con diseños de anime: riesgo de derechos (ya fue señal).
- Ola de megapacks láser «+300.000 / +700.000 archivos» a US$6,90 (Mega pack, Vector Láser Studio, Supreme Lab, Plantillas Premium láser): todos de 0-3 días, sin cohorte. Carrera de precio, observar.
- Hueco: nadie vende en CO/ES arte en capas (shadow box, mandalas o lámparas de papel) como archivo; `mandalas en capas` CO es cementerio con ALL y `cake topper archivo` también (CO y ES).
- Neutral Nature ES 50/≥50 y Diseñando Eventos CO 14/17 siguen firmes: ya tienen tarjeta o señal. Maestra de las Cajas, la única pura del nodo, sigue chica: 3/9 (55 d).

### 🎯 «Kit Farmacología Ilustrada» + guía visual de GLP-1 para la consulta — Estudia Sencillo ES·CO · `educacion-profesional/fichas-visuales-estudio/salud` → `farmacologia-ilustrada` (nuevo) · 2026-11-27 · sesión ES
- **Qué es:** kit digital de farmacología dibujada, «sin memorizar» («Domina Farmacología Sin Memorizar 🧠», «Kit Farmacología Ilustrada: sin rodeos»), más una guía visual clínica sobre GLP-1 para médicos y nutricionistas («Responde cada duda de GLP-1 con fuentes», «Qué te toca hacer y cuándo derivar»). Cobra en USD; la API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **ES 40/50** (re-conteo propio, 126 estimados: piso) y **CO 34/50** (153 estimados), en un solo page_id. 7 tandas entre el 06 y el 26-11, sin apagar ninguna; el ad más viejo visible lleva 21 d y hay otro entregando desde el 03-11. Operador vivo: creó ads hoy. Página fantasma. El mismo operador ya abrió FR («Pharmacologie Simplifiée», un título dice literal «Estudia Sencillo | …»), y el molde está copiado en IT, RO, PL, HU, CZ y GR.
- **Qué hacer:** modelar tal cual: farmacología en dibujos + una guía corta de un tema caliente de consulta (GLP-1) como segundo SKU · destino sugerido **Turquía** (validado): con `farmakoloji` TR en ALL solo sale ruido (dramas, preparadoras del TUS) y nadie de la red. Ir rápido: la red tradujo el molde a 8 idiomas en semanas. IT, FR, RO, MX no: ya están tomados por la red y sus clones.
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=113453315134646&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=113453315134646&search_type=page&media_type=all) · los más viejos: [GLP-1 (06-11)](https://www.facebook.com/ads/library/?id=1104027489107843) · [ídem (06-11)](https://www.facebook.com/ads/library/?id=1463229653544602) · [Farmacología (20-11)](https://www.facebook.com/ads/library/?id=1009922384836829)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, cuántas fichas trae y si la guía GLP-1 es un SKU aparte.
- Score 2/4 (duplicación: «Domina Farmacología Sin Memorizar» ×5 y el ángulo GLP-1 repetido; hueco TR con ALL; longevidad 21 d no llega; volumen 40 es piso) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 «Toda la carrera, ya resumida»: resúmenes de las 26 materias de Medicina, en app y en PDF para imprimir — Cuaderno de Medicina - APP CO · `educacion-profesional/fichas-visuales-estudio/salud` → `resumenes-carrera-medicina` (nuevo) · 2026-11-27 · sesión ES
- **Qué es:** «+2.600 resúmenes» de las 26 materias de la carrera, «del 1.er semestre al internado», en una app y también en PDF para imprimir y anillar («Imprime y anilla tu cuaderno», «¿Cuarenta PDFs sueltos?»). Cobra en USD; la API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 35/50** (re-conteo propio, 175 estimados: piso) en un solo page_id. 8 tandas entre el 04 y el 26-11, ninguna apagada; el ad más viejo lleva 22 d. Título «Toda la carrera, ya resumida» ×9 y cinco ángulos más repetidos ×3. Página fantasma. El molde ya corre traducido en RO, PT, IT, HU, SK, CZ y PL («Caietul Studentului la Medicină», «Caderno de Medicina», «Orvosi Jegyzetfüzet»…): una red que lo multiplica.
- **Qué hacer:** modelar tal cual, en PDF anillable (sin app): «toda la carrera de Medicina resumida, materia por materia» · destino sugerido **Turquía** (validado): `tıp özetleri` TR da 9 resultados con ALL y ninguno vende resúmenes; `tıp fakültesi ders notları` TR solo trae novelas. El resto de Europa ya lo tiene la red. Alternativa: el mismo molde para otra carrera de salud en un destino libre (validar con ALL).
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1372929795909878&search_type=page&media_type=all) · los más viejos: [Toda la carrera, ya resumida (04-11)](https://www.facebook.com/ads/library/?id=1804866317085977) · [Recorre la app por dentro (04-11)](https://www.facebook.com/ads/library/?id=2076896776337054) · [carrusel «Páginas reales del cuaderno»](https://www.facebook.com/ads/library/?id=1152513053890061)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio y si es pago único o suscripción a la app.
- Score 2/4 (duplicación: título ×9; hueco TR con ALL; longevidad 22 d y volumen 35 es piso) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-27, mañana · A huella)**
- Clara - Loncheras Saludables (1112878781915559): recetas para loncheras infantiles, CO ≥30/50 · ES ≥24/50, pero solo 2 tandas visibles (11 y 17-11): no pasa el filtro de zombis por API. Re-medir el 2026-12-01.
- Diseñando Eventos (104933269211198): sigue firme, CO 14/17, 8 tandas, 72 d (imprimibles navideños, de egresados y calendarios de adviento). Ya fue señal el 25-11.
- Darrit Store (657408760792590): cursos grabados de capricultura y piscicultura a $10.000 COP, CO 12/12, pero todo de una tanda del 22-07 y nada nuevo: posible zombi.
- Instituto La Palabra (799374959915226): 26/26 en CO y ES, 275 d, ningún ad en 30 días y producto invisible (títulos «⭐ 4.8/5»): ver el snapshot 1651481915871346 en la PC.
- Entrepedia (110261508293707): biblioteca con derechos de reventa a $97, CO 21/≥50: no es bajo ticket.
- Claridad y Acción CO 50/50 · ES 50/50 (52 d) y la red Aprendia (Guías Paso a Paso Aprendia CO 10/12) siguen firmes: ya tienen tarjeta.

ES 2026-11-26 (tarde · B perforar `oficios-digitales/guias-cricut/cricut-silhouette`): nada que pase la vara; se barrió guías de Cricut Design Space, Silhouette Studio, tablas de materiales/temperaturas, stickers imprimir-y-cortar, proyectos y plantillas, y otras máquinas (30 kw × CO/ES + ALL en 4 ceros).

**Señales del día ES (2026-11-26, tarde · B perforar `cricut-silhouette`)**
- Crea&emprende online (613506495180789): CO 18/24 · ES 18/23, 7 fechas, 26,7 d. Cierra por WhatsApp, pero los títulos solo dicen «Chatea con nosotros» ×14 y «Quiero más información» ×6: el copy no deja ver la oferta (probable curso de Cricut/vinil «con plantillas de práctica»). Ver el snapshot 1565555452256968 en la PC.
- Espacio Creativo (510930015432339): CO=ES 11/12, 148 d, WhatsApp con «Separa tu cupo»: curso con cupos, probablemente en vivo.
- Silhouette Experts (111113768359244): CO 47/≥50 · ES 19/25 de una sola tanda (11-11), clase gratis en BRL hacia un curso. Re-medir el 2026-12-03.
- Biblioteca Creativa (1244762302063129): bajó de 10/25 a **6/16**; abrió una página clon (1448302685034114, 0/4, 23-11) y empuja un 2º SKU, «+80 Fichas de Configuración para Silhouette». Neutral Nature sigue ES 47/≥50: ya tienen tarjeta.
- Hueco: nadie vende en CO/ES la «tabla de temperaturas y cortes» para vinil/Cricut en PDF (`vinil textil temperatura` ES y `vinilo textil guía` CO: 0 con ALL).

### 🎯 «Borda en papel desde hoy»: plantillas para imprimir, perforar y bordar sobre papel — Cofre de cursos ES·CO · `manualidades/patrones-pdf/bordado` · 2026-11-26 · sesión ES
- **Qué es:** plantillas digitales para imprimir, perforar y bordar a mano sobre papel (tarjetas y cuadros bordados): «Borda en papel desde hoy», «Imprime, perfora y borda». Cobra en USD; la API no muestra el precio. SKUs nuevos esta semana: «Tarjetas de Navidad bordadas por ti» (21 y 24-11) y «¿Dónde la compraste? La hice yo» (24-11).
- **Por qué es ganador:** cohorte 7+/activos **ES 15/21** (re-conteo propio) y **CO 10/16**, en un solo page_id. El ad más viejo lleva 24 d; la cohorte tiene 2 tandas (30-10 y 12-11) y no apagó ninguna. El título «Borda en papel desde hoy» se repite 14 veces en la cohorte de ES. El 20-11 no pasaba el filtro de operador vivo (2 fechas); hoy tiene 4 fechas y ads de hace 2 d. Página fantasma.
- **Qué hacer:** modelar tal cual: «borda en papel» en PDF con plantillas perforables + pack de tarjetas de Navidad bordadas como bono de temporada · destino sugerido **Francia** (validado): con `broderie sur papier` FR hay 26 activos y ningún vendedor parecido vivo, y en ALL ya pasaron tres testers en noviembre (Chloé Martin «+200 modèles» a 14,99 €, The Creative Calm Space, Élise Moreau), hoy los tres apagados: demanda probada y vacante. Alternativa Rumania (`brodat pe hârtie` 0 activos, 4 testers apagados, Taller Kinu a 79 lei: puede ser cementerio). MX no: saturado.
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1274791699050244&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1274791699050244&search_type=page&media_type=all) · los más viejos: [Borda en papel (30-10)](https://www.facebook.com/ads/library/?id=1073480215716960) · [ídem (30-10)](https://www.facebook.com/ads/library/?id=1809213676789752) · [ídem (12-11)](https://www.facebook.com/ads/library/?id=2224156738452878)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, cuántas plantillas trae y si incluye video.
- Score 2/4 (duplicación: título ×14 en la cohorte; hueco FR con ALL; longevidad 24 d y volumen 15 no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 «Procuraduría 2027 en 150 páginas»: el temario de un concurso público resumido en un PDF (COP 31.900) — Mapasyresumenes CO · `educacion-profesional/fichas-visuales-estudio` · 2026-11-26 · sesión ES
- **Qué es:** guía digital que resume en 150 páginas el temario del concurso de la Procuraduría colombiana 2027 («Todo el temario», «Admitido no es nombrado»). Precio en el título: **COP 31.900**. El mismo operador ya probó el molde con oposiciones españolas (12,90 €) y admisiones en PE/MX (S/ 33,90, MXN 179), y hoy solo pauta en CO.
- **Por qué es ganador:** cohorte 7+/activos **CO 20/36** en un solo page_id, con un solo SKU (título ×18 + «…ilustradas» ×2). Creció de 13 (23-11) a 20 y el 23-11 sumó ángulos nuevos sobre el mismo producto: operador vivo que escala. Página fantasma. En el borde: el ad más viejo lleva 7,8 d y casi toda la cohorte es una sola tanda grande (18-11).
- **Qué hacer:** modelar el molde, no la oferta: «el temario de <concurso público> en 150 páginas», a precio de impulso · destino sugerido **Rumania** (titularizare docente: con `subiecte concurs` RO solo hay Mesa Ligera, 1 ad del 24-11 en EUR) o **Portugal** (`concurso público`: 2 ads de un pack genérico brasileño en BRL). IT no: la red «La Mappa» ya corre una página por concurso. Validar con ALL el concurso puntual antes de producir.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=234866809700963&search_type=page&media_type=all) · los más viejos: [Procuraduría 2027 (18-11)](https://www.facebook.com/ads/library/?id=1428290769024150) · [ídem (18-11)](https://www.facebook.com/ads/library/?id=1441228874300655)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta ver el checkout y una muestra del PDF.
- Score 1/4 (duplicación: título ×18 en la cohorte; longevidad 8 d, volumen 20 y hueco confirmado no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-26, mañana · C operadores)**
- Estilismo Con Propósito (1341320769058929): la cohorte cayó de 38/50 · 35/50 a **CO 3/13 · ES 3/11** y hoy creó 10 ads nuevos: limpió o relanzó la cuenta; la tarjeta del 24-11 ya no pasa la vara. Re-medir el 2026-12-03.
- La botánica de Angélica (1158654217340196): la cohorte bajó de 26/50 a **9/27** (CO y ES). El 23-11 creó 18 ads con ángulo «emprender» («Tu primer producto natural», «6 cuadernos + 6 bonos + app»). Re-medir el 2026-12-03.
- Energía Rentable (656438854200927): CO 45/≥50 · ES 47/≥50, 49 d; nuevo CTA «MANUAL» (25-11). Producto invisible por API (comentario → DM): abrir el snapshot 1092160690183974 en la PC.
- Reino Hub (609309682275141): las tandas sobreviven (CO 28/32 · ES 28/33, 27,5 d); SKUs nuevos «Manual del Evangelista» (23-11) y «Guía para Plantar Iglesias» (24-11).
- LaOfi ES ≥31/50 · CO ≥32/50; Neutral Nature ES ≥47/50; Claridad y Acción ≥50/50 en los dos; Mundo de La Costura 33/33; Agendas Imprimibles CO 24/28 (abrió «Club Imprimible» el 25-11): siguen firmes, ya tienen tarjeta.
- Sofía Ramírez (221534091045377): la cohorte de chaquira asomó, **CO ≥12/50**, pero toda de una sola fecha (17-11) y en una página comodín con nombre de persona. Re-medir el 2026-12-01.
- Apagadas: Planos de Barro (0 incluso con ALL, el 23-11 tenía 31 activos), Escuela Fingerstyle, Imprime y Crea en CO/ES (último 30-10), Mari Carmen Ortega (de 23 a 3 ads).

### 🎯 Packs de diseños con semitono listos para imprimir en DTF («Diseños listos para imprimir» · «Únete al Lab») — Halftone Lab CO·ES · `oficios-digitales/guias-cricut/sublimacion-plantillas` → `dtf-camisetas` · 2026-11-25 (tarde) · sesión ES
- **Qué es:** packs digitales de arte con semitono (halftone), ya preparados para imprimir en DTF o serigrafía sobre camisetas. Los títulos ofrecen «Compra 2 packs, lleva 3», un «Complete Bundle Kit» y «Únete al Lab» (parece membresía); otro título habla de «sheet builder» (¿herramienta?). Cobra en USD; la API no muestra el precio. Corre en español y en inglés.
- **Por qué es ganador:** cohorte 7+/activos **CO 34/34** y **ES 12/12** (en ES solo creativos en inglés), en un solo page_id. No apagó ninguno de sus ads: dos tandas, del 23-10 (34 d) y del 03/04-11 (22 d). El ángulo «Únete al Lab / Join the Lab» se repite 12 veces en la cohorte de CO. Página fantasma, sin nombre de persona. Pasa el filtro de zombis por API, pero en el borde: 3 fechas UTC (2 tandas en hora local) y el último ad es de hace 21 d.
- **Qué hacer:** modelar el molde «pack de diseños con semitono para emprendedores DTF», en packs temáticos con el 3×2 de Halftone Lab y la biblioteca completa como upsell · destino sugerido **Grecia o Hungría con creativos en el idioma local**. Con `DTF designs` en HU/CZ/GR/PL/TR (ALL) solo aparecen máquinas e imprentas, más Mahe Print en inglés. IT y RO no: allí ya están HalftoneFlow (herramienta, EUR), Mundo Diseño (creativos en rumano) y el propio Halftone Lab. Diseños propios o con licencia: nada de personajes ni famosos.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=584549238084111&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=584549238084111&search_type=page&media_type=all) · los más viejos: [A bigger catalogue sells more (23-10)](https://www.facebook.com/ads/library/?id=1606246554573027) · [Art + halftone + sheet builder (23-10)](https://www.facebook.com/ads/library/?id=1780181649872063) · [Únete al Lab (03-11)](https://www.facebook.com/ads/library/?id=1045927715190366)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, si «Join the Lab» es suscripción, si el «sheet builder» es software y si los diseños usan figuras con derechos.
- Score 1/4 (duplicación: «Únete al Lab» ×12 en la cohorte; longevidad 34 d, volumen 34 y hueco confirmado no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-25, tarde · B perforar `sublimacion-plantillas`)**
- Pixelpack (116045223625247): CO ≥34/50 (61 estimados), 9 fechas. El 24-11 reactivó con 16 ads nuevos (megapack +500.000 diseños a US$9,99 y «Semitono Pro DTF»). Sigue siendo un megapack de reventa con riesgo de derechos. PixelPack LATAM (1320159831184828), con 27/39 y «+1 millón de diseños», es de la misma familia.
- PlantillasPremium (706886615847222): CO=ES 10/34, cuenta de 10 d. Su cohorte es el mismo molde de megapack «+500.000 diseños para imprimir», y desde el 19-11 suma «+750 moldes navideños». Re-medir el 2026-12-02.
- Mundo Sublimación (1123480224173576): 17/17, 125 d, sin ads nuevos desde el 28-08 (posible zombi). Smartsubli (659506740579643): 25/25, sin ads nuevos desde el 07-10; es una herramienta, no un pack.
- Academia Creativa (600663839792480): CO 26/26 · ES 19/19, 271 d, cierra por WhatsApp. Sigue siendo probable curso en vivo.
- `curso sublimación grabado` es un cementerio de marca personal (Alex Sublimazión). ES no tiene ningún vendedor digital propio en sublimación: todo son operadores LATAM o brasileños con segmentación amplia.

### 🎯 «Tu belén completo a ganchillo»: patrones para tejer el belén entero, figura a figura — Digital Shop ES · `manualidades/patrones-pdf/navideno-pesebre` · 2026-11-25 · sesión ES
- **Qué es:** patrones digitales de crochet para tejer el belén completo, figura a figura y «hasta Reyes». En ES lo llama belén y en CO «El Pesebre Completo a Crochet · 58 patrones». Ganchos nuevos: «El regalo para tu madre que teje», «Tu belén empieza por una figura», «El plan para tejer tu belén». Cobra en USD; la API no muestra el precio. Referencia: Puntada Maestra vende el mismo belén en ES por 24,99 €.
- **Por qué es ganador:** cohorte 7+/activos **ES 11/26** en un solo page_id (CO 0/8: allá recién arranca). La cohorte tiene 5 tandas (03, 05, 09, 15 y 16-11). El ad más viejo lleva 20,8 d, y hoy salieron ads nuevos: operador vivo que no apaga lo viejo. El título «Tu belén completo a ganchillo» se repite 11 veces dentro de la cohorte. Página fantasma. Medida el 16-11 (4/19) y el 23-11 (9/16): crece en cada medición.
- **Qué hacer:** modelar tal cual: «pesebre completo a crochet, figura a figura», en PDF con un calendario de tejido hasta el 6 de enero y el ángulo de regalo para la madre o abuela que teje · destino sugerido **México**. Con `pesebre crochet` MX hay 8 activos y 69 en ALL, ningún vendedor digital específico vivo, y el único que lo intentó (Crochetvibeshm) ya apagó. IT no: Digital Shop ya corre ahí (3/16), además de Puntada Maestra 4/10 y otros. PT es cementerio reciente. La ventana es corta: termina en Reyes.
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=552653941257698&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=552653941257698&search_type=page&media_type=all) · los más viejos: [Tu belén completo a ganchillo (03-11)](https://www.facebook.com/ads/library/?id=1472014478403063) · [ídem (05-11)](https://www.facebook.com/ads/library/?id=2348270839264822) · [ídem (09-11)](https://www.facebook.com/ads/library/?id=2245137396400179)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, cuántas figuras trae, si son PDF o videos y si hay upsell.
- Score 2/4 (duplicación: título ×11 en la cohorte; hueco MX con ALL; longevidad 21 d y volumen 11 no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 «247 Diseños de Amigurumis Navideños»: pack de patrones de crochet navideño — Flavia da Silva Araujo ES·CO·MX · `manualidades/patrones-pdf/navideno-pesebre` · 2026-11-25 · sesión ES
- **Qué es:** pack digital de 247 patrones de amigurumis navideños, vendido con un solo título en todos los ads. Cobra en USD; la API no muestra el precio. Por el nombre, el operador sería brasileño, pero no aparece ninguna cara en los títulos.
- **Por qué es ganador:** cohorte 7+/activos **ES 19/41**, **CO 10/32** y **MX 11/33**, en un solo page_id. La cohorte de ES tiene 6 tandas (02, 07, 12, 13, 15 y 16-11) y siguió subiendo hasta el 24-11. El ad más viejo lleva 22 d. El título se repite en los 41 ads. Pasó de 4/29 ES (18-11) a 12/27 (23-11) y hoy está en 19/41: escala sostenida en tres países.
- **Qué hacer:** modelar el molde, no la oferta: «biblioteca de +200 amigurumis navideños en PDF», con bonos por tema (adornos para el árbol, belén, regalitos para vender) · destino: **sin hueco confirmado esta temporada**. MX ya lo tiene la misma página. IT está ocupado (Katie McDow 7/35 con 101 patrones a 17 €, Sofia Bianchi 14/14 por confirmar). En RO, Christmas Crochet Club se apagó en días (cementerio). Tomarlo como molde para la temporada 2027, o medir PT/GR con ALL antes de decidir.
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=238104932713634&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=238104932713634&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=238104932713634&search_type=page&media_type=all) · los más viejos: [02-11](https://www.facebook.com/ads/library/?id=1067204843003652) · [07-11](https://www.facebook.com/ads/library/?id=2056762948226039) · [12-11](https://www.facebook.com/ads/library/?id=1765429484568283)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, el formato y si el creativo muestra a una persona.
- Score 1/4 (duplicación: título ×19 en la cohorte; longevidad 22 d, volumen 19 y hueco en destino no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-25, mañana · B perforar `navideno-pesebre`)**
- Bellas Oraciones CO (1230701833461285): 10/15, 7 fechas, 33 d, devocionales PDF en USD. Llega a 10 pero mezcla ofertas: 7 son del Rosario para imprimir y solo 3 de la novena. Re-medir el 2026-12-02.
- Alma con Fe CO (1252447024629943): 11/31, 35 d, en COP, con «Descárgalo ahora» y WhatsApp. La cohorte no deja ver qué producto vende; «Mi Pesebre de Adviento» es nuevo (24-11) y el «Kit de Juegos Bíblicos» roza un nicho excluido. Abrir en la PC el snapshot 1291189483122333.
- Emprende con Alma CO (707148429148795): ≥9/≥59, 10 fechas, 20 d, «Descarga ahora 📖🕊️». Puede pasar la vara, pero el producto no se ve. Abrir en la PC el snapshot 1073697072381279.
- Diseñando Eventos CO (104933269211198): 16/17, 70 d, imprimibles generalistas. La parte navideña son 6 de la cohorte («20 calendarios de adviento», «+1.000 imprimibles navideños»).
- Ola de recetarios navideños «para emprender» (Ana Costa, Cocina Moderna Academia, Cocina Con Plan) y «200+ Moldes de Cajas Navideñas» (Natalia Duarte): todo creado hace 0-2 d. Re-medir el 2026-12-02.
- Cero no descarta: `porcelana fría pesebre` = cementerio de noviembre (La Biblia de la Porcelana Fría y Libros Digitales Webstore, apagadas) · `novena imprimible` ES = hueco total con ALL · la novena es un mercado solo CO.

### 🎯 «Pack +25 Agendas 2027 listas para imprimir» (para revender) — Agendas Imprimibles CO·ES · `manualidades/patrones-pdf/papercraft-fiesta/papeleria-negocio` · 2026-11-24 (tarde) · sesión ES
- **Qué es:** pack digital de 25 agendas 2027 listas para imprimir y encuadernar, vendido a quien quiere revenderlas en su papelería («¿No sabes qué vender? Agendas 2027», «Una agenda para cada clienta», «De archivo digital a agenda terminada (paso a paso)»). Tiene un upsell mensual, el «Club Imprimible», y un canal de WhatsApp gratis para captar. Cobra en MXN; la API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 25/29** y **ES 20/24** en un solo page_id; unos 14 de la cohorte son del pack de agendas, más 6 sin título. Hay 8 tandas (24-08, 23-09, 14-10, 16-10, 17-11, 18-11, 20-11 y 22-11) y el ad más viejo tiene 92 días: el operador sigue subiendo ads y no apaga los viejos. Página fantasma. Cuidado: 11 de los 25 ads cumplen hoy justo 7 días.
- **Qué hacer:** modelar tal cual: «kit agenda 2027 para imprimir y vender», con 25 diseños, guía de encuadernado y precios sugeridos de reventa, en PDF, y un club mensual como escalón siguiente. Destino sugerido **Grecia o Hungría**, todavía sin medir. Italia, Rumania y Portugal ya tienen el molde de una red europea: en IT, Stampa, Rilega e Vendi («Kit Completo 2027 · 5.000+ file», 16,90 €, unos 30 ads desde octubre); en RO, Caiet Frumos («Kitul Agendei 2027», 15,90 €); en PT, Rowan House Press. Ángulo: «el producto que tus clientas compran en diciembre». La ventana es estacional y cierra en enero.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=637552659437337&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=637552659437337&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=637552659437337&search_type=page&media_type=all) · los más viejos: [70 diseños (23-09)](https://www.facebook.com/ads/library/?id=928392293250746) · [25 diseños en un pack (16-10)](https://www.facebook.com/ads/library/?id=1103647832422237) · [El precio por agenda te va a sorprender (16-10)](https://www.facebook.com/ads/library/?id=1901409727486499)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, si el pack es PDF o plantillas de Canva y cuánto cuesta el Club Imprimible.
- Score 1/4 (la longevidad de 92 días suma; volumen 25 < 50; duplicación chica, con 2 títulos ×2; el hueco en destino no está confirmado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 «Tu guía de cortes siempre a mano»: guía de cortes de cabello paso a paso — Estilismo Con Propósito CO·ES · `belleza/guia-cortes-peluqueria` · 2026-11-24 · sesión ES
- **Qué es:** guía digital de cortes de cabello para consultar «siempre a mano», un solo producto con creativos rotados (título idéntico en los 50 ads visibles). El clon Viana Laurent la vende como «+150 cortes femeninos paso a paso» y Aprende y Crece (MX, de hoy) como «80 cortes paso a paso, una página por corte». Cobra en USD. La API no muestra el precio ni si es PDF o app.
- **Por qué es ganador:** cohorte 7+/activos **CO 38/50** (85 est.) y **ES 35/50** (89 est.) en un solo page_id; los dos son piso (tope de 50). Siete tandas: 06, 07, 08, 09, 14, 21 y 24-11, la última hoy (operador vivo, deja vivas las viejas). Ad más viejo visible: 18 d. Página fantasma, sin persona. Dos operadores más ya la copian.
- **Qué hacer:** modelar tal cual: «+100 cortes paso a paso, una página por corte», PDF para el celular y para imprimir, con avatar peluquera que arranca o estudiante de peluquería · destino sugerido **Italia**: con `guida tagli parrucchieri` IT (ALL, 55) solo aparece Haircut Atlas («96 tagli passo dopo passo», 4 ads de fines de octubre) y un ad de Mind Co; el resto son advertoriales «tagli over 60» y salones. MX no: ya tiene un clon de hoy. Ángulo: «el corte que te piden, sin buscar videos con la clienta en la silla».
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1341320769058929&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1341320769058929&search_type=page&media_type=all) · los más viejos: [06-11](https://www.facebook.com/ads/library/?id=1129064513197285) · [06-11](https://www.facebook.com/ads/library/?id=1635782974897635) · [07-11](https://www.facebook.com/ads/library/?id=1092687137098883)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, si es PDF o app, cuántos cortes trae y si los creativos muestran a una peluquera (cara) o solo las páginas.
- Score 2/4 (duplicación: título ×50; hueco IT con ALL; longevidad 18 d y volumen 38 no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 «Tus 52 clases, listas para dar»: un año de clases de yoga armadas para instructoras (+ pilates) — Impulsar Digital CO·ES · `deportes/planes-clases-yoga-pilates` · 2026-11-24 · sesión ES
- **Qué es:** pack digital de 52 clases de yoga planificadas, «una por semana», para instructoras que improvisan; el 24-11 sumó el SKU «104 clases de pilates, listas para dar». Ganchos: «Basta de improvisar tus clases», «Dejá de armar la clase en el auto 🚗», «Te falta un sistema, no posturas», «Mirá una clase por dentro 📖». Copy en voseo (operador AR), USD. La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **ES 10/23** y **CO 10/23** en un solo page_id, justo en la vara. Cinco tandas (04, 10, 18, 20 y 24-11), ad más viejo 20 d; nunca apagó la tanda del 04-11 y ahora abre un segundo SKU sobre el mismo molde. Página fantasma. Es chico: entra por la vara, no por el volumen.
- **Qué hacer:** modelar «52 lezioni di yoga pronte da insegnare» (PDF: secuencia, tiempos, variantes y música por clase) y, si el pilates prende, el combo · destino sugerido **Italia**: con `lezioni pronte yoga` IT (ALL) solo hay cursos de anatomía para profes (KINEA) y un atlas de posturas de 1 d (Atelier Nova): nadie vende las clases armadas. Alternativa **MX** (`clases yoga listas` ALL: solo anatomía para profes y estudios físicos). Ángulo: «tu año de clases resuelto un domingo».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1282636054941712&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1282636054941712&search_type=page&media_type=all) · los más viejos: [Tu año de clases, ya armado (04-11)](https://www.facebook.com/ads/library/?id=2274569203276818) · [52 clases, una por semana (04-11)](https://www.facebook.com/ads/library/?id=1368457328535495) · [Tus 52 clases (10-11)](https://www.facebook.com/ads/library/?id=1151985503986970)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, el formato (PDF, videos o app) y qué trae cada clase.
- Score 1/4 (hueco IT con ALL; longevidad 20 d, volumen 10 y duplicación baja no llegan) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-24, tarde · B perforar `papercraft-fiesta`)**
- Crea&emprende online (613506495180789, no es la Crea y Emprende del 09-11): **CO 18/21 · ES 18/21**, 6 tandas desde el 30-10, todo por WA/Messenger («Chatea con nosotros», «Habla con un asesor», «Incluye plantillas de practica»). Pasa el volumen, pero sin copy no se ve la oferta: parece un curso de papelería con asesor. Verificar en la PC.
- Manualidades Idearte: CO 14/17 (15/17 el 21-11). Sigue estable, con cursos con certificado por WA.
- Papeleria Digital (1286871437843547, USD): CO=ES 17/17, pero en 2 fechas (24-10 y 03-11), con un título único «4.9/5» y el producto invisible. Posible zombi.
- Elizabeth Colombia CO 12/12 en tres ofertas de 4 (una es invitaciones XV editables a $11.900 COP) · Crea Con Vivi Glow CO 10/10 (7 son «+500 plantillas Canva»): ninguna llega a 10 con una sola oferta.
- Luna de Papel (casitas de papel) CO 9/9 · ES 6/6, todo de un lote del 09-11. Re-medir el 01-12.
- Lena Braun: ≥50 en CO y ES, todo del 20 al 23-11 («200+ Aldea Navideña», moldes de Navidad y otros nichos). Re-medir el 01-12.
- Lanzamientos: Topos de Luxo («+85.000 diseños para cake toppers», 24-11) y Papelaria Creativa («+200 moldes Canva + letras 3D», US$9.90). Ambos son operadores BR vendiendo en español.
- Papercraft 3D: cementerio en CO/ES. En ALL hay 340-364 ads (Pack Maestro +3.500 moldes, dinosaurios 3D, «cuesta $2, se vende a $20»), todos de abril a agosto, y hoy no queda ninguno activo.

**Señales del día ES (2026-11-24, mañana · A huella)**
- Silvia Menéndez (111642171338135): **ES 39/39 · CO 40/40** (179 d), kit de plantillas para escribir un libro («Escribe tu libro paso a paso», «Descarga tu Kit»). Pasa el volumen, pero la página es un nombre de persona metido en el título: probable marca personal, verificar la cara en el [snapshot de 179 d](https://www.facebook.com/ads/library/?id=3390261887802411).
- Atril Estudio (1282575998279080): **ES ≥36/50** (249 est.) · CO ≥17/50, 19 d, un solo título «⭐⭐⭐⭐⭐ 4.9 / 5 Estrellas»: el producto no se ve por API. Verificar en la PC.
- Caroline Machado (512478251941670): 15/21 CO=ES (17 d), título único «+1872 Opiniones positivas», salió por `planificador digital`: producto invisible.
- Finanzas Total (380017768538870): CO 12/12 · ES 11/11, pero son dos SKU de 6 (ISO 14001 en Excel y dashboard de mantenimiento): ninguna oferta llega a 10. Re-medir 2026-12-01.
- Clones nuevos de la guía de cortes: Viana Laurent 2/16 CO=ES y Aprende y Crece (MX, de hoy).
- Huellas basura: `acceso de por vida`, `guía paso a paso` (short-dramas), `calendario 2027`, `agenda 2027` (colegios, citas, impresos).

ES 2026-11-23 (tarde): nada que pase la vara; se barrió foami genérico, fofuchas, fieltro, navideño en foami, decoración de aula y flores/fiestas en goma eva (30 kw × CO/ES).

**Señales del día ES (2026-11-23, tarde · B perforar `goma-eva-fieltro`)**
- Elena Río (1389863360871936): sigue en **CO 15/15 · ES 11/11** (50,7 d). Sale con `moldes fieltro`, pero sus 15 ads dicen `moldes` y `tamaño real`, 10 dicen `PDF` y 9 `tela`, y ninguno `fieltro`: es la misma oferta de bordado que ya tiene tarjeta (20-11 tarde).
- Foami y goma eva en CO/ES = cementerio: la ola de 2025 está apagada (`moldes fomi` ES: 59 ads con ALL, 0 activos). Solo queda Mundo Creativo, 5/9 CO=ES («Pack +2000 Moldes de Goma Eva», 39 d).
- Ola navideña de fieltro sin cohorte: Feltprofit 0/32 CO·ES («Taller de Libros de Fieltro™»), Lena Braun 0/29 en moldes («Moldes De Navidad», «200+ Aldea Navideña»), Camila Navarro, Casa Fieltro y Mundo Fieltro. Re-medir el 2026-11-30.
- Formativa Digital Pro (927289300475651): CO 11/11 (95 d), pero sin ads en los últimos 30 días (posible zombi) y con WA «Hablar con un asesor» sin oferta en el copy.

### 🎯 «Recetas de cosmética natural»: ebooks + app con 6 bonos — La botánica de Angélica CO·ES · `hogar/cosmetica-natural-recetas` · 2026-11-23 · sesión ES
- **Qué es:** colección 100% digital de recetas para hacer cosmética natural en casa: ebooks + app, «+6 bonos de regalo», «Ebooks + App con 50% OFF». Ganchos: «Dejá de acumular recetas que nunca hacés», «Las recetas de la abuela, en tu celular», «+2.223 mujeres ya comenzaron». Copy en voseo (operador AR), cobra en USD. La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 26/50** (51 est.) y **ES 22/50** (55 est.) en un solo page_id. El ad activo más viejo lleva **112 d** (03-08) y hay 16 fechas de creación, la última del 22-11 (operador vivo, sube tandas cada 2-3 días). Es el operador hispano del molde que en GB corre The Beauty Crafts (tarjeta EN 16-11). Los clones de 0-2 d del 16-11 (Valentina Ríos, Cosmética Viva) no aparecen hoy en CO/ES.
- **Qué hacer:** modelar «+400 recetas de cosmética natural en tu celular» (PDF + acceso web tipo app) con el ángulo ahorro + saber qué tiene cada frasco · destino sugerido **Rumania**: con `rețete cosmetice naturale` RO (ALL) hay 34 ads en total, Crearis Digital (agosto) y 3 ads de Neuralforkids del 20-11; el resto son talleres presenciales y tiendas. Alternativa **Portugal** (el jugador fuerte cobra en BRL y sus ads son de jun-ago). MX e IT no: Angélica ya corre en MX e Italia tiene 4 operadores.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1158654217340196&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1158654217340196&search_type=page&media_type=all) · los más viejos: [+1033 mujeres (03-08)](https://www.facebook.com/ads/library/?id=1022843587388819) · [Dejá de acumular recetas (14-10)](https://www.facebook.com/ads/library/?id=1673116297605615) · [Ebooks + App 50% OFF (21-11)](https://www.facebook.com/ads/library/?id=4560685614145842)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, qué es la «app» (¿web app o app de tienda?), cuántas recetas trae y si la cara de Angélica aparece en los creativos (la página tiene nombre de persona; los títulos venden la colección).
- Score 3/4 (longevidad 112 d; volumen 26 en un page_id; hueco RO con ALL; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 Escalera de packs «50 X de Crochet» (ponchos, abrigos, blazers, vestidos, mantas, cestas…) — El Universo Del Crochet CO·ES · `manualidades/patrones-pdf/crochet-amigurumi/prendas-accesorios` · 2026-11-23 · sesión ES
- **Qué es:** catálogo de packs digitales por prenda o accesorio, cada uno con su tanda de ads: «50 Camisetas», «50 Pulseras», «50 Mantas para Sofá», «50 Cestas», «50 Pendientes», «50 Amigurumis para Bebés», «50 Vestidos», «50 Blazers» y, desde el 18-11, «50 Ponchos» y «50 Abrigos de Crochet». Cobra en BRL con copy en español (operador brasileño que traduce). La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO 38/50** (60 est.) y **ES 39/50** (59 est.) en un solo page_id. El ad más viejo lleva **82 d** (01-09) y hay 6 fechas de creación (01-04/09, 12-10, 18-11). El 18-11 subió 12 ads nuevos sin apagar los viejos: **ya no es posible zombi** (así estaba anotado el 18-11). Sin marca personal.
- **Qué hacer:** modelar la escalera como «50 prendas de crochet con patrón paso a paso», un PDF por prenda más un combo, abriendo con ponchos, abrigos y blazers (temporada) · destino sugerido **Rumania** o **Grecia**, en el idioma local: con `tipare croșetat` RO (ALL, 50) solo hay amigurumi (Mundo Digital, Nexora), bolsos (The Viral Crochet) y bebé; con `πατρόν βελονάκι` GR (ALL, 42) solo flores y un pack de 16,99 €. **Prendas = hueco en los dos.** Ángulo: «la prenda de temporada que te piden, hecha por vos».
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1283144374890089&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1283144374890089&search_type=page&media_type=all) · los más viejos: [50 Camisetas (01-09)](https://www.facebook.com/ads/library/?id=2195007471357890) · [50 Mantas para Sofá (03-09)](https://www.facebook.com/ads/library/?id=1542971240913296) · [50 Blazers (12-10)](https://www.facebook.com/ads/library/?id=1585907879661656)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, si cada pack trae patrón escrito o gráfico (o solo fotos de inspiración) y si vende los packs sueltos o en combo.
- Score 3/4 (longevidad 82 d; volumen 38 en un page_id; hueco RO/GR con ALL; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-23, mañana · C operadores)**
- The Leather Blueprint (1111361138727626): **ES 40/44 · CO 37/41** (196 d, patrones de cuero en inglés, EUR, «Black Friday: 50% Off 180+ Patterns»). Pasa la vara, pero el molde ya está clonado en IT (6 páginas, «Non erano le tue mani. Era il cartamodello»), PT (Oficina de Couro em Casa, Alma Artesana «180+ modelos») y en español (El Arsenal del Marroquinero, La Biblia del Cuero): sin destino libre.
- Mapaclpladder (1253942927808210): sube a **33/50** CO=ES (65 est., 33 d, 19 fechas; tarjeta del 16-11 con 25/50) y ya prueba en inglés («+200 Visual Maps for Automation»).
- Energía Rentable (656438854200927): **CO 50/50 (76 est.) · ES 50/50** (46 d, 4 fechas), todos «Comenta "Yo Quiero" y te envío el link» (comentario → DM). No se sabe qué vende: verificar en la PC.
- HIJOS DEL REY (1124309607441637): CO 23/29 · ES 22/29 (87 d, BRL), «Print & Play / ¡Imprime y úsalo!». No va a tarjeta hasta ver en el snapshot que no son juegos imprimibles (nicho excluido).
- Isabel Navarro 49/50 CO=ES (194 d), Planner Hoy Solo 3 ES 38/50, Creaciones con Alma CO 33/33: siguen firmes (ya tienen tarjeta).
- Apagadas o caídas: Med Spa Documents Kit, Lash Pro/Nail Pro Catálogo, Consultorio Nutri Listo, Psicologia & Recursos 2025, Arcano Luz, Mi Tarot Guiado, Eureka Aprende, CMDigital, Manual del Electricista Residencial, Impulso Digital IA. Edwindigital 26/26 sin ads nuevos en 30 d (posible zombi).
- Ola navideña: Digital Shop ES 9/16, Flavia da Silva Araujo ES 12/27 («247 Diseños de Amigurumis Navideños», un solo título), Puntada Maestra ES 5/40 (5 SKUs por 24,99 €): estacional, re-medir 2026-11-30.

ES 2026-11-22 (tarde): domingo de lint, nada que pase la vara; no se barrió nada (re-chequeo del lint de la mañana: nada cambió en la cola ES).

ES 2026-11-22: domingo de lint de la cola, sin caza ni tarjetas. Hay 33 tarjetas ES pendientes de revisión; 6 re-mediciones de operadores pasan al 26-11, 7 operadores con país principal fuera de CO/ES (y 0 en CO/ES) bajan a mensual (19-12), y 17 re-mediciones vencidas de nodos + la ola navideña Digital Shop van al C del lunes 23-11. Detalle en `RAW/cazas-auto/2026-11-22-es-lint-cola.md`.

ES 2026-11-21 (tarde): nada que pase la vara; se barrió macramé, pulseras de hilo, mostacilla/miyuki, bisutería/alambrismo, resina y emprender bisutería (30 kw × CO/ES).

**Señales del día ES (2026-11-21, tarde · B perforar `macrame-bisuteria`)**
- Manualidades Idearte (558732267318684): **CO 15/17 · ES 9/11** (116 d, 15 fechas, WA). Vende cursos online de manualidades con certificado: `curso` aparece en 16 de 17 ads y `bisutería`/`aretes` en 5. No aparecen `vivo` ni `presencial`. Es multi-curso y la oferta de bisutería no llega a 10. Verificar en la PC qué curso es, si es grabado y el precio.
- Academia Creativa (600663839792480): **CO 26/26 · ES 19/19** (268 d, WA). Es un curso de negocio de sublimación con certificado, pero `vivo` aparece en 15 de 26 ads: probable curso en vivo. Solo tiene 1 ad de los últimos 30 días.
- Escuela de manualidades (1071326689389327): CO 10/12 (87 d, 7 fechas). Vende un pack de cursos con «+3 cursos adicionales gratis» por WA, pero el producto no se ve por API.
- Sofía Ramírez (221534091045377): CO ≥50 activos (82 est.), todos de 5 días o menos. Vende «Artesanía en Chaquira: 8 guías con 200+ proyectos» y «Joyas Miyuki desde cero». La cohorte está oculta detrás del tope y la página también corre crianza. Re-medir el 2026-11-28.
- Hilo Propio (1361803930343915): 7/11 CO=ES, con «Kumihimo Fácil: 30 pulseras paso a paso» (USD, 2 fechas). Es el único digital de pulseras.
- Cementerio: `tapiz macramé` ES (ALL 270), donde Marija Marković («Biblioteca de Macramé +1.000 proyectos») y La Biblioteca del Macrame se apagaron. Huecos: `chaquira patrones` CO/ES y `telar mostacilla` ES (0 también en ALL).

### 🎯 Packs «50 proyectos de costura en tela, con patrones» (bolsas, mochilas, estuches, neceseres, delantales, adornos) — Mundo de La Costura CO·ES · `manualidades/patrones-pdf/costura-moldes` · 2026-11-21 · sesión ES
- **Qué es:** un catálogo de packs digitales por tema: «50 Bolsas de Tela», «40 Mochilas de Tela», «50 Estuches», «50 Neceseres», «50 Delantales», «50 Adornos Navideños», «50 Piezas para Bebés» y, desde el 19-11, «50 Sombreros Bucket con Patrones» y «50 Blusas». Cobra en BRL y algún título trae portugués filtrado: es un operador brasileño que traduce al español. La API no muestra el precio.
- **Por qué es ganador:** cohorte 7+/activos **CO ≥32/50** (66 est.; los 16 que no se ven son más viejos, ~48 estimados) y **ES ≥34/50** (64 est.), en un solo page_id. Escalona tandas de 6-12 ads por SKU sin apagar las viejas: 12-09, 17-09, 24-10, 28-10, 18-11 y 19-11. El ad más viejo activo lleva **70 d** y lanzó una tanda nueva hace 2 d (operador vivo). Página sin marca personal.
- **Qué hacer:** modelar el catálogo como **«50 proyectos de costura en tela para hacer y vender, con patrones en tamaño real»**, empezando por bolsas + neceseres + estuches (los SKUs más viejos vivos) y Navidad como estacional. Destino sugerido **Grecia**, en griego: con `πατρόν τσάντες` GR (ALL, 29) solo salen patrones de cuero y con `πατρόν ραπτικής` la ola LATAM es de ropa (Ελένη Καραγιάννη, 4-5 d). Mundo de La Costura ya llega a GR (19) e IT (56), pero con creativos en español. Ventana corta: esta semana entraron testers de moldes en IT, PT, RO, CZ y HU. Ángulo: «convertí retazos en bolsas que se venden».
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1349247861598328&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1349247861598328&search_type=page&media_type=all) · los más viejos: [50 Piezas para Bebés (12-09)](https://www.facebook.com/ads/library/?id=1084811354183161) · [50 Estuches (17-09)](https://www.facebook.com/ads/library/?id=1635273704701756) · [50 Bolsas (24-10)](https://www.facebook.com/ads/library/?id=1790074478750228)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber la landing, el precio, el formato exacto (PDF con patrones o videos) y si vende los packs sueltos o en combo.
- Score 2/4 (longevidad 70 d; hueco GR en griego con 2 kw + ALL; volumen ~48 est., no 50; duplicación ≤7 por título) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-21, mañana · B perforar `costura-moldes`)**
- Arte en Tus Manos (1350045274849539): sube a **CO 35/41 · ES 33/33** (7 fechas, ~26 d, BRL). Sigue sin destino libre: el molde de moldes de ropa ya entró esta semana en IT, PT, RO, GR, CZ y HU.
- Atlas de Moda (1457280554129538): **CO ≥41/100 · ES ~40/52** (≥22 d, USD), «más de 600 referencias con su nombre». Parece un glosario visual de moda, no moldes: verificar en la PC qué vende.
- Dra Martha Cecilia (674547175751297): CO 16/25 (40 d, 7 fechas). Vende moldes de muñecas de trapo para vender, con «recibe primero y paga después». La página tiene nombre de persona: verificar la cara en la PC.
- Yuli Creativa (1153715804488611): CO 12/12 (31 d, solo 3 fechas). Vende material de bolsos, mochilas y cartucheras, pero el producto no se ve por API.
- Costura creativa (157829814080816): CO 12/13 = ES (~204 d). Es un «Curso online de Bikinis»: verificar en la PC si es grabado.
- Aprende con maju (106199005407214): CO 13/13 (~95 d), sin títulos y con un tema dudoso (solo 3 de 13 ads dicen moldes). Gonzalo de Souza (403077443784885): CO 14/37 con «Método GDS», probable marca personal.
- Cementerios en ES: `moldería PDF`, `moldes muñecas tela`, `muñecas trapo moldes` y `moldes camas mascotas`. Educa Online y Emprendedores se apagaron en CO (quedan 3 ads en EC y 3 en BO).

### 🎯 PDF de dibujos y diseños para bordar a mano, con acceso inmediato — Elena Río CO·ES (+MX) · `manualidades/patrones-pdf/bordado/riscos-dibujos-pdf` · 2026-11-20 (tarde) · sesión ES
- **Qué es:** un PDF de dibujos y diseños para bordar a mano. Las sondas sobre la página lo confirman: `PDF` aparece en 14 ads, `diseños` en 14, `bordar` en 7, `acceso inmediato` en 5 y `dibujos` en 3. El título de todos los ads es «⭐⭐⭐⭐⭐ (4.8/5.0)», es decir, prueba social en vez del nombre del producto. Cobra en USD. La API no muestra el precio, cuántos diseños trae ni el nombre exacto del producto.
- **Por qué es ganador:** cohorte 7+/activos **CO 15/15** y **ES 11/11** (MX 18/18): toda la tanda activa tiene 7+ días. Hay 11 fechas de creación entre el 04-10 y el 06-11, sin apagar tandas, y el ad más viejo activo lleva **46 d**. Es un solo page_id. Es lo único del nodo que pasa la vara. Cofre de cursos llega a 15 en ES, pero con solo 2 fechas de creación (no pasa el filtro de operador vivo), y el resto del bordado en CO/ES está en 9 o menos.
- **Qué hacer:** modelarlo como **«Más de 300 dibujos para bordar a mano: imprimí, calcá y bordá»**, en PDF por temas (flores, letras, Navidad, bebé, religioso), con guía de puntadas y tamaño real por bastidor. Destino sugerido **Grecia**, en griego: con `σχέδια κεντήματος` GR (ALL, 71) solo aparecen matrices de máquina (Sofia Art and Craft) y tiendas. Elena llega a GR, pero con creativos en español. IT, PT y RO **no** sirven: esta semana se llenaron de packs de riscos (Nexora Italia, Linda Ferreira a €12,90, Maria Rita a 14,90 €, Taller Kinu). Ángulo: «no sabés dibujar, no importa: imprimí el diseño y empezá a bordar hoy».
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1389863360871936&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1389863360871936&search_type=page&media_type=all) · el más viejo (04-10): [ad](https://www.facebook.com/ads/library/?id=1567188848045986) · el más nuevo (06-11): [ad](https://www.facebook.com/ads/library/?id=991473384038977)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber la landing, el precio, cuántos diseños trae y si el creativo muestra una cara (la página tiene nombre de persona).
- Score 2/4 (longevidad 46 d; hueco GR con 1 kw; volumen 15, no 50; duplicación no medible) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo; el producto sale de sondas `search_terms` sobre la página.

**Señales del día ES (2026-11-20, tarde · B perforar `bordado`)**
- Cofre de cursos (1274791699050244): **ES 15/15**, CO 10/10 y MX 10/10, con «Borda en papel desde hoy» (plantillas para imprimir y perforar, USD). Tiene solo 2 fechas de creación (30-10 y 12-11) y 18 d, así que no pasa el filtro de operador vivo. Re-medir el 2026-11-27.
- Ola de «bordado en papel» de 0 a 2 días: Valentina Morales CO 0/10 («500 patrones», BRL), Aprende Ya CO 0/18, Valentina Ríos 0/9 y Hoja & Hilo. Re-medir el 2026-11-27.
- Sofia Miller Matrices y Bordados (1043621755501069): CO 8/9 (5 meses, 5 fechas). Vende matrices de máquina a US$ 7,90. Es longeva, pero le faltan 2 para la vara.
- Bordados y Ponchados desde cero (644618125398589): 8/9 en CO, ES y MX (97 d, 7 fechas). Es un curso de ponchado Wilcom «Antes de inscribirte»: verificar en la PC si es grabado o en vivo.
- Angela Castro (1281640281699163): MX 10/10, CO 9/9, ES 8/8, con «+500 moldes · Acceso inmediato» (BRL). Tiene una sola fecha (06-11) y parece costura.
- Cementerios navideños de punto de cruz (BR, apagados en días): Pieza Justa, Vida de Fé (US$ 9,90) y Prof Priscila (US$ 5). `abecedario bordado` y `punch needle patrones` también son cementerios en CO/ES.

### 🎯 «Tu planificación de Inicial lista: +500 actividades» (pack de actividades para la docente de nivel inicial, en 4 idiomas) — Rachel Bennett ES·CO (+MX, IT, PT, DE) · `docentes/planificacion-inicial` · 2026-11-20 · sesión ES
- **Qué es:** un pack de más de 500 actividades listas para que la maestra de inicial o preescolar tenga hecha la planificación. Cuesta **$9.90** en la versión en español y **5 €** en italiano, portugués y alemán («Oggi solo 5 €», «Deine Kita-Planung ist fertig»). La misma página corre la oferta en 4 idiomas. La API no muestra el formato exacto (se infiere PDF) ni qué trae el pack.
- **Por qué es ganador:** **CO 18/19** en español (tandas del 02-11 y del 13-11, 18 d) y **ES 21/≥50** (76 estimados; 21 es piso porque los 26 que no entran en el tope serían más viejos). Tiene 6 tandas vivas en ES y crea ads todos los días, así que no es zombi. Es un solo page_id con títulos de producto y sin «mi método». El mismo título se repite ×18 en la cohorte de CO.
- **Qué hacer:** modelarlo como **«La planificación anual de inicial, hecha: 500 actividades por mes y por área»**, en PDF imprimible con índice por semanas. Destino sugerido **Rumania**, en rumano: con `activități grădiniță` RO solo aparecen juguetes, jardines y libros físicos, más un tester digital de 0 d con otro producto. Rachel llega a RO, pero con ads en italiano y alemán. Segunda opción: **Grecia**, pero hay que moverse rápido: Mesa Ligera, una página hispana, ya corre «200 δραστηριότητες» para el νηπιαγωγείο, con 2 ads de 4 d. Ángulo: «dejá de planificar el domingo a la noche».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=280579905138659&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=280579905138659&search_type=page&media_type=all) · el más viejo en CO (02-11): [ad](https://www.facebook.com/ads/library/?id=1825883255210771) · en alemán: [ad](https://www.facebook.com/ads/library/?id=2367774614055087)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber la landing, el precio final con bumps, qué trae el pack y si el creativo muestra una cara (la página tiene nombre de persona).
- Score 2/4 (duplicación ×18 por título; hueco RO con 1 kw; longevidad 18 d; volumen 21 piso, no 50) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-20, mañana · A huella)**
- Planner Hoy Solo 3 (1280820831792286): **ES 39/49** (13 fechas, 21-10 a 19-11). Ya tuvo tarjeta el 10-11 (21/35) y el 12-11 estaba en 30/41. Sigue creciendo sin apagar tandas.
- Mente Ordenada (1084424138077543): CO 0/16 («Vacía tu cabeza en 10 minutos», 16-11). Es un clon del planner de vaciar la cabeza. Re-medir el 2026-11-27.
- Atelio Guides (1363006713573237): ES 0/≥50 (67 estimados). Fábrica multiproducto (guías por raza de perro, carpeta familiar o testamento, crianza) con tandas del 13 al 20-11. Re-medir el 2026-11-27.
- Master Educativo MegaPacks (109636082179917): ES 0/≥50 (66 estimados), megapacks educativos con tandas del 16 al 19-11. Re-medir el 2026-11-27.
- Gestión Profesional con Excel (961233043748737): CO 5/8 (76 d, 5 fechas). Vende plantillas de Excel: es longevo pero chico.
- Biblioteca Creativa (1244762302063129): CO 3/22 (42 d). Tuvo tarjeta el 10-11 y la cohorte bajó.

### 🎯 «Tejido para Abuelas – 3 Libros en 1» (libro de tejido a dos agujas para mayores, en 12 idiomas) — Guss Fds ES·CO (+MX) · `manualidades/patrones-pdf/tejido-dos-agujas/principiantes-abuelas` · 2026-11-19 (tarde) · sesión ES
- **Qué es:** un pack de 3 libros de tejido a dos agujas pensado para abuelas. Corre en 12 idiomas desde la misma página, con el mismo título traducido: «Knitting for Grandmas», «Stricken für Großmütter», «Tricô para Avós», «Lavoro a Maglia per Nonne» y otros. Cobra en USD. Es una editorial sin cara que vende libros «3 en 1» para mayores: también tiene «Android for Seniors» y estudios bíblicos de Navidad, y el 18-11 apareció una versión de ganchillo. La API no muestra el precio ni si el libro es digital o impreso.
- **Por qué es ganador:** en ES la cohorte 7+ del libro es **≥34**, sobre 50 ads visibles y 77 estimados. Son dos tandas que siguen vivas: 28-10 (7 idiomas) y 04-11 (6 idiomas más). En CO, la cohorte del libro es 10/10. El operador sigue subiendo ads (16 y 18-11): está vivo. Un solo page_id y sin cara. Es lo único del nodo que pasa la vara: en las dos agujas puras no hay ningún jugador con cohorte en CO ni en ES.
- **Qué hacer:** modelarlo como **«Tejer a dos agujas para abuelas»**: letra grande, paso a paso con fotos, proyectos para nietos (gorros, mantitas, bufandas) y 3 libros en 1. Destino sugerido **Grecia**, en griego. No hay versión griega del libro (tampoco sueca, polaca ni turca). Con `πλέξιμο` GR solo aparecen tiendas de lana y una tester de 0 d (Lily Morgan, «2000 patrones»). Segunda opción: **Suecia**. Ángulo: «nunca es tarde para tejer: el libro que tu abuela hubiera querido».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=109768791282065&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=109768791282065&search_type=page&media_type=all) · en español, el más viejo (28-10): [ad](https://www.facebook.com/ads/library/?id=1851007399368540) · en inglés: [ad](https://www.facebook.com/ads/library/?id=1112866471636349)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, si es ebook o libro impreso (si es impreso, pasarlo a PDF) y qué trae cada uno de los 3 libros. La búsqueda web del título no encontró la landing.
- Score 1/4 (longevidad 22 d; volumen ≥34, no 50; duplicación ≤7 por idioma; hueco GR con 1 kw) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-19, tarde · B perforar `tejido-dos-agujas`)**
- Arte en Tus Manos (1350045274849539): **CO 33/40, ES 27/31** (24 d, 7 fechas, BRL). Vende packs PDF de moldes de costura por tema (bebé, novia, quinceañera, pijamas, perros, bolsos, deportiva, trajes de baño) y ya arrancó en inglés. Pasa la vara, pero no lleva tarjeta: es costura (nodo hermano `costura-moldes`) y la «biblioteca de moldes» ya corre en IT, PT y RO (La Gran Biblioteca de Moldes, Il Grande Archivio, Atelier De Moldes). No hay destino libre.
- Ola de «biblioteca de patrones de punto» en ES, todo de 0 a 2 días: Mari Carmen Ortega 0/23 («La Biblia del Punto, +2.500 patrones»), Lily Morgan 0/5 (19,90 €, ya en griego) y Tejido con Amor 0/15 + Lana y Magia 0/20 (misma oferta en dos páginas). Re-medir el 2026-11-26.
- La Biblioteca Definitiva De Tejido (1151253608079340): ES 23/23 y CO 22/22, pero sin ads nuevos desde el 20-09 (60 d). Sigue como posible zombi.
- Emprende con Arte (1026486940545647): 17/30 CO=ES (~160 d, 17 fechas). La oferta sigue invisible («70 % DE DESCUENTO POR HOY»): verificar en la PC.
- Mayra Chacón (945963501943967): 17/26 CO/ES, «El método que nadie te enseñó». La página tiene nombre de persona y el producto no se ve: verificar en la PC si hay cara.
- Telar: `telar maya` CO da 0 también en ALL (hueco puro). Sin infoproducto con cohorte; Rincon creativo CO 3/18.

### 🎯 «El kit original (y el más completo)»: sistema para que el diseñador cobre branding premium y ponga límite a los cambios — LaOfi ES·CO (+MX) · `plantillas-canva/kits-por-oficio/formato-packs-genericos` · 2026-11-19 · sesión ES
- **Qué es:** un kit editable para diseñadores gráficos y de marca. Según el título, es un «Sistema para cobrar branding premium y blindar cambios»: lo más probable es que incluya presupuesto, propuesta, contrato y manual de marca. Se vende a «Precio único» con «66% OFF solo por hoy» y cobra en USD. La API no muestra el precio ni si es Canva, Notion o PDF.
- **Por qué es ganador:** la cohorte 7+/activos es **ES 42/50 visibles** (75 estimados) y **CO 42/50**. Con las sondas, ES llega a **≥53/75**, pero hay que confirmarlo porque la API a veces ignora la sonda. MX tiene el mismo set. Las tandas del 05, 07-08, 10 y 12-11 están todas en cohorte y siguen vivas, y hay otra del 14-11 en camino. El 13-11 tenía ES 12/50 piso, así que las tandas maduraron sin que apagara ninguna. «El kit original» se repite ×39 dentro de la cohorte. Es un solo page_id, sin cara visible.
- **Qué hacer:** modelarlo como «kit del diseñador que cobra bien»: plantillas de presupuesto por paquetes, contrato con número de rondas de cambios, brief, propuesta y manual de marca editable, más un bundle. Destino sugerido **Italia**, en italiano. Con `kit branding` y `kit grafici` IT no aparece ningún kit para diseñadores con cohorte, solo una persona con «Kit Antipanico Portfolio» de 0 d, y LaOfi no corre en IT, PT ni FR. Segunda opción: **Portugal** (con `kit designers` PT solo aparecen plantillas en inglés). Ángulo: «dejá de hacer cambios gratis: el sistema para cobrar branding como agencia».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=101087078492489&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=101087078492489&search_type=page&media_type=all) · más duplicado: [ad](https://www.facebook.com/ads/library/?id=1101996902811315) · «66% OFF»: [ad](https://www.facebook.com/ads/library/?id=1058165890582888)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, qué trae exactamente el kit y en qué herramienta está.
- Score 2/4 (duplicación ×39 y hueco IT con 2 kw; longevidad 18 d; volumen 50+ sin confirmar) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-19, mañana · C operadores)**
- Acordes en Claro (1205940002609789): ES **41/50** visibles (211 est.), CO 0/50 con 386 est. (cohorte oculta), AR 31/50. SKU nuevo: violín. Pasa la vara, pero entre el 13 y el 19-11 abrió **IT y FR** («La teoria della chitarra disegnata sul manico», «340 pages, 148 exercices corrigés»; 1.363 est.). Ya no le queda un destino prioritario libre: la ventana europea se cerró.
- Pixelpack (116045223625247): **40/50** en CO y ES (62 d, US$9,99, +500.000 diseños DTF). No crea ads desde el 13-11. Sigue siendo un megapack de reventa con riesgo de derechos de autor.
- Taller Creativo (1156743057524645): **13/22** en CO y ES, 42 d, 12 fechas, crea ads a diario. La oferta sigue invisible (título único «Haz clic en "Más información"»): verificar en la PC.
- Operadores con tarjeta que siguen fuertes: Planner Hoy Solo 3 ES **39/44** (antes 21/35), Claridad y Acción CO 40/43 y ES 30/33 (suma SKU de estudios de obra), Neutral Nature CO 27/31 y ES 42/50 piso, Reino Hub 31/31 en CO, ES y AR (sin tanda nueva desde el 04-11), Aprende Astrología ES 49/50 y CO 17/20, Mapaclpladder ES ≥30/60, Saber Cristão ES 19/50, Creaciones con Alma CO 17/36, Pack Insta CO 15/46 y ES 14/40, Sector Digital ES 14/50 (abre línea «counseling»).
- TI em Mapas (1171375182736345, tarjeta BR): la versión en español ya tiene **31/31** en CO y en ES desde el 29-10. Es la señal de que el molde BR → hispano ya cruzó.
- Derecho en Mapas + Mapas del Derecho (CO): 7/18 + 9/25. Ninguna llega a 10 por page_id. La hermana suma DISCIPLINARIO, CGP y LABORAL.
- Fuera de CO y ES: Consultorio Nutri Listo AR 34/46, Psicologia & Recursos 2025 MX **16/16** (kits por WhatsApp, COP), Axo y Yo MX 14/27 (cuadernillo por grado a MXN 149), Biblioteca maestra arcilla AR 21/39, Colección Digital Plus CL 12/26 (chat sin oferta), Tienda de Hechizos MX 10/24 (SKU nuevo: numerología).
- Relanzamientos, con la cohorte en 0: Regarte (todo recreado el 18-11; SKU nuevo «Kit de Radiestesia Integral PDF»), Talleres Listos ES 0/20, Odonto en Orden AR 0/10, Mente Ordenada 0/16, Bendiciones creativas (rota a diario).
- Apagados o caídos: Med Spa Documents Kit (0 activos; ~100 en ALL del 13 al 17-11), El Bolso del Profe (ni un ad), Mapasyresumenes ES (apagó oposiciones y pasó a CO con «Procuraduría 2027» a COP 31.900, 0/23), Cristianas con Poder MX 1/5, Tendencias Online, Cristiano Digital, Valentina Ríos, Digital Academy y Biblioteca Digital (0 en CO y ES).
- Nuevos para mirar: Doctor PDF 0/13 (entra en cohorte hoy), Studio Facile ES 161 est. de 0-2 d (incluye soldadura, nicho excluido), NeuroKit Clínico «78 fichas de duelo» en español 0/15.

### 🎯 «+120 Actividades del Nervio Vago» / «+90 Protocolos Somáticos» / «+1.500 Metáforas Terapéuticas Ilustradas» — Isabel Navarro CO·ES · `docentes/dinamicas-grupales/psicologos-terapeutas` · 2026-11-18 (tarde) · sesión ES
- **Qué es:** bibliotecas de recursos listos para terapeutas en 3 SKUs: 120 actividades del nervio vago, 90 protocolos somáticos y 1.500 metáforas terapéuticas ilustradas. Los títulos usan «75% OFF solo 24 h», «⭐(4,9/5)», «Accede al material 👉» y «El secreto de Erickson estaba en el silencio». Cobra en BRL: es un operador brasileño que vende en español y ya tradujo al italiano («Protocolli Somatici», «Attività del Nervo Vago»). La API no muestra el precio ni el formato.
- **Por qué es ganador:** cohorte 7+/activos **ES 49/≥50** (53 estimados) y **CO 49/≥50**, el mismo set. Tiene ~11 fechas de creación entre el 21-07 y el 17-11; el ad más viejo lleva **~121 d** y sigue creando, así que está vivo. Un solo page_id, sin hermanas sumadas. Es el más fuerte del nodo, muy por encima de Talleres Listos (CO 4/25, ES 4/38 hoy).
- **Qué hacer:** modelar tal cual: tres PDFs para psicólogos, terapeutas y coaches (actividades del nervio vago, protocolos somáticos, metáforas ilustradas) más un bundle. Destino sugerido **Portugal**, en portugués europeo: `nervo vago` PT no trae a ningún vendedor de recursos para terapeutas, solo suplementos y un curso en vivo. **Francia** como segunda opción: hoy apareció Olivia Grant con la misma plantilla «⭐(4.9/5)» (0 d), así que la ventana se cierra. Italia ya la cubre el mismo operador. Ángulo: «la sesión de mañana, lista: 120 ejercicios para regular el sistema nervioso».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=110050558601097&search_type=page&media_type=all) · [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=110050558601097&search_type=page&media_type=all) · más viejo (metáforas, 21-07): [ad](https://www.facebook.com/ads/library/?id=2090924911769804) · nervio vago: [ad](https://www.facebook.com/ads/library/?id=1635621261609394)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, si es PDF o membresía, y si «Isabel Navarro» muestra la cara (por la moneda BRL y las versiones en IT parece un avatar de operador, no marca personal).
- Score 2/4 (121 d y 49 en cohorte; hueco PT con 1 kw; embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

### 🎯 Fichas y dinámicas listas para animar adultos mayores — Geriactiva CO·ES · `docentes/dinamicas-grupales/adultos-mayores` · 2026-11-18 (tarde) · sesión ES
- **Qué es:** material de actividades y dinámicas listas para profesionales que trabajan con adultos mayores (geriátricos, centros de día, terapeutas ocupacionales, animadores). Todos los títulos dicen «👍 +3000 Profesionales lo recomiendan». Cobra en USD. La API no muestra el precio ni el formato.
- **Por qué es ganador:** cohorte 7+/activos **CO ≥36/50 mostrados** (119 estimados) y lo mismo en ES. Sube lotes casi semanales: 30-10, 01-11, 05-11, 09-11, 12-11 y 17-11, 6 fechas a la vista. Los 69 ads que no se ven son anteriores al ad visible más viejo (~20 d), así que la cohorte real probablemente ronda los 100 y la longevidad es mayor de lo que se puede probar. Un solo page_id. Detrás corren clones de 0-2 d (Activa Mayor Pro, Mente Activa, PasoFirme, Entrena Tu Mente, Mente Sin Olvidos, GeriaVital): el molde se está copiando.
- **Qué hacer:** modelar como kit PDF de sesiones listas (estimulación cognitiva, motricidad, juegos de grupo, fechas especiales), organizado por semana: «tu sesión de mañana, lista en 5 minutos». Destino sugerido **Italia**, en italiano: con `attività anziani` IT solo aparecen geriátricos y dos testers nacidos hoy (Quaderni per Anziani, Digitalfullkits); Geriactiva llega a IT con su creativo en español. Segunda opción: **Portugal**.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1259324537268785&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1259324537268785&search_type=page&media_type=all) · más viejo visible: [ad](https://www.facebook.com/ads/library/?id=1735676718271244) · lote del 01-11: [ad](https://www.facebook.com/ads/library/?id=2216864269713775)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, si es PDF imprimible o plataforma, y la edad real de los ads ocultos (el tope de 50 los esconde).
- Score 2/4 (≥36 en cohorte y escalando; IT con 2 testers de 0 d; longevidad visible de solo 20 d) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API, cohorte = piso por el tope de 50). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-18, tarde)**
- HIJOS DEL REY (1124309607441637): CO **14/28**, ES **14/25**, «¡Imprime y úsalo!» (dinámicas y material cristiano para jóvenes y campamentos, BRL). Tiene 6 fechas del 28-08 al 15-11; el ad más viejo lleva 83 d. Pasa la vara y quedó fuera por el tope de 2 tarjetas; es hermano de `fe/material-cristiano-imprimible`. Re-medir el 2026-11-25.
- Pequeñitos en la Fe (1123670514153402): CO 14/14 y ES 14/14 (catequesis, BRL), pero son solo 2 fechas (08-10 y 15-10) y no tiene ningún ad de los últimos 30 días: posible zombi.
- Marcela Fernandez (445164115347240): ES 10/10, CO 8/8, una sola fecha (05-10) y el título «Últimas unidades». Posible zombi y posible físico.
- Talleres Listos (1423115024221032): bajó a CO 4/25 y ES 4/38. Rota lotes y la cohorte del 12-11 (ES ≥26) ya no está. Clones nuevos de 0-7 d: Thomas Walker «Talleres Grupales Listos» ES 0/5, Kit Dinámicas Grupales Pro CO 0/4, Trabajo en Equipo 0/4, «Mis Mejores 200 Dinámicas de Grupo» 0/1.
- Molde de RR. HH. joven: Marina Duarte «+250 dinámicas de RR. HH. US$9,90» 4/5 (31 d) y Dinámicas Pro Pack «+1500 dinámicas» 3/4 (58 d). Re-medir el 2026-11-25.
- Recursos terapéuticos cerca de la vara: Bienestar Emocional 9/17 («kit para adolescentes», 8 d) y Sofía Rodrigues 8/13 («+300 recursos terapéuticos», 47 d). Re-medir el 2026-11-25.
- El Gran Fichero de Dinámicas de Grupo (1457843237410815): ES 0/10, todo del 16-11. Re-medir el 2026-11-25.

ES 2026-11-18: nada pasa la vara. Se barrieron 6 subnichos de `crochet-amigurumi` con 30 keywords en CO/ES: `amigurumi PDF`, `patrones amigurumi`, `muñecos crochet`, `belén ganchillo`, `navidad crochet`, `adornos crochet`, `patrones ganchillo`, `ganchillo PDF`, `crochet vender`, `tejer vender`, `bolsos crochet`, `mantas crochet`, `flores crochet`, `llaveros crochet`, entre otras.

**Señales del día ES (2026-11-18, mañana)**
- Emprende con Arte (1026486940545647): **23/32** en CO y el mismo set en ES. Lleva ~19 fechas de creación desde el 12-06 (el ad más viejo tiene 158 d) y sumó ads hoy. Llega a la vara por volumen, pero todos los títulos dicen «70% DE DESCUENTO POR HOY» o «Chatea con nosotros», así que la oferta de crochet no se ve por API. Abrir en la PC los snapshots 1903792583664667 y 2551450975362719: si es un pack digital de patrones con precio, es tarjeta. Re-medir el 2026-11-25.
- El Universo Del Crochet (1283144374890089): **48/48** en CO, mismo set en ES. Son 8 packs «50 X de Crochet» (mantas, blazers, vestidos, amigurumis para bebés, cestas…), cobra en BRL y vende en español. Los ads tienen entre 48 y 77 días, pero no creó ninguno en los últimos 47: posible zombi. Confirmar impresiones en el snapshot 27788889094126364.
- Digital Shop (552653941257698): ES **7/19**, belén a ganchillo, 6 fechas, sigue escalando. Re-medir el 2026-11-25. Puntada Maestra 2/10 y Endulzarte corren el mismo belén en ES.
- Aprende y Juega (1221090801091643): CO 7/7, «Empieza a Tejer tu Navidad Hoy». El ad más viejo tiene 50 d y no tiene ads nuevos.
- Crea y Emprende (tarjeta del 09-11): ES 5/10, CO 0. No creció en ES.
- Ola navideña de crochet sin cohorte: Flavia da Silva Araujo 4/29 ES y 4/19 CO, Navidad Tejida con Amor 0/15, Natália Silva 1/9 («¡Solo US$2,90!»), Modatejida 0/14 CO, Flores que no se marchitan 0/11 CO. Re-medir el 2026-11-25.

### 🎯 «Mini Yesitos para pintar»: fabricar figuritas de yeso y venderlas en kits — Creaciones con Alma CO·AR·MX · `manualidades/plantillas-ceramica/yeso-cemento` · 2026-11-17 (tarde) · sesión ES
- **Qué es:** enseña a fabricar figuritas de yeso para pintar y a venderlas en packs para cumpleaños, souvenirs y Navidad («Aprendé a hacer Mini Yesitos para vender», «Un cumpleaños, 30 kits», «Tres pasos para que no se vea casero», «¡Basta de tutoriales que no funcionan!»). Por los títulos parece una guía o un curso grabado de emprendimiento. Cobra en USD. La API no muestra el precio ni el formato.
- **Por qué es ganador:** cohorte 7+/activos **AR 26/39**, **CO 21/37** y **MX 21/37** (mismo set de ads que CO), sin tope. Tiene 4 lotes escalonados (28-10, 02-11, 10-11 y 15-11) y el ad más viejo lleva **~20 d**. Página sin persona y un solo operador. El 13-11 apareció en Italia **Maria Bianchi** con los mismos títulos traducidos (5 ads de 4 d): el operador ya está exportando la oferta.
- **Qué hacer:** modelar la oferta como guía PDF + videos cortos: receta del yeso, moldes, pintado, armado del kit y cuánto cobrar el pack de 30. Destino sugerido **Portugal**, donde `gesso pintar` no trae a nadie con esta oferta; mirar también **Francia**. Italia ya tiene el clon, y AR y MX ya los cubre este operador. Ángulo: «un cumpleaños = 30 kits vendidos».
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1245082028680065&search_type=page&media_type=all) · [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1245082028680065&search_type=page&media_type=all) · más viejo: [ad](https://www.facebook.com/ads/library/?id=2145199606365394) · «Aprendé a hacer…»: [ad](https://www.facebook.com/ads/library/?id=1127554959681057) · clon IT: [Maria Bianchi](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=IT&view_all_page_id=1355153611018190&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta saber el precio, si vende guía/curso o moldes físicos, y si los videos muestran la cara de alguien.
- Score 1/4 (hueco en PT; 20 d y 26 en cohorte no llegan a 45 d ni a 50) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La API solo devolvió títulos, sin el texto del creativo.

**Señales del día ES (2026-11-17, tarde)**
- Planos de Barro (1463269926874211), el clon de Planos de arcilla: CO **10/18**, pero los 10 son un solo lote de 7,1 d (6-7 por inicio de entrega) y ES está en 0. «229 plantillas de cerámica a tamaño real». Re-medir el 2026-11-20.
- Cerámica a Medida (1435809522953262): tercer operador del molde de plantillas de cerámica, CO 0/4 (todo de hoy), «40 plantillas + 4 libros».
- Ceramicaemprendedor (860004577196412): «La Biblia de las Recetas Cerámicas» (esmaltes, USD), ~40 ads entre el 04-10 y el 17-10, hoy en 0 en CO y ES: cementerio reciente de un recetario digital.
- Klayful Store ES (109662462160795): 8/16 a 29 d, pero son kits físicos de arcilla (huella de bebé, bautizo): el objeto es el mecanismo.
- Porcelana fría, arcilla polimérica, esmaltes y cemento: solo talleres con cupo, tiendas y academias por WhatsApp; `arcilla autosecante` = hueco (0 también con ALL).

ES 2026-11-17: nada que pase la vara; se barrió `PDF descargable`, `versión digital`, `guía descargable`, `PDF editable`, `recibes PDF`, `MXN PDF`, `COP PDF`, `imprimibles navidad`, `resúmenes PDF`, `plantillas listas`, `material imprimible`, `guía ilustrada`, `megapack imprimible`, `recetario digital`, `manual digital`, `kit plantillas`, `formato PDF`, `descarga al instante`, `bonos PDF`, `pack PDF` (9 países, ~35 páginas contadas).

**Señales del día ES (2026-11-17, huella)**
- Colección Digital Plus CL (626238063897333): **11/26** (31-10 → 08-11, 7 fechas, CLP), pero todos los títulos son «Chatea con nosotros»: la oferta no se ve por API. Abrir en la PC los snapshots 1679544637034323 y 1405802171730271; si es imprimible navideño con precio, es tarjeta.
- Tienda de Hechizos MX (100963788488774): sube de 20 a **29/68** en cohorte (tarjeta del 14-11 todavía pendiente) y suma «Numerología paso a paso»; AR, ES y CO siguen en 0.
- Mapas Visuales PRO PE (1291088710759821): 22/22 (megapack de automatización industrial, desde el 18-09), pero sin ads nuevos desde el 14-10: posible zombi. Es el mismo formato que Mapaclpladder (tarjeta del 16-11).
- Edutechdigital PE (208255869038018): 9/9 («Evaluaciones finales 2026», material docente). Re-medir el 2026-11-20.
- Nena Tarot (1219594787912266): ráfaga de guía de tarot con 303 ads en MX, 380 en AR y 318 en ES; cohorte oculta detrás del tope. Re-medir el 2026-11-24.
- Ola navideña sin cohorte: Hecho por vos AR 0/≥50, Creando AR 0/41 («Cosé y Vendé: 55 moldes»), Mi Taller Creativo MX 0/22, EducaTlon MX 3/6. Re-medir el 2026-11-24.

### 🎯 «PLC y Ladder Visual 2026™ — +200 Mapas Visuales» (+ «Guía Visual de Redes Industriales — +100 Mapas Visuales») — Mapaclpladder ES·AR·MX·CO · `tecnologia/electronica-programacion-pdf/automatizacion-plc-industrial` · 2026-11-16 (tarde) · sesión ES
- **Qué es:** manual visual de automatización industrial: más de 200 mapas de PLC y lenguaje ladder, con una segunda guía de redes industriales y protocolos de comunicación (+100 mapas). Es el formato «mapas visuales» que en BR ya corre por carrera (`mapas-visuais-r10`), aplicado a técnicos y estudiantes de automatización. Cobra en USD. Desde el 15-11 lanza también la versión en inglés («+200 Visual Maps for Automation»). La API no muestra precio ni cierre.
- **Por qué es ganador:** cohorte 7+/activos **ES 25/50 (piso; 53 estimados)**, con el mismo set en AR (54 est.), MX y CO. Ad más viejo del 20-10 (**27,8 d**), 13 fechas de creación dentro de la cohorte y ads nuevos hoy: operador vivo y escalonado. Página sin persona, un solo operador, un producto central. Detrás empiezan a copiarlo (CMDigital, Formula dg, Macro Aula, Aprendia con PLC de < 7 d).
- **Qué hacer:** modelar el formato para **AR**, con voseo y precio en pesos: «Mapas visuales de PLC y Ladder», más un segundo SKU de **tableros y comandos eléctricos**, que en AR y PE se está lanzando ahora (Método Tablerista, Manual del Electricista Residencial, < 7 d). Así se entra por el lado industrial ya probado y se suma el residencial · destino sugerido **AR** · ángulo: «entendé un ladder de un vistazo: 200 mapas en vez de 600 páginas».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1253942927808210&search_type=page&media_type=all) · [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1253942927808210&search_type=page&media_type=all) · más viejo: [ad](https://www.facebook.com/ads/library/?id=2219976192290174) · PLC y Ladder (título en español): [ad](https://www.facebook.com/ads/library/?id=1137891842109391) · redes industriales: [ad](https://www.facebook.com/ads/library/?id=965296689985089)
- **Landing:** embudo no verificado desde la nube (ningún ad trae la URL): verificar en la PC antes de decidir. Falta precio, si es PDF o acceso a plataforma, y el tipo de cierre.
- Score 2/4 (cohorte ancha y escalonada en los dos destinos; precio y embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). La mitad de los creativos no tiene título: el tema se infiere por la página.

**Señales del día ES (2026-11-16, tarde)**
- Macro Aula (1216430771552642): **9/57** (10 si entra un ad del 9-11 a la noche), los 57 vistos. Línea de PDF de tecnología: Scratch Cuadernillo (6 en cohorte), ESP32 (3), y desde el 13-11 Arduino, PLC, electrónica y Wi-Fi. Pasa la vara mañana si no apaga: re-medir 2026-11-19.
- Ola de manuales eléctricos «Edición Argentina» y en PEN, todos con ≤ 6 d: Método Tablerista (1363399653534668) 0/18 · Manual del Electricista Residencial (1523299904190973) 0/6 · Impulso Digital IA (S/ 10) 0/2 · Aprenvo · Max Shute Russo. Re-medir 2026-11-23.
- Shopi Store BO (1397937420068178) 12/12, pero solo 4 ads confirmados de electricidad («FORMATO DIGITAL PDF», «Curso grabado»): abrir snapshots en la PC.
- CMDigital (962417550298160, voseo, USD): megapacks multinicho ≥11/59; su «Sistema completo de PLC: 6 tomos + 5 bonos» tiene 0 en cohorte (14-11). El título «Pago único, acceso inmediato, garantía siete días» sugiere checkout.
- Digital Perú (1292427827281929) 6/7 a 34 d y MindLab con el mismo título «OBTÉN LA OFERTA», en física e ingeniería resuelta: producto invisible por API.
- Arduino para niños y docentes (Profes Tecnomaketers, Sofía Hernández «Megapack Niños Inventores», Aprende en ixza «+120 inventos», Mentes En Acción): todo con < 1 semana.
- Pista para BR: páginas en BRL que anuncian en español sobre oficios técnicos (Al Punto US$ 5,90, Diagnosticando Impressoras, Inverter en La Práctica US$ 67, Loja Mecatronica Power On).

### 🎯 Informes astrológicos personalizados (Carta Natal · Revolución Solar · «Ikigai astrológico» vocacional · Carta Natal Infantil · combos) — Aprende Astrología ES·AR · `esoterismo/grimorio-brujeria/astrologia-numerologia` · 2026-11-16 · sesión ES
- **Qué es:** un catálogo de informes astrológicos que se arman con la fecha de nacimiento: Revolución Solar, Informe Vocacional («Descubre tu Ikigai Astrológico»), Carta Natal Infantil y el combo Carta Natal + Revolución Solar. Los productos tienen nombre fijo y se venden en combos. Ningún título habla de consulta, sesión ni lectura en vivo. Cobra en USD. La API no muestra precio ni formato.
- **Por qué es ganador:** cohorte 7+/activos **ES 37/38** (61 d) y **AR 32/39** (59 d), sin tope en ninguno de los dos. En AR hay 7 fechas de creación y el ad más nuevo es de hace 1,7 d, así que el operador sigue activo. Crece desde el 14-11 (ES 20/37 → 37/38). Página sin persona y un solo operador.
- **Qué hacer:** si los informes salen solos (plantilla + datos de nacimiento), se modela como **informe PDF automatizado**. Se arma con un generador de cartas y textos fijos por posición, y la entrega es inmediata. Si los hace una persona, es servicio y no entra. AR y ES ya los pisa este operador: conviene entrar con un solo informe fuerte y no con el catálogo, por ejemplo el **vocacional/Ikigai**, que es el ángulo más original · destino sugerido **ES** · ángulo: «¿sientes que naciste para algo más? tu carta natal lo dice».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=446279405782137&search_type=page&media_type=all) · [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=446279405782137&search_type=page&media_type=all) · más viejo ES: [ad](https://www.facebook.com/ads/library/?id=1068128852691222) · más viejo AR: [ad](https://www.facebook.com/ads/library/?id=2574862236350381)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio y saber si el informe es automático o lo hace una persona: eso decide si es producto o servicio.
- Score 2/4 (cohorte ancha y vieja en los dos destinos; formato y embudo sin ver) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-16)**
- Consultorio Nutri Listo (1431610173366748) AR **36/46** (13/42 el 12-11, 12,3 d): sigue creciendo y sigue solo en AR (ES y MX 0). Ya tuvo tarjeta.
- Neutral Nature (919376131265589): la cohorte ya se ve. ES ≥25/104 y MX ≥25/103 (pisos), CO 27/27 sin ads nuevos en 13 d. El clon Pura Idea está apagado. Ya tuvo tarjeta.
- Planner Hoy Solo 3 ES 30/39 · MX 31/40 (AR 0) · Claridad y Acción AR 30/40 · MX 30/40 · ES 20/30 (10 en cohorte por cada plantilla: freelance, obras, abogados) · Planos de arcilla AR 21/39 (≥16 el 10-11). Los tres ya tuvieron tarjeta y siguen vivos.
- Sector Digital ES ≥20/81 (todo deportiva). La línea adicciones sigue en 0 en cohorte, pero sus primeros 6 ads cumplen 7 d hoy a la tarde (AR y MX).
- Por entrar en cohorte mañana: Psicologia & Recursos 2025 MX 6/16 → 16 (kits de terapia de pareja, duelo y orientación vocacional, WhatsApp, COP) · Odonto en Orden (1355504520987314) AR 9/30 → 15.
- Med Spa Documents Kit MX 0/68 y CO 0/67 visibles (pisos): saca ~10 ads por día y la cohorte queda detrás del tope (~18 ocultos).
- Studio Facile ES 0/114 visibles (piso): ebooks ilustrados por profesión o tema («La audiometría ilustrada», «La geopolítica, con dibujos»), escalando.
- Ola navideña de crochet y belén, todavía joven: Digital Shop (552653941257698) ES 4/19 · Santos En Punto AR 4/7 (15 patrones de pesebre a $12.990) · Flavia da Silva Araujo MX 4/10 · Amigurumi Terapia MX 1/12. Re-medir el 22-11.
- Crea y Emprende AR 8/14 (17/20 el 09-11) abre SKU «Tejé la colección del Verano 2027» · Talleres Listos AR ≥12/198, mientras ES y MX bajan a 4 (relanzó 22 ads en 2 d).
- Pixelpack MX/AR ≥34/61: además del megapack, «herramienta de semitonos DTF» con 9 en cohorte y lanzamiento de 15 ads (es software, no infoproducto).
- Se apagan o están zombis: Cursos Online (0 activos) · Educa Online (11, solo EC, 4 en cohorte) · Puntada Maestra ES 2/6 · Planner Lovers AR/MX 20/20 en 2 fechas · La Biblioteca Definitiva De Tejido MX 23/23 sin ads nuevos en 56 d. Saber Cristão no confirma (ES ≥9/151, MX 0/160 visibles; la línea en portugués tiene < 7 d).

ES 2026-11-15 (tarde): lint de la cola, sin caza ni tarjetas; nada cambió en ES desde el lint de la mañana.

ES 2026-11-15: domingo de lint de la cola, sin caza ni tarjetas. Hay 21 tarjetas ES pendientes de revisión, 27 re-mediciones ES que vencen entre el 16 y el 21-11 y 9 verificaciones que solo se pueden hacer en la PC (lista en `RAW/cazas-auto/2026-11-15-es-lint-cola.md`).

### 🎯 Rituales y hechizos digitales «paso a paso» («Acceso inmediato» · «Rituales para fin de año») — Tienda de Hechizos MX · `esoterismo/grimorio-brujeria/hechizos-rituales` · 2026-11-14 (tarde) · sesión ES
- **Qué es:** rituales y hechizos en formato digital, con acceso inmediato. Los títulos dicen «Aprende paso a paso», «Acceso inmediato» y, desde el 13-11, «Rituales para fin de año», «Cierra el año de forma excepcional». Cobra en MXN. La API no trae precio ni formato exacto (PDF, guía o video).
- **Por qué es ganador:** cohorte 7+/activos **20/50 en MX (piso; 56 estimados)**. Tres tandas: 29-10 (7 ads, 16,6 d, ninguno apagado), 07-11 (17 ads, «Acceso inmediato») y 13-11 (26 ads de fin de año). Sigue lanzando. Tienda fantasma, sin persona, un solo operador. **En AR y ES no tiene ningún ad.**
- **Qué hacer:** modelar tal cual para **AR** o **ES**, que están libres: un kit «rituales paso a paso» (PDF imprimible + calendario de rituales) y una edición estacional «rituales para cerrar el año / Año Nuevo 2027», que tiene ventana hasta enero · destino sugerido **AR** · ángulo: «cerrá el año en orden y abrí tus caminos, paso a paso».
- **Ads Library:** [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=100963788488774&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1665785568216408) · acceso inmediato: [ad](https://www.facebook.com/ads/library/?id=1088097260716494) · fin de año: [ad](https://www.facebook.com/ads/library/?id=1655819066217142)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, el formato y si cierra por WhatsApp.
- Score 1/4 (cohorte de 2 semanas, volumen detrás del tope, destino libre) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Riesgo: esoterismo puede chocar con políticas de Meta; mirar cómo lo esquiva el creativo.

### 🎯 «Aprendé a usar tu péndulo en 7 días» — Regarte AR (+MX·ES) · `esoterismo/grimorio-brujeria/pendulo-radiestesia` · 2026-11-14 (tarde) · sesión ES
- **Qué es:** guía o mini-curso para aprender a usar el péndulo en 7 días. Una sola oferta con versión en vos (AR) y en tú (MX/ES). Cobra en USD. Formato y precio no visibles por API.
- **Por qué es ganador:** cohorte 7+/activos **≥29/50 en AR (piso; 63 estimados)**. Los 13 que no se ven son todavía más viejos. Escalonado en **13 fechas** (03-11 → 14-11, una tanda casi por día) y no apaga. También corre MX 13/40 y ES 13/40. Página fantasma, una sola oferta, un solo operador.
- **Qué hacer:** AR y ES ya los pisa este operador, así que no conviene la copia literal. Conviene modelar el formato «aprendé X en 7 días» sobre un ángulo vecino que nadie tiene con cohorte: **péndulo + tablas/mapas imprimibles** (en BR ya corren mapas de péndulo en PDF, nodo `esoterismo/radiestesia-mapas`), o radiestesia para el hogar · destino sugerido **ES** (13 en cohorte, el más flojo) · ángulo: «dejá de dudar: tu péndulo responde claro en una semana».
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1342388312284290&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1342388312284290&search_type=page&media_type=all) · creativo más viejo visible: [ad](https://www.facebook.com/ads/library/?id=1788880745561628) · versión tú: [ad](https://www.facebook.com/ads/library/?id=1466907392252954)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, confirmar que es PDF o curso grabado (no en vivo) y que no hay cara.
- Score 1/4 (cohorte joven pero diaria, volumen detrás del tope, destino ocupado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-14, tarde)**
- Aprende Astrología (446279405782137) AR 32/39 (57 d) · ES 20/37 (59 d): pasa volumen, pero vende informes personalizados (carta natal infantil, revolución solar, Ikigai astrológico); verificar en la PC si son automáticos (producto) o hechos a mano (servicio).
- El Poder de la Energía (656646417531034) MX 50+/67 (~414 d): producto invisible y nada nuevo en 30 d, posible zombi.
- Sanamente.ARG (597119330159000) AR 38/50 página entera: tienda multinicho de PDFs; lo esotérico (hechizos 18 libros $4.800, magia gitana, velomancia) son 7 ads en 4 ofertas.
- Holística y Energías (100286322915957) AR 10/11, pero repartido en dos ofertas (5+5); Ángeles en tu camino (1084752698054821) MX 9/12: a uno de la vara.
- Tarot de autoaprendizaje joven y repartido: Karen Bizarro MX 7/37 (persona, Messenger), Mapas del Tarot 6/10 (BRL), Arcano Luz y Mi Tarot Guiado 0/10: re-medir 2026-11-21.
- Calendario de Brujas 2027 (Livia Montaury, CO 0/14) y Caja del Terapeuta numerología (cohorte oculta, 177 est. AR): re-medir 2026-11-21.
- Cementerios/ruido: `libro de hechizos` y `libro de las sombras` = short-drama; manifestación y cristales en PDF = cohorte 0.

### 🎯 «La Biblia explicada versículo por versículo» (4.786 versículos · Cartas de Pablo · Profetas · Apocalipsis) — Saber Cristão MX·ES·AR · `fe/material-cristiano-imprimible/estudio-biblico-ministerial` · 2026-11-14 · sesión ES
- **Qué es:** línea de guías digitales que explican la Biblia libro por libro: «4.786 Versículos Explicados Uno a Uno» (el producto madre), «Las 13 Cartas de Pablo», «Los 12 Libros Históricos», «Los 12 Profetas Menores», «Daniel y Apocalipsis: 761 Versículos». Operador brasileño que pauta en español (cobra en USD); desde el 11-11 testea la versión en portugués y una línea de escuela dominical. Precio y formato exacto no se ven por API.
- **Por qué es ganador:** cohorte 7+/activos **≥45/50 en MX** (solo la línea «explicados», 61 estimados), **≥32/50 en ES** (136 est.) y **≥22/50 en AR** (152 est.): pisos, la cola sigue detrás del tope. Escalonado en 6 tandas (19-10 · 22-10 · 26-10 · 27-10 · 04-11 · 06-11) y sigue lanzando a diario. El producto madre está repetido 9 veces dentro de la cohorte. Página fantasma, un solo operador. Es el mismo molde que RootedinFaith en inglés (tarjeta EN del 11-11).
- **Qué hacer:** AR y ES ya los pisa este mismo operador, así que no conviene la copia literal. Conviene modelar el formato «X versículos explicados» con un ángulo que no toca: **versión católica** (73 libros, con deuterocanónicos), donde en el hispano solo hay ofertas jóvenes sin cohorte · destino sugerido **AR** (piso más bajo, 22 en cohorte) · ángulo: «entendé por fin lo que leés, versículo por versículo».
- **Ads Library:** [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=409263028944196&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=409263028944196&search_type=page&media_type=all) · [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=409263028944196&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1462833422384955) · producto madre: [ad](https://www.facebook.com/ads/library/?id=2651734505286607) · Cartas de Pablo: [ad](https://www.facebook.com/ads/library/?id=1600684861538560)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. El cierre es «Más información / Saber más» (landing, no WhatsApp). Falta el precio y confirmar que es PDF y no libro impreso.
- Score 0/4 (cohorte de 25 d, volumen detrás del tope, duplicación 9, destino ocupado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Manuales para líderes de iglesia («Forma Líderes Para Tu Iglesia» · Manual del Diácono · Teología Sistemática · Homilética) — Reino Hub AR·ES·MX · `fe/material-cristiano-imprimible/estudio-biblico-ministerial` · 2026-11-14 · sesión ES
- **Qué es:** catálogo de manuales digitales de formación ministerial: formar líderes, plantar iglesias, manual del diácono, teología sistemática («Digital»), consejería pastoral, homilética y escatología. Operador brasileño (cobra en BRL) con creativos en español. Precio no visible por API.
- **Por qué es ganador:** cohorte 7+/activos **30/30 en AR** y **30/30 en ES** (31/31 en MX): **todo lo que tiene activo lleva 10 o más días**. 6 tandas entre el 25-10 y el 04-11, el más viejo con 17,3 días, y no apagó ninguno. Página fantasma, un solo operador. El SKU que más empuja es «Forma Líderes Para Tu Iglesia» (9 ads); el resto, 3-5 por manual.
- **Qué hacer:** ya pauta en AR y ES, así que conviene modelar el **catálogo por cargo** y no un manual suelto: kit «el ministerio listo» (líder de célula, maestro de escuela dominical, diácono, ujier, alabanza), un PDF por cargo y un bundle · destino sugerido **AR** · ángulo: «el próximo líder de tu iglesia ya está cerca: dale el manual».
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=609309682275141&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=609309682275141&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1001753025510455) · líderes: [ad](https://www.facebook.com/ads/library/?id=1181373734384385) · teología: [ad](https://www.facebook.com/ads/library/?id=2594394417705534)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio y confirmar que es PDF y no curso con tutor.
- Score 0/4 (cohorte de 17 d, 30 activos, máx. 9 por SKU, destino ocupado) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Riesgo: cohorte joven y multi-SKU; re-medir el 2026-11-21.

**Señales del día ES (2026-11-14)**
- Tendencias Online (1225944363928959) AR 17/17 (46,4 d): los 12 viejos dicen solo «OFERTA ESPECIAL!» (producto invisible) y los 5 del 05-11 «De nuevo creyente a discípulo»; verificar en la PC qué vende. Cristiano Digital (105939112387960) AR 13/15 (44 d) usa los mismos títulos: probable mismo operador.
- Cristianas con Poder (1306900159163457) CL 13/29 (16 fechas, 45 d), MX 8/17, AR 7/20: pasa la vara en CL, pero «¡Primero recibe, luego pagas!» sin oferta en el copy; verificar en la PC.
- Creaciones Maravillosas (1100378686494541) MX 10/10 (49 d, 6 fechas): devocional imprimible a $100 MXN, justo en la vara; quedó fuera por el tope de 2.
- Café con Jesús (1390063744181837) MX 13/13 y Mapa Didáctico de la Biblia (958179187385380) MX 20/20 (274 d): una sola fecha y nada nuevo en 30 d, posible zombi.
- El Prediccador Certero (1164739126732342) MX 25/25: software PredicaIA a US$59,90/año, SaaS (fuera de alcance).
- Bendiciones creativas (1128535147014509, 98 est.) y Daniela Ramírez J. (991052380767123, 87 est.) MX: ráfaga de esta semana con cohorte oculta; ola de calendarios católicos 2027 (Calendarios de Fe 0/9): re-medir 2026-11-21.
- Huecos: `lapbook bíblico` y `navidad cristiana imprimible` (0 también con ALL).

### 🎯 Kit de marca y gestión por oficio «Tu marca de coach, prolija y en orden» (+ abogados) — Mind Digital Studio AR · `plantillas-canva/kits-por-oficio/profesionales-servicios` · 2026-11-13 (tarde) · sesión ES
- **Qué es:** kit digital de identidad de marca + gestión para un oficio concreto: un SKU para coaches (el que escala) y otro «Kit de identidad y gestión para abogados». Cobra en USD. El precio y el formato exacto (plantillas Canva o marca hecha a medida) no se ven: la API de esta corrida solo trajo títulos.
- **Por qué es ganador:** cohorte 7+/activos **18/50 en AR (piso; ~60 estimados)**, 17 de ellos del SKU coach. Escalonado en 5 tandas (14,7 · 12,9 · 11 · 9 · 7,2 d) y sigue sumando tandas el 08, 10 y 12-11. Estudio fantasma, sin nombre de persona, un solo operador. Pauta solo en AR: en MX, ES y CO no tiene ads.
- **Qué hacer:** llevar el molde a **ES**, que está libre: «tu marca de <oficio>, prolija y en orden», un kit editable de identidad (logo, paleta, posts) + gestión (presupuestos, fichas de cliente) por oficio. Empezar por coach y sumar oficios que no toca (psicólogos, nutricionistas, abogados en ES) · ángulo: «dejá de improvisar tu imagen».
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=100484571813019&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=4510640945866740) · coach: [ad](https://www.facebook.com/ads/library/?id=1424817626493336) · abogados: [ad](https://www.facebook.com/ads/library/?id=1154543433778819)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta el precio, y confirmar que es plantilla (producto) y no diseño a medida (servicio).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Riesgo: cohorte de dos semanas; re-medir el 2026-11-20.

### 🎯 Pack de plantillas para Instagram («Plantillas Black Friday» · «Haz crecer tu Instagram») — Pack Insta de Impacto AR·MX (+ES) · `plantillas-canva/kits-por-oficio/formato-packs-genericos` · 2026-11-13 (tarde) · sesión ES
- **Qué es:** pack de plantillas editables para Instagram, hoy con edición Black Friday. Operador que cobra en BRL con creativos en español (brasileño pautando en el hispano). Títulos de clickbait («¡No te pierdas este trucazo!»): precio y cantidad de plantillas no se ven por API.
- **Por qué es ganador:** cohorte 7+/activos **19/44 en AR** y 21/47 en MX. El ad más viejo lleva **65,5 días** y hay escalonamiento (65 · 24 · 22 · 15 · 10 · 7 d), con tandas nuevas el 09, 11, 12 y 13-11: el más longevo del nodo. Página sin marca personal visible, un solo operador.
- **Qué hacer:** ya corre en AR, MX y ES, así que conviene modelar el molde y no la oferta genérica: pack de plantillas IG **por oficio** (estética, uñas, psicología, nutrición), que es justo donde la ola hispana todavía no tiene cohorte · destino sugerido **ES** · ángulo: «tu Instagram profesional listo para el Black Friday en una tarde».
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=802396849634003&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=802396849634003&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=28762542953337453) · Black Friday: [ad](https://www.facebook.com/ads/library/?id=2496842867391771)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta precio, contenido del pack y si hay cara.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Hay una página homónima (1194180837101878) sin contar.

**Señales del día ES (2026-11-13, tarde)**
- Taller Creativo (1156743057524645): 15/23, 36,7 d, pero los 23 ads dicen «Haz clic en "Más información"» y nada más: oferta invisible, verificar en la PC.
- LaOfi (101087078492489): ES 12/50 piso (10,2 d), MX 4, CO 5, AR 0/50; kit para diseñadores («Sistema para cobrar branding premium»); cohorte detrás del tope, re-medir 2026-11-20.
- Med Spa Documents Kit (1318045718067882) MX 0/48 por entrega pero 10 creados el 06-11: cruza la vara mañana si siguen vivos (documentos para estética, USD); re-medir 2026-11-16.
- Odonto en Orden (1355504520987314) AR 0/26 (9 del 07-11) y Lash/Nail Pro Catálogo MX 0/14 · 0/13 (tanda del 12-11): ola joven por oficio, re-medir 2026-11-19.
- Cer Solutions (106139672439939) MX 11/18 (145 d) pero multi-oficio (psicólogos 4 en cohorte); Neri Designer (303587820364240) MX 8/50 piso, «500+ artes editables» a USD 4-6,90.
- Revelarte (1268335106370092) AR 14/50 piso (8,5 d): láminas de bienestar, no Canva.
- Cocina en Regla (1458517994007884) pausada: 0 activos (39 con ALL), «Manual + 4 bonus · 19 €».
- Cementerio: `Canva fisioterapeutas` (0 ACTIVE / 151 ALL). Casi huecos: `Canva restaurantes` (8), `Canva educadoras` (2), kits para inmobiliarias y contadores (0).

### 🎯 Pack de actividades emocionales imprimibles (autoestima · rechazo · emociones) para chicos y adolescentes — Laura Educa ES · `educacion-emocional/actividades-imprimibles` · 2026-11-13 · sesión ES
- **Qué es:** colección de actividades emocionales en PDF para imprimir, para que padres/psicólogos acompañen a chicos y adolescentes (autoestima, rechazo, manejo de emociones, «emociones adolescentes»). «+100 actividades listas para usar», «Ya lo utilizan en psicoterapia». Oferta navideña: 50% OFF + 5 bonos + «Manual de Acompañamiento» de regalo. Cobra en EUR; el precio exacto no se ve en los ads (solo el % OFF), pero es low-ticket digital.
- **Por qué es ganador:** cohorte 7+/activos **14/28 en ES** (los 28 ads corren solo en ES). El ad más viejo lleva **144,4 días** y hay 11+ fechas de creación distintas, con tanda nueva del 12-11 (edición navideña): escala sostenida de casi 5 meses, no una ráfaga. Página fantasma de un solo producto, un solo operador.
- **Qué hacer:** llevar el molde a **AR**, que está libre (la página no pauta fuera de ES) · modelar «pack de actividades emocionales imprimibles para acompañar a tu hijo/alumno», con escalera de bonos y edición navideña · ángulo: «de la teoría a herramientas listas para imprimir». Si resulta ser material impreso, se modela igual en PDF (el dolor se resuelve con las actividades, no con el objeto).
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=109425057952071&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=900533646404636) · producto: [ad](https://www.facebook.com/ads/library/?id=2062028624511565) · oferta: [ad](https://www.facebook.com/ads/library/?id=1538058271669576)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. El cierre es «Más información» (landing), no WhatsApp. Falta el precio piso.
- Score 3/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Verificar en la PC: que no sea marca personal (cara de «Laura» en los creativos) y que sea educación emocional general y no roce el nicho excluido (los títulos hablan de autoestima/rechazo/emociones, no de TEA/TDAH).

**Señales del día ES (2026-11-13, huella)**
- Ola «plantillas Canva» por oficio (verificar en la PC si es plantilla o mini-curso; la oferta no se ve en el copy): Taller Creativo (1156743057524645) 15/22 AR y 15/23 MX, 36 d, 12 fechas — el más sólido estructuralmente, pero título único «Haz clic en Más información» sin producto ni precio; LaOfi (101087078492489) ES ≥12/50 piso (172 est.), kit editable para diseñadores; Mind Digital Studio (100484571813019) AR ≥17/50; Revelarte (1268335106370092) AR ≥19/50 láminas de bienestar; Odonto en Orden, Lash Pro Catálogo, Cocina en Regla: ola joven del 12-11.
- Axo y Yo (1358953320636772) MX: 10/20, pero los 10 se crearon el 05-11 (cohorte de una sola fecha, ~7,5 d): cuadernillos escolares por grado personalizados con el nombre, $149 MXN; re-medir 2026-11-20 para ver si la cohorte se sostiene.
- Cristianas con Poder (1306900159163457): 31/71 en el bloque (16 en CL, MX 8, AR 7), 47 d; «¡Primero recibe, luego pagas!» sin producto ni precio en el copy (antes «Pequeños Cristianos»): no se puede reconstruir la ficha WA; verificar en la PC.
- Megapacks con oferta invisible por API («OFERTA SOLO POR HOY», títulos genéricos): Pro Academy (1376930888834648) 13/32, Impulso Creativo (1060958123777585) 2/25, Megapack Online 0/35: producto no visible, re-medir y abrir snapshot.
- Grimorio Cósmico (705078809356115) 6/26 (68 d, brujería imprimible) y Macro Aula (1216430771552642) 5/20 (PDFs técnicos de electrónica/programación): operadores con longevidad pero sin cohorte de 10; seguir.
- Cohorte no medible por el tope de 50: Música Sin Vueltas (1276982315507030, 493 activos AR, teoría de teclado PDF) y Cuadernos de Oficio (1449810074873055, 86 ES, cuaderno de estudio por oficio): re-medir por país con menos ruido.
- Cementerios/trampas: `envío inmediato` y precios en soles sueltos (`S/ 15`) → short-dramas y físicos; `cuaderno de trabajo` → cuadernos físicos.


### 🎯 Plantillas Notion por oficio (freelancer · estudio de obras · abogados) — Claridad y Acción AR·ES·MX · `productividad/planner-vaciar-cabeza` · 2026-11-12 (tarde) · sesión ES
- **Qué es:** plantillas de Notion para gestionar el trabajo de un oficio: clientes, presupuestos, proyectos, tareas y cobros en un solo panel, con «instructivo paso a paso incluido». Hay tres SKUs: freelancer, estudio de arquitectura/obras y abogados/casos. Cobra en USD. El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **30/40** en los 9 países (AR 30/40, ES 20/30, MX 30/40), con 10 en cohorte por cada SKU. El ad más viejo tiene **37,6 días**. Hay 6 fechas de creación y la última es del 10-11, con 10 ads nuevos de freelancer: está escalando. Página fantasma, un solo operador. Salió del eje formato (`plantilla Notion`).
- **Qué hacer:** ya corre en AR y en ES, así que conviene modelar el molde y no la oferta: «tu negocio en una sola plantilla» para un oficio que no toca (psicólogos, nutricionistas, profes particulares, fotógrafos) · destino sugerido **ES** · ángulo: «del WhatsApp y el Excel a un solo panel».
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=771123896085843&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=771123896085843&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1779100009908413) · obras: [ad](https://www.facebook.com/ads/library/?id=3736736096474074)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. El cierre es «Comenta FREELANCER» (DM por comentario). Falta el precio.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «La agenda para cabezas que van a mil» — Mente Inquieta ES·MX · `productividad/planner-vaciar-cabeza` · 2026-11-12 (tarde) · sesión ES
- **Qué es:** una agenda/planner para adultos que se dispersan («hecha para tu cerebro», «la agenda que no te juzga si la dejas», «un plan también para los días malos»). Cobra en EUR. El precio y el formato (PDF o impresa) no se ven en los ads.
- **Por qué es ganador:** cohorte 7+/activos **18/40 en ES** y 18/40 en MX. Es joven: el ad más viejo tiene 14,3 días. Hay 5 fechas de creación y la última es del 11-11, con un lote de 22 ads en curso. Página fantasma, un solo operador. Es el mismo molde que Planner Hoy Solo 3 (30/41, ya en bandeja): dos operadores con cohorte, y ninguno pauta en AR.
- **Qué hacer:** llevar el molde a **AR**, que está libre: planner PDF «para cabezas que van a mil», con hoja de vaciado, 3 prioridades del día y plan B para los días malos · ángulo: «sin culpa si lo dejás». Si resulta ser una agenda impresa, se modela igual en PDF, porque el dolor se resuelve con el método y no con el objeto.
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1335956396276935&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1335956396276935&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2269026110674995) · «cabezas que van a mil»: [ad](https://www.facebook.com/ads/library/?id=4479179522300537)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta confirmar si es PDF o física y el precio.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Riesgo: la cohorte tiene dos semanas; re-medir el 2026-11-19.

**Señales del día ES (2026-11-12, tarde)**
- Planner Hoy Solo 3 (1280820831792286, ya en bandeja): 30/41, ES 29/40 y MX 29/40; sigue sin pautar en AR.
- Mente Ordenada (1084424138077543): 0/40 pero con 40 ads de 4-5 fechas en 6 días («Planner + 5 bonos · Descarga inmediata», «Vaciá tu cabeza en 10 minutos»). Es el tercer operador del molde; re-medir el 2026-11-19.
- Pack Digital Emprendor (104462436003652, AR): 18/18, 108 días y 11 fechas, pero los títulos son «50%off» o vacíos: no se sabe qué vende. Hay que ver el snapshot en la PC.
- Edwindigital (630965730107298): plantillas Excel de finanzas a US$6, 41/41 (AR 13, MX 13), pero sin ads nuevos en 35 días: posible zombi. Habitos exitosos (13/13 AR, 233 días, sin ads nuevos): también posible zombi.
- Planner Lovers (ya en bandeja EN 09-11): AR 19/19 y MX 20/20, solo 2 fechas de creación y sin ads nuevos desde el 01-11.
- Retos de ahorro imprimibles (Ositos de Entrecasa 0/10 de ayer, Guias e Manuais 3/14 desde cuenta BR): ola nueva; re-medir el 2026-11-19.
- Cementerios: agendas 2027 en hispano (imprentas y PLR), `planner estudiante` y `planner oposiciones`.

### 🎯 «+150 dinámicas grupales listas para aplicar» — Talleres Listos ES·MX·AR · `operadores ES` · 2026-11-12 · sesión ES
- **Qué es:** un pack de más de 150 dinámicas grupales listas para usar en talleres, clases o grupos. Es un solo SKU con un solo título en los tres países y cobra en USD. El precio y el formato exacto no se ven en los ads.
- **Por qué es ganador:** cohorte 7+/activos **≥26/50 en ES** (115 estimados), **≥22/50 en MX** (122) y **≥12/50 en AR** (194; en AR los lotes nuevos tapan a los viejos). Las tres son pisos. El ad más viejo tiene 12 días, hay 8 fechas de creación y la última es del 11-11: está escalando con lotes cada 1-3 días. Página fantasma, un solo operador. El 10-11 ya pasaba la vara y quedó afuera solo por el tope de 2 tarjetas; hoy sigue creciendo.
- **Qué hacer:** ya corre en AR y en ES, así que conviene modelar el molde y no la oferta: un «banco de dinámicas listas» para un avatar concreto (docentes de secundaria, RR. HH. y onboarding, catequesis o grupos de jóvenes), con fichas de objetivo, tiempo y materiales · destino sugerido **ES**, que es donde más cohorte junta · ángulo: «tu próximo taller armado en 5 minutos».
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1423115024221032&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1423115024221032&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=2000317804259636)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Faltan el precio y confirmar que es una descarga (PDF) y no un curso en vivo.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Sistema de consultorio para nutricionistas «Pago único · Acceso inmediato» — Consultorio Nutri Listo AR · `operadores ES` · 2026-11-12 · sesión ES
- **Qué es:** materiales listos para el consultorio de nutricionistas («+1.500 materiales · 7 módulos»), con pago único y acceso inmediato. Cobra en USD. El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **13/42 en AR** (completo; ayer estaba en 6/40). Corre solo en AR: MX, ES, CO, PE, EC y CL dan 0. Es joven: el ad más viejo tiene 8 días y la página ~9. Hay 4 fechas de creación, con una tanda hoy («4.7/5 +3400 Nutricionistas», 18 ads). Página fantasma, un solo operador.
- **Qué hacer:** llevarlo a **ES**, donde no corre nadie con esta oferta: el sistema de consulta del dietista-nutricionista (fichas de primera consulta, planes, seguimiento y educación al paciente) · ángulo: «tu consulta organizada desde el primer paciente, sin armar nada desde cero». Para AR conviene esperar: ya tiene dueño y la cohorte todavía es joven.
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1431610173366748&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1740005817558070) · «Pago único»: [ad](https://www.facebook.com/ads/library/?id=1833848121092150)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Faltan el precio y ver si es PDF/plantillas o un área de miembros.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API). Riesgo: la cohorte tiene un día; re-medir el 2026-11-18.

**Señales del día ES (2026-11-12)**
- Pixelpack (116045223625247, MX): creció de ≥29 a **≥42/50**, con un ad de 103 días («+500.000 diseños» DTF/sublimación a US$9,99). Pasa la vara, pero es un megapack de reventa con diseños de terceros (anime, entre otros): riesgo de derechos de autor.
- Red Aprendia 1 «Aprende con Guías Profesionales» (1380966491766673): ≥44/50 MX, ≥26/50 PE y 27/34 BO (país nuevo, con temas bolivianos). Pasa volumen, pero es catálogo de guías sueltas, casi todas sin título; mismo molde que Aprendia, que ya está en bandeja.
- Valentina Ríos (1280761195116636): papelería cristiana para revender, **19/19 en AR** y 20 ads nuevos en ES (del 05-11, entran en cohorte ~13-11). Página con nombre de persona y cobro en BRL.
- Mapasyresumenes (234866809700963): SKU nuevo para ES lanzado hoy, oposiciones «2027 en 150 páginas» a 12,90 € (Guardia Civil, Policía Nacional, Justicia, Abogacía), 20 ads. Re-medir el 2026-11-19.
- Todo Digital (916814288184704, MX): 10/24 pero repartido entre SKUs; el nuevo son guías de topografía a $125 MXN (6 en cohorte).
- Crea y Emprende (AR 14/22): abrió hoy el tema siguiente a Navidad, «Tejé la colección del Verano 2027» + «cuánto cobrar tus tejidos» (6 ads).
- Neutral Nature: CO bajó a 42/42 sin creativos nuevos desde 03-11; entró a AR con un test de 8 ads (09-11). Planner Hoy Solo 3 creció a 28/40 en ES y MX; Planos de arcilla a ≥26/50 en AR. Derecho en Mapas bajó a 5/41 (debajo de la vara).
- Posibles zombis: La Biblioteca Definitiva De Tejido (23/23, sin ads nuevos en 53 d), Planner Lovers (sin ads desde 01-11, no corre en ES) e IA Programas (16/22 → 11/11).

### 🎯 «Planificación anual de vóley / newcom / básquet / handball + 5 bonos» — Biblioteca Digital AR · `deportes/planificacion-entrenadores` · 2026-11-11 (tarde) · sesión ES
- **Qué es:** packs de planificación anual para profes y entrenadores de clubes, uno por deporte («6 libros de vóley», «Megapack Handball: 6 libros», «+500 ejercicios y +250 entrenamientos»), a **$19.990 ARS** (antes $35.000; $18.500 por transferencia; cupón NEWCOM10).
- **Por qué es ganador:** cohorte 7+/activos **25/33 en AR** (todo corre en AR; ES y el resto del bloque, 0) · el ad más viejo tiene **63,6 días** (08-09) · 12 fechas de creación, la última del 10-11 (operador vivo) · página fantasma · un solo operador. Sale al perforar `salud-mental/sistemas-de-sesiones` por el eje entrenadores.
- **Qué hacer:** modelar el molde para **ES**, donde no corre: «tu temporada armada» por deporte para profes de educación física y entrenadores de base (vóley, baloncesto, balonmano; el newcom no existe allá, así que va fútbol sala o multideporte) · ángulo: «tu clase lista en 5 minutos, toda la temporada planificada». En AR ya tiene dueño.
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1270799516117158&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1765783258019900) · vóley $19.990: [ad](https://www.facebook.com/ads/library/?id=27974495148892383)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta confirmar que son PDF descargables y no libros impresos.
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-11, tarde)**
- Sector Digital (1122535934265327, ya en bandeja desde el 09-11): sigue creciendo. Contado por país da AR ≥15/50, ES ≥28/50 y MX ≥14/50, con ≥31 ads únicos en cohorte, todos de psicología deportiva. La línea de adicciones tiene cohorte 0.
- Consultorio Nutri Listo (1431610173366748): sistema de consultorio para nutricionistas, «Pago único · Acceso inmediato». Tiene 6/40 y la página tiene 8 días: re-medir el 2026-11-18.
- Soy Nutri Digital (106039621913944, ARS): materiales para nutricionistas, 22/22 con ads de hasta 226 días, pero sin un ad nuevo en 112 días (posible zombi).
- Psico Express (690918464110425, PEN): «+8000 instrumentos» y Excel automatizado para psicólogos, 7/21 con un ad de 77 días.
- Psicologia & Recursos 2025 (469568772899568, COP): kits PDF por WhatsApp (pareja, duelo, trabajo social), 6/16 con un ad de 43 días.
- Terapia de pareja para terapeutas, ola de esta semana: Clínica del vínculo («84 ejercicios», 0/12) y Kit Graduación Listo (24 protocolos + fichas Word, 0/36). Re-medir el 2026-11-18.

### 🎯 Packs de «50 fichas ilustradas» por oficio (pintura anticorrosiva, seguridad en altura, puesta a tierra, salud pública) — Aprendia : Guias profesionales MX · `educacion-profesional/fichas-visuales-estudio` · 2026-11-11 · sesión ES
- **Qué es:** packs PDF de unas 50 fichas visuales con diagramas, cada uno sobre un oficio o una carrera. Los temas van de «pulido, juntas y epóxicos», «granallado y recubrimientos» y «carga y descarga en cisterna» a «quimioterapia explicada en fichas» y crucigramas para el aula. Cobra en MXN. El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **38/50 en MX** (piso, 63 estimados). El ad más viejo tiene ~68 días (04-09) y hay ~17 fechas de creación, con una tanda hoy. Página fantasma. Es la única página de la red «Aprendia» (≥17 page_ids con la misma plantilla) que deja correr los ganadores. Las otras rotan cada 2-3 días con cohorte ~0. **No corre en AR ni en ES.**
- **Qué hacer:** modelar el formato «50 fichas visuales de <oficio>» en PDF, empezando por los temas con ads de 30+ días (recubrimientos y pintura industrial, seguridad en altura, puesta a tierra) · destino sugerido **AR**, después ES (normativa local en cada ficha) · ángulo: «todo el oficio en 50 fichas, con diagramas, para estudiar o llevar a la obra».
- **Ads Library:** [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1319574141233447&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1401147972145855) · fichas de granallado: [ad](https://www.facebook.com/ads/library/?id=1071865185849020)
- **Landing:** no verificado desde la nube: verificarlo en la PC antes de decidir. Faltan el precio y confirmar que es descarga PDF.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «Mapas mentales de Derecho Penal / Administrativo» — Derecho en Mapas CO · `educacion-profesional/fichas-visuales-estudio` · 2026-11-11 · sesión ES
- **Qué es:** dos packs de mapas mentales de derecho («Quiero los mapas del Penal», «Quiero los mapas del Administrativo»). Es el molde brasileño de «mapas mentais de direito» traducido al español: el operador es brasileño y cobra en BRL. El precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **10/34 en CO** (cohorte justa en la vara; los 34 corren solo en CO). El ad más viejo tiene ~23 días (19-10) y hay ~11 fechas de creación, con tandas el 09-11 y el 10-11. Página fantasma, con una hermana (Mapas del Derecho) que no se sumó. **No corre en AR ni en ES.**
- **Qué hacer:** hacer el producto propio con el ordenamiento de cada país: mapas de Penal y Administrativo argentino para estudiantes de abogacía (**AR**), y para oposiciones en **ES** (temario ya esquematizado) · ángulo: «toda la materia en mapas, para leer en 10 minutos antes del parcial».
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1356269490904663&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1055540124204793)
- **Landing:** no verificado desde la nube: verificarlo en la PC antes de decidir. Faltan el precio y saber si son PDF o un área de miembros.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-11)**
- IA Programas (809461785581622, MX): 16/22 en cohorte, el ad más viejo del 27-10. Aparece en «resúmenes derecho/medicina PDF» pero todos los títulos están vacíos, así que no se sabe qué vende. Abrir los snapshots en la PC.
- Mapasyresumenes (234866809700963): guías de admisión «X en 150 páginas» con precio local (S/ 33,90 · COP 31.900 · MXN 179). Está en 4/50: re-medir el 2026-11-18.
- Studio Facile (1272162682644374): «X ilustrada» (contabilidad, ECG, náutica) con 43 ads en ES, todos del 09 al 11-11. Re-medir el 2026-11-18.
- Red Aprendia: ≥17 páginas con la misma plantilla y cohorte ~0 por rotación. Contarla por país, nunca página por página en los 9 juntos.
- `mapas conceptuales imprimibles`: cementerio (0 activos, 43 viejos).

### 🎯 «300 tarjetas pop-up para imprimir» — Neutral Nature CO (+ES·MX) · `oficios-digitales/guias-cricut/tarjetas-popup-papeleria` · 2026-11-10 (tarde) · sesión ES
- **Qué es:** biblioteca de 300 plantillas de tarjetas pop-up (3D) para imprimir, cortar y armar. Es un solo producto con un solo título. Cobra en USD y no se ve el precio en los ads.
- **Por qué es ganador:** cohorte 7+/activos **47/47 en CO**, con ads de hasta 10,9 días y 4 fechas de creación. Está escalando a ES (130 activos estimados) y a MX (128), con tandas diarias del 05-11 al 10-11. Página fantasma, un solo operador. Desde hace 7 días tiene un clon que copia el título palabra por palabra: **Pura Idea**, con 43 ads.
- **Qué hacer:** modelar tal cual en PDF imprimible, con un ángulo de regalo hecho a mano («tarjetas que se abren en 3D, imprimí y armá») y Navidad en primer plano · destino sugerido **AR**, donde recién entró (10 ads, ninguno de 7+ días). En ES ya escala. La ventana es corta.
- **Ads Library:** [CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=919376131265589&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=919376131265589&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1544989384137370)
- **Landing:** no verificado desde la nube: verificarlo en la PC antes de decidir. Falta el precio y confirmar que es descarga PDF.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «+100 guías visuales de Cricut Design Space» (+ «80 fichas para Silhouette») — Biblioteca Creativa AR·ES·MX·CO · `oficios-digitales/guias-cricut/cricut-silhouette` · 2026-11-10 (tarde) · sesión ES
- **Qué es:** guías paso a paso con capturas para aprender a usar la Cricut y la Silhouette (configuración por material, proyectos). Tercer SKU: «200 Modelos de Bordado en Papel». El operador es brasileño: escribe en español y cobra en BRL. No se ve el precio.
- **Por qué es ganador:** cohorte 7+/activos **10/25 en AR** (los mismos 25 ads corren en ES, MX y CO). El ad más viejo tiene 32,7 días (09-10) · 8 fechas de creación, la última del 09-11 · subió de 8/26 ayer a 10/25 · página fantasma, con un clon en inglés (Creative Library) y una página-persona con la misma oferta. Es una cohorte justa en la vara.
- **Qué hacer:** hacer un producto propio en castellano rioplatense: guías visuales por máquina y por material («qué cuchilla, presión y velocidad para cada material») más proyectos para vender · destino sugerido **AR**: el competidor traduce del portugués y cobra en reales · ángulo: «tu Cricut está guardada porque no sabés configurarla».
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1244762302063129&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1244762302063129&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1692908435779062)
- **Landing:** no verificado desde la nube: verificarlo en la PC antes de decidir. Falta el precio y saber si son PDF o un área de miembros.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-10, tarde)**
- Deco Mundo (746385791884775): «Kit Fiesta Mágica», plantillas de fiesta editables en Canva. Tiene 11/23 con ads de hasta 17 días: pasa la vara, pero quedó afuera por el tope de 2 tarjetas.
- Pixelpack (116045223625247): «+500.000 diseños» para DTF y sublimación a US$9,99. Tiene ≥29/62 con ads de hasta 108 días. Es un megapack de reventa, con riesgo de derechos de autor.
- Smartsubli (659506740579643): 25/25 con ads de hasta 51 días, pero no creó ningún ad en 30 días (posible zombi). Puede que venda una herramienta y no un pack.
- Pablo Ruiz – Diseños profesionales (1253043424549276): diseños para láser/CNC + «método de venta», 16/28 en AR. La página tiene nombre de persona: verificar si hay cara en los creativos.
- Neutral Nature en ES (130) y MX (128): la cohorte está detrás del tope de 50. Re-medir el 2026-11-17.
- The Leather Blueprint (1111361138727626, patrones de cuero, EUR, 92 activos) y Planos & Proyectos (1365754686630257, «+2.000 planos para cajas de sonido», 93 activos): cohorte oculta, re-medir.
- Vectores Laser (1182186001656075): 9/9 con un ad de 78 días, cierra por Messenger. Queda a uno de la vara.

### 🎯 «Planner para vaciar la cabeza» (elegí tus 3 de hoy) — Planner Hoy Solo 3 ES·MX · `productividad/planner-vaciar-cabeza` · 2026-11-10 · sesión ES
- **Qué es:** planner de una hoja para descargar todo lo pendiente y quedarte con 3 prioridades por día («La lista eterna de tu cabeza cabe en una hoja», «Lo abres y ya sabes por dónde empezar»). Cobra en USD y no se ve el precio en los ads.
- **Por qué es ganador:** cohorte 7+/activos **21/35 en ES** (contados uno por uno) y unos 20 en MX · el ad que vende más viejo tiene 19,2 días · 10 fechas de creación entre el 21-10 y el 09-11 (operador vivo, rota ángulos) · página fantasma · un solo operador.
- **Qué hacer:** modelar tal cual en PDF imprimible + versión digital («vaciá la cabeza y elegí tus 3 de hoy») · destino sugerido **AR**, donde no corre (0 activos) · ángulo: «la lista eterna de tu cabeza en una hoja», para gente saturada, no para fans de la papelería.
- **Ads Library:** [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1280820831792286&search_type=page&media_type=all) · [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1280820831792286&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1625984888978251)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio y saber si es PDF o planner digital).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 «246 plantillas de cerámica a tamaño real» — Biblioteca maestra: Planos de arcilla AR · `manualidades/plantillas-ceramica` · 2026-11-10 · sesión ES
- **Qué es:** biblioteca de moldes para imprimir, cortar la arcilla y armar piezas de cerámica a mano («Dejá de adivinar. Empezá a armar.»). Desde el 09-11 son 248 plantillas. Cobra en ARS y no se ve el precio en los ads.
- **Por qué es ganador:** cohorte 7+/activos **≥16/≥50 en AR** (piso; 61 estimados, contados uno por uno) · dos tandas en cohorte, de 10,3 días (×9) y de 7,2-7,5 días (×7) · 5 fechas de creación, la última del 09-11 · página fantasma · un solo operador. Ojo: es una cohorte joven.
- **Qué hacer:** modelar tal cual en PDF · destino sugerido **ES**, donde no corre (0 activos) · ángulo: «dejá de adivinar las medidas» + «¿no tenés horno? también sirven» (arcilla polimérica o de secado al aire). La ventana es corta: **Planos de Barro** (1463269926874211) arrancó hoy un clon de 229 plantillas en USD y tuteo, con 10 ads.
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1435630566293933&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1128024273319002)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio y confirmar que es descarga PDF).
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-10)**
- Talleres Listos (1423115024221032): «+150 dinámicas grupales listas para aplicar». Ayer la cohorte estaba oculta; hoy, contada por país, da **AR 20/≥50, ES 24/≥50 y MX 21/≥50**, con ads de hasta 12 días. Pasa la vara, pero ya corre en los dos destinos: es molde y competidor, no hueco. Quedó fuera por el tope de 2 tarjetas.
- Red «Aprendia» (Aprende Fácil con Guías, Aprende Ya, Aprende con Guias Profesionales): fichas visuales de estudio para oficios y carreras (tratamiento de agua, oftalmología, CNC), de 342 a 659 ads estimados por página, pero los 50 visibles son de los últimos 3 días: re-medir por país.
- Bienestar Digital (1319255167927860): material docente en videos y PDF, 7/31 con un ad de 42 días; en horas suma 3 más y queda en ~10.
- Todo Digital (916814288184704): pack de plantillas Excel a 90 MXN, 4/24, con 7 ads que entran en cohorte en 1-2 días.
- Matriz Digital (1268089893046373): kit para anfitriones de alquiler temporario, ≥4/≥50 en AR (65 estimados); la cohorte está detrás del tope.
- Psicologia & Recursos 2025 (469568772899568): kits de formatos para psicólogos y trabajadores sociales por WhatsApp, 6/19 con un ad de 31 días.

### 🎯 «Navidad Tejida · +100 patrones» (+ «Florería Tejida · 50 patrones») — Crea y Emprende AR·ES · `manualidades/patrones-pdf/crochet-amigurumi` · 2026-11-09 (tarde) · sesión ES
- **Qué es:** biblioteca digital de patrones de crochet por tema: más de 100 adornos y regalos navideños, y una segunda oferta de 50 flores tejidas. No se ve el precio en los ads (cobra en USD).
- **Por qué es ganador:** cohorte 7+/activos **17/20 en AR** (19/30 en todo el hispano y 5/13 en ES) · Navidad Tejida pone sola 14 de la cohorte · tandas de 7 a 20,5 días · 14 fechas de creación, del 20-10 al 06-11 (operador vivo) · página fantasma · un solo operador.
- **Qué hacer:** modelar el molde, no la misma oferta, porque ya corre en AR y en ES. La idea es una «biblioteca temática de patrones tejidos» por ocasión (Navidad ahora, después Día de la Madre, bebé, flores) · destino sugerido **ES**, donde su cohorte es chica · ángulo: «tejé tus regalos de Navidad». Es estacional: la ventana se cierra a fines de diciembre.
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1056023200924288&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1056023200924288&search_type=page&media_type=all) · creativo más viejo de Navidad: [ad](https://www.facebook.com/ads/library/?id=1397980735440944)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (falta el precio y confirmar que es PDF).
- Score 2/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

### 🎯 Mega Pack Papercraft / «Crea tu Pueblito Navideño» — Cursos Online MX · `manualidades/patrones-pdf/papercraft-fiesta` · 2026-11-09 (tarde) · sesión ES
- **Qué es:** plantillas para imprimir y armar casitas y miniaturas de papel: un pueblito navideño y, desde esta semana, «120 patrones de casitas navideñas». Cobra en MXN y no se ve el precio en los ads.
- **Por qué es ganador:** cohorte 7+/activos **11/24** (20 activos en MX) · 4 ads de papercraft de hasta 17,3 días y 5 de pueblito que recién pasaron los 7 días · 6 fechas de creación, la última del 07-11 · un solo operador.
- **Qué hacer:** modelar tal cual en PDF («armá tu pueblito navideño de papel») · destino sugerido **AR**, después ES: no corre en ninguno de los dos. ⚠️ Es justo en la vara: la mitad de la cohorte tiene 7 días, la página se llama «Cursos Online» y vende varios productos (también mostacillas 3D).
- **Ads Library:** [MX](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=512123288644096&search_type=page&media_type=all) · creativo más viejo: [ad](https://www.facebook.com/ads/library/?id=1823877388628931)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Hay 2 ads «Chatea con nosotros» (WA) y falta confirmar que sea PDF y no curso.
- Score 1/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales ES, corrida de la tarde (2026-11-09)**
- La Biblioteca Definitiva De Tejido (1151253608079340): «+5200 patrones», 23/23 en cohorte con ads de hasta 57 días, pero no crea un ad nuevo hace ~49 días. Es un posible zombi: abrir el snapshot.
- Ola navideña de esta semana en patrones y moldes: Digital Shop (belén, 0/17), Hecho por vos (150 moldes de Papá Noel, 0/48), Premium Master Academy (1.500 moldes, 0/19), Santos En Punto, Forgium. Todo tiene menos de 7 días: re-medir el 16-11.
- Educa Online (880717081793459): mega pack de moldes de ropa y bebé a **$4**, 9/43. Le falta uno para la vara.
- Recursos creativos (708050409060790): moldes de foami, 8/≥50 (piso). Puede tener más cohorte detrás del tope.
- Puntada Maestra (1314855495043139): belén de 30 figuras a crochet en PDF, en España (EUR), 4/23 con 9 tandas.
- Sofía Ramírez (1386276927902506): patrones de crochet por WhatsApp, unos 180 ads. Los 50 que se ven son de hoy, así que la cohorte queda oculta.

### 🎯 Sistema de sesiones listo para usar para psicólogos deportivos — Sector Digital AR·ES·MX · `salud-mental/sistemas-de-sesiones` · 2026-11-09 · sesión ES
- **Qué es:** kit digital con «7 módulos y recursos prácticos de psicología deportiva» para planificar las sesiones de toda la temporada (en español y en inglés). Desde el 08-11 suma una segunda línea: «Sistema completo para adicciones en 8 etapas». No se ve el precio ni si es PDF o mini-curso grabado.
- **Por qué es ganador:** cohorte 7+/activos **25/≥50** (piso, 62 estimados) · el ad que vende más viejo tiene 28,6 días · 12 fechas de creación, la última del 08-11 (operador vivo) · página fantasma · un solo operador.
- **Qué hacer:** modelar el molde, no copiar la especialidad: el mismo «sistema de sesiones» para otra profesión (nutricionistas, entrenadores, coaches de salud) · destino sugerido **ES**, después AR · ángulo: «Dejá de armar cada sesión desde cero». Ojo: ya corre en AR (58) y en ES (55), así que para psicología deportiva no hay hueco.
- **Ads Library:** [AR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1122535934265327&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1122535934265327&search_type=page&media_type=all) · creativo: [ad](https://www.facebook.com/ads/library/?id=1424759336524519)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Falta confirmar que no sea un curso en vivo y que no haya una cara que venda.
- Score 0/4 · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube (longevidad por API).

**Señales del día ES (2026-11-09)**
- Digital Academy (858372700683858): 15/41 en cohorte, con un ad de 88 días, pero es una tienda de muchos packs (AutoCAD, sublimación, mecánica, Montessori) que cierra por WhatsApp; ninguna oferta sola llega a 10.
- Biblioteca Creativa (1244762302063129): «+100 guías visuales de Cricut» y fichas de Silhouette, 8/26 con un ad de 31 días; volver a mirar el 16-11.
- emprender con manualidades (116221641477307): patrones navideños en PDF y biblioteca de macramé, 5/≥50 vistos de 79; puede haber más cohorte detrás del tope.
- Talleres Listos (1423115024221032): «+150 dinámicas grupales listas», 304 ads estimados con un solo título; los 50 que se ven son nuevos y la cohorte puede estar oculta.
- Planner de limpieza en hispano: Casa en Orden 5 activos (hasta 34 días) y Casa en Calma 2 de hoy; nadie con volumen, el hueco para el molde de Honey Home sigue abierto.
- Contabilidad hispana: muchos testers (Ediciones Vertice, Aprende Ya, Aldinio Digital, Ebookify, Contabilidad Argentina Paso a Paso) y ninguno con cohorte.
- Avenlo (1434008009790850): libro ilustrado en PDF + 2 de regalo, 20 activos y ninguno de 7 días; el molde de libros ilustrados de EN ya corre en español.


<!-- TARJETAS-EU: la sesión EU inserta sus tarjetas del día justo debajo de esta línea -->

### 🎯 Método de tarot «sin memorizar» — Die Kunst des Tarot DE · `esoterismo/tarot-guias-eu` · 2026-11-17 · sesión EU
- **Qué es:** un método para leer el tarot sin aprenderse las cartas de memoria («Tarot lesen ohne Auswendiglernen», «Jede Karte mit einem Plan lesen», «Die 16 Hofkarten mit einer Formel»), vendido también como regalo para fans del tarot. En Alemania no se ve el precio. El mismo operador lanzó hoy la versión italiana, La Mappa dei Tarocchi, a 18 € con 6 regalos.
- **Por qué es ganador:** cohorte 7+/activos **≥12/50 visibles en DE**, de 82 estimados, así que es un piso · ad más viejo visto de 10 días (07-11) · 10 tandas, la última hoy · cada ángulo duplicado ×5 · marca sin persona, cobra en USD. El mismo molde corre en inglés con The art of tarot (≥28/96 en GB el 16-11).
- **Qué hacer:** modelarlo como mapa o guía visual de las 78 cartas, con una fórmula por palo y figura y un mazo imprimible de regalo. Destino sugerido: **Rumania o Grecia**, porque Italia ya se está cerrando. Ángulo: «leé cualquier carta con un plan, sin memorizar nada».
- **Ads Library:** [DE](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=DE&view_all_page_id=1401739863026385&search_type=page&media_type=all) · [IT, La Mappa dei Tarocchi](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=IT&view_all_page_id=1504273442761198&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir.
- Score 0/4 (④ sin medir) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

### 🎯 «A Bíblia do Tricot», más de 2000 modelos — Isabel Martins PT · `manualidades/patrones-tricot-pt` · 2026-11-17 · sesión EU
- **Qué es:** una colección digital de más de 2000 modelos de tricot (dos agujas), «organizados e prontos a usar». Es un solo producto y el precio no se ve en los ads.
- **Por qué es ganador:** cohorte 7+/activos **16/27 en PT** (conteo completo) · ad más viejo de **34 días** (14-10) · unas 19 fechas de creación, la última hoy · el mismo título repetido en 26 de 27 ads · la página tiene nombre de persona pero no hay nombre ni cara en los títulos, y cobra en USD (probable operador brasileño apuntando a Portugal).
- **Qué hacer:** modelarla tal cual como biblioteca PDF de patrones de tricot por categoría (bebé, chalecos, mantas, puntos). Destino sugerido: **Italia o Rumania**. Ángulo: «la biblia del tricot, más de 2000 modelos en un solo lugar».
- **Ads Library:** [PT](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=PT&view_all_page_id=1431639723356021&search_type=page&media_type=all)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir.
- Score 1/4 (③ título duplicado ×16 en la cohorte; ④ sin medir) · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube.

**Señales del día EU (2026-11-17)**
- O Pomar Mês a Mês (1349673428238130): «Poda de Árvores de Fruto Mês a Mês» a 14,90 €, 10/22 en PT con 13 días, página portuguesa en EUR. Pasa la vara pero quedó afuera por el tope de 2. ¿PDF o libro impreso? Verificar en la PC.
- Prof. Sabrina Maia (1442918862233237): «+200 Atividades de Natal» a 5,90 €, 14/27 en PT, pero creados en solo 2 fechas (posible zombi), con nombre de persona y oferta de temporada.
- Rachel Bennett (280579905138659): «+500 Kita-Aktivitäten» a 5 € en DE, IT, PT y ES, 6/≥50 de 68 estimados en DE; la cohorte puede estar detrás del tope. Re-medir el 2026-11-24.
- Elsa Rivière · Pilates et Yoga (1498431200011027): clases listas para dar, para instructores, dentro de una app, 7/12 en FR con 14 días; tiene nombre de persona.
- La Bible des Patrons (1418428721348749) 5/21 en FR con 18 días (156 patrones imprimibles) y Clara Zuhause (1341978468987935) 4/25 (planner de limpieza en FR e IT). Re-medir el 2026-11-24.
- Ráfagas con la cohorte oculta detrás del tope: Studio Facile (PDFs ilustrados de oficios, 563 estimados en IT), Mente Accademica (244, BRL) y learndigital.shop (atlas visuales de salud, 102).
- El molde «guías visuales de software» ya llegó a Europa: Creative Factory con 130 guías de Cricut en IT (3/10, 26 días) y Trenly Group con Inkscape en FR (0/11).

---

## Revisiones

| Fecha | Tarjetas revisadas | `Idea` | `tirar` | `re-cazar` | `profundizar` | Tasa |
|---|---|---|---|---|---|---|
| | | | | | | |

> Tasa = `Idea` / revisadas. Por debajo de 20 % se sube la vara; por encima de 70 % se baja.

## Histórico (decididas)

| Fecha | Sesión | Producto | Decisión | A dónde fue |
|---|---|---|---|---|
| | | | | |
