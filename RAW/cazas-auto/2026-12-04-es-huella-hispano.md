# Caza automática — ES · A huella · hispano (CO/ES) — 2026-12-04

Corrida de la mañana (viernes → A huella, columna ES de la rotación). 15 huellas nuevas × CO/ES (30 consultas,
distintas de las del 10, 13, 17, 20, 24, 27-11 y 01-12), 3 subagentes de lectura + re-conteo propio de
Recursos Digitales (CO, y sonda multi-país) y Misguias (ES, y sonda multi-país) + 3 sondas de destino con ALL
(MX, PT, IT) + 1 búsqueda web. Sin navegador: toda la evidencia sale de la API (`NUBE.md` §4).

> Límite de la API en esta corrida: solo devuelve `ad_creative_link_title`, fechas, moneda y snapshot. No trae
> el cuerpo del anuncio ni la URL de destino, así que precio, landing y cara salen «no visible» salvo que el
> título los diga. Corte de cohorte: ads con `ad_delivery_start_time` de hace 7+ días (re-conteo propio: 7 × 24 h
> antes de la corrida; subagentes: antes del 27-11 00:00 UTC, un poco más estricto).

## Shortlist

### 1. Recursos Digitales — plantilla de propuesta comercial para contadoras (TARJETA)
- page_id 1233128043210260 · país principal CO · [Ads Library CO](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1233128043210260&search_type=page&media_type=all) · [ES](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1233128043210260&search_type=page&media_type=all)
- Cohorte/activos: **CO 36/48** (re-conteo propio) · ES 28/44 (subagente, corte estricto). La sonda con
  `countries` MX·PT·IT·AR·PE·CL devuelve los mismos ids (49 est.): la campaña apunta a un paquete multi-país;
  la cohorte por país es la misma segmentada.
- Escalonamiento: tandas del 08-09/11 (6 ads, 25 d), 14-15/11 (8, ~19 d), 18/11 (6, ~16 d), 22-23/11 (11, ~11 d),
  26-27/11 (6, ~7 d) y 01-02/12 (11, 2 d). **6 fechas de creación**, ninguna tanda apagada: deja vivo lo que gana.
- Hook (títulos): «Propuesta lista para Contadoras», «Así te respetan tus clientes», «⭐⭐⭐⭐⭐ +100 / +150 / +200
  profesionales ya lo usan» (la cifra sube con cada tanda). Cobra en USD.
- Snapshots: [2362979271171190](https://www.facebook.com/ads/library/?id=2362979271171190) (09-11, «Propuesta lista para Contadoras») · [1118284374294290](https://www.facebook.com/ads/library/?id=1118284374294290) (09-11, «Así te respetan tus clientes») · [1825981575394613](https://www.facebook.com/ads/library/?id=1825981575394613) (23-11, «+150»).
- Tipo de página: nombre genérico, sin persona en página ni títulos (Filtro A: pasa en lo visible).
- Embudo: no verificado desde la nube (sin URL en la API; WebSearch no encontró la landing). Producto
  inferido de los títulos: plantilla/kit de propuesta de servicios contables (honorarios, alcance) para
  contadoras independientes. Formato exacto y precio: verificar en la PC.
- Score 3/4: longevidad ✓ (25 d, 6 tandas) · volumen ✓ 36 · duplicación ✓ (mismo título ×18 en la última tanda) · hueco ✓ PT provisorio.

### 2. Misguias — guías para usar la IA (señal, no tarjeta)
- page_id 1393187080545747 · ES 12/12 (re-conteo propio), 5 fechas (17 al 22-11), longevidad máx. 16 d, nada nuevo
  desde el 22-11. CO 0. Sonda IT·PT·FR·MX·DE con ALL = 0: solo España. EUR.
- Títulos: «Aprende a aprovechar la IA al máximo», «Dale tu tono a los textos de la IA», «Tus apuntes. Instrucciones
  más claras.», «Mismo correo. Mejores instrucciones.» → guías de prompts por uso. Formato y precio no visibles.
- No va a tarjeta: pasa la vara justa (12) pero sin tanda nueva en 12 días y los destinos están llenos: `guida
  prompt intelligenza artificiale` IT con ALL = 1.104 est. (Udemia.IA, Educa Nova «101 prompt pronti», Milena
  Cattaneo «Claude per insegnanti»); en MX, Educly e IA Sin Filtro. Re-medir 2026-12-11.

### Otras páginas con cohorte ≥10 (no van a tarjeta)
- **Agendas Creativas LLC** (623862570815385): CO 29/≥50 · ES 32/≥50, «+1,850 Agendas 2027 editables en Canva y
  PowerPoint», «Edítalas hoy, véndelas siempre», escuela de armado incluida; ads desde el 07-07 (~149 d), tanda
  nueva el 30-11. **Es la misma oferta que ya tuvo tarjeta** (Agendas Imprimibles, 24-11): segundo operador más
  fuerte del mismo molde → señal de que la oferta sigue escalando. Visto antes solo como clon en la sonda PT del
  24-11.
- **PlantillasPremium** (706886615847222): CO=ES 14/14 (bajó de 20/46 el 02-12), megapack «+500.000 diseños» +
  «+750 moldes navideños». Ya en señales (riesgo de derechos).
- **Pack Insta de Impacto** (802396849634003): CO 13/36 · ES 13/35, plantillas Instagram/Canva, BRL. Ya tuvo tarjeta el 13-11.
- **Gato Funcionario** (684008914788113): ES ≥19/≥50, temarios de oposiciones españolas resumidos, suscripción
  «20 €/mes para siempre» + imán «examen oficial resuelto gratis por WhatsApp». Suscripción y atado a España: no
  es bajo ticket de pago único. Señal.
- **Ikigai Reborn** (849531904915069): CO 13/13 repartido en 3 ofertas (+500.000 recursos, Excel + plantillas,
  dibujo); ninguna llega a 10. Ya en señales.
- **Taller Creativo** (1156743057524645): CO=ES 10/10, 57 d, título genérico: producto invisible. Ya en la cola.
- **Lidere seu Projeto** (113699370977272): ES 18/18, ~135 d, títulos vacíos, BRL: producto invisible.
- **Automentor360** (108218218978464): CO 12/12, 2 fechas (14 y 17-11) → no cumple ≥3 fechas; «Domina Ford 2001-2025
  · diagnóstico y programación», formato n/v (probable curso). Re-medir 2026-12-11.
- **La Biblioteca Definitiva De Tejido** (1151253608079340): CO=ES 15/15, una sola fecha (21-09), nada en 30 d →
  posible zombi.
- **Lumen Akasha** (476060365588167): CO 29/42 · ES ≥20/≥50; tarjeta del 03-12.

## Veredicto provisorio
- Recursos Digitales → **ENTRAR → Portugal** (validado), traducido a PT-PT para contabilistas certificados
  independientes. Con ALL, `proposta contabilista` PT (90 est.) solo trae gabinetes de contabilidad pidiendo
  propuestas a clientes (Contas Sem Stress, Primavera Conta, Ingtrust) y Studio Facile (mediador imobiliário):
  **ningún infoproducto de propuestas** → hueco provisorio (1 keyword). México no: `propuesta contadores` MX ALL
  = 865, ruido de IA (Educly) y despachos; y los ads de Recursos Digitales ya se sirven en MX.
- Misguias → observar (re-medir 2026-12-11).

## Cobertura
| Huella | País | ACTIVE (est.) | ALL | Qué trajo |
|---|---|---|---|---|
| `diapositivas editables` | CO / ES | 82 / 81 | — | Mundo Creativo (filosofía, 6/42), Tácticas Deportivas, Clara Laurent, packs docentes |
| `presentaciones editables` | CO / ES | 65 / 33 | — | Ivana Torres (presentaciones médicas 0/14), MB Papelería, Lidere seu Projeto, EBIS |
| `hoja de cálculo` | CO / ES | 436 / 397 | — | ruido (short-dramas, Educly); Caja del Terapeuta ≥50 (todo del 03-12), Diego Moya (persona) |
| `plantillas PowerPoint` | CO / ES | 57 / 44 | — | **Agendas Creativas LLC**, Taller Creativo, Higiene y Seguridad Latinoamérica 4/4, Ikigai Reborn |
| `recursos digitales` | CO / ES | 656 / 306 | — | reventa de packs, «franquicias IA»; **Recursos Digitales** (contadoras), Eloy Oviedo 0/13 |
| `fichas técnicas PDF` | CO / ES | 89 / 55 | — | fichas visuales de salud y oficios, Fenix Library, Adriano Diniz 7/13 |
| `láminas educativas` | CO / ES | 4 / 3 | — | casi vacío (preescolar) |
| `protocolos PDF` | CO / ES | 194 / 129 | — | estética y terapias: **Lumen Akasha**, Krealia 0/12, Isabelle Mercier (Atlas Auricular 17 €) 0/10, academias |
| `guía definitiva PDF` | CO / ES | 20 / 47 | — | Biblioteca de Tejido (zombi), **Misguias**, Comida Sana ≥7/≥50, Bulldog Francés 0/3 |
| `manuales descargables` | CO / ES | 35 / 5 | — | **Automentor360**, Gestión Profesional con Excel 2/9 («Único pago $7»), NeuroClass/CEMER (cursos) |
| `formatos listos` | CO / ES | 194 / 131 | — | PIAR 2027, PsicoDocs, Solunetpro SG-SST 0/21, ProfessionalHub 0/≥50 (sesiones listas, todo ≥30-11) |
| `pídelo por WhatsApp PDF` | CO / ES | 95 / 38 | — | Plaza Digital y Tu guía digital (chat, producto n/v), **Gato Funcionario**, FemBooks 4/≥50 |
| `envío al correo` | CO / ES | 425 / 587 | — | short-dramas y moda (trampa) |
| `500 plantillas` | CO / ES | 184 / 112 | — | **PlantillasPremium**, **Pack Insta de Impacto**, Maestro Host 0/21, Aura Templates 2/8, Reina valera 2/8 |
| `curso grabado` | CO / ES | 489 / 375 | — | marcas personales y cursos en vivo (trampa) |

Sondas de destino (ALL): `propuesta contadores` MX (865: Educly, IA Sin Filtro, despachos, noticias) ·
`proposta contabilista` PT (90: gabinetes de contabilidad, Studio Facile; **sin infoproducto**) ·
`guida prompt intelligenza artificiale` IT (1.104: Udemia.IA, Educa Nova, Milena Cattaneo) · Misguias por
`page_ids` IT·PT·FR·MX·DE con ALL = 0 · Recursos Digitales por `page_ids` MX·PT·IT·AR·PE·CL = 49 (mismos ids).

Páginas contadas con `page_ids` + país: ~32 (subagentes) + 2 propias.

Trampas nuevas: `envío al correo` y `curso grabado` (CO/ES) → short-dramas, moda, marcas personales y cursos en
vivo; `hoja de cálculo` y `recursos digitales` → matcher suelto (400-650 resultados de ruido); `láminas
educativas` → casi vacío. Rinden: `plantillas PowerPoint`, `500 plantillas`, `protocolos PDF`, `guía definitiva PDF`.

Nodos nuevos propuestos para la cola: `contabilidad/plantillas-propuestas-clientes` (superficial, apareció por
huella), `productividad/guias-prompts-ia` (superficial).

## Profundización a pedido de Marisol (2026-12-04, sesión en vivo)

Pregunta: «¿qué puedo vender y en qué país?». 8 consultas más sobre la oferta de las contadoras:
- Competencia en hispano: `plantillas contadores` (CO/MX/ES/AR/PE, 68 est.) y `contadoras clientes` (34 est.) no
  traen ningún clon de Recursos Digitales: packs de Excel (Organizando Con Excel S/10, Nova Digital $75 MXN),
  despachos y academias. Lo más cercano: ABC Emprendedor (AR, «Definí cuánto cobrás antes del próximo
  presupuesto», 2 ads). **Hoy es una oferta de un solo operador.**
- Recursos Digitales con `countries: ["MX"]` devuelve los mismos ids (49 est.): sus ads ya se sirven en LATAM; no
  hay hueco limpio en hispano.
- **Portugal: hueco con 3 keywords y ALL.** `proposta contabilista` (90: gabinetes), `modelo proposta honorários
  contabilidade` (**0**), `contabilista clientes honorários` (26: Vasco Lopes Contabilista Certificado, servicios).
  Ningún infoproducto para contabilistas.
- **Rumania: casi vacío** con 1 keyword: `ofertă servicii contabilitate model` ALL = 5 (Bogdan Vaida, IA).
- **Italia: ocupada en el formato.** `preventivo commercialista modello` ALL = 100: Digital Products
  (1312166178653406, ~125 ads, fábrica multi-SKU USD) corre «Il preventivo pronto la sera stessa» desde el 13-11
  (≈11 ads), más «Tariffe Commercialista 730» de arbitraje. No para el primer test.

Veredicto: **ENTRAR → Portugal** (primero), **Rumania** de segundo destino; Italia no.

## Lo que no se pudo verificar
- Landing, precio y formato exacto de Recursos Digitales (sin URL en la API; búsqueda web sin resultado).
- Formato de Misguias, Automentor360, Taller Creativo y Lidere seu Projeto (títulos genéricos o vacíos).
- Cara en los creativos: no visible por API en ninguno.
