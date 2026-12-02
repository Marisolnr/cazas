# Caza automática — BR · huella (A) · — — 2026-12-02 (mañana)

Corrida de nube, desatendida. Modo del miércoles: A huella (columna BR de «Rotación vigente»). 18 huellas BR
nuevas (ninguna en los informes de huella del 09, 11, 14, 18, 21, 25 y 28-11), corridas por 3 subagentes de
lectura (6 c/u) + re-conteo propio de S.S Simulados y Protocolos da Nutri + 6 sondas de destino con ALL.
Cohorte 7+ = activo con `ad_delivery_start_time` ≤ 2026-11-25. La API volvió a devolver solo título del link,
fechas y snapshot: sin cuerpo del copy ni URL → ningún embudo verificable desde la nube.

Decisiones tomadas sin preguntar (default del método):
- El primer subagente se lanzó con la lista de huellas sin completar y eligió 6 propias que no estaban en
  los informes previos (`acesso imediato`, `planner pdf`, `modelos editáveis`, `atividades prontas`,
  `manual em pdf`, `workbook`). `acesso imediato` ya figuraba como huella de arranque de §1 y como trampa
  amplia: se cuenta igual, sin valor de medición.
- Catálogos de una sola página con muchos SKU del mismo molde (S.S Simulados: un simulado por concurso;
  Protocolos da Nutri: kits B2B para nutricionistas) se tratan como una oferta = una fábrica de un formato,
  igual que la tarjeta Aprovaconcursobb del 01-12. Catálogos mezclados (Tudo para o Professor, Templates
  Pack) no.

## Shortlist

### 1. S.S Simulados — BR — page_id 698360183366595
- Ads Library: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=698360183366595&search_type=page&media_type=all
- Cohorte 7+ / activos: **31 / 42** (est. 42, todos visibles). Escalonamiento: 22 ads del 30-10 (33 d), 6 del
  02-11 (30 d), 2 del 17-11, 1 del 18-11, 11 creados hoy (02-12). 5 fechas distintas, ad de < 30 d: vivo.
- Producto: «Simulados <concurso>» — un SKU por edital abierto (GCM São Gonçalo, PM SC, PM PE, PC PE, TRT 4 y
  8, DPE SP y PB, Câmara dos Deputados, TJ PB, Banestes, UFBA, prefeituras, ACS/ACE…). Formato probable: PDF
  o banco de questões online; precio n/d.
- Tipo de página: marca, sin persona. BRL.
- Embudo: no verificado desde la nube.
- Snapshots (más viejos): 2187645668523344 (Belo Vale, 33 d), 1836220767568420 (GCM São Gonçalo, 33 d),
  1886259966062421 (PM SC, 33 d), 1061679543559637 (CBM PE, 30 d).
- Duplicación: ninguna (cada ad es un concurso distinto).
- Score 1/4: longevidad 33 d ✗; volumen 31 ✗; duplicación ✗; hueco PT con ALL ✓ (provisorio).

### 2. Protocolos da Nutri — BR — page_id 110990731239433
- Ads Library: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=110990731239433&search_type=page&media_type=all
- Cohorte 7+ / activos: **19 / 19**. Escalonamiento: 1 desde 15-09 (78 d), 5 del 14-10 (49 d), 4 del 25-10
  (38 d), 4 del 22-11, 4 del 24-11 (arrancan 24/25-11). 5 fechas, último ad creado 24-11: vivo.
- Productos (B2B para nutricionistas): «Protocolo GLP-1 na Prática Clínica» + «versão 2.0» (6 ads, el más
  viejo 78 d), «O segredo do pós-consulta» (3), intérprete de exámenes «Digite o resultado. A conclusão
  aparece / Valores ideais, não só a faixa do laboratório» (4; puede ser planilha o herramienta), «Você
  entrega a dieta. E a rotina?» (1), 5 de marca sin título.
- Tipo de página: marca, sin persona. BRL. En ALL tiene además ads GLP-1 de julio-agosto (corrió también
  hacia MX).
- Embudo: no verificado desde la nube.
- Snapshots: 2409729789558240 (GLP-1, 78 d), 1136875138857102 (GLP-1, 38 d), 990818137400344
  (pós-consulta, 38 d), 2141503510068166 (GLP-1 v2.0, 10 d).
- Score 2/4: longevidad 78 d ✓; volumen 19 ✗; duplicación ×6 ✗; hueco PT con ALL ✓.

## Veredicto provisorio
- S.S Simulados → **ENTRAR → Portugal (test)**: con ALL, `simulados concurso` PT = 208 resultados de desborde
  brasileño (Themas Cartórios, QG Concursos BRL), novelas y una app; `guarda prisional simulado` PT = 0 con
  ALL (hueco o cementerio, una sola keyword: provisorio). Italia no: `simulazioni concorso` IT = 5.846 con
  academias, quiz commentati y operadores en BRL/USD (Mesa Ligera, Rafael Torres, La Mappa dell'Allegato A).
- Protocolos da Nutri → **ENTRAR → Portugal**: con ALL, `GLP-1 nutricionista` PT = 258, todo nutricionistas
  persona de consumo, recetas Mounjaro y Novo Nordisk; nadie vende protocolo GLP-1 **para el profesional**.
  México e Italia no: el molde ya está clonado (La Biblia de la Nutri, MX, USD, desde 18-11, «Protocolo
  GLP-1 para Nutris» / «El semáforo del paciente con GLP-1»; Salud Didáctica, IT, desde 25-11, «Il paziente
  in terapia con GLP-1»).

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| acesso imediato | BR | 50 (est. 41.722) | — | mezcla total; sirve para nombres |
| planner pdf | BR | 50 (522) | — | la más limpia: planners 2027 (profesor, ministerio infantil, lactancia, oración) |
| modelos editáveis | BR | 50 (2.947) | — | kits SST/ISO, artes de tazas y topos, ingeniero-servicio |
| atividades prontas | BR | 50 (4.127) | — | imprimibles pedagógicos, Natal, fichas TCC/AEE, muchas personas |
| manual em pdf | BR | 50 (1.782) | — | manuales técnicos (pinagem ECU, hidráulica R$10, abejas), ruido |
| workbook | BR | 50 (512) | — | basura: short-dramas USD y escuelas Wizard |
| guia passo a passo | BR | 50 (370.495) | — | clínicas, odontología, consórcio: ruido total |
| templates editáveis | BR | 50 (533) | — | packs Canva R$1,99-47, slides, mini sitios; todo 29-11/02-12 |
| planner editável | BR | 50 (71) | — | única que mostró ads viejos: pedagógico, kits nutri, Segredo de Mãe |
| pdf bônus | BR | 50 (6.938) | — | concursos (persona), calendarios R$4,90, crochê, TO |
| videoaulas gravadas | BR | 50 (521) | — | cursos y formaciones, terapeutas |
| mini curso | BR | 50 (2.094) | — | figurinhas R$5,99, médicos-persona, todo nuevo |
| coleção digital | BR | 50 (2.936) | — | catálogos crochê/papelería, mapas anatomía; todo < 24 h |
| biblioteca digital | BR | 50 (1.879) | — | ebooks, mapas psicología, hidráulica, SST |
| simulados pdf | BR | 50 (1.015) | — | concursos: S.S Simulados, Lia Reino (persona), OAB, mentorías |
| dinâmicas prontas | BR | 50 (1.283) | — | EF além da bola, dinámicas navideñas, bautismo |
| atividades natal | BR | 50 (2.844) | — | kits navideños para imprimir (R$19,90-29,90), ruido Netshort |
| estudo dirigido | BR | 50 (126) | — | mentorías, colegios, Corujinha Jurídica, Filosofia Esquematizada |
| protocolo GLP-1 nutricionista | MX | — | 17 | La Biblia de la Nutri (USD, 18-11→), Protocolos da Nutri, nutris persona |
| GLP-1 nutrizionista | IT | — | 797 | chefs/dramas, nutris persona, Salud Didáctica (GLP-1 para el profesional, 25-11) |
| GLP-1 nutricionista | PT | — | 258 | nutris persona de consumo, recetas Mounjaro, Novo Nordisk |
| simulazioni concorso | IT | — | 5.846 | academias de concorsi, quiz commentati, clones BRL/USD |
| simulados concurso | PT | — | 208 | desborde BR, novelas, app |
| guarda prisional simulado | PT | — | 0 | nada |

Páginas contadas con `page_ids` + BR (~40): S.S Simulados 31/42 · Protocolos da Nutri 19/19 · Central
Mecânica 12/≥51 · Loja Mecatronica Power On ≥17/62 · Tudo para o Professor 13/37 · Segredo de Mãe 35/39 ·
Kit Posicionamento Nutri 19/19 (una fecha) · Ju.Alfabetização 46/46 (sin ads desde 08-03) · Templates - Pack
de artes ≥26/≥50 · Hellen Teacher 9/18 · Salva Aula Física 8/15 · Obra Descomplicada 7/35 · Nail Boss 6/6 ·
ATFS Soluções 5/8 · Infograficompanies tapada (7 visibles/≥50) · Lia Reino tapada · Central do Engenheiro
tapada (0 visibles/≥50) · Tudo Pronto Serviço Social 3/3 · Pacotes de Figurinhas 3/8 · Cantinho dos Recursos
Digitais 3/7 · Mundo da sabedoria 2/25 · Junir 2/16 · y en 0 de cohorte (lanzamientos o relanzamientos del
29-11 al 02-12): Bento Artesão de Casinhas 0/25, Club dos Mapas 0/27, Educação Física além da bola 0/25,
Fernanda Oliveira 0/18, Exata Conteúdo 0/16, Camila Duarte 0/11, Áurea em Criatividade 0/10, SST Online Gold
0/10, EduKids, Filosofia Esquematizada, Fisioterapia com Amor, Violão à Vista, Mãe Que Amamenta, Packs Midia,
Mundo das Abelhas, Criatividades Bíblicas, Biblioteca da Saúde, OAB em Destaque, Diagnóstico Sem Chute.

Trampas nuevas: `workbook` (short-dramas USD + escuelas Wizard) · `guia passo a passo` (370 mil: clínicas y
servicios) · `templates editáveis` / `mini curso` / `coleção digital` / `pdf bônus` (todo de las últimas
24-72 h: sirven para nombres, no para medir) · `simulazioni concorso` IT (5,8 mil, academias).
Huellas que rinden: `planner editável` (71, deja ver páginas viejas), `planner pdf` (522), `simulados pdf`.

Nodos nuevos propuestos para la cola: `saude/protocolos-nutricionistas` (superficial). Nota en
`concursos/material-estudo/questoes-simulados` (S.S Simulados).

## Lo que no se pudo verificar
- Ningún embudo: la API no devolvió cuerpo del copy ni URL en ningún ad; sin URL no hay WebFetch.
- Precio de S.S Simulados y de Protocolos da Nutri, formato (¿PDF, plataforma de questões, planilha?).
- Central Mecânica (12/≥51, 13 d, título único «Mais de (1.762) Alunos✅»): pasa volumen pero la oferta es
  invisible (¿curso grabado de mecánica?) → señal, verificar en la PC.
- Segredo de Mãe (35/39): producto invisible por 3.ª vez.
- Minha Lúdica (1516498098206874) no se midió: integración sensorial / TO infantil roza neurokids.
