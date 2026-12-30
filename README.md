# BankAnalytics — Análise de Dados & Dashboard de Varejo Bancário (Power BI)

Projeto end-to-end de **Análise de Dados e Business Intelligence** focado no monitoramento de transações financeiras, base de clientes, desempenho de agências/colaboradores e projeções de volume.

> **Nota sobre anonimização:** Este repositório apresenta uma versão sanitizada e adaptada do projeto de análise bancária para fins de portfólio público, sem exposição de marca proprietária original.

## Visão Geral do Dashboard

O relatório em Power BI (`Dashboard BankAnalytics.pbix`) é dividido em 4 páginas interativas:

### 1. Resumo de Transações

![Resumo de Transações](screenshots/dashboard_transacoes.png)

### 2. Clientes

![Clientes](screenshots/dashboard_clientes.png)

### 3. Agências e Colaboradores

![Agências e Colaboradores](screenshots/dashboard_agencias_colaboradores.png)

### 4. Previsões

![Previsões](screenshots/dashboard_previsoes.png)

## Estrutura do Projeto

* `Dashboard BankAnalytics.pbix` — Relatório interativo no Power BI Desktop (4 páginas, modelo de dados e medidas DAX).
* `analise_exploratoria_bankanalytics.py` — Script de análise exploratória de dados (EDA) em Python.
* `Documentação de Regras de Negócio - BankAnalytics.pdf` — Regras de negócio, definições de métricas e critérios de cálculo.
* `Apresentação BankAnalytics-BI - Guilherme Monteiro de M.pptx` — Apresentação executiva do projeto.
* `Mockup BankAnalytics.png` — Esboço inicial de layout do dashboard.
* `screenshots/` — Capturas recortadas das páginas do dashboard para visualização rápida no GitHub.

## Principais Áreas Analisadas

* **Transações:** Evolução anual e mensal, distribuição por tipo de operação (TED, DOC, Pix, débito/crédito, saques) e fluxo financeiro dos principais clientes.
* **Clientes:** Proporção de clientes ativos vs. inativos, distribuição etária e evolução mensal de abertura de contas.
* **Agências e Colaboradores:** Movimentação e volume financeiro por agência, ticket médio e ranking de colaboradores.
* **Previsões:** Série histórica e projeções de crescimento de transações.

## Como Abrir

1. Baixe ou clone este repositório.
2. Abra `Dashboard BankAnalytics.pbix` no **Power BI Desktop**.
3. Opcionalmente, execute `analise_exploratoria_bankanalytics.py` no VS Code ou Jupyter Notebook para revisar a etapa exploratória.

## Autor

**Guilherme Monteiro de Medeiros** — Tecnologia em Análise e Desenvolvimento de Sistemas | Data Analytics & BI
