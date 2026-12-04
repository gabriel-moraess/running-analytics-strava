# Running Analytics — Strava

Projeto de análise de dados de corrida a partir de atividades exportadas do Strava. O objetivo é transformar registros esportivos em indicadores para acompanhar evolução, desempenho e consistência dos treinos.

> **Status:** notebook Python, bases CSV e relatório Power BI publicados.

## Visão geral

O projeto explora o histórico de corridas para responder perguntas como:
- Como evoluíram a distância e o volume de treinos ao longo do tempo?
- Como se comportam os indicadores de performance?
- Em quais dias da semana e meses há maior frequência de corridas?
- Qual é o intervalo médio entre atividades?

## Dashboard Power BI

O relatório foi desenvolvido com três páginas. O arquivo PBIX está disponível em [`powerbi/Dashboard Strava.pbix`](powerbi/Dashboard%20Strava.pbix).
- **Evolução:** visão geral do volume de corrida e da evolução dos treinos.
- **Performance:** indicadores de pace, frequência cardíaca, cadência e ganho de elevação, conforme a disponibilidade dos dados.
- **Consistência:** frequência por dia da semana e mês, semanas com atividade e intervalo médio entre corridas.

## Prévia do dashboard

### Evolução

![Página Evolução](images/dashboard-evolucao.webp)

### Performance

![Página Performance](images/dashboard-performance.webp)

### Consistência

![Página Consistência](images/dashboard-consistencia.webp)

## Tecnologias

- Python e Pandas — preparação e manipulação dos dados.
- NumPy — operações numéricas.
- Matplotlib — visualizações exploratórias.
- Power BI e DAX — modelagem, indicadores e visualização.

## Estrutura atual

```text
running-analytics-strava/
├── data/
│   ├── raw/activities.csv
│   └── processed/
│       ├── fato_corridas.csv
│       ├── kpi_geral.csv
│       ├── kpi_mensal.csv
│       └── kpi_semanal.csv
├── notebooks/Strava_Analysis.ipynb
├── powerbi/Dashboard Strava.pbix
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Como executar

1. Clone o repositório.
2. Instale as dependências com `pip install -r requirements.txt`.
3. Abra `notebooks/Strava_Analysis.ipynb` no Jupyter.
4. Execute as células em ordem. O notebook lê `data/raw/activities.csv` e grava os CSVs tratados em `data/processed/`.

## Autor

**Gabriel Moraes Silva**  
Pós-graduação em Data Analytics | Administração

- [GitHub](https://github.com/gabriel-moraess)
- [LinkedIn](https://www.linkedin.com/in/gabriel-moraes-%E2%88%B4-470703128/)
