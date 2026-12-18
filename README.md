# Análise de Aprovação de Cartão de Crédito

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-consultas_anal%C3%ADticas-4479A1)
![Power BI](https://img.shields.io/badge/Power_BI-dashboard-F2C811?logo=powerbi&logoColor=black)

Projeto de análise de dados que investiga os fatores associados à aprovação de solicitações de cartão de crédito e compara dois modelos de classificação (Regressão Logística e Árvore de Decisão). Cobre exploração e preparação dos dados com Python, consultas analíticas em SQL e um dashboard em Power BI.

> **Aviso:** trata-se de um experimento exploratório sobre uma base pequena (672 registros). Os resultados **não devem ser usados em decisões reais de concessão de crédito**.

## Sumário

- [Objetivo](#objetivo)
- [Fluxo do projeto](#fluxo-do-projeto)
- [Tecnologias](#tecnologias)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Dados](#dados)
- [Análise exploratória](#análise-exploratória)
- [Preparação e modelagem](#preparação-e-modelagem)
- [Consultas SQL](#consultas-sql)
- [Dashboard](#dashboard)
- [Como executar](#como-executar)
- [Limitações](#limitações)
- [Melhorias futuras](#melhorias-futuras)
- [Autor e licença](#autor-e-licença)

## Objetivo

- Explorar o perfil dos solicitantes e a qualidade da base.
- Investigar a relação entre características financeiras e a aprovação.
- Preparar os dados para modelagem, com atenção a variáveis sensíveis e redundantes.
- Treinar e comparar modelos de classificação com métricas apropriadas.
- Apresentar os principais indicadores em um dashboard.

## Fluxo do projeto

```mermaid
flowchart LR
    A["data/raw/<br/>Card_Aprov_Pre.csv"] --> B["01_exploracao.ipynb<br/>análise exploratória"]
    A -->|"renomeação de colunas<br/>(etapa não versionada)"| C["data/processed/<br/>dados_limpos.csv"]
    C --> D["02_limpeza_preparacao.ipynb<br/>seleção de 6 variáveis"]
    D --> E["data/processed/<br/>dados_modelagem.csv"]
    E --> F["03_modelagem.ipynb<br/>Regressão Logística x Árvore de Decisão"]
    C --> G["sql/queries.sql<br/>consultas analíticas"]
```

## Tecnologias

| Finalidade | Tecnologia |
|---|---|
| Análise e preparação | Python, pandas, NumPy |
| Visualização | Matplotlib, seaborn, Power BI |
| Modelagem | scikit-learn (`LogisticRegression`, `DecisionTreeClassifier`, `Pipeline`, `StandardScaler`) |
| Consultas analíticas | SQL |
| Ambiente | Jupyter Notebook |

## Estrutura do repositório

```text
credit-card-analysis/
├── data/
│   ├── raw/
│   │   └── Card_Aprov_Pre.csv         # Base original (672 linhas, 16 colunas)
│   └── processed/
│       ├── dados_limpos.csv           # Base original com colunas renomeadas
│       └── dados_modelagem.csv        # 6 variáveis preditoras + alvo
├── notebooks/
│   ├── 01_exploracao.ipynb            # Análise exploratória
│   ├── 02_limpeza_preparacao.ipynb    # Qualidade, redundância e seleção de variáveis
│   └── 03_modelagem.ipynb             # Treino e avaliação dos modelos
├── sql/
│   └── queries.sql                    # Consultas sobre a tabela dados_limpos
├── docs/
│   └── dashboard_power_bi.png         # Captura do dashboard
├── requirements.txt
└── README.md
```

## Dados

- **Arquivo original:** `data/raw/Card_Aprov_Pre.csv`, com 672 registros e 16 colunas, sem valores ausentes e sem duplicados.
- **Origem:** conjunto de dados público obtido no [Kaggle](https://www.kaggle.com/datasets), conforme informado pelo autor. A página específica do dataset e sua licença **ainda não estão registradas neste repositório**. Uma versão anterior deste README (abril de 2026) descrevia os dados como de "clientes fictícios". O dicionário de dados não acompanha o arquivo, então o significado dos códigos numéricos das variáveis categóricas é desconhecido.
- **`dados_limpos.csv`:** os valores são idênticos aos do arquivo original; mudam apenas os nomes das colunas (minúsculas, sem acentos e sem pontuação). A etapa que gera esse arquivo não está nos notebooks.

| Coluna original | Coluna em `dados_limpos.csv` | Usada no modelo |
|---|---|:---:|
| Idade | `idade` | Sim |
| Dívida | `divida` | Sim |
| Anos Empregado | `anos_empregado` | Sim |
| Pontuação de Crédito | `pontuacao_de_credito` | Sim |
| Renda | `renda` | Sim |
| Cliente do Banco | `cliente_do_banco` | Sim |
| Aprovado | `aprovado` | Variável-alvo (1 = aprovado, 0 = reprovado) |
| Gênero | `genero` | Não (variável sensível) |
| Etnia | `etnia` | Não (variável sensível) |
| Código Postal | `codigo_postal` | Não (identificador geográfico) |
| Inadimplência Anterior | `inadimplencia_anterior` | Não (códigos sem documentação) |
| Empregado(a) | `empregadoa` | Não (redundante com a pontuação de crédito) |
| Casado(a) | `casadoa` | Não |
| Setor da Indústria | `setor_da_industria` | Não |
| Cidadania | `cidadania` | Não |
| Carteira de Motorista | `carteira_de_motorista` | Não |

## Análise exploratória

Principais constatações do notebook `01_exploracao.ipynb`:

- Das 672 solicitações, 296 foram aprovadas (44,05%) e 376 reprovadas (55,95%). A variável-alvo não apresenta desbalanceamento severo.
- Há 288 registros com renda igual a zero (42,86%) e 388 com pontuação de crédito igual a zero (57,74%). A taxa de aprovação com pontuação zero é de 24,48%, contra 70,77% com pontuação positiva.
- Todos os registros com `Empregado(a)` igual a 0 têm pontuação de crédito zero, e todos com 1 têm pontuação positiva, o que caracteriza redundância entre as duas variáveis.
- A taxa de aprovação cresce com a renda: 30,08% (de 1 a 500), 72,97% (de 501 a 1.500), 79,17% (de 1.501 a 5.000) e 92,31% (acima de 5.000).
- `Inadimplência Anterior` apresenta taxas de aprovação de 6,79% (código 0) e 78,74% (código 1). Como os códigos não são documentados, a variável não foi interpretada nem usada no modelo.

## Preparação e modelagem

**Preparação (`02_limpeza_preparacao.ipynb`).** Verificação de ausentes e duplicados, análise de redundância e seleção de seis variáveis preditoras, gerando `dados_modelagem.csv` (672 linhas e 7 colunas, contando o alvo).

**Modelagem (`03_modelagem.ipynb`).**

- Divisão em treino (537 registros) e teste (135 registros), 80/20, estratificada pela variável-alvo (`random_state=42`).
- **Regressão Logística:** `Pipeline` com `StandardScaler` e `LogisticRegression(max_iter=1000)`.
- **Árvore de Decisão:** `DecisionTreeClassifier(max_depth=3, random_state=42)`.

### Resultados no conjunto de teste

| Métrica | Regressão Logística | Árvore de Decisão |
|---|---:|---:|
| Acurácia | 0,7852 | 0,7481 |
| Precisão | 0,8261 | 0,7907 |
| Recall | 0,6441 | 0,5763 |
| F1-Score | 0,7238 | 0,6667 |
| ROC-AUC | 0,8182 | 0,8015 |

A Regressão Logística obteve os melhores valores nas cinco métricas. Sua matriz de confusão no teste:

| | Previsto: reprovado | Previsto: aprovado |
|---|---:|---:|
| **Real: reprovado** | 68 | 8 |
| **Real: aprovado** | 21 | 38 |

## Consultas SQL

O arquivo [`sql/queries.sql`](sql/queries.sql) reúne oito consultas sobre a tabela `dados_limpos`: taxa geral de aprovação, renda e dívida médias por resultado, aprovação por histórico de inadimplência, pontuação média por resultado, perfis de reprovados, perfil médio dos aprovados e ranking por pontuação (com funções de janela).

Para executá-las, importe `data/processed/dados_limpos.csv` em uma tabela chamada `dados_limpos`. Exemplo com SQLite e pandas:

```python
import sqlite3
import pandas as pd

con = sqlite3.connect(":memory:")
pd.read_csv("data/processed/dados_limpos.csv").to_sql("dados_limpos", con, index=False)

print(pd.read_sql("""
    SELECT aprovado, COUNT(*) AS total,
           ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) AS percentual
    FROM dados_limpos
    GROUP BY aprovado
""", con))
```

## Dashboard

Dashboard desenvolvido em Power BI com os principais indicadores da base: taxa de aprovação, renda média, score médio de crédito, total de clientes e comparações por status de aprovação. O arquivo `.pbix` não está incluído no repositório; apenas a captura abaixo.

![Dashboard em Power BI](docs/dashboard_power_bi.png)

## Como executar

```bash
git clone https://github.com/ntanfumu/credit-card-analysis.git
cd credit-card-analysis

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook
```

Abra e execute os notebooks da pasta `notebooks/` na ordem `01`, `02`, `03`. Os caminhos de dados são relativos (`../data/...`), então os notebooks devem ser abertos a partir da própria pasta `notebooks/`, como o Jupyter faz por padrão.

Os três notebooks foram reexecutados do zero com Python 3.13, pandas 3.1, NumPy 2.5, scikit-learn 1.10, Matplotlib 3.11 e seaborn 0.13 (as dependências não têm versão fixada). A execução reproduziu as métricas acima e gerou um `dados_modelagem.csv` idêntico ao versionado.

## Limitações

- Base pequena (672 registros) e avaliação em uma única divisão treino/teste.
- Link e licença do dataset no Kaggle não registrados; dicionário de dados ausente, com códigos das variáveis categóricas sem significado conhecido.
- A unidade monetária de `renda` não está documentada; o dashboard exibe o rótulo "R$", mas isso não é confirmado pela documentação da base.
- A variável `Inadimplência Anterior` tem comportamento aparentemente contraintuitivo (maior aprovação no código 1), o que sugere inconsistência de codificação ou viés nos dados. O próprio dashboard registra essa ressalva.
- A base original contém atributos sensíveis (gênero e etnia) e código postal. Esses três campos foram excluídos do modelo, mas a análise de equidade ainda não foi feita.
- A etapa que gera `dados_limpos.csv` a partir do arquivo original não está versionada.

## Melhorias futuras

- Registrar o link e a licença do dataset no Kaggle e documentar o dicionário de dados.
- Versionar a etapa de geração de `dados_limpos.csv`.
- Aplicar validação cruzada e ajuste de hiperparâmetros.
- Avaliar outros algoritmos e comparar métricas por grupo (análise de equidade).
- Fixar versões das dependências no `requirements.txt`.

## Autor e licença

**Manuel Ntanfumu** — [github.com/ntanfumu](https://github.com/ntanfumu)

Licença: ainda não definida.
