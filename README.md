# Running Analytics — Strava

Projeto de análise de dados de corrida a partir de atividades exportadas do Strava. O objetivo é transformar registros esportivos em indicadores que ajudem a acompanhar a evolução, o desempenho e a consistência dos treinos.

> **Status:** Dashboard Power BI desenvolvido. O repositório está em sua etapa inicial de documentação; os arquivos de código, dados anonimizados e o relatório serão adicionados após revisão.

## Visão geral

O projeto explora o histórico de corridas para responder perguntas como:

- Como evoluíram a distância e o volume de treinos ao longo do tempo?
- Como se comportam os indicadores de performance?
- Em quais dias da semana e meses há maior frequência de corridas?
- Qual é o intervalo médio entre atividades?

## Dashboard Power BI

O relatório está organizado em três páginas:

### 1. Evolução

Visão geral do volume de corrida e da evolução dos treinos ao longo do tempo.

### 2. Performance

Indicadores relacionados ao desempenho, incluindo pace, frequência cardíaca, cadência e ganho de elevação, conforme a disponibilidade dos dados.

### 3. Consistência

Análise da frequência de treinos por dia da semana e por mês, semanas com atividade e intervalo médio entre corridas.

## Tecnologias utilizadas

- **Python** — preparação e análise dos dados.
- **Pandas** — manipulação de dados.
- **Power BI** — modelagem, medidas e visualização.
- **DAX** — construção de indicadores e métricas.
