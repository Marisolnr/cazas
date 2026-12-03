# Caza automática — BR · B perforar (tarde, 2ª corrida) · concursos/material-estudo/por-avatar-professor-saude — 2026-12-03

Corrida disparada a las 18:35 (ART). La corrida BR de la tarde ya había corrido a las 17:42 sobre `legislacao-lei-seca`
(2 tarjetas); esta es una 2ª firing del mismo día. Decisión desatendida: hacer igual B perforar sobre el siguiente nodo
libre (`superficial` BR más viejo sin tocar en 7 días: `por-avatar-professor-saude`, 2026-11-10) y anotarlo.
Fuente de datos: `ads_library_search` (Meta), `countries: ["BR"]`, `limit: 50`. La API devolvió solo títulos, fechas y
snapshot (sin cuerpo ni URL): ningún embudo verificable desde la nube. Corte de cohorte 7+: creado ≤ 2026-11-26.
3 subagentes de lectura (2 subnichos cada uno) + re-conteo propio de Bizupremium y Nutri concursada + 4 sondas de destino con ALL.

## Shortlist

### 1. Bizupremium — page_id 945475275308215 — BR
- Link: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=945475275308215&search_type=page&media_type=all
- **Cohorte 7+ / activos: 16/16** (est. total 16). Fechas de creación: 2026-09-24 (×3, 70 d), 09-29 (×2, 65 d), 10-11 (×2, 53 d), 11-18 (×2, 15 d), 11-19 (×5, 14 d), 11-25 (×2, 8 d). 6 fechas, último ad hace 8 d → operador vivo (no zombi por API).
- Tipo de página: marca de producto, sin cara ni nombre de persona en títulos. ✅
- Producto: cuadernillos PDF de preguntas oficiales Instituto AOCP por cargo: Medicina (+800, R$ 37,90), Farmácia SESA (+100), Biomedicina (combo), Enfermagem SESA/AP (reta final). «Pronto para imprimir ou usar no celular».
- Embudo: no verificado desde la nube (sin URL; WebSearch `"Bizupremium" questões AOCP PDF` sin resultados de la marca).
- Duplicados: «Pronto para imprimir ou usar no celular» ×7 — 1150318927596196, 1157598833584979, 1192102413383565, 29751483537803349, 1749015843464336, 2211009436515606, 1157785050053108. Medicina: 1582469903925147, 1099650829437804. Biomedicina: 1702088777519698, 1585596616305192, 3584003171764380. Farmácia: 2501651933654653, 2011680186315119. Enfermagem SESA/AP: 1842924383714709, 2429053104501670.
- Score 2/4: ① longevidad 70 d ✓ · ② volumen 16 ✗ · ③ duplicación ×7 ✗ · ④ hueco RO ✓.

### 2. Nutri concursada — page_id 103886651029790 — BR (señal, no tarjeta)
- 18/18 (est. 18). Fechas: 2026-02-02 (303 d), 07-07 (148 d), 09-19 (×10, 75 d), 11-12 (21 d), 11-21 (×4, 12 d). 5 fechas, último hace 12 d.
- Títulos: «Garanta a sua aprovação!» ×6, «O segredo dos nutris de alta performance 🍎» ×5, «Oferta por tempo limitado!» ×5, 2 sin título. Producto y precio invisibles; el nombre sugiere persona (nutricionista aprobada). No pasa el gate sin ver el ad: queda como señal.

## Veredicto provisorio
- Bizupremium: **ENTRAR → Rumania** (test). Par BR → RO: el molde «preguntas de la banca, un PDF por cargo» se adapta a las grile de examen (asistente medical, rezidențiat, concursuri). Italia descartada como destino para este eje (ya clonado por ≥6 operadores con molde BR); México ENARM saturado; Portugal sin demanda visible (`concurso enfermeiros` PT con ALL = sindicatos, Ordem, short-dramas).
- Resto del nodo: barrido completo de un nivel; ninguna otra página fantasma llega a 10 en la cohorte.

## Cobertura
| Subnicho | Keyword | País | ACTIVE (est.) | ALL | Qué trajo |
|---|---|---|---|---|---|
| professor-educacao-basica | concurso professor apostila | BR | 353 | — | EduRecorta, Aprova Prof R$27, Trilha do Estudo, Concursos Brasil (contra reembolso), AnaSousa R$17; personas (Giselly Dias, Emerson, Marengo) |
| professor-educacao-basica | PEB concurso | BR | 26 | — | cursinhos chicos, WA, avisos de vagas; Mundo de Apostilas, Mestres Concurseiras |
| professor-educacao-basica | conhecimentos pedagógicos | BR | 319 | — | ruido: Portal & OAB, colegios, Pedagoflix (suscripción), posgrados |
| professor-educacao-basica | concurso professor questões | BR | 1260 | — | trampa: policial/jurídico y aulões |
| professor-educacao-basica | prova professor PDF | BR | 552 | — | Resumos Pedagógicos R$17; mezcla con material para el aula |
| pedagogo-legislacao | legislação educacional | BR | 351 | — | ruido (Anhanguera, abogados); Resumos Pedagógicos, Aprova Prof, Trilha |
| pedagogo-legislacao | LDB esquematizada | BR | 8 | — | hueco; personas |
| pedagogo-legislacao | concurso pedagogo | BR | 120 | — | Resumos Pedagógicos, Aprovaconcursobb (SEDUC AM), Gabriela almeida R$5,90 |
| pedagogo-legislacao | BNCC concurso | BR | 118 | — | Trilha, Mapa da Aprovação, Maria Ferraz (USD), Concurso Da Cidade |
| pedagogo-legislacao | ECA concurso professor | BR | 38 | — | Concurso Aprovado 6/6, Maria Ferraz |
| enfermagem-sus | concurso enfermagem apostila | BR | ~150 | — | Certiva, Apostila 10, Aprovaconcursobb, Técnico de enfermagem de valor (persona) |
| enfermagem-sus | SUS concurso questões | BR | ~233 | — | Bizu de Enfermagem, Mentagrama R$10, Aprovex (app) |
| enfermagem-sus | enfermeiro concurso | BR | ~443 | — | marcas personales y mentorías (Mayron Viana, Cássio Rossi) |
| enfermagem-sus | legislação SUS | BR | ~465 | — | Susana Concursos, Kgx studios; abogados de salud |
| enfermagem-sus | EBSERH enfermagem | BR | ~215 | — | Bizu de Enfermagem ×12, FlashCards da Enfermeira, Edital Master R$67 |
| acs-ace | agente comunitário saúde | BR | ~406 | — | ruido: facultades, abogados, noticias |
| acs-ace | apostila ACS | BR | ~40 | — | Nathalia R$10 (6/8), Direito com Pupilo, Mestre dos Concursos |
| acs-ace | agente endemias concurso | BR | ~60 | — | Evolução Digital, Prof. Pinheiro Neto R$57, cursinhos |
| acs-ace | concurso ACS questões | BR | ~41 | — | Nathalia, Missão ACS, WA |
| acs-ace | ACE apostila | BR | ~19 | — | saúde concurseiro R$49,90, Só Concurso Saúde |
| residencia-multi | residência multiprofissional | BR | 50 | — | ruido: hospitales, geriátricos, abogados del INSS |
| residencia-multi | residência enfermagem questões | BR | 24 | — | Dani Lages (persona), Enfermeira Elisa, Atlas |
| residencia-multi | residência SUS apostila | BR | 10 | — | Aprovex ×8 |
| residencia-multi | prova residência resumos | BR | 41 | — | residência médica: QBanks y cursinhos (Coria 18/22 suscripción) |
| residencia-multi | residência multi PDF | BR | 2 | — | apps «PDF Tools» |
| outras-saude | concurso psicólogo | BR | 230 | — | Edital Master, Psicologia Nova 9/18 (cursinho) |
| outras-saude | concurso assistente social | BR | 305 | — | Aprova As (264 est., todo del 03-12) |
| outras-saude | concurso nutricionista | BR | 93 | — | clínicas de adelgazamiento; EduRecorta, Nutri concursada |
| outras-saude | concurso fisioterapeuta | BR | 83 | — | personas; pericia judicial |
| outras-saude | concurso farmacêutico | BR | 90 | — | cursos, personas; Bizupremium, bizu.farma |
| destino | ENARM preguntas | MX | — | 71 | ≥10 jugadores (Dr. Blue Medicina, ENARMPass, EasyEnarm, apps, cursos): saturado |
| destino | concurso enfermeiros | PT | — | 67 | sindicatos, Ordem, short-dramas: sin vendedor ni demanda visible |
| destino | concorso infermieri quiz | IT | — | 71 | Mesa Ligera 16,90 €, Studio Facile, Il Concorso in Mappe, Alma Artesana, Daniel Martin: clonado |
| destino | grile asistenti medicali | RO | — | 24 | Editura Dabomed (impreso), MEDSkill (plataforma), Everyday Academy (USD): hueco digital |

Páginas contadas con `page_ids` + BR (subagentes + propio): Aprovaconcursobb 34/≥50, Trilha do Estudo 33/≥50, EduRecorta 12/50 (4 de concurso), Concurso Aprovado 6/6, Concurso Da Cidade 6/23, Mapa da Aprovação 4/7, Resumos Pedagógicos 0/50 (89 est.), Aprova Prof 0/5, Concursos Brasil 0/15, Maria Ferraz 0/25, Mestre dos Concursos 11/11 (zombi), FlashCards da Enfermeira 9/16, Nathalia 6/8, Direito com Pupilo 5/40, Técnico de enfermagem de valor 2/≥50 (persona), Só Concurso Saúde 1/2, Edital Master 0/43, Bizu de Enfermagem 0/36, Mentagrama 0/7, Susana Concursos 0/5, Bizupremium 16/16, Nutri concursada 18/18, Coria QBank 18/22 (suscripción), Psicologia Nova 9/18, Aprovex 4/32, Aprova As 0/≥50, Concursos Meu Preparatório 0/≥50, Max concurso 2/2.

Trampas nuevas: `concurso professor questões` (policial/jurídico), `conhecimentos pedagógicos` / `legislação educacional` (Portal & OAB, posgrados), `agente comunitário saúde` (facultades, abogados), `residência multiprofissional` / `residência multi PDF` (hospitales, apps PDF), `concurso <profesión de salud>` (Portal & OAB en las cinco; nutri = adelgazamiento; fisio = pericia). Rinden: `concurso professor apostila`, `concurso pedagogo`, `EBSERH enfermagem`, `apostila ACS`.

Nodos nuevos propuestos: hijos `professor-educacao-basica`, `pedagogo-legislacao-educacional`, `enfermagem-sus-ebserh`, `acs-ace`, `residencia-multiprofissional`, `saude-questoes-por-banca` (Bizupremium; por banca AOCP/FGV/IBFC × cargo).

## Lo que no se pudo verificar
- Ningún embudo: la API no devolvió cuerpo ni URL; WebSearch sin resultados para Bizupremium ni Nutri concursada.
- Snapshots no abiertos (403 desde la nube): longevidades por API.
- Nutri concursada: producto y si hay cara.
- Cohortes tapadas por el tope de 50 (Aprova As, Meu Preparatório, Resumos Pedagógicos, Aprovaconcursobb).
