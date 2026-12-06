# Metodologia — Halving & Market Pressure Analyzer

**Versão:** 1.0  
**Data:** 2026-12-06  
**Estado:** proposta metodológica, sujeita a validação

## 1. Princípio de inferência

O preço resulta da interação entre ordens de compra e venda em mercados específicos. A emissão protocolar é apenas um componente da oferta potencial; não equivale à oferta imediatamente disponível para venda. Da mesma forma, volume negociado não equivale a entrada ou saída líquida de capital.

Toda análise deve separar facto protocolar, observação, estimativa, hipótese e conclusão. Cada categoria deve ser identificada no relatório.

## 2. Halving e emissão

A recompensa por bloco é reduzida pela metade a cada 210.000 blocos. O halving de abril de 2024 reduziu o subsídio de 6,25 BTC para 3,125 BTC por bloco. As taxas de transação são adicionais ao subsídio e não são reduzidas pelo halving.

Emissão aproximada num intervalo = blocos minerados × subsídio por bloco.

A estimativa diária baseada em 144 blocos é uma aproximação (10 minutos por bloco em média), não uma garantia de produção diária. A dificuldade ajusta-se para manter o intervalo médio de blocos ao longo do tempo.

Não inferir que a redução de emissão provoca necessariamente valorização; que todos os BTC recém-minerados são vendidos; ou que saldo de mineradores equivale a oferta para venda.

## 3. Oferta disponível e fluxos

Distinguir emissão nova, transferências on-chain, depósitos em exchanges identificadas, levantamentos de exchanges, vendas efetivamente executadas e inventário de custodiantes/ETFs.

Uma transferência para uma exchange pode não resultar numa venda. Uma transferência interna pode parecer fluxo sem representar mudança económica. Endereços etiquetados podem ser incompletos ou reclassificados.

## 4. Procura institucional

Para ETFs, registar por produto e por data: criações e resgates de unidades; BTC detido, quando divulgado; ativos sob gestão; fonte e hora de publicação; convenção de sinal e moeda.

Não misturar fluxo diário de um produto com variação de AUM: AUM também varia por efeito de preço. Não somar fontes que reportem o mesmo fluxo por metodologias diferentes.

## 5. Liquidez de mercado

Medidas mínimas: bid-ask spread; profundidade a distâncias fixas do mid-price; slippage estimado para tamanhos de ordem predefinidos; volume spot por exchange e par; concentração por venue; divergência entre preço spot e futuros.

Volume reportado pode conter incentivos, wash trading ou diferenças de metodologia. Preferir venues com dados verificáveis e documentar exclusões.

## 6. Derivativos

- Open Interest: contratos em aberto, não direção líquida.
- Funding: pagamento periódico entre posições em contratos perpétuos; comparar venues e frequência.
- Basis: diferença entre futuro e spot, anualizada com convenção explícita.
- Liquidações: estimativas dependentes da cobertura e metodologia do fornecedor.
- Opções: volatilidade implícita, skew, maturidade e open interest por strike.

Nunca interpretar OI crescente isoladamente como bullish ou bearish. Combinar preço, volume, funding, basis e estrutura de posições.

## 7. Métricas on-chain

Cada métrica deve guardar fórmula e fornecedor. SOPR, MVRV e Realized Price não são definições universais: variantes, filtros de entidades, UTXOs e janelas temporais podem diferir.

- SOPR: razão entre valor realizado na saída e valor na entrada das moedas gastas, com variantes.
- MVRV: relação entre valor de mercado e valor realizado, dependente da metodologia de realized cap.
- Realized Price: realized cap dividido pela oferta considerada.
- Exchange netflow: depósitos menos levantamentos etiquetados; não representa vendas líquidas confirmadas.

## 8. Macro e sincronização

Usar timestamps e calendários oficiais. Normalizar timezone para UTC e preservar timestamp original. Para séries macroeconómicas, registar data de referência, data de publicação e revisões. Não alinhar uma série por data de referência quando a informação ainda não era pública naquele momento (look-ahead bias).

## 9. Desenho de análise

1. Definir início/fim e benchmark de preço antes de observar os resultados.
2. Definir janelas pré-evento e pós-evento.
3. Construir baseline histórico comparável.
4. Alinhar séries pela disponibilidade real da informação.
5. Medir alterações absolutas e normalizadas.
6. Testar defasagens e estabilidade.
7. Controlar variáveis concorrentes.
8. Executar análise de sensibilidade.
9. Classificar evidência como forte, moderada, fraca ou inconclusiva, com critérios explícitos.

## 10. Confiança e qualidade

A confiança de cada resultado deve considerar autoridade e transparência da fonte; cobertura e granularidade; latência e revisões; completude e consistência; risco de duplicação; dependência de estimativas ou etiquetas privadas.

Não converter estes critérios num score sem pesos e validação documentados.
