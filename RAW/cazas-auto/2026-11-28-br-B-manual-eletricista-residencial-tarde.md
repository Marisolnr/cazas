# Caza automática — BR · B perforar (tarde) · oficios/manual-eletricista-residencial — 2026-11-28

Corrida desatendida de la tarde (sábado 18:36 ART). Nodo: el `virgen` más viejo de BR. Hay dos, los dos
nacidos en la huella de esta mañana (`oficios/manual-eletricista-residencial` y `automotivo/guias-pintura-mecanica`);
empate de fecha → el primero de la tabla. Ninguna otra sesión los tocó.

Método: 6 subnichos × 5 kw BR (1 kw propia + 29 en 3 subagentes de lectura; ninguna dio 0, ALL no hizo falta)
+ ~35 páginas contadas con `page_ids` + `countries: ["BR"]` + re-conteo propio de Ideias Práticas y Edgar Projetos
+ 4 sondas de destino con ALL (MX ×2, PT ×2). Hoy = 1795901810; cohorte = `ad_delivery_start_time` ≤ 1795297010.

## Shortlist

### 1. Ideias Práticas (1456766554178326) — fábrica de «Manual Visual» de oficios a R$ 37,90 → TARJETA
- [Ads Library BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1456766554178326&search_type=page&media_type=all)
- Cohorte/activos **34/50** (piso; 56 est.). Re-conteo propio. Sin contar un SKU de rubro excluido: **27 en cohorte**.
- SKUs (título = oferta + precio, todos con el patrón «Manual Visual do <oficio> · R$ 37,90»):
  - Gestor de Frota R$ 47,90: 10 ads, **10 en cohorte** (una tanda, 10,7 d) — ej. 29414363144864230, 1163101899740217
  - Costura Industrial («Manual de Regulagem»): 9 ads, 8 en cohorte (14,7 d) — ej. 2667112087076425
  - Fôrma e Ferragem (obra): 7 ads, 5 en cohorte (14,7 d) — ej. 4710438849279610
  - Instalador de Energia Solar: 12 ads, 4 en cohorte (12,1 d) + 8 nuevos de ~3 d — ej. 2089219948394136
  - Caminhoneiro: 4 ads, 0 en cohorte (~3,6 d)
  - (un SKU de nicho excluido, 7 en cohorte: no se trabaja)
- Escalonamiento: 6 fechas de creación (14-11, 17-11, 18-11, 22-11, 24-11, 26-11); ad más viejo 14,7 d; ad nuevo hace 3 d → operador vivo, no zombi.
- Página de marca genérica, sin cara. Cuenta USD, precio en BRL en el título.
- Embudo: la API no da URL → no verificado desde la nube.
- Score 1/4: volumen sí (≥50); longevidad no (14,7 d); repetición 10 en Gestor de Frota; hueco PT parcial.

### 2. Mapaclpladder (1253942927808210) — CLP e Ladder Visual 2026 · R$ 37 → señal (ya tarjeta ES 16-11)
- BR 25/26, 62,7 d, 7 fechas, 4 ads en 30 d. Misma oferta que la tarjeta ES (mapas visuales de PLC).

### 3. Edgar Projetos (888334494352521) → señal
- 10/35 (re-conteo propio), ad más viejo 15,9 d (tandas 11-11, 13-11, 21-11 → 26-11, 27-11). 30 de 35 títulos «👉 Acesse agora»;
  los 5 nuevos hablan de esquemas y comandos eléctricos. Oferta y precio invisibles por API. El 11-11 tenía 9/29: rota y
  mantiene ~10. Verificar en la PC.

### Otras páginas contadas
| Página | page_id | cohorte/activos | más viejo | nota |
|---|---|---|---|---|
| Francisco Eletricista | 1020999811104129 | 18/18 | 219,5 d | «🎁 Bônus Grátis», «6300+ Alunos»: probable persona/curso |
| Antônio Ferreira | 1258204817383298 | 20/≥50 | 40,1 d | app de presupuesto por audio, R$ 37: SaaS |
| Packs & Moldes Pro | 1227856100409706 | 26/26 | 93 d | sin ads nuevos en ~75 d: zombi |
| Tudo para Eletricista | 777047315485573 | 9/41 | 30,3 d | «ACESSO VITALÍCIO», 8 fechas, oferta invisible |
| Gilmar Energia Solar | 1229123500284213 | 6/6 | 29,5 d | persona |
| Obra Descomplicada | 1028442997012826 | 6/37 | 19 d | multinicho de guías visuales de ingeniería |
| Easy Mapas | 1310056155527139 | 5/11 | 38,3 d | apostila off grid R$ 19,90 |
| Marina cardozo | 1019209551268731 | 3/27 | 7,4 d | «Off Grid: 101 Projetos Práticos»; 20 ads de 6,7 d |
| Pronto Para Usar | 1450339664834262 | 1/8 | 10,4 d | manual de solar residencial |
| Elétrica Residencial PRO | 1173490002525185 | 0/5 | 1,5 d | «Manual de Elétrica + 520 Projetos» |
| André Eletricista | 1427401663792972 | 0/8 | 0,7 d | Manual R$ 19,90; persona por nombre |
| Academia do Eletricista | 1011252692275234 | 0/9 | 0,7 d | |
| Eletricista Premium | 1539077942614415 | 0/14 | 4,7 d | curso |
| Estude Visual | 1443756622147939 | 0/6 | 1,3 d | +200 guías visuales de solar |
| Mariana Ferreira | 1183037731568843 | 0/12 | 3,7 d | comandos eléctricos; ¿persona? |
| Roberto Ferreira | 1043057118894960 | 0/7 | 0,4 d | 80 mapas de automação |
| Tecnologia e Informação Brasil | 1169746819565095 | 0/12 | 0,5 d | cadernos de inversor por modelo |
| Comando Destravado | 1443386505535363 | 0/6 | 3,9 d | desde R$ 17,90 |
| clp_napratica · Donizetti · Márcio Santos · Inversor na Mão · Orça Pro · Maria Ferraz · Central do Engenheiro · Eu Mesmo Conserto · Manual do Independente | — | 0/1-13 | ≤ 3,7 d | lanzamientos o multinicho |

## Veredicto provisorio
- **Ideias Práticas → ENTRAR → Portugal** (validado; mismo idioma, se traduce a PT-PT y euros): con ALL, `gestor de frota` PT solo
  trae software y alquiler, ningún manual. En MX el solar ya tiene operadores BR en español (Instalador Solar «Aprende Energía Solar
  Desde Cero», Atril Estudio, octubre-noviembre): México queda como segundo destino solo para los SKUs sin solar.
- Subnicho `comandos-industrial`: SUBNICHO probado (Mapaclpladder BR 25/26 + ES), ya en la bandeja por ES.
- Resto: observar. Nunca DESCARTAR.

## Cobertura
| Subnicho | Keyword | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| eletricista-iniciante | manual eletricista | 185 | — | Elétrica Res. PRO, André, Inversor na Mão, servicio local, spam Winner |
| eletricista-iniciante | apostila eletricista | 225 | — | André, Edgar, Eletricista Raiz, escuelas, automotivo |
| eletricista-iniciante | eletricista iniciante | 26 | — | escuelas, eléctrica automotiva, Ideias Práticas |
| eletricista-iniciante | instalação elétrica residencial | 1.935 | — | servicio local |
| eletricista-iniciante | curso eletricista pdf | 72 | — | Edgar, Fenix Library (NR-10 USD), Limão Eletricista |
| esquemas-diagramas | esquemas elétricos | 323 | — | Elétrica Res. PRO, Edgar, Márcio Santos, André, Obra Descomplicada |
| esquemas-diagramas | diagramas elétricos | 500 | — | idem + camiones y automação |
| esquemas-diagramas | esquema de ligação | 126 | — | Edgar, 12V automotivo, spam de microdramas |
| esquemas-diagramas | quadro de distribuição | 664 | — | servicio local, Tudo para Eletricista |
| esquemas-diagramas | mapas visuais elétrica | 88 | — | André; mapas de otros oficios |
| normas-projeto | NBR 5410 | 350 | — | servicio local, Potência Educação (curso), Tudo para Eletricista |
| normas-projeto | projeto elétrico residencial | 440 | — | inmobiliarias, posgrado |
| normas-projeto | dimensionamento de cabos | 185 | — | fabricantes de cable, Mariana Ferreira |
| normas-projeto | NR10 apostila | 22 | — | reciclaje NR-10, Maria Ferraz (multinicho) |
| normas-projeto | laudo elétrico | 1.856 | — | 100 % laudo cautelar de autos |
| comandos-industrial | comandos elétricos | 3.865 | — | concesionarias de autos; Donizetti |
| comandos-industrial | inversor de frequência | 385 | — | distribuidores; Tecnologia e Informação Brasil |
| comandos-industrial | CLP ladder | 67 | — | Mapaclpladder, Roberto Ferreira, clp_napratica |
| comandos-industrial | partida de motores | 556 | — | autopartes; Comando Destravado |
| comandos-industrial | eletricista industrial | 694 | — | empleo, escuelas, combos de cursos |
| energia-solar | apostila energia solar | 33 | — | Francisco Eletricista, Gilmar, Easy Mapas, Pronto Para Usar |
| energia-solar | instalador solar | 301 | — | integradoras; Ideias Práticas, Estude Visual |
| energia-solar | projeto fotovoltaico | 938 | — | integradoras, ingenierías |
| energia-solar | energia solar pdf | 107 | — | Manual do Independente, Pronto Para Usar, Marina cardozo |
| energia-solar | off grid manual | 7.375 | — | spam |
| negocio-eletricista | orçamento eletricista | 2.363 | — | servicio local, apps (Antônio Ferreira, Orça Pro) |
| negocio-eletricista | tabela de preços eletricista | 12 | — | casi vacío |
| negocio-eletricista | clientes eletricista | 579 | — | agencias, mentor con cara, SaaS |
| negocio-eletricista | eletricista autônomo | 78 | — | escuelas, marketplaces |
| negocio-eletricista | planilha eletricista | 85 | — | agencia, Ideias Práticas, Márcio Santos |
| destino | manual visual (MX, ALL) | 21.242 | sí | ruido ancho |
| destino | manual visual (PT, ALL) | 19.427 | sí | ruido ancho |
| destino | manual instalador solar (MX, ALL) | — | 213 | Atril Estudio (USD), Instalador Solar (BRL, en español) |
| destino | gestor de frota (PT, ALL) | — | 255 | software de flota, alquiler: sin manual |

Trampas nuevas: `eletricista do zero` (246 mil, «do zero»), `laudo elétrico` (autos), `comandos elétricos` (autos), `off grid manual` (spam),
`projeto elétrico residencial` (inmobiliarias), `partida de motores` (autopartes), `manual visual` (ancho en MX/PT).

Nodos nuevos propuestos para la cola: `oficios/manuais-visuais-oficios` (fábrica Ideias Práticas: gestor de frota, costura industrial,
fôrma e ferragem, caminhoneiro, solar) como `virgen`.

## Lo que no se pudo verificar
- Ningún embudo: la API no devolvió URLs de landing; snapshots 403 desde la nube.
- Edgar Projetos y Tudo para Eletricista: oferta invisible por API.
- Francisco Eletricista: ¿persona o marca? Ver snapshot en la PC.
