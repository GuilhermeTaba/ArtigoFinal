# 1. Introducao

Este artigo apresenta o desenvolvimento de uma estratégia de trend following com sinal do fator time series momentum (MOSKOWITZ; OOI; PEDERSEN, 2012). Estratégias de momentum apresentam retornos médios positivos em diversos mercados e classes de ativos. No entanto, seus retornos são pontuados por perdas severas e concentradas em períodos de alta volatilidade (DANIEL; MOSKOWITZ, 2016). Tendo isso em vista, este trabalho utiliza um modelo de mudança de regime markoviano por meio do filtro de Hamilton (HAMILTON, 1989), para identificar períodos de alta volatilidade, de modo que a estratégia assuma posição apenas quando houver tendência clara e baixa volatilidade. 

A estratégia é aplicada a dois mercados, o brasileiro e o norte-americano, o que permite verificar se os resultados se mantêm em contextos com níveis distintos de juros, liquidez e volatilidade. Em cada mercado, a estratégia opera o principal índice de ações por meio de um ETF: o BOVA11, que replica o Ibovespa, e o SPY, que replica o S&P 500. O uso de índices segue Moskowitz, Ooi e Pedersen (2012), que aplicam o time series momentum a contratos futuros de índices, e evita que o resultado dependa do comportamento de poucas empresas. O período de julho de 2001 a junho de 2021 é utilizado para a estimação do modelo, e o período de julho de 2021 a junho de 2026 é reservado para a avaliação fora da amostra. Como o BOVA11 começou a ser negociado no fim de 2008, a estimação no mercado brasileiro utiliza os dados disponíveis a partir dessa data.

# 2. Metodologia

A metodologia está estruturada em duas etapas: o modelo de trend following e o filtro de regime. Na primeira, o sinal de time series momentum (MOSKOWITZ; OOI; PEDERSEN, 2012) define a direção e o tamanho da posição em cada índice; na segunda, um modelo markoviano de mudança de regime, estimado pelo filtro de Hamilton (HAMILTON, 1989), determina quando a estratégia deve permanecer fora do mercado. As seções a seguir detalham cada uma dessas etapas e a forma como foram combinadas para gerar a estratégia.

A. Modelo de Trend Following

B. Filtro de Regime


