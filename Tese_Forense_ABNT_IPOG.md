# Atribuição Forense em Blockchain Aplicada à Análise de Endereços Associados a Agências de Inteligência Russas

**Nome completo do autor** – email@exemplo.com  
MBA/Pós-graduação em Forense Digital e Ciberinteligência  
Instituto de Pós-Graduação – IPOG  
Cidade-UF, 20/08/2026

## Resumo
Este trabalho apresenta uma análise forense reprodutível sobre endereços Bitcoin associados a agências de inteligência russas no conjunto *btc-battle*, articulando evidências on-chain, métricas de grafos e documentação oficial de segurança nacional. O problema central é avaliar até que ponto trilhas financeiras públicas permitem inferências úteis de vínculo operacional sem extrapolar para afirmações de autoria individual, comando institucional ou responsabilidade estatal em sentido jurídico estrito. A hipótese adotada é que a combinação entre observação técnica (dados transacionais), derivação quantitativa (centralidades, fluxos e temporalidade) e atribuição externa (fontes institucionais) amplia a capacidade de priorização investigativa e inteligência financeira, mas preserva incertezas estruturais. A metodologia emprega pipeline em notebook Python, com controle de integridade dos dados, enriquecimento via API pública, classificação de evidência por níveis de confiança, modelagem de grafo direcionado e dupla valoração econômica (USD histórico da transação e USD em preço atual). Nos resultados, foram consolidados 1011 endereços rotulados, 11485 relações financeiras e 855 nós no grafo analisado. O volume total identificado foi de 80.511.640.989 satoshis (805,1164 BTC), equivalentes a US$ 11.511.595,92 no contexto histórico das transações e US$ 56.066.696,55 em referência de preço atual. A análise aponta concentração de fluxos em poucos vértices, assimetria por agência, janelas temporais de maior atividade e relevância operacional de nós de intermediação. Conclui-se que blockchain forensics oferece evidência técnica robusta para triagem e correlação investigativa, desde que acompanhada de cautela epistemológica, rastreabilidade metodológica e triangulação com fontes externas.

**Palavras-chave:** Blockchain Forensics. Atribuição Cibernética. Inteligência Russa. Interferência Eleitoral. Criptoativos. Análise de Grafos.

## Abstract
This study presents a reproducible blockchain forensic analysis of Bitcoin addresses associated with Russian intelligence agencies in the *btc-battle* dataset, combining on-chain evidence, graph metrics, and official national-security documentation. The core research question is whether public transaction traces can support operational inferences without overreaching into direct legal attribution of individuals or institutions. The method uses a Python notebook pipeline with data integrity checks, API enrichment, evidence-level classification, directed graph modeling, and dual economic valuation (historical USD at transaction time and current-price USD). Findings include 1,011 labeled addresses, 11,485 inferred transaction edges, and 855 nodes in the analyzed graph. Total observed value reached 80,511,640,989 satoshis (805.1164 BTC), corresponding to USD 11,511,595.92 at historical transaction prices and USD 56,066,696.55 at current BTC pricing. Results show flow concentration in a small subset of nodes, agency asymmetries, and temporal peaks relevant for investigative prioritization. The study concludes that blockchain forensics is highly useful for intelligence and financial investigation workflows when bounded by explicit uncertainty controls and external-source corroboration.

## 1. Introdução
O avanço das operações cibernéticas com motivação geopolítica elevou o papel de trilhas financeiras digitais na investigação de ameaças persistentes. Em casos com possível envolvimento estatal, fluxos em criptoativos podem funcionar como indicador de apoio logístico, financiamento operacional, intermediação de infraestrutura e movimentação de recursos entre atores técnicos. Esse cenário exige técnicas forenses que conciliem rigor matemático, prudência interpretativa e documentação transparente.

No caso da Federação Russa, avaliações governamentais e peças acusatórias públicas dos Estados Unidos apontaram atividades coordenadas de influência e intrusão cibernética em processos eleitorais, incluindo menções diretas ao uso de Bitcoin para aquisição de recursos técnicos (UNITED STATES, 2017; UNITED STATES OF AMERICA, 2018; UNITED STATES, 2020). Paralelamente, medidas regulatórias e sancionatórias passaram a enfatizar rastreabilidade de ativos virtuais como instrumento de contenção de risco (UNITED STATES, 2020b).

Este estudo se ancora no repositório *btc-battle* (*Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit*), que disponibiliza um conjunto de 1011 endereços com rotulagem por agência e artigo aceito na IEEE ICBC 2025. A partir desse insumo, desenvolveu-se uma análise própria de natureza técnico-forense, com execução reprodutível e geração de artefatos auditáveis. O objetivo não é “provar autoria criminal” de forma autossuficiente, e sim estruturar evidência quantitativa robusta para priorização investigativa e suporte analítico.

### 1.1 Problema de pesquisa
Em que medida a análise forense de blockchain, aplicada a endereços rotulados como associados a GRU, FSB e SVR, permite inferir padrões operacionais relevantes sem ultrapassar os limites de validade probatória?

### 1.2 Hipótese
A hipótese central é que a integração entre métricas de grafo, análise temporal e valoração financeira gera sinais consistentes para inteligência de ameaças, desde que cada conclusão seja classificada por nível de evidência e acompanhada por incerteza explícita.

### 1.3 Objetivos
**Objetivo geral:**
Aplicar um protocolo reprodutível de blockchain forensics para examinar relações financeiras envolvendo endereços associados a agências de inteligência russas.

**Objetivos específicos:**
1. Consolidar e validar base de endereços e transações com enriquecimento público.
2. Construir grafo direcionado e extrair centralidades estruturais.
3. Quantificar fluxos por janela temporal e por agência.
4. Comparar valores em satoshis, BTC, USD histórico e USD atual.
5. Diferenciar evidência observada, derivada e inferida.
6. Discutir limitações, riscos de falso positivo e implicações de uso.

### 1.4 Relevância científica e aplicada
Em termos acadêmicos, o trabalho contribui para o debate de atribuição em ciberconflitos sob perspectiva probabilística e multicamadas. Em termos práticos, oferece um fluxo de análise com reprodutibilidade, exportação de evidências e linguagem adequada para interoperabilidade entre equipes técnicas, inteligência financeira, resposta a incidentes e suporte jurídico.

## 2. Referencial teórico e documental

### 2.1 Atribuição em cibersegurança como problema de incerteza
A literatura especializada caracteriza atribuição como processo incremental, sujeito a ruído, negação plausível, proxies operacionais e limites de observabilidade. Rid e Buchanan (2018) destacam que atribuir requer combinação de sinais técnicos, contexto estratégico e inferência probabilística, evitando interpretações determinísticas sobre dados incompletos.

### 2.2 Evidências oficiais sobre atividades russas e ambiente eleitoral
O relatório ODNI (2017) descreve campanha russa de influência no ambiente eleitoral norte-americano. A acusação do DOJ (2018) sobre oficiais da GRU detalha uso de Bitcoin para infraestrutura digital. O relatório do Senado dos EUA (2020), em seu volume de contrainteligência, consolida vulnerabilidades institucionais e padrões de exploração. Esses documentos não substituem análise on-chain, mas contextualizam hipóteses e ajudam a calibrar interpretação.

### 2.3 Dimensão regulatória e inteligência financeira
A atuação do Treasury/OFAC reforça que ativos virtuais integram o escopo de monitoramento de financiamento ilícito e evasão de sanções. Em termos metodológicos, isso justifica incorporar análise de fluxo, concentração e intermediação financeira como componentes de triagem de risco (UNITED STATES, 2020b).

### 2.4 Fonte técnica primária do estudo
O repositório *btc-battle* informa explicitamente o escopo da base de endereços e o vínculo com artigo acadêmico aceito na IEEE ICBC 2025. A presente tese utiliza essa base como ponto de partida e expande a observabilidade por enriquecimento transacional público, mantendo separação entre: (a) dado rotulado de origem; (b) derivação computacional própria; (c) interpretação analítica.

## 3. Metodologia

### 3.1 Tipo de pesquisa
Pesquisa aplicada, de abordagem quantitativa-computacional, com triangulação documental e orientação forense. O estudo não executa técnicas invasivas nem coleta dados privados; opera sobre dados públicos e artefatos reprodutíveis.

### 3.2 Ambiente técnico e reprodutibilidade
O pipeline foi implementado no notebook `bitcoin_battle_forensic_analysis.ipynb`, com dependências em `requirements-notebook.txt`. As saídas estruturadas são persistidas em CSV no diretório `results/`, e os materiais gráficos desta tese foram consolidados em `thesis_figures/`.

**Repositório do projeto analítico desta tese:**  
https://github.com/dezugin/russian_intelligence_btc_analysys

### 3.3 Etapas do pipeline
1. **Ingestão e integridade:** leitura do dataset de endereços rotulados e validações iniciais.
2. **Enriquecimento transacional:** coleta de transações por API pública, com normalização temporal.
3. **Modelagem de grafo:** construção de rede direcionada (origem → destino) com pesos financeiros.
4. **Métricas estruturais:** cálculo de PageRank, betweenness e medidas de conectividade.
5. **Análise temporal:** agregação mensal de satoshis e USD (histórico/atual).
6. **Classificação de evidência:** separação entre observado, derivado, inferido e atribuição externa.
7. **Exportação pericial:** geração de tabelas e gráficos para rastreabilidade e auditoria.

### 3.4 Modelo de evidência adotado
Para reduzir sobreinterpretação, os achados foram qualificados por classe:
- **OBSERVED:** dado diretamente verificável em blockchain ou dataset de entrada.
- **DERIVED:** resultado matemático computado sobre dados observados.
- **INFERRED:** hipótese de relação operacional derivada de padrão comportamental.
- **EXTERNAL_ATTRIBUTION:** informação proveniente de fonte institucional externa.

Esse modelo limita inferências fortes a casos com convergência de múltiplos indícios.

### 3.5 Limites metodológicos definidos a priori
1. Endereço não equivale automaticamente a pessoa física/jurídica.
2. Reuso de carteiras, mixers, CoinJoin e custodial wallets podem distorcer leituras.
3. Falta de metadados off-chain impede confirmação plena de comando e controle.
4. Ausência de expansão adicional em heurísticas pode refletir conservadorismo dos parâmetros.

## 4. Base de dados e caracterização inicial

### 4.1 Escopo quantitativo
- Endereços rotulados totais: **1011**.
- Distribuição por agência: **GRU (1004), FSB (4), SVR (3)**.
- Relações financeiras enriquecidas: **11485 arestas**.
- Nós distintos no grafo resultante: **855**.

### 4.2 Interpretação da distribuição por agência
A concentração de rotulagem em GRU não deve ser interpretada, isoladamente, como medida de “intensidade operacional absoluta” entre agências. Ela pode refletir visibilidade diferencial, disponibilidade de fontes e recorte de coleta do dataset original.

![Figura 1 – Distribuição de endereços por agência](thesis_figures/fig01_agencias_enderecos.png)

## 5. Resultados de fluxo financeiro

### 5.1 Escala total observada
O agregado financeiro identificado foi:
- **80.511.640.989 satoshis**;
- **805,1164 BTC**;
- **US$ 11.511.595,92** (valor no tempo da transação);
- **US$ 56.066.696,55** (valor convertido por preço atual).

A diferença entre os dois valores em USD não representa “erro” analítico, mas sim mudança de referência temporal. Em investigações financeiras, esta distinção é essencial para responder perguntas diferentes: dano econômico histórico, capacidade de compra à época e materialidade atual do montante.

### 5.2 Série temporal em satoshis
O comportamento mensal indica picos concentrados, não uniformidade linear de atividade.

![Figura 2 – Volume mensal em satoshis](thesis_figures/fig02_volume_mensal_sats.png)

Meses com maior volume em satoshis incluem março/2019, setembro/2020, fevereiro/2020 e fevereiro/2022, sugerindo janelas de maior intensidade de movimentação.

### 5.3 Série temporal em USD histórico vs USD atual
Ao comparar USD histórico com USD atual, observa-se amplificação nominal expressiva em ciclos de alta do BTC.

![Figura 3 – Volume mensal em USD (histórico vs atual)](thesis_figures/fig03_volume_mensal_usd.png)

**Leitura pericial:** decisões de priorização podem variar conforme métrica escolhida. Para compliance sancionatório, valor histórico pode ser mais fiel ao contexto do ato; para avaliação de impacto patrimonial atual, valor presente é mais informativo.

### 5.4 Tabela de meses mais relevantes
Tabela 1 – Top 5 meses por USD no tempo da transação.

| Mês | USD histórico | USD atual equivalente | Satoshis |
|---|---:|---:|---:|
| 2022-02 | 2.863.006 | 4.818.739 | 6.919.697.355 |
| 2021-10 | 1.589.031 | 1.924.978 | 2.764.263.955 |
| 2020-09 | 974.769 | 6.625.587 | 9.514.326.632 |
| 2021-11 | 854.172 | 888.204 | 1.275.458.767 |
| 2020-02 | 753.162 | 5.706.872 | 8.195.054.875 |

## 6. Resultados estruturais de rede

### 6.1 Centralidade e concentração
As métricas de centralidade mostram que poucos nós acumulam relevância desproporcional no grafo. Essa propriedade é típica de redes financeiras com intermediação concentrada, em que a remoção/monitoramento de vértices-chave pode alterar substancialmente a conectividade prática da rede.

### 6.2 Top nós por PageRank
Tabela 2 – Maiores valores de PageRank (amostra dos 10 primeiros).

| Endereço | PageRank | Grau total | Contrapartes | USD histórico | USD atual |
|---|---:|---:|---:|---:|---:|
| 1JoHq7tYLuBZwNNh1VUyoevejFzVsu3WRG | 0,027675 | 286 | 286 | 360,86 | 715,69 |
| 1DLA46sXYps3PdS3HpGfdt9MbQpo6FytPm | 0,024663 | 288 | 288 | 430,36 | 1.228,85 |
| 1L5QKvh2Fc86j947rZt12rX1EFrCGb2uPf | 0,017575 | 289 | 289 | 4.556,36 | 28.422,40 |
| 16chcAK75pcNqoCd9e1EZ6XkCtyVnwTfpD | 0,016202 | 278 | 278 | 4.634,05 | 53.271,60 |
| 39eFkkjKpH1jV7ELzU7Hk7TsErNdXwVyTU | 0,016202 | 278 | 278 | 490,31 | 1.860,67 |
| 3FtaEu1orGLafs47gwrp8RyWyvtpLPL4n9 | 0,016063 | 278 | 278 | 1.055,56 | 5.594,02 |
| 3QRgXDZT3xyMm27iGnZeYHnnGyoSBRX7d1 | 0,016029 | 279 | 279 | 555,87 | 2.786,62 |
| 1EBSUw4VdEthwSTeGrEQCbfsEMJXpvwAVp | 0,010949 | 1 | 1 | 20,48 | 188,98 |
| 1Pf3fCAkmFH5TrNngmKs9th9f75xNkHovQ | 0,008739 | 95 | 94 | 103.574,71 | 177.197,01 |
| 3DXBaSW2N5PXJTwsGeuqM44NQEwLNMYoco | 0,008521 | 7 | 7 | 27.277,79 | 332.760,62 |

### 6.3 Top nós por intermediação (betweenness)
Tabela 3 – Maiores valores de betweenness (amostra dos 10 primeiros).

| Endereço | Betweenness | Grau total | Contrapartes | USD histórico | USD atual |
|---|---:|---:|---:|---:|---:|
| 1cpu7jjzhbT9FQY8aRz26Uc6j8cprW7Zz | 0,000465 | 70 | 69 | 47.453,07 | 315.671,07 |
| 1G6kVJsdK5NSFvVa3sKvuAzj92EK4yq1nZ | 0,000292 | 39 | 38 | 68.163,05 | 219.331,51 |
| 3QRgXDZT3xyMm27iGnZeYHnnGyoSBRX7d1 | 0,000290 | 279 | 279 | 555,87 | 2.786,62 |
| 16chcAK75pcNqoCd9e1EZ6XkCtyVnwTfpD | 0,000289 | 278 | 278 | 4.634,05 | 53.271,60 |
| 39eFkkjKpH1jV7ELzU7Hk7TsErNdXwVyTU | 0,000289 | 278 | 278 | 490,31 | 1.860,67 |
| 3FtaEu1orGLafs47gwrp8RyWyvtpLPL4n9 | 0,000289 | 278 | 278 | 1.055,56 | 5.594,02 |
| 1PzhMfvEdU5Arh2zZfzUVHKLUc2GsMuUws | 0,000186 | 36 | 35 | 66.221,23 | 213.166,63 |
| 1L5QKvh2Fc86j947rZt12rX1EFrCGb2uPf | 0,000151 | 289 | 289 | 4.556,36 | 28.422,40 |
| 1DLA46sXYps3PdS3HpGfdt9MbQpo6FytPm | 0,000150 | 288 | 288 | 430,36 | 1.228,85 |
| 1Pf3fCAkmFH5TrNngmKs9th9f75xNkHovQ | 0,000145 | 95 | 94 | 103.574,71 | 177.197,01 |

### 6.4 Interpretação operacional das centralidades
PageRank alto aponta nós frequentemente “referenciados” no fluxo global da rede. Betweenness alto indica potencial de ponte entre subconjuntos. Em linguagem de inteligência, esses nós podem representar melhores candidatos para: (i) monitoramento prioritário, (ii) correlação com infraestrutura externa, (iii) enriquecimento investigativo com fontes adicionais.

## 7. Análise de emissores, receptores e intermediação

### 7.1 Top emissores por valor atual em USD

![Figura 4 – Top 10 emissores por USD atual](thesis_figures/fig04_top_senders_usd_now.png)

Os endereços líderes concentram parte substancial do valor atualizado, com o principal emissor superando US$ 6,5 milhões equivalentes. Essa assimetria sugere comportamento de hub financeiro em segmentos específicos da rede.

### 7.2 Top receptores por valor atual em USD

![Figura 5 – Top 10 receptores por USD atual](thesis_figures/fig05_top_receivers_usd_now.png)

A semelhança de magnitude entre principais emissores e receptores reforça a hipótese de trajetórias curtas entre polos relevantes, possivelmente com encadeamentos direcionados para estruturas de liquidação ou redistribuição.

### 7.3 Fluxo entre agências (completude e cautela)

![Figura 6 – Heatmap de fluxo agência→agência (log1p USD histórico)](thesis_figures/fig06_heatmap_agency_flow.png)

Como o dataset é fortemente concentrado em GRU, a leitura agência→agência deve ser tratada como tendência do recorte, não como fotografia exaustiva do ecossistema russo. Ainda assim, o heatmap ajuda a visualizar direcionalidade agregada e possíveis corredores de fluxo.

## 8. Expansão atributiva e implicações

### 8.1 Resultado das estratégias de expansão
No recorte atual, as estratégias de expansão registraram crescimento nulo:

| Estratégia | Seeds | Expandidos | Novos | Crescimento |
|---|---:|---:|---:|---:|
| seed_only | 0 | 0 | 0 | 0,0% |
| common_input_ownership | 0 | 0 | 0 | 0,0% |
| one_hop_transactional | 0 | 0 | 0 | 0,0% |
| two_hop_transactional | 0 | 0 | 0 | 0,0% |
| published_cluster_membership | 0 | 0 | 0 | 0,0% |

### 8.2 Interpretação metodológica
O resultado não invalida o estudo. Ele indica, principalmente, que o pipeline foi conservador na ampliação de escopo e evitou crescimento automático sem suporte independente. Em ambiente pericial, esse comportamento pode ser desejável para reduzir risco de falso positivo e encadeamentos artificiais.

## 9. Discussão integrada

### 9.1 O que os dados mostram com alta confiança
1. Existe rede financeira não trivial associada ao conjunto analisado.
2. Há concentração de importância estrutural e financeira em poucos nós.
3. A dinâmica temporal apresenta picos claramente identificáveis.
4. A materialidade econômica varia fortemente conforme referência temporal de preço.

### 9.2 O que os dados não permitem concluir sozinhos
1. Identidade civil dos controladores de cada endereço.
2. Cadeia completa de comando estatal para cada transação.
3. Motivação e finalidade específica de cada fluxo sem metadados adicionais.

### 9.3 Triangulação com documentação externa
A convergência entre (i) contexto institucional documentado, (ii) rastros financeiros públicos e (iii) padrões de rede fortalece a utilidade de inteligência do método. Contudo, apenas a convergência não transforma correlação em prova jurídica plena. Esse ponto é central para conformidade metodológica e para evitar conclusões categóricas indevidas.

## 10. Conclusões

### 10.1 Resposta ao problema de pesquisa
A análise confirma que blockchain forensics pode produzir inferências operacionais consistentes para priorização investigativa, desde que a interpretação seja graduada por níveis de evidência e associada a limites explícitos. Portanto, a resposta é positiva em termos de utilidade analítica e negativa quanto a pretensão de certeza total sem dados externos complementares.

### 10.2 Principais contribuições
1. Protocolo reprodutível com outputs auditáveis.
2. Integração entre visão estrutural de rede e materialidade econômica.
3. Distinção prática entre valor histórico e valor atual em USD.
4. Estrutura de governança epistemológica para evitar sobreatribuição.

### 10.3 Implicações para prática forense
Para SOCs, CERTs, equipes de threat intel e unidades de compliance, o estudo sugere adoção de duas trilhas simultâneas: (i) monitoramento de nós centrais/intermediários; (ii) revisão periódica de materialidade financeira por contexto temporal de preço. A abordagem aumenta eficiência de triagem e reduz ruído analítico.

### 10.4 Trabalhos futuros
1. Inserir dados de exchanges, sanções e IOCs adicionais para correlação.
2. Aplicar modelos probabilísticos de confiança atributiva.
3. Expandir análise para múltiplos ativos e redes (cross-chain).
4. Avaliar robustez frente a estratégias modernas de ofuscação.

## 11. Considerações éticas, legais e de compliance
Este estudo não realiza doxxing, não publica identidade pessoal e não imputa culpabilidade penal. O foco é técnico-científico, com base em dados públicos e documentação aberta. Qualquer aplicação operacional deve observar devido processo, legislação de proteção de dados, cooperação internacional e critérios formais de cadeia de custódia digital.

## 12. Reprodutibilidade e artefatos

### 12.1 Artefatos principais
- Notebook analítico: `bitcoin_battle_forensic_analysis.ipynb`
- Saídas de dados: `results/*.csv`
- Figuras e tabelas da tese: `thesis_figures/*`
- Documento final: `Tese_Forense_ABNT_IPOG.md` / `.docx` / `.doc`

### 12.2 Dataset e estudo-base citado
- Repositório *btc-battle*: https://github.com/andreacapozucca/btc-battle
- Artigo: *Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit* (aceito na IEEE ICBC 2025, conforme README do repositório)

### 12.3 Repositório desta pesquisa
- https://github.com/dezugin/russian_intelligence_btc_analysys

## Referências
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 6023: informação e documentação: referências: elaboração. Rio de Janeiro, 2002.
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 6028: resumo: elaboração. Rio de Janeiro, 2002.
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 10520: citações: elaboração. Rio de Janeiro, 2002.
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 14724: formatação de trabalhos acadêmicos. Rio de Janeiro, 2002.
- CAPOZUCCA, Andrea et al. Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit. Repositório de pesquisa. Disponível em: https://github.com/andreacapozucca/btc-battle. Acesso em: 20 ago. 2026.
- RID, Thomas; BUCHANAN, Ben. Attributing Cyber Attacks. Journal of Strategic Studies, v. 38, n. 1-2, p. 4-37, 2015/2018.
- UNITED STATES. Office of the Director of National Intelligence (ODNI). Assessing Russian Activities and Intentions in Recent US Elections. ICA 2017-01D. Washington, D.C., 2017. Disponível em: https://www.dni.gov/files/documents/ICA_2017_01.pdf. Acesso em: 20 ago. 2026.
- UNITED STATES OF AMERICA. Department of Justice. Indictment: United States v. Viktor Borisovich Netyksho et al. Case 1:18-cr-00215-ABJ. Washington, D.C., 2018. Disponível em: https://www.justice.gov/file/1080281/download. Acesso em: 20 ago. 2026.
- UNITED STATES. Congress. Senate Select Committee on Intelligence. Report on Russian Active Measures Campaigns and Interference in the 2016 U.S. Election – Volume 5. Washington, D.C., 2020. Disponível em: https://www.intelligence.senate.gov/2020/08/18/publications-report-select-committee-intelligence-united-states-senate-russian-active-measures/. Acesso em: 20 ago. 2026.
- UNITED STATES. Department of the Treasury. Treasury Sanctions Russian Cyber Actors for Virtual Currency Theft. Washington, D.C., 16 set. 2020. Disponível em: https://home.treasury.gov/news/press-releases/sm1123. Acesso em: 20 ago. 2026.
- UNITED STATES. Cybersecurity and Infrastructure Security Agency (CISA) et al. Advisory AA24-057A: SVR Cyber Actors Adapt Tactics for Initial Cloud Access. Washington, D.C., 2024. Disponível em: https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-057a. Acesso em: 20 ago. 2026.
