# Registo de decisões — Market Pressure Analyzer

## 2026-12-06 — DEC-001 — Especificação inicial V1

**Estado:** aceite como direção inicial de investigação.

### Decisão
Separar a análise em seis motores (Supply, Demand, Liquidity, Derivatives, On-chain e Macro) e um motor de diagnóstico/atribuição.

### Fundamentação
Atribuir movimentos de preço a uma única variável cria risco de erro causal. O halving altera a emissão programada, mas não determina a procura, a liquidez ou a quantidade de BTC que os detentores decidem vender.

### Consequências
- Não publicar score composto opaco na V1.
- Não declarar causa sem teste de hipóteses concorrentes.
- Registar fontes, timestamps, metodologia, unidades e limitações.
- Não implementar recolha automática antes de aprovar fontes, licenças e contratos de dados.

### Questões em aberto
1. Universo inicial de exchanges e pares spot.
2. Universo de ETFs/produtos e convenção de fluxo.
3. Fornecedores on-chain e respetivas licenças.
4. Infraestrutura de nó próprio versus APIs.
5. Frequência de atualização e custo operacional.

## 2026-12-06 — DEC-002 — Sem inferência de identidade por endereço

**Estado:** aceite.

Endereços e clusters não serão atribuídos a indivíduos ou entidades sem fonte verificável. Métricas de baleias serão apresentadas como estimativas de entidades/endereço segundo a metodologia do fornecedor, nunca como identificação factual automática.
