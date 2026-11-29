# Trend Following com Filtro de Regime Markoviano

# 1. Introdução

Este artigo apresenta o desenvolvimento de uma estratégia de trend following com sinal do fator time series momentum [1]. Estratégias de momentum apresentam retornos médios positivos em diversos mercados e classes de ativos. No entanto, seus retornos são pontuados por perdas severas e concentradas em períodos de alta volatilidade [2]. Tendo isso em vista, este trabalho utiliza um modelo de mudança de regime markoviano por meio do filtro de Hamilton [3], para identificar períodos de alta volatilidade, de modo que a estratégia assuma posição apenas quando houver tendência clara e baixa volatilidade. Adicionalmente, o tamanho da posição é dimensionado de forma inversa à volatilidade recente do ativo, mantendo o risco da estratégia em torno de uma meta constante, conforme proposto por Moskowitz, Ooi e Pedersen [1]. Utilizou-se a linguagem Python e as bibliotecas pandas e NumPy para manipulação dos dados, SciPy para a estimação do modelo de regime e backtrader para a simulação do backtest; os preços são obtidos do Yahoo Finance pela biblioteca yfinance.

A estratégia é avaliada no mercado acionário norte-americano. A partir de um conjunto de grandes empresas com histórico desde 2001, selecionam-se as três ações com maior retorno ajustado ao risco — medido pela razão entre o drift e a volatilidade anualizados no período de estimação — sobre as quais a estratégia é operada em uma carteira de pesos iguais. O período de julho de 2001 a junho de 2021 é utilizado para a estimação do modelo, e o período de julho de 2021 a junho de 2026 é reservado para a avaliação fora da amostra. Como referência, a estratégia é comparada à compra e manutenção dos mesmos ativos (buy-and-hold) e ao ativo livre de risco, representado pela T-Bill de três meses.

# 2. Metodologia

A metodologia está estruturada em duas etapas: o modelo de trend following e o filtro de regime. Na primeira, o sinal de time series momentum [1] define a direção da posição em cada ativo, e o tamanho da posição é dimensionado de forma inversa à sua volatilidade recente, de modo a mantê-la em torno de uma meta de risco; na segunda, um modelo markoviano de mudança de regime, estimado pelo filtro de Hamilton [3], determina quando a estratégia deve permanecer fora do mercado. As seções a seguir detalham cada uma dessas etapas e a forma como foram combinadas para gerar a estratégia.

## 2.1 Ferramentas utilizadas

O desenvolvimento foi feito em Python, com as seguintes bibliotecas:

- **yfinance** — obtenção dos preços históricos ajustados por proventos e desdobramentos (Yahoo Finance).
- **pandas** e **NumPy** — manipulação das séries e cálculo dos sinais e retornos.
- **SciPy** — estimação do modelo de mudança de regime por otimização numérica (Nelder–Mead).
- **backtrader** — simulação do backtest, rebalanceamento e contabilização das operações.

## 2.2 Dados e seleção de ativos

O universo inicial reúne trinta ações de grandes empresas norte-americanas negociadas continuamente desde 2001. Usam-se preços diários ajustados por proventos e desdobramentos (Yahoo Finance), tratando dias sem negociação como faltantes e exigindo cobertura de ao menos 90% dos pregões no período de estimação.

A seleção segue Shi e Lian [4]: sob um movimento browniano geométrico, o trend following comprado se beneficia de drift elevado e baixa volatilidade, de modo que tendências mais nítidas correspondem a uma razão drift/volatilidade maior. Sobre os retornos logarítmicos diários $r_t = \ln(P_t/P_{t-1})$ do período de treino, calculam-se o drift e a volatilidade anualizados,

$$\mu = 252 \cdot \overline{r}, \qquad \sigma = \sqrt{252}\cdot \operatorname{dp}(r),$$

e ordenam-se as ações pela razão $\mu/\sigma$. Selecionam-se as três de maior razão, operadas em carteira de pesos iguais: AAPL, NKE e AMZN.

## 2.3 Modelo de trend following

**Sinal.** O sinal de time series momentum [1] é dado pelo sinal do retorno acumulado em excesso à taxa livre de risco nos últimos $L = 252$ pregões (aproximadamente doze meses). Seja $R^f_t$ o índice acumulado da T-Bill de três meses alinhado às datas da ação; o sinal do ativo $i$ no dia $t$ é

$$s_{i,t} = \operatorname{sign}\!\big[\big(\ln P_{i,t} - \ln P_{i,t-L}\big) - \big(\ln R^f_t - \ln R^f_{t-L}\big)\big],$$

que vale $+1$ quando a tendência de doze meses supera a taxa livre de risco (comprado) e $-1$ caso contrário (vendido). O excesso sobre a taxa livre de risco, em vez do retorno bruto, segue a definição original e evita sinal de compra para uma ação que apenas acompanha o caixa.

**Dimensionamento por volatilidade.** O tamanho da posição é escalado de forma inversa à volatilidade recente do ativo, visando risco constante [1]. Estima-se a volatilidade anualizada ex-ante por uma janela móvel de $60$ pregões,

$$\hat{\sigma}_{i,t} = \sqrt{252}\cdot \operatorname{dp}\big(r_{i,t-59},\dots,r_{i,t}\big),$$

e define-se o fator de dimensionamento

$$w_{i,t} = \min\!\left(\frac{\sigma^{\text{alvo}}}{\hat{\sigma}_{i,t}},\, 1\right), \qquad \sigma^{\text{alvo}} = 20\%\ \text{a.a.}$$

O teto de $1$ impede alavancagem: a posição é reduzida quando a volatilidade supera a meta, mas nunca ampliada além do capital alocado — simplificação em relação a Moskowitz, Ooi e Pedersen [1], que adotam meta de 40% e permitem alavancagem.

**Carteira e carrego.** Com $N = 3$ ativos, o peso-alvo do ativo $i$ sobre o patrimônio é

$$x_{i,t} = s_{i,t}\cdot w_{i,t}\cdot \frac{0{,}99}{N},$$

reservando-se uma folga de caixa para custos. O capital não investido rende a T-Bill, de modo que ficar fora do mercado equivale a aplicar na taxa livre de risco.

## 2.4 Filtro de regime

**Modelo.** Sobre os retornos diários em pontos percentuais $y_t = 100\,r_t$ de cada ativo, estima-se um modelo markoviano de mudança de regime com dois estados, $S_t \in \{0,1\}$, em que a volatilidade — e não a média — depende do regime:

$$y_t = \mu + \sigma_{S_t}\,\varepsilon_t, \qquad \varepsilon_t \sim t_\nu\ \text{padronizada}, \qquad \sigma_1 > \sigma_0,$$

sendo $0$ o regime de baixa e $1$ o de alta volatilidade. Modelar apenas a volatilidade (média única) apoia-se em Ang e Timmermann [5] — "regimes are mostly identified by volatility", com diferenças de média pequenas — e em Hamilton [3, p. 369], que registra a validade do filtro com variância dependente do regime. As inovações seguem uma $t$ de Student para acomodar as caudas pesadas.

**Transições e filtro.** A dinâmica dos estados é uma cadeia de Markov de primeira ordem, com probabilidades de permanência $p = P(S_t=1\mid S_{t-1}=1)$ e $q = P(S_t=0\mid S_{t-1}=0)$. O filtro de Hamilton [3] percorre a série de forma causal e produz, a cada dia, a probabilidade filtrada de estar no regime de alta volatilidade,

$$\xi_t = P\big(S_t = 1 \mid y_1,\dots,y_t\big),$$

bem como a verossimilhança, maximizada numericamente (Nelder–Mead) para estimar $(p, q, \mu, \sigma_0, \sigma_1, \nu)$. A probabilidade incondicional do regime de alta é $\pi_1 = (1-q)/(2-p-q)$, e as durações esperadas de alta e baixa são $1/(1-p)$ e $1/(1-q)$ pregões.

**Aplicação à estratégia.** O filtro atua como um interruptor sobre a posição definida na Seção 2.3: a estratégia mantém a posição apenas quando a probabilidade de alta volatilidade é baixa, e vai integralmente para o caixa caso contrário:

$$x^{\text{filtrado}}_{i,t} = \begin{cases} x_{i,t}, & \text{se } \xi_{i,t} < 0{,}5,\\[2pt] 0, & \text{se } \xi_{i,t} \ge 0{,}5.\end{cases}$$

O corte em $0{,}5$ equivale a sair do mercado quando o regime de alta volatilidade é o mais provável — justamente o ambiente em que os crashes de momentum se concentram [2].

**Estimação fora da amostra (walk-forward).** Para evitar look-ahead bias, os parâmetros são reestimados por janela deslizante (*walk-forward*): a cada doze meses (julho a junho), o modelo é reajustado com os vinte anos anteriores e aplicado apenas ao bloco seguinte, usando só informação disponível até aquela data. Isso reproduz a reestimação periódica de um gestor e separa a amostra de estimação da de avaliação. A primeira janela completa (julho de 2001 a junho de 2021) serve apenas para reportar os parâmetros e caracterizar os regimes.

## 2.5 Desenho do backtest

A estratégia é simulada na biblioteca *backtrader*, com capital inicial de US\$ 1.000.000. O sinal é verificado diariamente e a posição rebalanceada no fechamento quando o alvo muda — ao contrário do holding mensal de Moskowitz, Ooi e Pedersen [1], o que gera mais operações. Cada operação incorre em custo de 0,0325% (emolumentos).

A avaliação fora da amostra cobre julho de 2021 a junho de 2026, preservando os períodos de crise para testar se o filtro de regime reduz as perdas em janelas de volatilidade elevada sem direção definida.

Os referenciais são o *buy-and-hold* da mesma carteira de pesos iguais e a T-Bill de três meses. As métricas são retorno total, CAGR, índice de Sharpe (sobre retornos diários, anualizado, com a T-Bill como taxa livre de risco), máximo drawdown, número de operações e taxa de acerto. Além das três configurações principais — *buy-and-hold*, time series momentum puro (tsmom) e com filtro de regime (regime_tsmom) —, conduzem-se testes de robustez variando a meta de volatilidade, a janela do sinal e o limiar do regime.

# 3. Resultados

Esta seção reporta os resultados fora da amostra (julho de 2021 a junho de 2026): a seleção de ativos e os regimes estimados, o desempenho das estratégias, a contribuição marginal de cada componente e os testes de robustez.

## 3.1 Seleção de ativos e regimes estimados

A Tabela 1 mostra o topo do ranking de retorno ajustado ao risco ($\mu/\sigma$) na estimação. As três maiores razões — AAPL (0,84), NKE (0,65) e AMZN (0,62) — são as selecionadas; a quarta colocada (MCD) já cai para 0,59.

**Tabela 1 — Seleção por retorno ajustado ao risco (treino, 2001–2021)**

| Ação | Drift $\mu$ (a.a.) | Volatilidade $\sigma$ (a.a.) | $\mu/\sigma$ |
|---|---|---|---|
| **AAPL** | 0,297 | 0,355 | **0,836** |
| **NKE** | 0,180 | 0,277 | **0,651** |
| **AMZN** | 0,274 | 0,438 | **0,625** |
| MCD | 0,133 | 0,225 | 0,592 |
| UNH | 0,172 | 0,310 | 0,553 |
| PG | 0,099 | 0,184 | 0,539 |

A Tabela 2 reporta os parâmetros do modelo de regime. Em todas as ações, o regime de alta tem desvio-padrão cerca de duas vezes o de baixa ($\sigma_1 \approx 2\sigma_0$), separando bem os estados pela volatilidade. A persistência é alta ($\lambda = p + q - 1$ entre 0,97 e 0,98), com duração esperada do regime de alta de ~50 pregões (NKE) a 97 (AAPL). Os graus de liberdade ($\nu$ entre 4 e 5) indicam caudas pesadas, justificando a $t$ de Student.

**Tabela 2 — Parâmetros do modelo de regime (treino, 2001–2021)**

| Ação | $p$ | $q$ | $\sigma_0$ | $\sigma_1$ | $\nu$ | Dur. alta | Dur. baixa |
|---|---|---|---|---|---|---|---|
| AAPL | 0,990 | 0,990 | 1,09 | 2,24 | 5,2 | 97 | 98 |
| NKE | 0,980 | 0,994 | 0,94 | 2,10 | 4,4 | 50 | 165 |
| AMZN | 0,986 | 0,992 | 1,20 | 2,68 | 4,0 | 73 | 121 |

A Tabela 3 traz a fração de dias em regime de alta volatilidade no teste, por janela anual. O padrão é concentrado: o ano julho/2022–junho/2023 — que inclui a queda de 2022 — reúne a maior incidência (52% a 85% dos dias), enquanto 2023–2024 fica quase todo em regime calmo. É nesse ano de estresse que o filtro tem a chance de evitar as maiores perdas.

**Tabela 3 — Dias em regime de alta volatilidade no teste, por janela anual (%)**

| Janela | AAPL | NKE | AMZN |
|---|---|---|---|
| jul/2021 – jun/2022 | 42,1 | 37,7 | 43,3 |
| jul/2022 – jun/2023 | 52,6 | 54,2 | 84,5 |
| jul/2023 – jun/2024 | 3,6 | 6,0 | 12,4 |
| jul/2024 – jun/2025 | 25,2 | 36,8 | 26,4 |
| jul/2025 – jun/2026 | 4,8 | 58,6 | 15,9 |

## 3.2 Desempenho das estratégias

A Tabela 4 traz o desempenho fora da amostra das três configurações por ação e para a carteira, com a T-Bill como referência. Na carteira, o *buy-and-hold* rendeu 27,67%, contra 10,39% do tsmom e 17,73% do regime_tsmom; a T-Bill acumulou 18,96%. Em retorno, nenhuma versão superou o *buy-and-hold*, e o regime_tsmom ficou pouco abaixo da taxa livre de risco.

O ganho aparece no **risco**, não no retorno. O drawdown da carteira cai de 38,18% (*buy-and-hold*) a 17,88% no regime_tsmom — menos da metade —, e o Sharpe passa de negativo (−0,05 no tsmom) a levemente positivo (0,03). O filtro ainda eleva a taxa de acerto de 27,3% para 34,8%.

Nas ações, o efeito é heterogêneo. Na NKE, cujo *buy-and-hold* foi desastroso (−70,89%), o regime_tsmom rende 59,27% (drawdown 30,98%). Na AAPL, o filtro não reverte o sinal negativo, mas reduz a perda de −38,38% para −14,43% e o drawdown de 60,21% para 42,73%. Na AMZN (*buy-and-hold* +38,63%), a estratégia fica para trás, como esperado num ativo de alta persistente.

**Tabela 4 — Desempenho fora da amostra (jul/2021 – jun/2026)**

| Ativo | Estratégia | Retorno (%) | CAGR (%) | Sharpe | Max DD (%) | Trades | Acerto (%) |
|---|---|---|---|---|---|---|---|
| AAPL | buy_hold | 115,25 | 16,66 | 0,57 | 33,16 | — | — |
| | tsmom | −38,38 | −9,27 | −0,54 | 60,21 | 38 | 18,4 |
| | regime_tsmom | −14,43 | −3,08 | −0,29 | 42,73 | 50 | 26,0 |
| NKE | buy_hold | −70,89 | −21,96 | −0,64 | 74,28 | — | — |
| | tsmom | 58,59 | 9,71 | 0,37 | 37,62 | 41 | 29,3 |
| | regime_tsmom | 59,27 | 9,80 | 0,42 | 30,98 | 57 | 43,9 |
| AMZN | buy_hold | 38,63 | 6,78 | 0,26 | 55,61 | — | — |
| | tsmom | 1,86 | 0,37 | −0,04 | 30,63 | 42 | 31,0 |
| | regime_tsmom | −1,85 | −0,37 | −0,14 | 30,49 | 54 | 31,5 |
| **Carteira** | **buy_hold** | **27,67** | **5,03** | **0,18** | **38,18** | — | — |
| | **tsmom** | **10,39** | **2,01** | **−0,05** | **24,72** | 121 | 27,3 |
| | **regime_tsmom** | **17,73** | **3,33** | **0,03** | **17,88** | 161 | 34,8 |
| Referência | T-Bill | 18,96 | 3,55 | — | — | — | — |

A Figura 1 mostra as curvas de capital da carteira, com a T-Bill como referência: o *buy-and-hold* domina em retorno acumulado, mas com oscilações muito maiores, enquanto o regime_tsmom segue trajetória mais suave, preservando capital nas quedas.

![Figura 1 — Curvas de capital da carteira (base 100) para as configurações buy-and-hold, tsmom e regime_tsmom, com o carrego da T-Bill como referência.](fig_carteira.png)

**Figura 1 — Curvas de capital da carteira (base 100), com o carrego da T-Bill como referência.**

## 3.3 Contribuição de cada componente

A Tabela 5 isola cada camada, partindo do sinal puro (peso fixo, sem vol-targeting e sem filtro) e somando os componentes no nível da carteira. O sinal puro perde 17,99% (drawdown 42,77%). O vol-targeting sozinho reverte o retorno para +10,39% e baixa o drawdown para 24,72%. O filtro de regime eleva o retorno a +17,73% e reduz o drawdown a 17,88%, com Sharpe positivo.

Os componentes são complementares: sozinho sobre o sinal puro, o filtro elevaria o retorno a 8,22% (drawdown 25,18%); combinado ao vol-targeting, o resultado supera a soma das partes. O desempenho não vem de um único artifício, mas da combinação dos três elementos.

**Tabela 5 — Contribuição marginal de cada componente (carteira)**

| Configuração | Retorno (%) | Sharpe | Max DD (%) |
|---|---|---|---|
| Sinal puro (peso fixo) | −17,99 | −0,33 | 42,77 |
| + dimensionamento por volatilidade | 10,39 | −0,05 | 24,72 |
| + filtro de regime (modelo completo) | 17,73 | 0,03 | 17,88 |

## 3.4 Robustez

A Tabela 6 testa a sensibilidade a três parâmetros. A **meta de volatilidade** é estável: 15% e 20% dão retornos próximos (16,69% e 17,73%), e 15% reduz o drawdown a 12,71%. O **limiar do regime** mostra o trade-off retorno-proteção: um limiar mais alto (0,6), que filtra menos, eleva o retorno a 26,27% e o Sharpe a 0,16, ao custo de mais drawdown.

A exceção é a **janela do sinal**: com 126 pregões o retorno fica negativo (−3,29%), contra 17,73% com 252. A estratégia depende do horizonte de doze meses — o adotado por Moskowitz, Ooi e Pedersen [1] —, limitação registrada na Seção 4.

**Tabela 6 — Robustez do modelo completo (carteira regime_tsmom)**

| Parâmetro | Valor | Retorno (%) | Sharpe | Max DD (%) |
|---|---|---|---|---|
| Meta de volatilidade | 15% | 16,69 | −0,01 | 12,71 |
| | **20%** | **17,73** | **0,03** | **17,88** |
| | 25% | 13,11 | −0,02 | 24,60 |
| Janela do sinal | 126 dias | −3,29 | −0,35 | 18,22 |
| | **252 dias** | **17,73** | **0,03** | **17,88** |
| Limiar do regime | 0,4 | 15,39 | −0,01 | 13,72 |
| | **0,5** | **17,73** | **0,03** | **17,88** |
| | 0,6 | 26,27 | 0,16 | 19,12 |

# 4. Conclusão

Este artigo avaliou, fora da amostra, uma estratégia de trend following construída sobre o sinal de time series momentum, com a posição dimensionada por uma meta de volatilidade e filtrada por um modelo markoviano de mudança de regime estimado pelo filtro de Hamilton. A estratégia foi aplicada, no mercado acionário norte-americano, às três ações de maior retorno ajustado ao risco no período de estimação.

Os resultados indicam que a contribuição do modelo está na redução de risco, e não na geração de retorno excedente. No período de teste, dominado por um mercado em alta, nenhuma versão da estratégia superou a compra e manutenção dos mesmos ativos em retorno total, e o modelo completo rendeu próximo ao ativo livre de risco. Em contrapartida, o modelo completo reduziu o máximo drawdown da carteira a menos da metade do observado no buy-and-hold e tornou positivo o índice de Sharpe, que era negativo no time series momentum puro. A decomposição por componentes mostra que o dimensionamento por volatilidade e o filtro de regime são complementares: cada um contribui marginalmente para reduzir o risco, e o efeito conjunto supera a soma das partes. Esse comportamento é coerente com a literatura, segundo a qual o controle de risco sobre o momentum atenua as perdas concentradas em períodos de alta volatilidade sem, em geral, superar a compra e manutenção em mercados de alta persistente.

Os testes de robustez reforçam a conclusão qualitativa: os resultados são estáveis em relação à meta de volatilidade e ao limiar de corte do regime, sendo este último um controle do compromisso entre retorno e proteção. A principal sensibilidade identificada é a janela do sinal, cujo desempenho se deteriora fora do horizonte de doze meses. O trabalho está ainda sujeito a simplificações em relação à especificação original — o rebalanceamento diário em vez do holding mensal, a variação apenas da volatilidade no modelo de regime e a ausência de alavancagem no dimensionamento — que devem ser consideradas na interpretação dos resultados.

## 4.1 Próximos passos

A partir dessas limitações, destacam-se os seguintes desdobramentos para trabalhos futuros:

- **Outros mercados.** Avaliar a estratégia em mercados com níveis distintos de juros e volatilidade, como o brasileiro, para testar a generalidade do filtro de regime em contextos diferentes do norte-americano.
- **Tratamento mais realista de custos.** Aprofundar a análise de custos de transação, incorporando corretagem, spread de compra e venda e eventual impacto de mercado; como a estratégia realiza um número elevado de operações, uma modelagem de custos mais fiel é determinante para avaliar sua viabilidade prática.
- **Operação em ETFs de índice.** Aplicar a estratégia a ETFs de índice amplo, aproximando-a dos contratos futuros de índice utilizados por Moskowitz, Ooi e Pedersen [1], o que reduz o ruído idiossincrático das ações individuais e alinha a aplicação ao arcabouço original do fator.

# 5. Referências

[1] T. J. Moskowitz, Y. H. Ooi, and L. H. Pedersen, "Time series momentum," *J. Financial Econ.*, vol. 104, no. 2, pp. 228–250, 2012.

[2] K. Daniel and T. J. Moskowitz, "Momentum crashes," *J. Financial Econ.*, vol. 122, no. 2, pp. 221–247, 2016.

[3] J. D. Hamilton, "A new approach to the economic analysis of nonstationary time series and the business cycle," *Econometrica*, vol. 57, no. 2, pp. 357–384, 1989.

[4] C. Shi and X. Lian, "Trend following strategies: a practical guide," SSRN, Working Paper 5140633, 2025.

[5] A. Ang and A. Timmermann, "Regime changes and financial markets," *Annu. Rev. Financ. Econ.*, vol. 4, no. 1, pp. 313–337, 2012.
