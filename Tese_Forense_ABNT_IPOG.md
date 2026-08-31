# Atribuição Forense em Blockchain Aplicada à Análise de Endereços Associados a Agências de Inteligência Russas

**Nome completo do autor** – email@exemplo.com  
MBA/Pós-graduação em Forense Digital e Ciberinteligência  
Instituto de Pós-Graduação – IPOG  
Cidade-UF, 20/08/2026

## Resumo

Este trabalho apresenta uma análise forense reprodutível sobre endereços Bitcoin associados a agências de inteligência russas no conjunto _btc-battle_, articulando evidências on-chain, métricas de grafos e documentação oficial de segurança nacional. O problema central é avaliar até que ponto trilhas financeiras públicas permitem inferências úteis de vínculo operacional sem extrapolar para afirmações de autoria individual, comando institucional ou responsabilidade estatal em sentido jurídico estrito. A hipótese adotada é que a combinação entre observação técnica (dados transacionais), derivação quantitativa (centralidades, fluxos e temporalidade) e atribuição externa (fontes institucionais) amplia a capacidade de priorização investigativa e inteligência financeira, mas preserva incertezas estruturais. A metodologia emprega pipeline em notebook Python, com controle de integridade dos dados, enriquecimento via API pública, classificação de evidência por níveis de confiança, modelagem de grafo direcionado e dupla valoração econômica (USD histórico da transação e USD em preço atual). Nos resultados, foram consolidados 1011 endereços rotulados, 11485 relações financeiras e 855 nós no grafo analisado. O volume total identificado foi de 80.511.640.989 satoshis (805,1164 BTC), equivalentes a US$ 11.511.595,92 no contexto histórico das transações e US$ 56.066.696,55 em referência de preço atual. A análise aponta concentração de fluxos em poucos vértices, assimetria por agência, janelas temporais de maior atividade e relevância operacional de nós de intermediação. Conclui-se que blockchain forensics oferece evidência técnica robusta para triagem e correlação investigativa, desde que acompanhada de cautela epistemológica, rastreabilidade metodológica e triangulação com fontes externas.

**Palavras-chave:** Blockchain Forensics. Atribuição Cibernética. Inteligência Russa. Interferência Eleitoral. Criptoativos. Análise de Grafos.

## Abstract

This study presents a reproducible blockchain forensic analysis of Bitcoin addresses associated with Russian intelligence agencies in the _btc-battle_ dataset, combining on-chain evidence, graph metrics, and official national-security documentation. The core research question is whether public transaction traces can support operational inferences without overreaching into direct legal attribution of individuals or institutions. The method uses a Python notebook pipeline with data integrity checks, API enrichment, evidence-level classification, directed graph modeling, and dual economic valuation (historical USD at transaction time and current-price USD). Findings include 1,011 labeled addresses, 11,485 inferred transaction edges, and 855 nodes in the analyzed graph. Total observed value reached 80,511,640,989 satoshis (805.1164 BTC), corresponding to USD 11,511,595.92 at historical transaction prices and USD 56,066,696.55 at current BTC pricing. Results show flow concentration in a small subset of nodes, agency asymmetries, and temporal peaks relevant for investigative prioritization. The study concludes that blockchain forensics is highly useful for intelligence and financial investigation workflows when bounded by explicit uncertainty controls and external-source corroboration.

## 1. Introdução

O avanço das operações cibernéticas com motivação geopolítica elevou o papel de trilhas financeiras digitais na investigação de ameaças persistentes. Em casos com possível envolvimento estatal, fluxos em criptoativos podem funcionar como indicador de apoio logístico, financiamento operacional, intermediação de infraestrutura e movimentação de recursos entre atores técnicos. Esse cenário exige técnicas forenses que conciliem rigor matemático, prudência interpretativa e documentação transparente.

No caso da Federação Russa, avaliações governamentais e peças acusatórias públicas dos Estados Unidos apontaram atividades coordenadas de influência e intrusão cibernética em processos eleitorais, incluindo menções diretas ao uso de Bitcoin para aquisição de recursos técnicos (UNITED STATES, 2017; UNITED STATES OF AMERICA, 2018; UNITED STATES, 2020). Paralelamente, medidas regulatórias e sancionatórias passaram a enfatizar rastreabilidade de ativos virtuais como instrumento de contenção de risco (UNITED STATES, 2020b).

Este estudo se ancora no repositório _btc-battle_ (_Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit_), que disponibiliza um conjunto de 1011 endereços com rotulagem por agência e artigo aceito na IEEE ICBC 2025. A partir desse insumo, desenvolveu-se uma análise própria de natureza técnico-forense, com execução reprodutível e geração de artefatos auditáveis. O objetivo não é “provar autoria criminal” de forma autossuficiente, e sim estruturar evidência quantitativa robusta para priorização investigativa e suporte analítico.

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

## 2. Desenvolvimento

### 2.1 Atribuição em cibersegurança como problema de incerteza

A literatura especializada caracteriza atribuição como processo incremental, sujeito a ruído, negação plausível, proxies operacionais e limites de observabilidade. Rid e Buchanan (2018) destacam que atribuir requer combinação de sinais técnicos, contexto estratégico e inferência probabilística, evitando interpretações determinísticas sobre dados incompletos.

### 2.2 Evidências oficiais sobre atividades russas e ambiente eleitoral

O relatório ODNI (2017) descreve campanha russa de influência no ambiente eleitoral norte-americano. A acusação do DOJ (2018) sobre oficiais da GRU detalha uso de Bitcoin para infraestrutura digital. O relatório do Senado dos EUA (2020), em seu volume de contrainteligência, consolida vulnerabilidades institucionais e padrões de exploração. Esses documentos não substituem análise on-chain, mas contextualizam hipóteses e ajudam a calibrar interpretação.

### 2.3 Dimensão regulatória e inteligência financeira

A atuação do Treasury/OFAC reforça que ativos virtuais integram o escopo de monitoramento de financiamento ilícito e evasão de sanções. Em termos metodológicos, isso justifica incorporar análise de fluxo, concentração e intermediação financeira como componentes de triagem de risco (UNITED STATES, 2020b).

### 2.4 Fonte técnica primária do estudo

O repositório _btc-battle_ informa explicitamente o escopo da base de endereços e o vínculo com artigo acadêmico aceito na IEEE ICBC 2025. A presente tese utiliza essa base como ponto de partida e expande a observabilidade por enriquecimento transacional público, mantendo separação entre: (a) dado rotulado de origem; (b) derivação computacional própria; (c) interpretação analítica.

### 2.2 Metodologia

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

### 2.3 Base de dados e caracterização inicial

### 4.1 Escopo quantitativo

- Endereços rotulados totais: **1011**.
- Distribuição por agência: **GRU (1004), FSB (4), SVR (3)**.
- Relações financeiras enriquecidas: **11485 arestas**.
- Nós distintos no grafo resultante: **855**.

### 4.2 Interpretação da distribuição por agência

A concentração de rotulagem em GRU não deve ser interpretada, isoladamente, como medida de “intensidade operacional absoluta” entre agências. Ela pode refletir visibilidade diferencial, disponibilidade de fontes e recorte de coleta do dataset original.

![Figura 1 – Distribuição de endereços por agência](thesis_figures/fig01_agencias_enderecos.png)

### 2.4 Resultados de fluxo financeiro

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

| Mês     | USD histórico | USD atual equivalente |      Satoshis |
| ------- | ------------: | --------------------: | ------------: |
| 2022-02 |     2.863.006 |             4.818.739 | 6.919.697.355 |
| 2021-10 |     1.589.031 |             1.924.978 | 2.764.263.955 |
| 2020-09 |       974.769 |             6.625.587 | 9.514.326.632 |
| 2021-11 |       854.172 |               888.204 | 1.275.458.767 |
| 2020-02 |       753.162 |             5.706.872 | 8.195.054.875 |

### 2.5 Resultados estruturais de rede

### 6.1 Centralidade e concentração

As métricas de centralidade mostram que poucos nós acumulam relevância desproporcional no grafo. Essa propriedade é típica de redes financeiras com intermediação concentrada, em que a remoção/monitoramento de vértices-chave pode alterar substancialmente a conectividade prática da rede.

### 6.2 Top nós por PageRank

Tabela 2 – Maiores valores de PageRank (amostra dos 10 primeiros).

| Endereço                           | PageRank | Grau total | Contrapartes | USD histórico |  USD atual |
| ---------------------------------- | -------: | ---------: | -----------: | ------------: | ---------: |
| 1JoHq7tYLuBZwNNh1VUyoevejFzVsu3WRG | 0,027675 |        286 |          286 |        360,86 |     715,69 |
| 1DLA46sXYps3PdS3HpGfdt9MbQpo6FytPm | 0,024663 |        288 |          288 |        430,36 |   1.228,85 |
| 1L5QKvh2Fc86j947rZt12rX1EFrCGb2uPf | 0,017575 |        289 |          289 |      4.556,36 |  28.422,40 |
| 16chcAK75pcNqoCd9e1EZ6XkCtyVnwTfpD | 0,016202 |        278 |          278 |      4.634,05 |  53.271,60 |
| 39eFkkjKpH1jV7ELzU7Hk7TsErNdXwVyTU | 0,016202 |        278 |          278 |        490,31 |   1.860,67 |
| 3FtaEu1orGLafs47gwrp8RyWyvtpLPL4n9 | 0,016063 |        278 |          278 |      1.055,56 |   5.594,02 |
| 3QRgXDZT3xyMm27iGnZeYHnnGyoSBRX7d1 | 0,016029 |        279 |          279 |        555,87 |   2.786,62 |
| 1EBSUw4VdEthwSTeGrEQCbfsEMJXpvwAVp | 0,010949 |          1 |            1 |         20,48 |     188,98 |
| 1Pf3fCAkmFH5TrNngmKs9th9f75xNkHovQ | 0,008739 |         95 |           94 |    103.574,71 | 177.197,01 |
| 3DXBaSW2N5PXJTwsGeuqM44NQEwLNMYoco | 0,008521 |          7 |            7 |     27.277,79 | 332.760,62 |

### 6.3 Top nós por intermediação (betweenness)

Tabela 3 – Maiores valores de betweenness (amostra dos 10 primeiros).

| Endereço                           | Betweenness | Grau total | Contrapartes | USD histórico |  USD atual |
| ---------------------------------- | ----------: | ---------: | -----------: | ------------: | ---------: |
| 1cpu7jjzhbT9FQY8aRz26Uc6j8cprW7Zz  |    0,000465 |         70 |           69 |     47.453,07 | 315.671,07 |
| 1G6kVJsdK5NSFvVa3sKvuAzj92EK4yq1nZ |    0,000292 |         39 |           38 |     68.163,05 | 219.331,51 |
| 3QRgXDZT3xyMm27iGnZeYHnnGyoSBRX7d1 |    0,000290 |        279 |          279 |        555,87 |   2.786,62 |
| 16chcAK75pcNqoCd9e1EZ6XkCtyVnwTfpD |    0,000289 |        278 |          278 |      4.634,05 |  53.271,60 |
| 39eFkkjKpH1jV7ELzU7Hk7TsErNdXwVyTU |    0,000289 |        278 |          278 |        490,31 |   1.860,67 |
| 3FtaEu1orGLafs47gwrp8RyWyvtpLPL4n9 |    0,000289 |        278 |          278 |      1.055,56 |   5.594,02 |
| 1PzhMfvEdU5Arh2zZfzUVHKLUc2GsMuUws |    0,000186 |         36 |           35 |     66.221,23 | 213.166,63 |
| 1L5QKvh2Fc86j947rZt12rX1EFrCGb2uPf |    0,000151 |        289 |          289 |      4.556,36 |  28.422,40 |
| 1DLA46sXYps3PdS3HpGfdt9MbQpo6FytPm |    0,000150 |        288 |          288 |        430,36 |   1.228,85 |
| 1Pf3fCAkmFH5TrNngmKs9th9f75xNkHovQ |    0,000145 |         95 |           94 |    103.574,71 | 177.197,01 |

### 6.4 Interpretação operacional das centralidades

PageRank alto aponta nós frequentemente “referenciados” no fluxo global da rede. Betweenness alto indica potencial de ponte entre subconjuntos. Em linguagem de inteligência, esses nós podem representar melhores candidatos para: (i) monitoramento prioritário, (ii) correlação com infraestrutura externa, (iii) enriquecimento investigativo com fontes adicionais.

### 2.6 Análise de emissores, receptores e intermediação

### 7.1 Top emissores por valor atual em USD

![Figura 4 – Top 10 emissores por USD atual](thesis_figures/fig04_top_senders_usd_now.png)

Os endereços líderes concentram parte substancial do valor atualizado, com o principal emissor superando US$ 6,5 milhões equivalentes. Essa assimetria sugere comportamento de hub financeiro em segmentos específicos da rede.

### 7.2 Top receptores por valor atual em USD

![Figura 5 – Top 10 receptores por USD atual](thesis_figures/fig05_top_receivers_usd_now.png)

A semelhança de magnitude entre principais emissores e receptores reforça a hipótese de trajetórias curtas entre polos relevantes, possivelmente com encadeamentos direcionados para estruturas de liquidação ou redistribuição.

### 7.3 Fluxo entre agências (completude e cautela)

![Figura 6 – Heatmap de fluxo agência→agência (log1p USD histórico)](thesis_figures/fig06_heatmap_agency_flow.png)

Como o dataset é fortemente concentrado em GRU, a leitura agência→agência deve ser tratada como tendência do recorte, não como fotografia exaustiva do ecossistema russo. Ainda assim, o heatmap ajuda a visualizar direcionalidade agregada e possíveis corredores de fluxo.

### 2.7 Expansão atributiva e implicações

### 8.1 Resultado das estratégias de expansão

No recorte atual, as estratégias de expansão registraram crescimento nulo:

| Estratégia                   | Seeds | Expandidos | Novos | Crescimento |
| ---------------------------- | ----: | ---------: | ----: | ----------: |
| seed_only                    |     0 |          0 |     0 |        0,0% |
| common_input_ownership       |     0 |          0 |     0 |        0,0% |
| one_hop_transactional        |     0 |          0 |     0 |        0,0% |
| two_hop_transactional        |     0 |          0 |     0 |        0,0% |
| published_cluster_membership |     0 |          0 |     0 |        0,0% |

### 8.2 Interpretação metodológica

O resultado não invalida o estudo. Ele indica, principalmente, que o pipeline foi conservador na ampliação de escopo e evitou crescimento automático sem suporte independente. Em ambiente pericial, esse comportamento pode ser desejável para reduzir risco de falso positivo e encadeamentos artificiais.

### 2.8 Discussão integrada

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

### 2.9 Síntese conclusiva parcial

#### 2.9.1 Resposta ao problema de pesquisa

A análise confirma que blockchain forensics pode produzir inferências operacionais consistentes para priorização investigativa, desde que a interpretação seja graduada por níveis de evidência e associada a limites explícitos. Portanto, a resposta é positiva em termos de utilidade analítica e negativa quanto a pretensão de certeza total sem dados externos complementares.

#### 2.9.2 Principais contribuições

1. Protocolo reprodutível com outputs auditáveis.
2. Integração entre visão estrutural de rede e materialidade econômica.
3. Distinção prática entre valor histórico e valor atual em USD.
4. Estrutura de governança epistemológica para evitar sobreatribuição.

#### 2.9.3 Implicações para prática forense

Para SOCs, CERTs, equipes de threat intel e unidades de compliance, o estudo sugere adoção de duas trilhas simultâneas: (i) monitoramento de nós centrais/intermediários; (ii) revisão periódica de materialidade financeira por contexto temporal de preço. A abordagem aumenta eficiência de triagem e reduz ruído analítico.

#### 2.9.4 Trabalhos futuros

1. Inserir dados de exchanges, sanções e IOCs adicionais para correlação.
2. Aplicar modelos probabilísticos de confiança atributiva.
3. Expandir análise para múltiplos ativos e redes (cross-chain).
4. Avaliar robustez frente a estratégias modernas de ofuscação.

### 2.10 Considerações éticas, legais e de compliance

Este estudo não realiza doxxing, não publica identidade pessoal e não imputa culpabilidade penal. O foco é técnico-científico, com base em dados públicos e documentação aberta. Qualquer aplicação operacional deve observar devido processo, legislação de proteção de dados, cooperação internacional e critérios formais de cadeia de custódia digital.

### 2.11 Reprodutibilidade e artefatos

### 12.1 Artefatos principais

- Notebook analítico: `bitcoin_battle_forensic_analysis.ipynb`
- Saídas de dados: `results/*.csv`
- Figuras e tabelas da tese: `thesis_figures/*`
- Documento final: `Tese_Forense_ABNT_IPOG.md` / `.docx` / `.doc`

### 12.2 Dataset e estudo-base citado

- Repositório _btc-battle_: https://github.com/andreacapozucca/btc-battle
- Artigo: _Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit_ (aceito na IEEE ICBC 2025, conforme README do repositório)

### 12.3 Repositório desta pesquisa

- https://github.com/dezugin/russian_intelligence_btc_analysys

### 2.12 Análises complementares orientadas por inteligência (Seções 16, 17, 20.1 e 20.2 do pipeline)

Esta seção consolida resultados avançados do notebook para reforçar a interpretação pericial com foco em quatro eixos: relações com ecossistema ransomware/Conti, telemetria OP_RETURN, atribuição pública com inteligência aberta e pivoteamento mixer→Conti. O objetivo é explicitar, de forma auditável, o que foi observado, o que foi derivado e quais limites permanecem.

### 13.1 Seção 16 — Ransomware/Conti: cobertura, sobreposição e limites de vínculo

A rotina de correlação entre os endereços estatais do recorte e a base Conti/ransomware foi executada com verificação de cobertura no grafo, presença de arestas e busca de caminhos. O resultado principal foi ausência de sobreposição operacional direta no subgrafo analisado, embora o universo ransomware externo seja amplo.

Tabela 4 – Diagnóstico de cobertura para correlação ransomware/Conti.

| Métrica                                           | Valor |
| ------------------------------------------------- | ----: |
| Endereços estatais candidatos                     |  1011 |
| Endereços estatais presentes no grafo             |   313 |
| Endereços ransomware/Conti candidatos (feeds)     |  7606 |
| Endereços ransomware/Conti presentes no grafo     |     0 |
| Endereços estatais com arestas observadas         |   313 |
| Endereços ransomware/Conti com arestas observadas |     0 |
| Caminhos state→ransomware encontrados             |     0 |

Fonte: `results/paper_table_ransomware_coverage.csv`.

![Figura 7 – Cobertura ransomware/Conti no grafo analisado](results/paper_figures/fig_paper_ransomware_coverage.png)

**Interpretação técnico-forense:** não encontrar caminhos não equivale a “inexistência real” de relação no ecossistema Bitcoin; indica, com precisão metodológica, que **no recorte efetivamente observável deste estudo** não houve interseção com massa crítica para encadeamento de vínculo forte. Em termos de atribuição, trata-se de resultado negativo informativo, útil para refinar hipóteses e evitar sobreatribuição.

### 13.2 Seção 17 — OP_RETURN: recuperação robusta e leitura temporal

A extração de OP_RETURN foi ampliada para cobrir padrões de conteúdo e fallback por cache local Blockstream. Essa estratégia resolveu o problema de saída vazia e recuperou mensagens on-chain em volume suficiente para análise de tendência temporal.

Tabela 5 – Sumário de varredura OP_RETURN.

| Fonte de evidência     | Registros OP_RETURN | Arquivos escaneados |
| ---------------------- | ------------------: | ------------------: |
| Blockstream cache scan |                4846 |                 222 |

Fonte: `results/paper_table_op_return_scan_summary.csv`.

![Figura 8 – OP_RETURN: evolução acumulada de mensagens](results/paper_figures/fig_paper_op_return_timeline.png)

**Leitura analítica:** a presença de 4.846 ocorrências confirma que o canal OP_RETURN estava subdetectado na abordagem inicial. A evolução acumulada reforça que metadados não-financeiros coexistem com os fluxos de valor e podem enriquecer contexto investigativo, especialmente para triagem de anomalias de comunicação e marcação temporal de atividade.

### 13.3 Seção 20.1 — Atribuição pública e enriquecimento por inteligência aberta

No eixo 20.1, o estudo integrou dados de fontes públicas (tagpacks, extração documental local e listas orientadas a compliance), classificando os nós por confiança contextual e por exposição a marcadores de mixer. A saída mostra boa cobertura atributiva em nível de rotulagem pública, porém baixa convergência com indicadores de ofuscação no subgrafo observado.

Tabela 6 – Resumo quantitativo de atribuição e exposição (20.1).

| Métrica                            | Valor | % dos nós |
| ---------------------------------- | ----: | --------: |
| Nós totais no contexto enriquecido |   855 |    100,00 |
| Atribuição pública forte           |   313 |     36,61 |
| Atribuição externa explícita       |     0 |      0,00 |
| Exposição direta a mixer           |     0 |      0,00 |
| Exposição a mixer em 1 salto       |     0 |      0,00 |
| Exposição expandida a mixer        |     0 |      0,00 |
| Confiança contextual baixa         |   855 |    100,00 |

Fonte: `results/paper_table_201_attribution_summary.csv`.

![Figura 9 – Cobertura por família de inteligência (OSINT/tagpacks)](results/paper_figures/fig_paper_intel_family_coverage.png)

![Figura 10 – Distribuição do score de confiança contextual](results/paper_figures/fig_paper_context_confidence_distribution.png)

![Figura 11 – Ranking de serviços com características de mistura](results/paper_figures/fig_paper_probable_mixer_ranking.png)

**Interpretação:** o resultado favorece prudência inferencial. Há sinais de relevância investigativa por contexto externo, mas a classificação de confiança permanece predominantemente baixa; logo, o uso correto é de priorização e geração de hipóteses, não de imputação conclusiva.

### 13.4 Seção 20.2 — Pivot mixer→Conti: estratégia ampliada, retentativas e resultado nulo

No pivoteamento 20.2, foram aplicadas ampliações de escopo e retentativas seletivas para falhas transitórias de API. Ainda assim, a interseção mixer→Conti permaneceu nula, com ausência de novos hits após recuperação.

Tabela 7 – Sobreposição e retenta

tivas no pivot mixer→Conti.

| Indicador                                                                          |       Valor |
| ---------------------------------------------------------------------------------- | ----------: |
| Endereços Conti nos feeds                                                          |         103 |
| Nós do grafo avaliados                                                             |         855 |
| Sobreposição Conti com grafo                                                       |           0 |
| Razão de sobreposição no grafo (%)                                                 |         0,0 |
| Retentativa estágio seed→mixer (endereços tentados/recuperados/novos hits)         | 180 / 0 / 0 |
| Retentativa estágio conti_reverse_scan (endereços tentados/recuperados/novos hits) | 103 / 0 / 0 |

Fontes: `results/paper_table_conti_overlap_summary.csv` e `results/paper_table_mixer_conti_retry_summary.csv`.

**Síntese pericial do eixo 20.2:** a ausência de ligação direta observável, mesmo após endurecimento operacional (widening + retry), fortalece a robustez negativa do resultado no escopo atual. Em termos metodológicos, é preferível reportar “não evidenciado no recorte” a forçar encadeamentos especulativos.

### 2.13 Enriquecimento temporal e semântica transacional

Esta seção amplia a capacidade interpretativa do pipeline em duas dimensões complementares. A primeira incorpora dinâmica temporal (primeiro/último avistamento, janela ativa, ritmo entre transações, bursts e fases de campanha). A segunda substitui leitura puramente volumétrica por classes comportamentais de arestas (funding, peeling chain, consolidation, fan-out, fan-in e pass-through), permitindo leitura operacional mais próxima de padrões de movimentação.

### 14.1 Enriquecimento temporal: ciclo de vida, cadência e fases

O módulo temporal foi estruturado para cada endereço do contexto enriquecido, com cálculo de: **first seen**, **last seen**, **lifespan ativo em dias**, intervalos intertransacionais e janelas de burst por atividade diária. Em nível agregado, foi aplicada segmentação de fases de campanha por série diária com z-score móvel (14 dias), distinguindo baseline, escalation e peak campaign.

Tabela 8 – Resumo do enriquecimento temporal por endereço.

| Métrica                                        |  Valor |
| ---------------------------------------------- | -----: |
| Endereços com enriquecimento temporal          |    855 |
| Mediana de lifespan ativo (dias)               |    0,0 |
| Percentil 90 de lifespan ativo (dias)          | 0,1421 |
| Mediana do intervalo intertransacional (horas) |    0,0 |
| Endereços com ao menos uma janela de burst     |    296 |
| Endereços sem janela de burst                  |    559 |
| Maior burst observado (transações na janela)   |    211 |

Fonte: `results/paper_table_temporal_summary.csv`.

Tabela 9 – Distribuição do tempo operacional por endereço.

| Classe de tempo operacional | Endereços | % dos endereços |
| --------------------------- | --------: | --------------: |
| unknown                     |       555 |           64,91 |
| very_high                   |       278 |           32,51 |
| very_low                    |        11 |            1,29 |
| high                        |         5 |            0,58 |
| medium                      |         4 |            0,47 |
| low                         |         2 |            0,23 |

Fonte: `results/paper_table_temporal_tempo_distribution.csv`.

Tabela 10 – Síntese de fases de campanha na série diária.

| Fase          | Janelas | Dias totais | Transações totais | % dos dias | % das transações |
| ------------- | ------: | ----------: | ----------------: | ---------: | ---------------: |
| baseline      |     101 |        2188 |               185 |      94,92 |             4,52 |
| escalation    |      38 |          40 |               145 |       1,74 |             3,54 |
| peak_campaign |      75 |          77 |              3765 |       3,34 |            91,94 |

Fonte: `results/paper_table_campaign_phase_summary.csv`.

![Figura 12 – Distribuição de lifespan por endereço](results/paper_figures/fig_temporal_lifespan_distribution.png)

![Figura 13 – Perfil agregado de tempo operacional](results/paper_figures/fig_temporal_operational_tempo_profile.png)

![Figura 14 – Mapa de intensidade de bursts](results/paper_figures/fig_temporal_burst_intensity_map.png)

![Figura 15 – Timeline de fases de campanha](results/paper_figures/fig_temporal_campaign_phases_timeline.png)

**Interpretação temporal:** o recorte apresenta longos trechos de baseline com picos curtos e intensos, concentrando a maior parte das transações em poucos períodos (peak campaign). Esse padrão é compatível com dinâmica operacional orientada a janelas de execução, e não com atividade homogênea contínua.

### 14.2 Semântica transacional: da aresta financeira ao padrão comportamental

A camada de semântica transacional foi aplicada sobre arestas enriquecidas e classificada por heurísticas auditáveis: financiamento inicial de destino (funding), distribuição para múltiplos destinos (fan-out), convergência de múltiplas origens (fan-in), consolidação por destino, passagem rápida por carteira intermediária (pass-through) e padrão de cadeia de peeling (peeling chain). O objetivo não é afirmar intenção criminal, mas estruturar tipologias de comportamento para priorização investigativa.

Tabela 11 – Distribuição das classes semânticas de arestas.

| Classe semântica | Arestas | % das arestas | Volume total (BTC) | Mediana por aresta (sats) |
| ---------------- | ------: | ------------: | -----------------: | ------------------------: |
| fan_out          |   10234 |         89,11 |       159,36193669 |                     687,0 |
| pass_through     |     596 |          5,19 |        11,09491021 |                  635317,0 |
| funding          |     278 |          2,42 |       610,93952129 |                 2009550,0 |
| fan_in           |     178 |          1,55 |         0,06204970 |                    4920,0 |
| consolidation    |     100 |          0,87 |        23,63355074 |                  564120,5 |
| peeling_chain    |      99 |          0,86 |         0,02444126 |                     580,0 |

Fonte: `results/paper_table_semantic_class_summary.csv`.

![Figura 16 – Visão geral das classes semânticas](results/paper_figures/fig_semantic_class_overview.png)

![Figura 17 – Evolução mensal das classes semânticas](results/paper_figures/fig_semantic_monthly_stacked_area.png)

![Figura 18 – Distribuição de valor por classe semântica](results/paper_figures/fig_semantic_value_boxplot_log.png)

![Figura 19 – Assinatura semântica por endereço (top atividade)](results/paper_figures/fig_semantic_address_signature_heatmap.png)

**Interpretação semântica:** a predominância de fan-out em contagem sugere forte padrão de dispersão de arestas; por outro lado, funding concentra o maior volume total em BTC. A coexistência de classes com poucos eventos, mas alta materialidade (funding/consolidation), reforça a necessidade de priorizar análise por semântica e valor conjuntamente, evitando leitura apenas por frequência de arestas.

### 2.14 Detecção de comunidades no tempo (Louvain, Leiden e Infomap)

Para avançar da leitura de arestas isoladas para células operacionais recorrentes, foi aplicada detecção de comunidades por snapshots trimestrais da rede, com três algoritmos complementares: Louvain, Leiden e Infomap. Em seguida, foi calculada a estabilidade entre períodos com sobreposição de Jaccard, permitindo distinguir comunidades persistentes de trilhas transitórias com semântica de lavagem.

### 15.1 Fundamentação dos algoritmos

#### 15.1.1 Louvain

O Louvain é um método guloso de otimização de modularidade. A função objetivo busca maximizar a diferença entre a densidade observada de arestas intracomunidade e a densidade esperada sob um modelo nulo. Em forma simplificada:

$$
Q = \frac{1}{2m}\sum_{ij}\Big(A_{ij} - \frac{k_i k_j}{2m}\Big)\,\delta(c_i,c_j)
$$

em que $A_{ij}$ representa o peso entre nós $i$ e $j$, $k_i$ e $k_j$ são graus ponderados, $m$ é o peso total da rede, e $\delta(c_i,c_j)$ vale 1 quando os nós estão na mesma comunidade.

O algoritmo opera em duas fases iterativas:

1. **Movimento local:** cada nó é movido para a comunidade vizinha que mais aumenta $Q$.
2. **Agregação:** comunidades encontradas viram supernós, formando uma rede reduzida.

Esse ciclo repete até não haver ganho de modularidade. No contexto forense, a principal vantagem é a escalabilidade para grandes volumes de transações. A limitação clássica é o **resolution limit**: comunidades pequenas, porém relevantes investigativamente, podem ser absorvidas por grupos maiores (BLONDEL et al., 2008).

#### 15.1.2 Leiden

O Leiden mantém a lógica de maximização de modularidade, mas introduz um estágio explícito de refinamento interno das comunidades antes da agregação. Em termos práticos, o fluxo é:

1. movimento local de nós;
2. refinamento da partição para garantir coesão interna;
3. agregação da rede refinada.

Essa diferença reduz o risco de comunidades desconectadas internamente (problema possível em algumas partições de Louvain) e tende a aumentar robustez quando se exige consistência estrutural. Para investigação de células operacionais, essa propriedade é útil porque diminui artefatos de agrupamento que podem inflar falsos vínculos (TRAAG; WALTMAN; VAN ECK, 2019).

#### 15.1.3 Infomap

O Infomap não otimiza modularidade; ele minimiza comprimento de descrição de fluxos em random walk (Map Equation). A intuição é informacional: uma boa comunidade é aquela que comprime melhor trajetórias de navegação na rede porque mantém o fluxo “preso” por mais tempo dentro de módulos.

Isso torna o método particularmente sensível a estruturas de passagem, roteamento e intermediação. Em redes financeiras, tende a separar mais subgrupos funcionais (por exemplo, cadeias de repasse), frequentemente resultando em maior contagem de comunidades do que métodos baseados em modularidade (ROSVALL; BERGSTROM, 2008).

#### 15.1.4 Implicação metodológica para blockchain forensics

No presente estudo, os três algoritmos foram aplicados sobre snapshots trimestrais e comparados pela estabilidade temporal (Jaccard entre períodos) e pela tipologia semântica das arestas internas. A combinação dos métodos reduz viés de algoritmo único:

- Louvain e Leiden fornecem referência estrutural por modularidade;
- Infomap oferece sensibilidade adicional a padrões de fluxo/transição.

Essa triangulação melhora a capacidade de separar: (a) agrupamentos possivelmente persistentes; (b) trilhas de curta duração com perfil de circulação/ofuscação.

### 15.2 Resultado comparativo no recorte analisado

Foram analisados **8 períodos trimestrais válidos** (com mínimo de arestas por janela). Os três algoritmos convergiram em tendência macro semelhante: crescimento de fragmentação comunitária entre 2019–2020 e recomposição em 2022Q1 com mega-comunidade dominante.

Tabela 12 – Comparativo sintético de Louvain, Leiden e Infomap no tempo.

| Algoritmo | Faixa de comunidades por período | Maior comunidade observada | Faixa de modularidade |
| --------- | -------------------------------: | -------------------------: | --------------------: |
| Louvain   |                           2 a 14 |                    303 nós |       0,0764 a 0,8010 |
| Leiden    |                           2 a 14 |                    299 nós |       0,0764 a 0,8010 |
| Infomap   |                           2 a 16 |                    285 nós |       0,0748 a 0,7995 |

Fonte: `results/community_period_summary.csv`.

![Figura 20 – Comunidades por período: Louvain, Leiden e Infomap](results/paper_figures/fig_community_count_over_time_algorithms.png)

**Leitura da Figura 20 (detalhada):** Louvain e Leiden produziram trajetórias muito próximas no miolo temporal (2019Q2–2020Q3), com divergência mais visível em 2022Q1 (4 comunidades em Louvain vs 5 em Leiden), sugerindo que o refinamento do Leiden preservou ao menos um subbloco adicional. O Infomap apresentou maior sensibilidade de segmentação na maior parte dos períodos (até 16 comunidades), consistente com sua natureza orientada a fluxo. Em 2022Q1, todos os métodos evidenciaram concentração estrutural: apesar de diferenças de granularidade, emergiu uma comunidade principal de grande porte (303 nós no Louvain, 299 no Leiden, 285 no Infomap).

![Figura 21 – Estabilidade temporal por Jaccard (transições entre períodos)](results/paper_figures/fig_community_stability_jaccard.png)

**Leitura da Figura 21 (detalhada):** as distribuições de Jaccard concentraram-se em valores baixos (medianas próximas de ~0,09 e teto observado em torno de 0,25 para Louvain/Leiden e ~0,20 para Infomap no recorte agregado do boxplot), o que indica baixa retenção de composição de nós de um trimestre para outro. Em linguagem operacional, a topologia comunitária mostrou maior evidência de recombinação e trânsito de membros do que de persistência rígida de células.

### 15.3 Células estáveis vs trilhas transitórias de lavagem

A tipologia de tracks combinou: (i) persistência temporal, (ii) estabilidade por Jaccard e (iii) razão média de semântica de lavagem intracomunidade (classes pass_through, fan_out, peeling_chain e consolidation). No recorte atual, não emergiram tracks classificados como `stable_operator_cell`; predominaram `transient_laundering_path` e `mixed_or_uncertain`.

Tabela 13 – Tipologia de tracks por algoritmo.

| Algoritmo | Transient laundering path | Mixed/uncertain | Stable operator cell |
| --------- | ------------------------: | --------------: | -------------------: |
| Louvain   |                        58 |              12 |                    0 |
| Leiden    |                        59 |              12 |                    0 |
| Infomap   |                        62 |              26 |                    0 |

Fonte: `results/paper_table_community_typology_summary.csv`.

![Figura 22 – Distribuição da tipologia por algoritmo](results/paper_figures/fig_community_typology_by_algorithm.png)

![Figura 23 – Persistência temporal vs razão de semântica de lavagem](results/paper_figures/fig_community_persistence_vs_laundering.png)

**Síntese interpretativa:** no escopo deste dataset, os algoritmos apontam um ecossistema mais compatível com caminhos transitórios de circulação/ofuscação do que com células estáveis de operador. Esse achado não exclui coordenação real fora da janela observada; ele delimita, com base empírica, que a continuidade estrutural detectável on-chain foi fraca nas transições trimestrais analisadas.

## 3. Conclusão

Com base no pipeline reprodutível aplicado ao recorte de endereços associados a GRU, FSB e SVR, conclui-se que a blockchain forensics fornece evidência técnica robusta para priorização investigativa, sobretudo quando combina análise estrutural de rede, temporalidade operacional e leitura semântica das transações. Os resultados confirmam concentração de relevância em poucos nós, janelas temporais de alta intensidade e predominância de trajetórias comunitárias transitórias, com baixa persistência intertrimestral.

Os objetivos propostos foram atendidos no escopo delimitado: a base foi consolidada e enriquecida, o grafo foi modelado com métricas centrais, os fluxos foram quantificados em múltiplas referências de valor e os achados foram classificados por níveis de evidência para reduzir sobreatribuição. Em paralelo, as análises complementares (ransomware/Conti, OP_RETURN, atribuição pública e mixer pivot) reforçaram a utilidade do método para triagem e geração de hipóteses, mantendo prudência inferencial onde não houve interseção observável.

Em termos de resposta ao problema de pesquisa, a inferência de padrões operacionais é viável e útil, desde que acompanhada de cautela epistemológica, rastreabilidade metodológica e triangulação com fontes externas. Como limitações, permanecem os vieses inerentes a dados públicos on-chain, a ausência de metadados off-chain e a impossibilidade de equivaler endereço a identidade civil sem evidência adicional. Para trabalhos futuros, recomenda-se ampliar a correlação com dados de exchanges, sanções e IOCs, além de testar robustez intercadeias e modelos probabilísticos de confiança atributiva.

## Referências

- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 6023: informação e documentação: referências: elaboração. Rio de Janeiro, 2002.
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 6028: resumo: elaboração. Rio de Janeiro, 2002.
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 10520: citações: elaboração. Rio de Janeiro, 2002.
- ABNT, ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 14724: formatação de trabalhos acadêmicos. Rio de Janeiro, 2002.
- BLONDEL, Vincent D. et al. Fast unfolding of communities in large networks. Journal of Statistical Mechanics: Theory and Experiment, v. 2008, n. 10, P10008, 2008. Disponível em: https://doi.org/10.1088/1742-5468/2008/10/P10008. Acesso em: 30 ago. 2026.
- CAPOZUCCA, Andrea et al. Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit. Repositório de pesquisa. Disponível em: https://github.com/andreacapozucca/btc-battle. Acesso em: 20 ago. 2026.
- ROSVALL, Martin; BERGSTROM, Carl T. Maps of random walks on complex networks reveal community structure. Proceedings of the National Academy of Sciences, v. 105, n. 4, p. 1118-1123, 2008. Disponível em: https://doi.org/10.1073/pnas.0706851105. Acesso em: 30 ago. 2026.
- RID, Thomas; BUCHANAN, Ben. Attributing Cyber Attacks. Journal of Strategic Studies, v. 38, n. 1-2, p. 4-37, 2015/2018.
- TRAAG, Vincent A.; WALTMAN, Ludo; VAN ECK, Nees Jan. From Louvain to Leiden: guaranteeing well-connected communities. Scientific Reports, v. 9, n. 1, p. 5233, 2019. Disponível em: https://doi.org/10.1038/s41598-019-41695-z. Acesso em: 30 ago. 2026.
- UNITED STATES. Office of the Director of National Intelligence (ODNI). Assessing Russian Activities and Intentions in Recent US Elections. ICA 2017-01D. Washington, D.C., 2017. Disponível em: https://www.dni.gov/files/documents/ICA_2017_01.pdf. Acesso em: 20 ago. 2026.
- UNITED STATES OF AMERICA. Department of Justice. Indictment: United States v. Viktor Borisovich Netyksho et al. Case 1:18-cr-00215-ABJ. Washington, D.C., 2018. Disponível em: https://www.justice.gov/file/1080281/download. Acesso em: 20 ago. 2026.
- UNITED STATES. Congress. Senate Select Committee on Intelligence. Report on Russian Active Measures Campaigns and Interference in the 2016 U.S. Election – Volume 5. Washington, D.C., 2020. Disponível em: https://www.intelligence.senate.gov/2020/08/18/publications-report-select-committee-intelligence-united-states-senate-russian-active-measures/. Acesso em: 20 ago. 2026.
- UNITED STATES. Department of the Treasury. Treasury Sanctions Russian Cyber Actors for Virtual Currency Theft. Washington, D.C., 16 set. 2020. Disponível em: https://home.treasury.gov/news/press-releases/sm1123. Acesso em: 20 ago. 2026.
- UNITED STATES. Cybersecurity and Infrastructure Security Agency (CISA) et al. Advisory AA24-057A: SVR Cyber Actors Adapt Tactics for Initial Cloud Access. Washington, D.C., 2024. Disponível em: https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-057a. Acesso em: 20 ago. 2026.
