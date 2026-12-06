# Halving & Market Pressure Analyzer — V1

**Estado:** especificação inicial  
**Data:** 2026-12-06  
**Repositório:** carlos-andrade/BITCOIN

## 1. Objetivo

Investigar quais mecanismos explicam episódios de pressão sobre o preço do Bitcoin, sem assumir antecipadamente que o halving, os ETFs, os mineradores ou os derivativos sejam a causa.

A unidade de análise é um episódio de mercado definido por intervalo temporal, mercado de referência, moeda de cotação e granularidade. Cada diagnóstico deve ser acompanhado pelos dados utilizados, timestamp de recolha, transformações, limitações e hipóteses concorrentes.

## 2. Perguntas de investigação

- A emissão líquida de BTC mudou materialmente ou apenas a sua taxa programada?
- Há evidência observável de aumento de oferta transferida para locais de negociação?
- A procura spot e os fluxos de produtos negociados em bolsa estão a expandir ou contrair?
- A liquidez executável diminuiu? Spreads e impacto de mercado aumentaram?
- A alavancagem está a amplificar movimentos através de liquidações?
- As métricas on-chain indicam realização de perdas, lucro ou redistribuição?
- O movimento coincide com alterações macroeconómicas relevantes?
- As relações observadas persistem após controlar por volatilidade, tendência, sazonalidade e eventos?

## 3. Módulos

| ID | Módulo | Variáveis principais |
|---|---|---|
| SUP | Supply & Miner Economics | subsídio, taxas, emissão, reservas e fluxos atribuídos a mineradores |
| DEM | Spot & Institutional Demand | volume spot, ETF creations/redemptions, prémios/descontos |
| LIQ | Market Liquidity | spread, profundidade, slippage, volume e stablecoin supply |
| DER | Derivatives & Leverage | open interest, funding, basis, opções e liquidações |
| ONC | On-chain Behavior | SOPR, MVRV, realized cap, exchange flows e coin age |
| MAC | Macro & Cross-asset | taxas, dólar, condições financeiras, índices de risco |
| DIA | Diagnostic & Attribution | alinhamento temporal, hipóteses, evidência e confiança |

## 4. Modelo de diagnóstico

A V1 não terá um score agregado opaco. Cada módulo produz: (1) observação quantitativa; (2) comparação com baseline histórico; (3) direção e magnitude; (4) qualidade/frescura da fonte; (5) limitações; (6) hipóteses compatíveis e hipóteses não suportadas.

Um diagnóstico causal exige desenho específico, por exemplo estudo de evento ou modelo econométrico, controlos e testes de robustez. Coincidência temporal não é causalidade.

## 5. Entregáveis da V1

- Arquitetura e contratos de dados.
- Matriz de fontes e limitações.
- Dicionário de métricas.
- Protocolo de validação.
- Registo de decisões.
- Posteriormente: adaptadores de ingestão, testes e relatório reproduzível.

## 6. Fora do escopo inicial

- Recomendações de compra/venda.
- Previsão determinística de preço.
- Execução automática de ordens.
- Identificação de pessoas por trás de endereços.
- Atribuição causal baseada apenas em correlação.
- Recolha de dados cuja licença ou termos não tenham sido verificados.

## 7. Critérios de aceitação

A V1 estará especificada quando cada série tiver fonte, definição, unidade, frequência, timezone, política de revisões, limitações e regra de validação; e quando cada conclusão puder ser reproduzida a partir dos dados arquivados.
