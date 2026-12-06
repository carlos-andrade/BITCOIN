# BITCOIN

> Investigação técnica, económica e quantitativa do Bitcoin: protocolo, formação de preços, liquidez, fluxos institucionais, comportamento dos participantes e risco.

## Objetivo

Compreender como o preço do Bitcoin é formado e identificar, com evidência rastreável, quando e por que diferentes participantes — mineradores, investidores de longo prazo, fundos, ETFs, market makers e traders alavancados — alteram a sua exposição.

Este repositório separa factos, dados observados, hipóteses, inferências e opiniões. Não promete retornos nem transforma correlação em causalidade.

## Frentes de trabalho

1. Protocolo e oferta: whitepaper, consenso, Proof of Work, mineração, emissão, halving, nós, UTXO e segurança.
2. Mercado e formação de preços: mercado spot, liquidez, spreads, profundidade, volume, descoberta de preços e arbitragem.
3. Fluxos e participantes: ETFs, exchanges, mineradores, entidades on-chain e grandes detentores, respeitando limites de atribuição de endereços.
4. Derivativos: futuros, opções, funding, open interest, basis, liquidações e posicionamento.
5. On-chain: SOPR, MVRV, Realized Price, exchange flows, idade das moedas e limitações metodológicas.
6. Macro e risco: taxas, dólar, liquidez, condições financeiras, correlações e volatilidade.
7. Halving & Market Pressure Analyzer: investigação da interação entre emissão, procura, liquidez, alavancagem, distribuição e fatores macroeconómicos.

## Estado atual

- Repositório reconhecido em 2026-12-06.
- A especificação V1 do Halving & Market Pressure Analyzer está documentada em docs/market-pressure-analyzer/.
- A V1 é uma especificação de investigação; ainda não representa um sistema operacional de dados nem um sinal de negociação validado.
- Nenhuma conclusão sobre a causa da variação corrente do preço será publicada sem snapshot de dados datado, fontes identificadas e metodologia reproduzível.

## Princípios de investigação

- Priorizar fontes primárias: Bitcoin Core e documentação do protocolo, SEC/emitentes de ETFs, Federal Reserve/FRED, CFTC/CME e dados diretamente verificáveis da blockchain.
- Registar origem, timestamp, unidade, fuso horário, metodologia, revisões e limitações de cada série.
- Não inferir que um endereço corresponde a uma pessoa ou entidade sem evidência explícita.
- Distinguir fluxo bruto de fluxo líquido; volume negociado de fluxo de capital; oferta emitida de oferta disponível para venda.
- Evitar double counting entre produtos, exchanges, custodians e endereços.
- Guardar scripts reproduzíveis, testes, decisões e alterações metodológicas.

## Estrutura

- docs/market-pressure-analyzer/: arquitetura, metodologia, dicionário de dados e decisões.
- data/: reservado a dados versionados e respetivos metadados; não inserir dados sem licença e proveniência.
- scripts/: rotinas reproduzíveis, após definição dos contratos de dados.
- tests/: validações de qualidade, cálculos e regressões.

## Próximos passos

1. Auditar o conteúdo existente do repositório e preservar decisões anteriores.
2. Fechar contratos de dados e matriz de fontes.
3. Implementar ingestão incremental apenas após validar licenças, disponibilidade, granularidade e custos.
4. Construir testes de qualidade e cálculos independentes.
5. Só então produzir dashboard e diagnóstico quantitativo.

## Aviso

Conteúdo para investigação e educação. Não constitui aconselhamento financeiro. Resultados históricos e métricas on-chain não garantem resultados futuros.
