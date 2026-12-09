# Caza automática — BR · A huella · (sin nodo) — 2026-12-09

Corrida de la mañana (06:36 ART, miércoles → A huella). 18 huellas BR nuevas (distintas de las del 09, 11, 14, 18,
21, 25 y 28-11 y 02 y 05-12), 3 subagentes de lectura; re-conteo propio de Receitas Ilimitadas y Pets.apaixonados;
6 sondas de destino con ALL (1 subagente). Cohorte = `ad_delivery_start_time` ≤ 2026-12-02 23:59 ART.
La API devolvió solo id, página, `link_title`, fechas y snapshot: **sin copy, sin URL de landing** → embudo no
verificado desde la nube en todos los casos.

## Shortlist

### 1. Receitas Ilimitadas (100496145786623) — catálogo de recetarios PDF «para vender» desde R$ 3,99
- Ads Library BR: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=100496145786623&search_type=page&media_type=all
- **28/49 BR** (est. 49), 9 fechas de creación (15-10 → 08-12), el más viejo arrancó el **16-10 (54 d)**. Operador vivo (tandas 01, 02, 07, 08-12).
- SKUs (título): «Seu restaurante árabe começa na sua cozinha» ×5 (15-10, 54 d) · «170 receitas de conservas por R$ 3,99» ×6 (20-10, ~50 d) + 4 nuevos (07-12) · «Geleias sem açúcar feitas em casa» ×5 (11-11, 28 d) · «Renda extra com massas caseiras» ×6 (28-11) · «Receitas de Linguiça artesanal a partir de R$ 3,99» ×3 + «Comece pela receita básica e avance» ×3 (01-12) · «175 Receitas de gelatos sem sorveteira» ×11 (02-12, en el corte) · licores ×2 y finger foods ×2 (07-08/12, fuera de cohorte).
- Máximo por SKU en cohorte: conservas 6, massas 6, árabe 5, geleias 5, linguiça 6 (dos títulos). Modelo de fábrica de recetarios temáticos «renda extra» con ancla de precio R$ 3,99 (precio piso del título; probable order bump/upsell).
- Marca personal: no (nombre genérico). Embudo: no verificado. Moneda BRL.
- Snapshots: más viejo https://www.facebook.com/ads/library/?id=2942680299422048 · conservas 50 d https://www.facebook.com/ads/library/?id=2070236950304356
- Score 4/4 (longevidad 54 d ✓, volumen 28 ✓, duplicación ×5-11 por SKU ✓, hueco RO/IT ✓).

### 2. Pets.apaixonados (558813370647492) — fichas de recetas caseras para perros + fichas visuales de adiestramiento
- Ads Library BR: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=558813370647492&search_type=page&media_type=all
- **25/25 BR** (todos con 7+ d), 6 fechas de creación (08-10 → 11-11), el más viejo arrancó el **08-10 (62 d)**; último ad creado el 11-11 (28 d): pasa el filtro de operador vivo justo.
- Títulos: «VER AS RECEITAS» ×5 (08-10, 62 d) · «VER AS 75 RECEITAS» ×4 (14-10) · «VER AS FICHAS DAS RECEITAS» ×10 (18 y 22-10) · «FIHAS VISUAIS DE ADESTRAMENTO EM CASA» ×6 (11-11).
- Producto: «75 receitas» caseras para perros en formato fichas + un segundo SKU de fichas de adiestramiento. Precio n/d.
- Marca personal: no. Embudo: no verificado. Moneda BRL.
- Snapshots: https://www.facebook.com/ads/library/?id=1798477874823613 (62 d) · https://www.facebook.com/ads/library/?id=28791993443794652 (fichas, ×10)
- Score 3/4 (longevidad 62 d ✓, volumen 25 ✓, duplicación ×10 ✓, hueco: IT sin vendedores digitales pero keyword ancha, PT con 1 jugador fuerte, MX saturado ✗/parcial).

## Veredicto provisorio
- Receitas Ilimitadas → **ENTRAR → Rumania** (validado; `rețete conserve` ALL = 199, 1-2 vendedores digitales débiles) y/o **Italia** (`ricette conserve` ALL = 863, 2-3 débiles, mayormente marcas físicas). MX tiene un jugador (Cocina en Minutos 14 ads, todos ≤ 3 d) y derrame BR.
- Pets.apaixonados → **ENTRAR → Italia (test)**: `ricette cane fatte in casa` ALL = 0 vendedores digitales en la muestra (solo Edgard & Cooper, marca de alimento), pero la keyword matchea ancho (22.027): re-chequear en la PC con keywords más angostas. PT: Tigelacheia.pt 26 ads, 9,90 €, ~4 semanas (con jugadores). MX: saturado (Lola Chef Canina 29, varias páginas BR exportando).

## Señales (sin tarjeta)
- Comunidade Do Direito (1372082775989794): **25/≥50 BR** (est. 67), 6 fechas, más viejo 20-11 (19 d), «Todos os N artigos da Lei X explicados, artigo por artigo» (Inquilinato, Condomínio, Licitações, Planos de Saúde, Seguros, Crimes Ambientais, Estatuto do Idoso). Pasa el número; quedó afuera por el tope de 2 y porque es ley brasileña (adaptar = reescribir por país). Era señal del 05-12 («re-medir 10-12»). Candidata para un C.
- Farmácia Mapeada (105693778467803, ya tarjeta 12-11): ≥44/≥50 (est. 143), «Guia da Portaria 344 esquematizado» + EBSERH 2027; un ad del 03-11 sigue.
- Abordagens Da Psicologia (1265375666658089, ya tarjeta 07-12): ≥14 en cohorte (est. 114); suma TEA/ABA esquematizados (roza neurokids).
- Educação Inteligente (1142642775596940, señal en la cola): 18/≥49 (est. 56), ~17 fechas, «+200 Atividades passo a passo», USD.
- Academia da educação (1029702663570234): 16/34, 13 fechas, 92 d, «+150 cantigas dos Orixás em PDF»: religión afrobrasileña, no viaja.
- Engenharia da Reparação (390530547488024): 10/23 por fecha (8 estrictos 7×24 h), manuales de electrónica automotriz (ECU, ABS). Re-medir 2026-12-16.
- Lanzamientos sin cohorte: Clube do Passo a Passo (1921938334708186) 0/≥50 (est. 54), guías visuales a R$ 10 (mesa de som, abelhas sem ferrão, NR-10, enfermagem), todo del 08-09/12 → re-medir 2026-12-16. Portal Educa Digital 0/≥50 (radiología). Inclusão na Prática 0/≥50 (est. 340).
- Dicas da Mila (operador): ≥24/≥50 por fecha, estacional (Navidad/amigo secreto), WA, USD.
- Projeto Life (1439136982620949): 13/16 repartido en 4 SKUs (panetones, desafio 28 dias, marmitas, moldes de unha): ninguno llega.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| tabela imprimível | BR | 35 | — | útil: Abordagens, Semana Pronta, vero.papelaria; resto clínicas |
| manual técnico pdf | BR | 135 | — | útil: racimo de manuales técnicos R$ 17,90-49,90 (Engenharia da Reparação, Manual do Técnico, Biblioteca De Caminhões) |
| apostila técnica | BR | 1.755 | — | ruido: cursos de belleza, personas, capacitación en vivo |
| certificado incluso | BR | 6.419 | — | ruido: cursos, dramas |
| envio automático | BR | 1.549 | — | ruido: físicos, SaaS, autos |
| arquivo em pdf | BR | 3.724 | — | útil: imprimibles (Dicas da Mila, Atividades infantil, EducativaMente, «Calendário 3D da Professora» en 3 páginas) |
| guia de estudo | BR | 2.149 | — | útil: Clube do Passo a Passo, Comunidade Do Direito, Portal Educa Digital, Áurea em Estudo |
| cartilha digital | BR | 84 | — | mixto: Farmácia Mapeada, Técnica 3x1, Inclusão na Prática; banco, diarios |
| planilhas prontas | BR | 776 | — | ruido: G4 y fundadores con cara |
| projetos em pdf | BR | 1.696 | — | mixto: Pack de Projetos 2/5, Horta que se Rega Sozinha, cursos Fusion360/KiCad |
| plantas de casas | BR | 1.522 | — | ruido: short-dramas e inmobiliarias |
| baralho terapêutico | BR | 120 | — | ruido: terapeutas/tarotistas persona; mazo físico |
| dicionário pdf | BR | 208 | — | útil: Academia da educação, Hebraico Bíblico Visual, Mapas Visuais, diccionario de acordes R$ 19,90 |
| e-book de bolso | BR | 1.032 | — | basura: 50/50 app de lectura Book-mood |
| receitas caseiras pdf | BR | 56 | — | **la mejor**: Receitas Ilimitadas, Pets.apaixonados, Projeto Life; WA: Cantinho das Receitas |
| acesso na hora | BR | 35.140 | — | ruido de hoy |
| guia ilustrado pdf | BR | 404 | — | Clube do Passo a Passo (todo nuevo), Rafael Mapas, Guia Visual Bíblico |
| kit para professores | BR | 1.263 | — | Educação Inteligente, O Segredo da Alfabetização, EducativaMente; colegios y neurokids (salteados) |
| recetas caseras para perros | MX | — | 1.197 | saturado: Lola Chef Canina 29, ~9 vendedores, derrame BR |
| ricette cane fatte in casa | IT | — | 22.027 | 0 digitales en la muestra (match ancho) |
| receitas caseiras cães | PT | — | 160 | Tigelacheia.pt 26 ads ~4 sem, 9,90 € |
| recetas de conservas | MX | — | 1.115 | Cocina en Minutos 14 (≤ 3 d), derrame BR |
| ricette conserve | IT | — | 863 | 2-3 débiles (Klovana 7) |
| rețete conserve | RO | — | 199 | 1-2 débiles («Conserve care se vând» 5, 69 lei) |

Páginas contadas con `page_ids` + BR (~25): Receitas Ilimitadas 28/49 · Pets.apaixonados 25/25 · Comunidade Do Direito 25/≥50 ·
Farmácia Mapeada ≥44/≥50 · Dicas da Mila ≥24/≥50 · Educação Inteligente 18/≥49 · Academia da educação 16/34 · Abordagens ≥14 ·
Projeto Life 13/16 · Engenharia da Reparação 10/23 · Biblioteca De Caminhões 7/26 · Técnica 3x1 4/4 · Manual do Técnico 3/11 y 0/6 ·
EducativaMente 2/23 · Pack de Projetos 2/5 · vero.papelaria 2/2 · Áurea em Estudo 1/14 · Clube do Passo a Passo 0/≥50 ·
Portal Educa Digital 0/≥50 · Inclusão na Prática 0/≥50 · Atividades infantil 0/≥50 (est. 244, tapada) · O Segredo da Alfabetização 0/8 ·
Hebraico Bíblico Visual 0/6 · Mapas Visuais 0/4 · Guia Visual Bíblico 0/3 · Horta que se Rega Sozinha 0/3 · Bancada Sem Mistério 0/3 · Semana Pronta 0/3.

Trampas nuevas: `e-book de bolso` (app de lectura), `certificado incluso`, `envio automático`, `plantas de casas`, `baralho terapêutico`, `planilhas prontas`, `acesso na hora`, `apostila técnica`.
Nodos nuevos propuestos: `receitas/receitas-para-vender` (superficial), `pets/receitas-caseiras-caes` (superficial).
Excluidos salteados: Petterson henrique (reparación de lavarropas, nicho excluido), páginas neurokids en `kit para professores`, una página de detectives en `dicionário pdf`.

## Lo que no se pudo verificar
- Copy, URL de landing, precio real y tipo de embudo de todos los candidatos (la API no devolvió cuerpo ni link). Verificar en la PC.
- Si Pets.apaixonados y Receitas Ilimitadas muestran cara en los creativos (por nombre de página, no).
- Italia para recetas de perros: la keyword matcheó ancho; falta una búsqueda angosta (p. ej. `ricette per cani pdf`, `cucinare per il cane`).
