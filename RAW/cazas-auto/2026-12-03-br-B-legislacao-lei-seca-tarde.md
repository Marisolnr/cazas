# Caza automática — BR · B perforar (tarde) · concursos/material-estudo/legislacao-lei-seca — 2026-12-03

Corrida de la tarde (17:45 ART). Nodo: `concursos/material-estudo/legislacao-lei-seca` (superficial desde el 2026-11-10, el más viejo libre de BR; nadie lo tocó en 7 días). Corte de cohorte 7+: `ad_delivery_start_time` ≤ 2026-11-26 ~20:50 UTC. Evidencia solo por API (sin navegador): longevidad por API, snapshots y embudos no verificados desde la nube. La API devolvió títulos de link y fechas, no el cuerpo del ad ni la URL de destino; 3 búsquedas web no encontraron las landings.

## Shortlist

### 1. Criminal Lab — «Vade Mecum Criminal para IA» (tarjeta)
- page_id 990556554140638 · [Ads Library BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=990556554140638&search_type=page&media_type=all)
- **32/45** en BR (re-conteo propio). Tandas: 29-10 (~25 ads), 30-10 (1), 01-11 (6) → cohorte; 02/03-12 (13 nuevos, título único «Vade Mecum Criminal para IA»). Más viejo ~35 d. 3 fechas en cohorte + 1 nueva: operador vivo, no zombi. BRL.
- Qué vende (por títulos): 108 normas penales/procesales (incluye regimentos internos) en Markdown «com vigência», listas para arrastrar a Claude / NotebookLM («Pare de subir PDF na sua IA», «E se a IA citar lei revogada?», «Sem programação. Só arrastar.», «Lote de lançamento aberto»). Público: abogados criminalistas («Sexta, 18h, réu preso»).
- Fantasma de marca (no hay persona en ningún título). Precio n/d.
- Snapshots: https://www.facebook.com/ads/library/?id=2075990063120752 (madre 29-10) · https://www.facebook.com/ads/library/?id=1113502301409304 («108 normas prontas») · https://www.facebook.com/ads/library/?id=1037302179414817 (tanda 02-12, ×13 mismo título)
- Destino: sondas con ALL. PT `legislação IA` = Clear Guides «780 Prompts p/ Advogados em Portugal» 17,90 € (prompts, no base de leyes; USD/UYU, tester de nov) + Iura (plataforma). MX `leyes inteligencia artificial abogados` = 128, Dra. Catalina Leal «Claude para Abogados» (persona), Elevify (curso), Lex y Asociados: nadie vende el corpus de leyes listo para IA.
- Score: longevidad 35 d ✗ · volumen 32 ✗ · duplicación (13 × mismo título solo en churn; en cohorte, ~25 títulos distintos) ✗ · hueco PT/MX ✓ → 1/4. Entra por novedad del molde y cohorte sana.

### 2. OAB Ilustrada — «OAB Ilustrado: as 17 matérias da 1ª fase em resumos desenhados» (tarjeta)
- page_id 1195709313636457 · [Ads Library BR](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1195709313636457&search_type=page&media_type=all)
- **10/12** en BR (re-conteo propio). Fechas de creación: 22-10, 26-10, 02-11, 07-11 (×6), 14-11, 02-12 (×2). Más viejo ~41,8 d (22-10). Vivo (ads del 02-12). BRL.
- Qué vende: resúmenes dibujados de las 17 materias de la 1ª fase OAB (Exame 49). Títulos: «A 1ª fase da OAB desenhada» ×5 (tanda 07-11). Precio n/d.
- Segunda página probable espejo: OAB Ilustrada 1463477056847163 (0/2, USD, «OAB 48: revise o que mais cai»). No se suman.
- Snapshots: https://www.facebook.com/ads/library/?id=1495534052482057 (×5) · https://www.facebook.com/ads/library/?id=1377038324506240 (título completo) · https://www.facebook.com/ads/library/?id=969071662921654 (más viejo)
- Destino: PT tiene examen de acceso a la Ordem dos Advogados; `exame ordem advogados` PT con ALL = matcher roto (short-dramas, 2.036), nadie del nicho visible; Iura (plataforma) prepara exámenes. Provisorio.
- Score: longevidad 42 d ✗ (casi) · volumen ✗ · duplicación ×5 ✗ · hueco PT provisorio ✓ → 1/4. Justo en la vara (10).

## Veredicto provisorio
- Criminal Lab: ENTRAR → Portugal (test) y México (test), reconstruyendo el corpus con la ley local (Código Penal + Código de Processo Penal PT; Código Nacional de Procedimientos Penales + códigos penales MX). Observar si en 2 semanas la tanda del 02-12 madura.
- OAB Ilustrada: observar / test PT. Molde «examen de la Ordem dibujado».
- Nodo: `profundo`, con 6 hijos superficial. Nunca DESCARTAR.

## Señales (no tarjeta)
- Editora Amaral (853350331205167): ≥34/≥50 (271 est.), ~10,6 d, mapas por edital (TRT-4/5/8/23, SEFAZ-BA, BACEN, SP Águas, SEDMS, Tocantins, SEESP), embudo «Comente "X" que te envio» (comentario → DM), USD. Fábrica por edital: molde que ya tuvo dos tarjetas, no se repite.
- ELS – Estudo Lei Seca (704322222773937): 23/34, ~436 d, +1.200 mapas de lei seca + 50 h de audio, pero es app de suscripción («teste grátis 3 dias», iPhone). Valida el formato lei seca en mapas/audio; no modelable como PDF.
- Revisão de Concursos (2074848115978050): 33/38, ~28 d; 16 de la cohorte son fichas ilustradas (Combo PRF 1.811 fichas ×12, TJSP 600 fichas), 17 son de la app «Caderno Vivo». Mixto: mirar en la PC.
- Livro OAB simplificado (100381853054647): 18/18, solo 2 fechas (12-11, 26-11): no pasa el filtro de zombi por API (≥3 fechas) y «Livro» puede ser físico. Re-medir 2026-12-10.
- Alan Matos (115451494122865): ≥14/≥50, cohorte de «150 mapas Câmara dos Deputados»; «160 Mapas OAB 2027» empezó el 29-11. Ya señalado el 02-12 (cara posible). Re-medir 2026-12-09.
- Progresso Concursos (189398577579009): ≥14/≥50 (115 est.), combos de apostilas por concurso (CFO PMPE R$89,90); ya señalado el 02-12.
- Saberim (1466048166592624): 0/13, «Regimento Interno do TRT-4 em mapas» (350 mapas, USD); 9 ads cruzan 7 d el 04-12. Re-medir 2026-12-10.
- Estudos em Mapa (911460982057988): 68 est., «Todos os N artigos da [lei] explicados artigo por artigo» (LOAS, Reforma Tributária, Juizados): es lei seca explicada, justo el nodo; los 50 visibles son nuevos. + Comunidade do Direito (1372082775989794, «57 artigos da Maria da Penha explicados», USD), ¿mismo operador? Re-medir 2026-12-10.
- Red «⭐ 4.9/5» en USD: A Concurseira 25/39 (ya señal de la mañana), Aprovado Bizurado 21/42 (mapas Coren-SP, enfermería, fuera de nodo), Eu to aprovado 4/14, Elite Concurso 8/45, Atlas da Aprovação. Probable un operador con varias fanpages; no se suman.
- 123passei (109322741722198): 18/24, ~100 d, «Protocolo TRT/TJ-SP» R$27,90: ya tuvo tarjeta el 10-11, sigue vivo y creciendo (señal de ventana).
- Tribunal Cards (1419100877954350): 4/4, «lei seca em marca-texto por assunto», el producto más pegado al nodo; 1 sola fecha. Re-medir 2026-12-10.

## Cobertura

| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| lei seca esquematizada | BR | ≥50 (65) | — | Dedicação Delta, Decorando (suscripción), Repositório Jurídico, Rota da Posse |
| legislação esquematizada | BR | ≥50 (104) | — | Decorando, Shopee/Sanar (físico), marcas personales |
| lei seca pdf | BR | ≥50 (540) | — | casi todo marcas personales; AnkiPolicial R$47 |
| vade mecum concurso | BR | ≥50 (201) | — | cursinhos y suscripciones |
| lei seca grifada | BR | 32 | — | Decorando, Tribunal Cards |
| direito constitucional esquematizado | BR | ≥50 (69) | — | Progresso, red ⭐ USD |
| direito administrativo resumo | BR | ≥50 (209) | — | Progresso, Edital Master, personas |
| direito penal esquematizado | BR | ≥50 (179) | — | Progresso, EJ, Marcelomapas, Alan Matos |
| processo penal resumo | BR | ≥50 (108) | — | Progresso, Repositório, red ⭐ |
| lei 8112 resumo | BR | 6 | — | EJ Editora, Saberim |
| legislação policial | BR | ≥50 (265) | — | radios, abogados, cursinhos; Resumos Estratégicos, Mapas da Jeh |
| legislação PM | BR | ≥50 (187) | — | apostilas PMPE R$47, EJ, Elite Concurso |
| regimento interno tribunal | BR | 46 | — | Saberim, Editora Amaral, Revisão de Concursos, Criminal Lab |
| legislação SUS concurso | BR | ≥50 (212) | — | Bizu de Enfermagem, Edital Master, cursinhos |
| legislação extravagante | BR | ≥50 (301) | — | Criminal Lab, Aprovando Concurseiro, Gran |
| vade mecum OAB | BR | ≥50 (333) | — | Decorando ~25, Verbo Jurídico, Caixa Preta FGV |
| OAB lei seca | BR | ≥50 (569) | — | 47/50 Decorando |
| OAB esquematizado | BR | 29 | — | Livro OAB simplificado, Ataíde (persona) |
| OAB primeira fase material | BR | ≥50 (297) | — | Alan Matos, Atlas, OAB Ilustrada, Portal & OAB (grupos WA) |
| exame ordem apostila | BR | 18 | — | OAB Ilustrada, EJ |
| questões lei seca / lei seca questões | BR | ≥50 (1.192) | — | idénticas (matcher sin orden); cursinhos y personas |
| flashcards direito | BR | ≥50 (181) | — | Essencial, Mentagrama R$10, DireitoReverso (app) |
| revisão lei seca | BR | ≥50 (594) | — | Decorando, Piovesan (persona) |
| artigos mais cobrados | BR | ≥50 (184) | — | Progresso, Nomos (lead magnet), LJ Concursos |
| mapas mentais direito | BR | ≥50 (587) | — | Mapa do Aprovado R$10, Mentagrama, Marcelomapas |
| lei seca áudio | BR | 24 | — | ELS (app) |
| tabelas direito | BR | ≥50 (188) | — | ruido (nutri, abogados); Felipe Resumão |
| ECA esquematizado | BR | 5 | — | flaco |
| lei maria penha resumo | BR | 8 | — | EJ, Comunidade do Direito |
| legislação IA | PT | — | 5.997 | Clear Guides (780 prompts advogados 17,90 €), Iura |
| leyes inteligencia artificial abogados | MX | — | 128 | personas «Claude para abogados», cursos; sin corpus |
| mapas concurso | PT | — | 84 | Estudo Estatística (BRL), short-dramas: sin mapas de concursos PT |
| exame ordem advogados | PT | — | 2.036 | matcher roto: short-dramas |

30 kw BR (6 subnichos × 5, 1 duplicada por orden) + 4 sondas de destino con ALL; ~30 páginas contadas (3 subagentes de lectura + re-conteo propio de Editora Amaral, OAB Ilustrada y Criminal Lab). Ningún cero en BR: ALL no hizo falta.

Trampas nuevas: `questões lei seca` = `lei seca questões` (el matcher ignora el orden: no gastar dos consultas); `OAB lei seca` / `vade mecum OAB` = monopolio de Decorando (suscripción); `lei seca pdf` = marcas personales; `tabelas direito` = nutri y estudios de abogados; `exame ordem advogados` PT = short-dramas.

Nodos nuevos propuestos: `legislacao-lei-seca/lei-seca-para-ia` (Criminal Lab; abogados, no concurseros), `legislacao-lei-seca/oab-primeira-fase` (OAB Ilustrada, Livro OAB simplificado, Alan Matos, Caixa Preta FGV).

## Lo que no se pudo verificar
- Ningún embudo: la API no trae URL ni cuerpo; web sin resultados para las tres marcas. Precio n/d en las dos tarjetas.
- Criminal Lab: si el «lote de lançamento» es preventa o producto entregado; si hay suscripción de actualización («sempre em dia», «com vigência»).
- OAB Ilustrada: si es PDF o libro impreso; precio; si la 2.ª página (USD) es el mismo operador.
- Editora Amaral, EJ Editora, Decorando, Progresso: cohorte tapada por el tope de 50 (piso).
