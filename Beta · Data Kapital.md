[Saltar para a análise](#pAnalise)

Beta

Estimação econométrica

![Data Kapital](assets/dk-logo-escuro.png)

Motor pronto

## Dados

Conjunto de dados Carregar ficheiro CSV

Também pode arrastar o ficheiro para este painel. É lido neste navegador e não sai dele.

### PIB de Angola e componentes, 2002–2025

Período

2002 a 2025

Frequência

anual

Observações

24

Variáveis numéricas

21

Fonte INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8)

Notas sobre os dados

Valores em milhões de kwanzas a preços correntes, salvo indicação em contrário. 2025: dados preliminares. De 2002 a 2014, série com ano de referência 2002 (SCN 1993); a partir de 2015, nova série com ano de referência 2015 (SCN 2008), segundo a nota do INE.

Acrescente a este conjunto variáveis de outra base (por exemplo, inflação do INE com moeda do BNA) e analise-as em conjunto.

### Variáveis

Procurar variável

Marque as variáveis que quer analisar: a estatística descritiva, a matriz de correlação e a leitura da amostra ficam a um clique.

- Ano tempo
- [ ] PIB a preços correntes pib · milhões de Kz
- [ ] Consumo final das famílias consumo_familias · milhões de Kz
- [ ] Consumo final da administração pública consumo_publico · milhões de Kz
- [ ] Formação bruta de capital fixo fbcf · milhões de Kz
- [ ] Exportações de bens e serviços exportacoes · milhões de Kz
- [ ] Importações de bens e serviços importacoes · milhões de Kz
- [ ] Remuneração dos empregados remuneracoes · milhões de Kz
- [ ] Excedente bruto de exploração e rendimento misto excedente_exploracao · milhões de Kz
- [x] Crescimento real do PIB cresc_pib_real · % · 1 em falta
- [ ] População residente populacao · milhares
- [ ] PIB per capita a preços correntes pib_pc · Kz · 1 em falta
- [ ] Crescimento real do PIB per capita cresc_pib_pc_real · % · 2 em falta
- [ ] Deflator implícito do PIB, variação anual deflator_var · % · 1 em falta
- [ ] PIB petrolífero: extracção e refinação pib_petrolifero · milhões de Kz
- [ ] PIB não petrolífero pib_nao_petrolifero · milhões de Kz
- [x] Crescimento real do PIB petrolífero cresc_petrolifero · % · 1 em falta
- [x] Crescimento real do PIB não petrolífero cresc_nao_petrolifero · % · 1 em falta
- [ ] Remunerações em % do PIB remuneracoes_pib
- [ ] Poupança bruta em % do PIB poupanca_pib
- [ ] Taxa de investimento: FBCF em % do PIB taxa_investimento
- [ ] Necessidade de financiamento em % do PIB necessidade_financiamento · designação do INE

**3 variáveis** marcadas

Criar variáveis

Variável Transformação

Variáveis construídas

Variável binária (dummy) de período

De a

Também pode transformar as variáveis directamente nos formulários de cada análise.

## Análise

Medidas de tendência central e de dispersão, forma da distribuição, matriz de correlação e gráficos, com a leitura da qualidade da amostra. É o primeiro passo do ciclo: conhecer as unidades, a escala e a evolução das séries antes de testar ou estimar.

Variáveis: **3 de 21** marcadas (também pode marcá-las na lista do painel de dados)

[ ] pib [ ] consumo_familias [ ] consumo_publico [ ] fbcf [ ] exportacoes [ ] importacoes [ ] remuneracoes [ ] excedente_exploracao [x] cresc_pib_real [ ] populacao [ ] pib_pc [ ] cresc_pib_pc_real [ ] deflator_var [ ] pib_petrolifero [ ] pib_nao_petrolifero [x] cresc_petrolifero [x] cresc_nao_petrolifero [ ] remuneracoes_pib [ ] poupanca_pib [ ] taxa_investimento [ ] necessidade_financiamento

Transformações

Crescimento real do PIB cresc_pib_realCrescimento real do PIB petrolífero cresc_petroliferoCrescimento real do PIB não petrolífero cresc_nao_petrolifero

Amostra: início Amostra: fim

Estatística descritiva

## Estatística descritiva e análise das variáveis

cresc_pib_real, cresc_petrolifero, cresc_nao_petrolifero · amostra 2002 a 2025

Período

2002 a 2025

Observações

24

Variáveis

3

A amostra tem 2 pontos de atenção, explicados abaixo com as respectivas correcções.

### Estatísticas descritivas

| Variável | N | Média | Mediana | Desvio-padrão | Mínimo | Máximo |
| --- | --- | --- | --- | --- | --- | --- |
| cresc_pib_real | 23 | 4,400 | 3,557 | 5,071 | −5,273 | 14,15 |
| cresc_petrolifero | 23 | 1,630 | −2,416 | 10,121 | −11,451 | 25,26 |
| cresc_nao_petrolifero | 23 | 5,219 | 7,137 | 4,348 | −4,826 | 11,26 |

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

Evolução das variáveis

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital. *We measure it!*

### Leitura dos resultados

#### Crescimento real do PIB

«Crescimento real do PIB» tem 23 observações anuais entre 2002 e 2025, com 1 período sem valor. A média é de 4,40% e a mediana de 3,56%; a média acima da mediana mostra que alguns valores elevados puxam a distribuição para a direita. O desvio-padrão é de 5,07%, e os valores vão de −5,27% a 14,15%.

A assimetria é reduzida (0,44), e a curtose é próxima da de uma distribuição normal. O teste de Shapiro-Wilk não rejeita a normalidade a 5% (p = 0,205). No tempo, a série é muito persistente: a autocorrelação de primeira ordem é de 0,72, pelo que um choque num período se prolonga pelos seguintes.

#### Crescimento real do PIB petrolífero

«Crescimento real do PIB petrolífero» tem 23 observações anuais entre 2002 e 2025, com 1 período sem valor. A média é de 1,63% e a mediana de −2,42%; a média acima da mediana mostra que alguns valores elevados puxam a distribuição para a direita. O desvio-padrão é de 10,12%, e os valores vão de −11,45% a 25,26%.

A assimetria é moderada e positiva (0,91), com a cauda mais longa do lado dos valores altos, e a curtose é próxima da de uma distribuição normal. O teste de Shapiro-Wilk rejeita a normalidade a 5% (p = 0,031); com menos de 30 observações, convém dar preferência a testes não paramétricos ou transformar a variável. No tempo, a autocorrelação de primeira ordem é de 0,50: há alguma persistência de um período para o outro.

#### Crescimento real do PIB não petrolífero

«Crescimento real do PIB não petrolífero» tem 23 observações anuais entre 2002 e 2025, com 1 período sem valor. A média é de 5,22% e a mediana de 7,14%; a média abaixo da mediana mostra que alguns valores baixos puxam a distribuição para a esquerda. O desvio-padrão é de 4,35%, e os valores vão de −4,83% a 11,26%.

A assimetria é moderada e negativa (−0,69), com a cauda mais longa do lado dos valores baixos, e a curtose é próxima da de uma distribuição normal. O teste de Shapiro-Wilk não rejeita a normalidade a 5% (p = 0,105). No tempo, a autocorrelação de primeira ordem é de 0,63: há alguma persistência de um período para o outro.

Continuar a leitura: Correlações entre as variáveis

#### Correlações entre as variáveis

Com 23 observações completas, 2 dos 3 pares de variáveis têm correlação estatisticamente significativa a 5%. A associação mais forte é entre «Crescimento real do PIB» e «Crescimento real do PIB petrolífero» (r = 0,85; p \< 0,001): uma relação forte e positiva, o que significa que, quando uma variável está acima da sua média, a outra tende a estar também acima da sua. A associação mais fraca é entre «Crescimento real do PIB petrolífero» e «Crescimento real do PIB não petrolífero» (r = 0,40).

A correlação mede apenas a associação linear entre duas variáveis: não diz qual delas causa a outra, nem exclui que ambas dependam de um terceiro factor. O mapa de calor resume a matriz completa; o detalhe estatístico tem os intervalos de confiança e as medidas de Spearman e de Kendall, menos sensíveis a valores extremos.

### Qualidade da amostra e dos pressupostos

O que pode afectar as conclusões tiradas desta amostra, porque acontece e como corrigir.

Atenção **Valores em falta.** «Crescimento real do PIB», «Crescimento real do PIB petrolífero» e «Crescimento real do PIB não petrolífero» não têm valor no primeiro período da amostra (2002), o que costuma acontecer quando a série começou a ser compilada mais tarde, quando é uma taxa de variação (que perde os primeiros períodos) ou quando a fonte não cobre esses anos. Nas estatísticas de cada variável contam apenas os períodos com dados, mas as correlações e os modelos usam só os períodos em que todas as variáveis têm valor, o que encurta a amostra comum. A correcção mais segura é restringir a amostra a esse período comum. Evite preencher as falhas por interpolação numa série curta: a interpolação cria uma suavidade artificial e subestima a variância.

Atenção **Mudança de série em 2015.** As Contas Nacionais do INE mudaram de base em 2015: até 2014, a série tem ano de referência 2002 (SCN 1993); a partir de 2015, ano de referência 2015 (SCN 2008). Os valores antes e depois de 2015 podem não ser directamente comparáveis, o que cria uma quebra artificial nos níveis e pode inflacionar a variância. Compare as médias dos dois períodos no separador Inferência ou inclua uma variável binária a partir de 2015 nas regressões.

Nota **Dados preliminares.** Os valores a partir de 2025 são preliminares e podem ser revistos pela fonte. Resultados que dependam muito desses períodos devem ser confirmados quando saírem os dados definitivos.

Mapa de calor das correlações

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital. *We measure it!*

cresc_petrolifero contra cresc_pib_real

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital. *We measure it!*

Distribuição de cresc_pib_real

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital. *We measure it!*

Distribuição de cresc_petrolifero

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital. *We measure it!*

Distribuição de cresc_nao_petrolifero

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital. *We measure it!*

### Forma da distribuição e qualidade dos dados

| Variável | Coef. de variação (%) | Assimetria | Curtose (excesso) | Shapiro-Wilk (p) | Atípicos | Em falta |
| --- | --- | --- | --- | --- | --- | --- |
| cresc_pib_real | — | 0,436 | −0,430 | 0,205 | 0 | 1 |
| cresc_petrolifero | — | 0,906 | −0,0369 | 0,031 | 0 | 1 |
| cresc_nao_petrolifero | — | −0,693 | −0,260 | 0,105 | 0 | 1 |

O coeficiente de variação só se calcula para variáveis positivas. Atípicos pela regra de Tukey (1,5 × AIQ). Shapiro-Wilk: H0 de normalidade; p \< 0,05 rejeita-a.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

### Matriz de correlações de Pearson (N = 23)

| Variável | cresc_pib_real | cresc_petrolifero | cresc_nao_petrolifero |
| --- | --- | --- | --- |
| cresc_pib_real | 1 | 0,85\*\*\* | 0,80\*\*\* |
| cresc_petrolifero | 0,85\*\*\* | 1 | 0,40\* |
| cresc_nao_petrolifero | 0,80\*\*\* | 0,40\* | 1 |

\*\*\* p \< 0,01; \*\* p \< 0,05; * p \< 0,1 (H0: correlação nula). Calculada nas observações em que todas as variáveis têm valor.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

### Estudos sobre o tema

Para crescimento económico, petróleo e diversificação (doença holandesa), a base do Beta tem 10 estudos relacionados: 4 sobre Angola, 2 sobre a África Subsariana, 2 sobre outros exportadores de petróleo e 2 com amostras internacionais. Os tipos de modelo mais usados são VAR / SVAR e regressão (MQO). Compare os sinais e as magnitudes que obteve com os destes estudos e veja se as diferenças se explicam pelo período, pela frequência dos dados ou pelo tipo de modelo.

- 2008 Países exportadores de petróleo VAR / SVAR

  Husain, A. M., Tazhibayeva, K., & Ter-Martirosyan, A. (2008). [*Fiscal policy and economic cycles in oil-exporting countries*](https://doi.org/10.5089/9781451871111.001) (IMF Working Paper No. 2008/253). International Monetary Fund.

  Nos países onde o sector petrolífero é grande face à economia, o preço do petróleo afecta o ciclo da economia não petrolífera apenas através da política orçamental. Retirado o efeito das mudanças orçamentais, os choques do petróleo deixam de ter efeito independente significativo no ciclo.

  Partilha os temas petróleo, crescimento económico e diversificação (doença holandesa). Método: VAR em painel com funções impulso-resposta, dados anuais.
- 2007 Angola Análise descritiva

  Kyle, S. C. (2007). [*Oil, growth and political development in Angola*](https://ageconsearch.umn.edu/record/127007) (Working Paper). Cornell University, Department of Applied Economics and Management.

  A dependência extrema do petróleo produziu em Angola um caso severo de doença holandesa: a tendência de apreciação do kwanza é uma das maiores ameaças à recuperação da economia não petrolífera, devastada pela guerra. O autor quantifica as distorções da estrutura produtiva e discute a gestão da receita petrolífera ao longo do tempo.

  Partilha os temas petróleo e diversificação (doença holandesa) e usa um tipo de modelo semelhante ao desta análise. Método: Índice de distorção da estrutura produtiva face às trajectórias-padrão de Chenery e Syrquin, dados anuais.
- 2006 Comparação internacional Regressão (MQO)

  Mehlum, H., Moene, K., & Torvik, R. (2006). Institutions and the resource curse. *The Economic Journal*, *116*(508), 1–20. [doi.org/10.1111/j.1468-0297.2006.01045.x](https://doi.org/10.1111/j.1468-0297.2006.01045.x)

  A maldição dos recursos só se verifica em países com instituições fracas, que favorecem a captura de rendas. Onde as instituições protegem os produtores, a abundância de recursos deixa de prejudicar o crescimento.

  Partilha os temas petróleo, crescimento económico e diversificação (doença holandesa). Método: Regressões de crescimento com interacção entre recursos naturais e qualidade institucional; período 1965–1990, dados anuais.
- 2001 Comparação internacional Regressão (MQO)

  Sachs, J. D., & Warner, A. M. (2001). The curse of natural resources. *European Economic Review*, *45*(4–6), 827–838. [doi.org/10.1016/S0014-2921(01)00125-8](https://doi.org/10.1016/S0014-2921%2801%2900125-8)

  Os países ricos em recursos naturais tenderam a crescer menos do que os restantes, mesmo controlando a geografia e o clima. Os autores ligam a maldição dos recursos aos preços internos elevados das economias com abundância de recursos, que as afastaram do crescimento puxado pelas exportações.

  Partilha os temas petróleo, crescimento económico e diversificação (doença holandesa). Método: Regressões de crescimento em secção cruzada; período 1970–1990, dados anuais.

Ver os outros 6 estudos

- 2023 Angola ARDL / NARDL

  Biedermann, Z., Barczikay, T., & Szalai, L. (2023). The Dutch disease in Angola: An empirical analysis. *Engineering Proceedings*, *39*(1), Artigo 40. [doi.org/10.3390/engproc2023039040](https://doi.org/10.3390/engproc2023039040)

  O preço do petróleo e a taxa de câmbio efectiva real do kwanza estão cointegrados, o que os autores lêem como um sinal claro de doença holandesa. A relação de longo prazo é simétrica: as subidas e as descidas do petróleo afectam o câmbio com intensidade semelhante, ao contrário da assimetria que esperavam.

  Partilha os temas petróleo e diversificação (doença holandesa). Método: ARDL não linear (NARDL) entre o preço real do petróleo e a taxa de câmbio efectiva real do kwanza; período 2005–2018, dados mensais.
- 2019 Angola e Nigéria VAR / SVAR

  Vaz, C. (2019). [*Implications of oil price shocks for the macroeconomy of African oil exporting countries: Evidence from Angola and Nigeria*](https://core.ac.uk/download/199176567.pdf) \[Dissertação de mestrado, Universidade Católica Portuguesa\].

  Em Angola, o preço do petróleo causa, no sentido de Granger, o PIB, o câmbio real e os preços: um choque positivo aumenta o PIB no curto prazo, aprecia o câmbio real e reduz a inflação com cerca de três trimestres de desfasamento. O petróleo explica perto de 30% da variância do PIB e 40% da do câmbio, e Angola mostra-se mais vulnerável do que a Nigéria.

  Nota do Beta: O PIB angolano, publicado com frequência anual, foi convertido em trimestral pelo método de Denton.

  Partilha os temas petróleo e crescimento económico. Método: VAR estrutural recursivo com o preço real do petróleo, o PIB real, o câmbio real e os preços no consumidor; período 2002–2017, dados trimestrais.
- 2018 Angola ARDL / NARDL

  Mohammed, M. (2018). Oil production and economic growth in Angola. *International Journal of Energy Economics and Policy*, *8*(2), 127–131. [www.econjournals.com/index.php/ijeep/article/view/5963](https://www.econjournals.com/index.php/ijeep/article/view/5963)

  A produção de petróleo e o crescimento económico estão cointegrados, com causalidade de longo prazo da produção petrolífera para o crescimento e sem causalidade no sentido inverso. Para o autor, isto mostra a dependência do crescimento angolano da procura externa de petróleo e reforça a necessidade de diversificar a economia.

  Partilha os temas petróleo e crescimento económico. Método: ARDL com testes de causalidade de Granger; período 1985–2015, dados anuais.
- 2022 32 países da África Subsariana VAR / SVAR

  Miamo, C. W., & Achuo, E. D. (2022). Can the resource curse be avoided? An empirical examination of the nexus between crude oil price and economic growth. *SN Business & Economics*, *2*(1), Artigo 5. [doi.org/10.1007/s43546-021-00179-x](https://doi.org/10.1007/s43546-021-00179-x)

  No conjunto dos 32 países, o preço do petróleo tem efeito positivo no crescimento no curto e no longo prazo. Nos 10 exportadores líquidos, o efeito é positivo no curto prazo e negativo no longo prazo, o que os autores lêem como confirmação da maldição dos recursos.

  Partilha os temas petróleo e crescimento económico. Método: VAR em painel, com causalidade de Toda-Yamamoto e ARDL em painel como verificação; período 1980–2017, dados anuais.
- 2022 Sete exportadores líquidos de petróleo da África Subsariana, incluindo Angola Painel

  Babuga, U. T., & Naseem, N. A. M. (2022). Oil price change and economic growth: Evidence from net Sub-Saharan Africa oil exporting countries. *International Journal of Energy Economics and Policy*, *12*(2). [doi.org/10.32479/ijeep.12932](https://doi.org/10.32479/ijeep.12932)

  A relação entre o preço do petróleo e o PIB real per capita tem a forma de U invertido: acima de um certo limiar, novas subidas do preço passam a reduzir o PIB. Os autores recomendam diversificar a economia e poupar ou investir as receitas extraordinárias dos períodos de preços altos.

  Partilha os temas petróleo e crescimento económico. Método: Painel dinâmico heterogéneo (Pooled Mean Group), dados anuais.
- 2011 Nigéria VAR / SVAR

  Iwayemi, A., & Fowowe, B. (2011). Impact of oil price shocks on selected macroeconomic variables in Nigeria. *Energy Policy*, *39*(2), 603–612. [ideas.repec.org/a/eee/enepol/v39y2011i2p603-612.html](https://ideas.repec.org/a/eee/enepol/v39y2011i2p603-612.html)

  Os choques do preço do petróleo não têm grande impacto na maioria das variáveis macroeconómicas da Nigéria. Os efeitos são assimétricos: são os choques negativos que causam, de forma significativa, o produto e a taxa de câmbio real.

  Partilha os temas petróleo e crescimento económico. Método: VAR e testes de causalidade com medidas lineares e assimétricas dos choques petrolíferos.

### Detalhe estatístico

### Estatísticas completas

| Estatística | cresc_pib_real | cresc_petrolifero | cresc_nao_petrolifero |
| --- | --- | --- | --- |
| N | 23 | 23 | 23 |
| Em falta | 1 | 1 | 1 |
| Média | 4,400 | 1,630 | 5,219 |
| Erro-padrão da média | 1,057 | 2,110 | 0,907 |
| IC 95% da média (inf.) | 2,207 | −2,747 | 3,339 |
| IC 95% da média (sup.) | 6,593 | 6,007 | 7,100 |
| Mediana | 3,557 | −2,416 | 7,137 |
| Desvio-padrão | 5,071 | 10,12 | 4,348 |
| Variância | 25,72 | 102,44 | 18,91 |
| Coeficiente de variação (%) | 115,25 | 621,05 | 83,30 |
| Mínimo | −5,273 | −11,45 | −4,826 |
| 1.º quartil | 0,927 | −5,723 | 1,821 |
| 3.º quartil | 6,898 | 9,335 | 8,196 |
| Máximo | 14,15 | 25,26 | 11,26 |
| Amplitude | 19,43 | 36,71 | 16,09 |
| Amplitude interquartil | 5,972 | 15,06 | 6,375 |
| Assimetria | 0,436 | 0,906 | −0,693 |
| Curtose (excesso) | −0,430 | −0,0369 | −0,260 |

Desvio-padrão e variância amostrais (divisor N − 1). Curtose em excesso: 0 na distribuição normal. O intervalo de confiança da média usa a distribuição t de Student.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

### Correlações: estimativas e testes de significância

| Par | N | Pearson r | IC 95% inf. | IC 95% sup. | p-valor | Spearman ρ | p-valor | Kendall τ | p-valor |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cresc_pib_real × cresc_petrolifero | 23 | 0,846 | 0,666 | 0,933 | \< 0,001 | 0,814 | \< 0,001 | 0,668 | \< 0,001 |
| cresc_pib_real × cresc_nao_petrolifero | 23 | 0,801 | 0,580 | 0,912 | \< 0,001 | 0,777 | \< 0,001 | 0,605 | \< 0,001 |
| cresc_petrolifero × cresc_nao_petrolifero | 23 | 0,399 | −0,0160 | 0,697 | 0,059 | 0,456 | 0,029 | 0,304 | 0,044 |

H0: correlação nula. O intervalo de Pearson usa a transformação de Fisher. Spearman e Kendall medem associação monótona e são robustos a valores atípicos.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

### Correlações de Pearson nas primeiras diferenças

| Variável | cresc_pib_real | cresc_petrolifero | cresc_nao_petrolifero |
| --- | --- | --- | --- |
| cresc_pib_real | 1,000 | 0,622 | 0,471 |
| cresc_petrolifero | 0,622 | 1,000 | −0,341 |
| cresc_nao_petrolifero | 0,471 | −0,341 | 1,000 |

Sem a tendência comum, estas correlações medem a associação entre as variações das variáveis.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

### Normalidade de cada variável

| Variável | Shapiro-Wilk W | p-valor | Jarque-Bera | p-valor | Leitura a 5% |
| --- | --- | --- | --- | --- | --- |
| cresc_pib_real | 0,943 | 0,205 | 0,971 | 0,616 | normal |
| cresc_petrolifero | 0,904 | 0,031 | 2,815 | 0,245 | não normal |
| cresc_nao_petrolifero | 0,929 | 0,105 | 1,803 | 0,406 | normal |

H0: a variável segue uma distribuição normal. Com poucas observações, os testes têm pouca potência.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

### Valores atípicos (regra de Tukey)

| Variável | Limite inferior | Limite superior | N.º de atípicos | Períodos |
| --- | --- | --- | --- | --- |
| cresc_pib_real | −8,030 | 15,86 | 0 | — |
| cresc_petrolifero | −28,310 | 31,92 | 0 | — |
| cresc_nao_petrolifero | −7,742 | 17,76 | 0 | — |

São atípicos os valores abaixo de Q1 − 1,5 × AIQ ou acima de Q3 + 1,5 × AIQ.

Fonte: INE Angola, Contas Nacionais (quadros 1, 3, 6 e 8). Cálculos Data Kapital.

#### Como se calculam

Média: x̄ = Σxᵢ / N. Desvio-padrão amostral: s = √\[Σ(xᵢ − x̄)² / (N − 1)\].

Erro-padrão da média: s / √N. Intervalo de confiança a 95%: x̄ ± t(0,975; N − 1) × s / √N.

Coeficiente de variação: 100 × s / |x̄|. Assimetria e curtose: estimadores ajustados à amostra (curtose em excesso).

Correlação de Pearson: r = Σ(xᵢ − x̄)(yᵢ − ȳ) / √\[Σ(xᵢ − x̄)² Σ(yᵢ − ȳ)²\]; o teste usa t = r √(N − 2) / √(1 − r²).

Código para reproduzir (Python)

```
import numpy as np
import pandas as pd
import statsmodels.api as sm
dados = pd.read_csv("angola-pib-anual.csv")  # exportado da app DK
print(dados[['cresc_pib_real', 'cresc_petrolifero', 'cresc_nao_petrolifero']].describe())
print(dados[['cresc_pib_real', 'cresc_petrolifero', 'cresc_nao_petrolifero']].skew(), dados[['cresc_pib_real', 'cresc_petrolifero', 'cresc_nao_petrolifero']].kurt())
print(dados[['cresc_pib_real', 'cresc_petrolifero', 'cresc_nao_petrolifero']].corr())
```

O código lê o ficheiro obtido com «Descarregar CSV», no painel de dados, e recria as variáveis desta sessão.

Registo da sessão 1

1. 22:04 Estatística descritiva e análise das variáveis cresc_pib_real, cresc_petrolifero, cresc_nao_petrolifero · amostra 2002 a 2025 · análise inicial

## Meu assistente Beta

Activo. Pode correr o motor por si: cada análise que fizer aparece no painel de análise. O primeiro pedido pede-lhe autorização.

Pergunta de investigação (opcional)

Mensagem ao assistente Beta

O assistente vê os nomes e o resumo das variáveis, os resultados do motor e os estudos do espaço «Estudos sobre o tema», não os dados. Os números que cita são conferidos com o motor; os que não constam dos resultados ficam assinalados.

![Data Kapital](assets/dk-logo-claro.png) ![Data Kapital](assets/dk-logo-escuro.png)

Beta, versão 0.4.1 (pré-visualização). Os cálculos correm neste navegador e os dados não saem dele. [datakapitalz.com](https://datakapitalz.com)

*We measure it!*

Juntar dados de outro conjunto Conjunto de onde vêm as variáveis Conversão das frequências Variáveis a acrescentar