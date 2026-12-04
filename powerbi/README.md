# Dashboard Power BI

Esta pasta contém o relatório desenvolvido no Power BI Desktop.

## Arquivo

- [**Dashboard Strava.pbix**](Dashboard%20Strava.pbix) — arquivo editável do relatório.

## Páginas do relatório

### 1. Evolução
Acompanha a evolução do volume de corrida, distância percorrida e indicadores gerais ao longo do tempo.

### 2. Performance
Apresenta indicadores de desempenho, como pace, frequência cardíaca, cadência e ganho de elevação, conforme a disponibilidade dos registros.

### 3. Consistência
Analisa a frequência das corridas por dia da semana e mês, semanas com atividade e intervalo médio entre treinos.

## Dados utilizados

O relatório utiliza as tabelas tratadas disponíveis em `../data/processed/`:

- `fato_corridas.csv`
- `kpi_geral.csv`
- `kpi_mensal.csv`
- `kpi_semanal.csv`

Para atualizar o relatório em outro computador, abra o arquivo no Power BI Desktop, confira os caminhos das fontes de dados e atualize as consultas, se necessário.
