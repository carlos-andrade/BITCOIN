# Dicionário de dados — V1

Cada observação deve conter, sempre que aplicável:

| Campo | Descrição |
|---|---|
| series_id | Identificador estável da série |
| metric_name | Nome da métrica |
| value | Valor numérico ou categórico |
| unit | BTC, USD, %, contratos, USD/BTC etc. |
| observed_at | Momento a que a observação se refere |
| published_at | Momento em que ficou publicamente disponível |
| collected_at | Momento da recolha pelo projeto |
| timezone | Fuso original; normalizar análise para UTC |
| source_name | Instituição, API, nó ou fornecedor |
| source_url | URL/documentação de origem |
| methodology_version | Versão da metodologia do fornecedor |
| coverage | Exchanges, produtos, entidades ou universo coberto |
| revision_status | Provisório, final, revisto ou desconhecido |
| quality_flags | Missing, stale, estimated, revised, duplicate etc. |
| license | Licença/termos de utilização aplicáveis |

## Métricas prioritárias

| ID | Métrica | Unidade | Frequência desejada | Nota |
|---|---|---|---|---|
| SUP-01 | Block subsidy | BTC/bloco | Por bloco | Regra protocolar |
| SUP-02 | Newly issued BTC | BTC | Diário | Derivada de blocos e subsídio |
| SUP-03 | Miner fees | BTC | Por bloco/diário | Separar do subsídio |
| DEM-01 | ETF net creations/redemptions | USD e BTC | Diário | Por produto; metodologia explícita |
| DEM-02 | Spot volume | USD | Intradiário/diário | Por venue e par |
| LIQ-01 | Bid-ask spread | bps | Intradiário | Snapshot e profundidade |
| LIQ-02 | Order-book depth | USD | Intradiário | Distância ao mid definida |
| LIQ-03 | Stablecoin circulating supply | unidades/USD | Diário/semanal | Separar emissão, queima e preço |
| DER-01 | Open interest | USD/contratos | Intradiário/diário | Por venue e instrumento |
| DER-02 | Funding rate | % por intervalo | Por intervalo | Preservar periodicidade |
| DER-03 | Futures basis | % anualizado | Diário | Convenção documentada |
| ONC-01 | SOPR | razão | Diário | Variante e fornecedor obrigatórios |
| ONC-02 | MVRV | razão | Diário | Variante e universo obrigatórios |
| ONC-03 | Exchange netflow | BTC | Diário | Etiquetas incompletas; não é venda confirmada |
| MAC-01 | Federal funds target/effective rate | % | Conforme publicação | Distinguir taxa-alvo e efetiva |
| MAC-02 | DXY ou proxy do USD | índice | Diário | Identificar fornecedor |
| MAC-03 | Nasdaq-100 | índice | Diário | Benchmark de risco, não causa automática |

## Regras

1. Não substituir missing por zero.
2. Não misturar unidades ou periodicidades sem transformação explícita.
3. Não sobrescrever observações históricas revistas: guardar vintages ou snapshots.
4. Toda métrica derivada deve identificar séries de entrada, fórmula, código e versão.
5. Dados licenciados não podem ser redistribuídos sem autorização.
