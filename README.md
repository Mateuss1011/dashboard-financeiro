# Dashboard Financeiro Gerencial — Notas Fiscais

Dashboard para a coordenação e a gerência acompanharem os **valores** e a **quantidade de notas fiscais** por empresa, órgão, contrato e mês.

🔗 **Demonstração online:** https://mateuss1011.github.io/dashboard-financeiro/

![Prévia do dashboard](preview.png)

> ⚠️ **Todos os dados deste repositório são fictícios.** Foram gerados aleatoriamente para demonstração. Empresas, órgãos, contratos, números de notas, valores e datas não correspondem a registros reais.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | Dashboard web em um único arquivo (HTML + CSS + JavaScript) |
| `dashboard_financeiro.xlsx` | Versão em Excel, com filtros, fórmulas e gráficos nativos |
| `base_ficticia.xlsx` | Base de dados fictícia (aba `BASE`) |

## Tecnologias

- HTML5, CSS3 e JavaScript puro (Vanilla JS)
- [Chart.js](https://www.chartjs.org/) para os gráficos
- [SheetJS](https://sheetjs.com/) para importar e exportar planilhas
- Excel: fórmulas `SUMPRODUCT`, `INDEX/MATCH`, validação de dados e gráficos nativos

## Funcionalidades

- Cards com valor total, quantidade de notas, empresas, órgãos e contratos
- Análises por empresa, órgão e contrato, com ranking e participação percentual
- Evolução mensal por **competência** ou por **data de emissão**
- Quantitativo de notas por empresa, órgão, contrato e mês
- Tabela detalhada com pesquisa, ordenação e paginação
- Filtros integrados: empresa, órgão, contrato, competência, período de emissão e tipo
- Exportação dos dados filtrados para CSV e Excel, além de impressão
- Importação de uma nova planilha pelo navegador, sem alterar o código
- Painel de **qualidade dos dados**: detecta duplicidades exatas, números de nota repetidos e datas inconsistentes

A base fictícia contém de propósito algumas inconsistências, como linhas duplicadas e uma emissão anterior à competência, para demonstrar o painel de qualidade.

## Como usar

1. Acesse a demonstração online ou baixe o arquivo `index.html` e abra-o no navegador. É preciso estar conectado à internet para carregar as bibliotecas.
2. Para testar com outros dados, clique em **Importar planilha** e escolha um arquivo `.xlsx` com as colunas: `NOTA FISCAL`, `Competência`, `Tipo`, `Órgão`, `Valor`, `Data Emissão`, `CONTRATO`, `EMPRESA`.

## Autor

**Mateus Silva Santos** — Analista e Desenvolvedor de Sistemas (UCSal)  
GitHub: [@Mateuss1011](https://github.com/Mateuss1011)
