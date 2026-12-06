# Matriz de fontes — V1

**Princípio:** fonte primária sempre que possível; fornecedores comerciais podem complementar, mas não substituir documentação metodológica.

| Domínio | Fonte prioritária | Utilização | Limitação/controlo |
|---|---|---|---|
| Protocolo Bitcoin | Bitcoin whitepaper; Bitcoin Core; BIPs | Emissão, validação, nós, transações e consenso | Associar código e documentação à versão/release |
| Blockchain | Nó Bitcoin Core próprio / RPC | Blocos, transações, UTXOs, mempool | Requer sincronização, armazenamento e operação |
| ETFs EUA | SEC EDGAR; relatórios dos emitentes; páginas oficiais dos produtos | Holdings, criações/resgates e divulgações | AUM varia com preço; divulgações têm horários e atrasos |
| Política monetária EUA | Federal Reserve e FRED | Taxas e séries macro | Guardar data de publicação e revisões |
| Derivativos regulados | CFTC; CME | COT, contratos e especificações | COT é agregado e defasado; não cobre todo o mercado |
| Derivativos cripto | APIs/documentação oficial de cada venue | OI, funding, basis, liquidações | Cobertura, definições e histórico variam |
| Stablecoins | Relatórios e transparência dos emitentes; dados on-chain | Oferta, reservas e emissões/queimas | Oferta circulante não é igual a liquidez disponível para BTC |
| On-chain analytics | Definição pública do fornecedor e validação independente | SOPR, MVRV, realized cap, labels | Métricas e etiquetas proprietárias podem divergir |
| Preço e livros | APIs oficiais de exchanges selecionadas | Spot, trades, spread e profundidade | Fragmentação, qualidade e cobertura de venues |

## Referências de entrada

- Bitcoin whitepaper: https://bitcoin.org/bitcoin.pdf
- Bitcoin Core: https://bitcoincore.org/
- Bitcoin Developer Documentation: https://developer.bitcoin.org/
- Bitcoin Improvement Proposals: https://github.com/bitcoin/bips
- SEC EDGAR: https://www.sec.gov/edgar/search/
- Federal Reserve: https://www.federalreserve.gov/
- FRED: https://fred.stlouisfed.org/
- CFTC Commitments of Traders: https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm
- CME Bitcoin futures: https://www.cmegroup.com/markets/cryptocurrencies/bitcoin/bitcoin.html

## Gate de aprovação de fornecedor

Antes de implementar qualquer API comercial, documentar preço, licença, atribuição, limites de chamadas, histórico disponível, cobertura, metodologia, política de revisão, retenção permitida e possibilidade de exportação. Não presumir que dados visíveis gratuitamente podem ser armazenados ou redistribuídos.
