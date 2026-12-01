# Caza automática — BR · B perforar (tarde) · concursos/material-estudo/apostilas-por-cargo — 2026-12-01

Corrida de la tarde (18:36 ART). Nodo elegido: el `superficial` BR más viejo (2026-11-10), primero en la tabla
entre los hijos de `concursos/material-estudo`; ninguna sesión lo tocó en 7 días. Seis subnichos por cargo
(avatar) × 5 keywords nativas BR = 30 keywords, 3 subagentes de lectura + re-conteo propio de 2 páginas
(Aprovaconcursobb y Brabo Editora, con 2 sondas sobre página) + 3 sondas de destino con ALL (MX, IT, PT).
Evidencia solo por API: la API devuelve título del link, fechas, moneda y snapshot; **no devuelve cuerpo del
copy ni URL de landing**, así que ningún embudo se pudo verificar desde la nube.

Corte de cohorte: creado ≤ 2026-11-24 21:40 UTC (7 días antes de la corrida).

## Shortlist

### 1. Aprovaconcursobb — apostila por edital/cargo (BR) → TARJETA
- page_id 1067637653109051 · [Ads Library BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1067637653109051&search_type=page&media_type=all)
- Cohorte 7+/activos: **≥46 / 229 est.** (piso). `page_ids` + BR devuelve los 50 más nuevos: 37 de esos 50 tienen 7+ d
  (fechas 13·15·17·19·21·22·23·24-11). La sonda `Banco Brasil` sobre la página destapa 9 más, todos activos, creados
  entre el 09-06 y el 26-08 (175 → 97 d): «Baixe sua apostila agora» ×6, «Banco do Brasil a partir de R$29,90» ×3.
- Longevidad: ad más viejo 2232310244205076, **175 d** (09-06-2026). Escalonado en ≥14 fechas; ads nuevos hoy
  (Prefeitura de Jandira). Operador vivo: ✓ (≥3 fechas, ≥1 en 30 d).
- Catálogo: una apostila por concurso abierto, rotando el edital del momento: SEDUC MA (×9 títulos idénticos),
  SEDUC AM ×4, SEE-SP 2026/2027 Banca FGV ×6, TJPB ×5, PSS Saúde ×4, GCM Angra ×4, TJ-SP, SEDF, SESA-AP, DPDF, UFMS,
  IBGE Recenseador, PPPE, Jandira, Banco do Brasil (el SKU madre, junio-agosto). Precio en el título: **R$ 29,90 – 37,90**.
- Página de marca, sin nombre de persona; la cara no se puede ver por API.
- Hermana del mismo operador: **Aprovaconcurso** (676208382232077), 15/15, 205 d, 14 fechas, 1 ad en 30 d, títulos
  idénticos (PRF Adm, GCM, BB a R$29,90). No se suma (regla de page_id).
- Ya apareció como señal en la bandeja del 2026-11-10 (≥21/50, «tercer lugar porque cada SKU está atado a una
  convocatoria»). No está en `descartados.md` ni tiene ficha en `wiki/productos/`. Hoy duplica la cohorte y suma
  175 d de longevidad: sube a tarjeta.
- Embudo: no verificado desde la nube (sin URL). «Baixe sua apostila agora» sugiere checkout directo con PDF.
- Score 2/4: longevidad 175 d ✓ · volumen ≥46 (piso, bajo 50) ✗ · duplicación ×9 del mismo título SEDUC MA (bajo 10) ✗ · hueco MX con ALL ✓.

### 2. Brabo Editora — «Apostila Mestre em Questões TJ-SP» (BR) → señal (posible zombi por regla de fechas)
- page_id 396005163592042 · 160 est.; los 50 visibles tienen todos 7+ d (**≥50/160**), pero en **solo 2 fechas**
  (20-11 ×4, 23-11 ×47) y el más viejo tiene 11,1 d. La sonda `apostila` con ALL devuelve los mismos 50.
- Varios ads tienen `ad_delivery_start_time` días después de la creación (999619179334498: creado 23-11, empieza 01-12):
  publicación programada en tandas. No pasa el filtro de zombis de NUBE §4 (≥3 fechas distintas) → no es tarjeta.
- Producto: 2 apostilas con +1.500 questões comentadas VUNESP para Escrevente TJ-SP; precio no visible. Sin persona.
- Re-medir 2026-12-08 (si aparecen fechas nuevas y la cohorte sigue, es candidato).

### 3. Otros contados (no pasan)
| Página | page_id | cohorte/activos | Nota |
|---|---|---|---|
| Felipe Resumão | 759042973953984 | ≥8 / 885 est. (no medible) | persona (nombre propio + 1ª persona en títulos), R$19,90 por edital |
| Lacuna Concursos | 1173569735845788 | 4/23 | 50 d, «Baixe Agora», precio no visible |
| DigitalMax | 889819467544162 | 5/13 | TJ-SP Escrevente, PM-SP «a partir de R$17» |
| Mapas Visuais Brasil | 1208273665712546 | 4/13 | 170 mapas Receita Federal 2027 |
| Concurso Mapeado – Carreiras Policiais | 610354598831311 | 3/29 | 423 fichas ilustradas PCMG/PCGO |
| EJ Editora | 642249208963420 | 0/50 visibles de 139 | «o edital em N mapas», fábrica por edital, cohorte oculta |
| Passei no Concurso | 101590328841721 | 0/18 | TJ-SP R$47 + grupo IBGE grátis |
| Aprovaconcurso | 676208382232077 | 15/15 | hermana vieja de Aprovaconcursobb, casi no renueva |
| Aprovação Bancária | 1327840167072781 | 4/4 | BB R$49,90, una fecha, 0 en 30 d |
| EduRecorta | 1173831812488273 | ≥34/66 (≈20 de concursos) | catálogo mezclado (Hama Beads, kits clínicos); ningún SKU de concurso llega a 10 |
| Resumos Animados | 1454128997777436 | 11/40 | «N mapas de revisão [órgão] para [cargo]», 25 d, 11 fechas; re-medir 2026-12-08 |
| Apostilas Digitais | 104515792564994 | 12/24, todos del 23-11 | una sola tanda, «Fale conosco» (¿mensajería?) |
| Certiva Concursos | 1312360308622118 | no medible / 272 | apostila/edital esquematizado R$27,90 por municipio; 2 ads de ~50 d por keyword |
| Edital Master | 125481670646964 | ≥1 / 76 (no medible) | R$57/67/97 por cargo, «+1.000 apostilas» |
| Enfermagem Resumida | 101093207914538 | ≥38/122 | USD, ángulo EBSERH; ya seguido por `por-avatar-professor-saude` (webinar) |
| Farmácia Mapeada | 105693778467803 | ≥28/172 | ya tarjeta (mapas-visuais-r10/saude) |
| Técnico de enfermagem de valor | 108648354883645 | 12/36 | persona (Izabel Gonçalves), 520 d |
| Aprova As | 104594525398424 | ≥37/210 | cursinho presencial Contagem-MG |
| Nathalia | 1441433125712480 | 6/9 | 1.000 questões R$10 |
| Concurso Da Cidade | 1421241471077490 | 0/15 (6 a 6,7 d) | apostila por cargo municipal; re-medir 2026-12-08 |
| Julia Oliveira | 1443662458823779 | 0/58 (más viejos 6,3 d) | mapas por concurso de salud, USD, nombre de persona |

## Veredicto provisorio
- **Aprovaconcursobb → ENTRAR provisorio, destino México** (validado). Con ALL, `guía USICAMM` en MX trae 17 ads en
  total: centros de certificación y cursos («ÚLTIMOS LUGARES GRATIS», Curso de Preparación Examen de Admisión
  Docente), una persona (Francisco Rizo) y dos vendedores de guía muertos (Guía del docente, enero 2024; Material
  Usicamm, 2021). Nadie vende hoy «la guía de la convocatoria de tu estado/función» como PDF suelto. Una sola
  keyword: provisorio. El molde a llevar es el de la **fábrica por convocatoria** (un PDF por edital abierto, a
  precio fijo bajo), no un SKU.
- **Italia no por ahora:** con ALL, `dispensa concorso` en IT ya trae «Concorsi in Mappe» (133896043148377, **BRL**:
  operador brasileño) con «200 Mappe di Ripasso di Diritto Amministrativo · Concorsi 2026» del 20-21/11 → el molde
  BR ya se está traduciendo a IT. Hay que vigilarlo.
- Portugal: `concurso público manual` con ALL = ruido total (short-dramas, Cloudflare): sin dato. Probar `manual
  concurso PSP` / `GNR` en otra corrida.

## Cobertura

| Subnicho | Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|---|
| policia-seguranca | `apostila PM` | BR | 192 | — | Academia Prática, Bizu Pronto R$29,90, DigitalMax, EJ, Felipe; personas y presenciales |
| policia-seguranca | `apostila PRF` | BR | 252 | — | QC Aprova ~24 (plataforma), Aprova Concursos, Gabarita PRF |
| policia-seguranca | `polícia penal apostila` | BR | 151 | — | QC Aprova ~27, Felipe, Editora Pontes (USD) |
| policia-seguranca | `guarda municipal apostila` | BR | 141 | — | un vendedor por municipio, sin cohorte |
| policia-seguranca | `apostila polícia civil` | BR | 172 | — | QC Aprova, Concurso Mapeado, Marcelomapas R$97 |
| tribunais-inss-fiscal | `apostila TJ` | BR | 359 | — | Passei no Concurso, Lacuna, Trilha do Edital R$34,90, Brabo |
| tribunais-inss-fiscal | `escrevente apostila` | BR | 267 | — | duplica `apostila TJ` |
| tribunais-inss-fiscal | `apostila INSS` | BR | 66 | — | Método Aprova, Venci o edital, personas; ruido aves/DP |
| tribunais-inss-fiscal | `técnico judiciário apostila` | BR | 167 | — | Edital Master R$67, Felipe, Estratégia (imán) |
| tribunais-inss-fiscal | `apostila Receita Federal` | BR | 13 | — | Mapas Visuais Brasil, personas |
| bancos | `apostila Banco Brasil` | BR | 47 | — | Aprovaconcursobb, Aprovaconcurso, Aprovação Bancária + ruido |
| bancos | `apostila Caixa` | BR | 249 | — | ruido («caixa» común); ningún SKU Caixa |
| bancos | `escriturário apostila` | BR | 8 | — | solo Aprovaconcursobb/Aprovaconcurso |
| bancos | `Banrisul apostila` | BR | 4 | — | Aprovação Bancária (títulos BB) |
| bancos | `concurso Caixa material` | BR | 96 | — | mapas de revisão (Resumos Animados, EJ, AprovaForte) |
| prefeituras-educacao | `concurso professor apostila` | BR | 337 | — | Aprova Prof R$27, Resumou, EduRecorta, Certiva, 8020 |
| prefeituras-educacao | `apostila prefeitura` | BR | 465 | — | la más rica: Apostilas Digitais, EduRecorta, Edital Master, Certiva |
| prefeituras-educacao | `agente administrativo apostila` | BR | 197 | — | QC Aprova ~25, Saber Concursos |
| prefeituras-educacao | `PEB apostila` | BR | 1 | — | Portal de Apostilas |
| prefeituras-educacao | `apostila pedagogia concurso` | BR | 38 | — | Felipe, Mapas Pedagogia, Editora Amaral |
| saude-ebserh-acs | `apostila EBSERH` | BR | 87 | — | Edital Master, Enfermagem Resumida, Certiva, Farmácia Mapeada |
| saude-ebserh-acs | `agente comunitário apostila` | BR | 67 | — | Edital Master, Concurso Da Cidade, Nathalia |
| saude-ebserh-acs | `técnico enfermagem concurso` | BR | 396 | — | mentorías, cursinhos, personas |
| saude-ebserh-acs | `concurso saúde apostila` | BR | 155 | — | Edital Master, Certiva, Aprovex (USD) |
| saude-ebserh-acs | `apostila ACS` | BR | 45 | — | Nathalia, Direito com Pupilo, personas |
| correios-militares | `apostila Correios` | BR | 39 | — | Concurseiro Correios 2 ads R$27,90; artesanato, gráficas |
| correios-militares | `apostila ESA` | BR | 97 | — | Instituto Educarte (pré-militar gratis) llena 49/50 |
| correios-militares | `EsPCEx apostila` | BR | 1 | — | Professor Pereira |
| correios-militares | `apostila Marinha` | BR | 29 | — | escuelas náuticas (Arrais) |
| correios-militares | `apostila aeronáutica` | BR | 0 | 4 | cementerio 2020-21, irrelevante |
| sonda página | `Banco Brasil` + page Aprovaconcursobb | BR | 9 | — | 9 ads de 97-175 d |
| sonda página | `apostila` + page Brabo | BR | — | 160 | los mismos 50 (2 fechas) |
| destino | `guía USICAMM` | MX | — | 17 | cursos/centros, 2 vendedores de guía muertos (2021, 2024) |
| destino | `dispensa concorso` | IT | — | 382 | supermercados; Concorsi in Mappe (BRL) 2 ads 20-21/11 |
| destino | `concurso público manual` | PT | — | 5.364 | ruido (short-dramas, Cloudflare) |

Trampas nuevas: `apostila Caixa` (caixa = palabra común), `apostila ESA` (Instituto Educarte), `apostila Marinha`
(náutica), `apostila Correios` (artesanato/gráfica), `apostila aeronáutica` (muerta), `técnico enfermagem concurso`
(mentorías); `concurso público manual` PT y `dispensa concorso` IT (supermercados). QC Aprova satura PRF/Polícia
Penal/Agente Administrativo. Qué usar: `concurso Correios apostila`, `EEAR apostila`, `sargento ESA apostila`,
`Técnico Bancário Caixa`, `mappe concorso` IT.

Nodos nuevos propuestos para la cola: los 6 subnichos como hijos `superficial`.

## Lo que no se pudo verificar
- Ningún embudo: la API no da URL ni cuerpo del copy. Aprovaconcursobb: verificar en la PC checkout, formato (PDF),
  precio real y escalera (¿order bump de «pacote completo»?).
- Cara/persona: no se ve por API (títulos sin nombre propio en Aprovaconcursobb).
- Cohortes ocultas detrás del tope de 50 en Certiva (272), EJ (139), Edital Master (76), Felipe (885).
