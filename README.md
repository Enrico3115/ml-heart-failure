# Heart Failure Prediction — Classificação com Machine Learning

Projeto de Machine Learning voltado para **classificação binária** de risco de doença/insuficiência cardíaca (`HeartDisease`) a partir de indicadores clínicos e demográficos de pacientes, utilizando o conjunto de dados [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) disponibilizado no Kaggle.

> **Aviso:** Este projeto tem finalidade estritamente educacional e de estudo em Ciência de Dados, não devendo ser utilizado para diagnóstico ou tomada de decisão médica.

## Sobre o Dataset

- **Fonte:** [Kaggle — Heart Failure Prediction Dataset (`fedesoriano/heart-failure-prediction`)](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- **Origem dos dados:** Combinação de 5 bases públicas de doenças cardíacas (*Cleveland*, *Hungarian*, *Switzerland*, *Long Beach VA* e *Stalog*), sem duplicatas.
- **Dimensões:** 918 registros e 12 colunas (11 variáveis preditoras e 1 variável alvo).

### Dicionário de Variáveis

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `Age` | Numérica | Idade do paciente (em anos). |
| `Sex` | Categórica | Sexo do paciente (`M`: Masculino, `F`: Feminino). |
| `ChestPainType` | Categórica | Tipo de dor no peito (`TA`: Angina Típica, `ATA`: Angina Atípica, `NAP`: Dor Não-Anginosa, `ASY`: Assintomático). |
| `RestingBP` | Numérica | Pressão arterial em repouso (mm Hg). |
| `Cholesterol` | Numérica | Colesterol sérico (mg/dl). |
| `FastingBS` | Binária | Glicemia em jejum (`1`: > 120 mg/dl; `0`: caso contrário). |
| `RestingECG` | Categórica | Resultado do eletrocardiograma em repouso (`Normal`, `ST`: anormalidade de onda ST-T, `LVH`: hipertrofia ventricular esquerda). |
| `MaxHR` | Numérica | Frequência cardíaca máxima atingida (entre 60 e 202). |
| `ExerciseAngina` | Categórica | Angina induzida por exercício (`Y`: Sim, `N`: Não). |
| `Oldpeak` | Numérica | Depressão do segmento ST induzida por exercício em relação ao repouso. |
| `ST_Slope` | Categórica | Inclinação do segmento ST no pico do exercício (`Up`: ascendente, `Flat`: plano, `Down`: descendente). |
| `HeartDisease` *(alvo)* | Binária | Classe alvo indicando presença de doença cardíaca (`1`: doença cardíaca, `0`: normal). |

## Estrutura do Projeto

```text
ml-heart-failure/
├── data/                               # Dataset baixado do Kaggle (ignorado pelo Git)
├── models/                             # Modelos treinados serializados (.joblib, ignorado pelo Git)
├── notebooks/
│   └── heart_failure_prediction.ipynb  # EDA, pré-processamento, treinamento e avaliação
├── src/
│   ├── __init__.py
│   └── download_data.py                # Autenticação e download automático via API do Kaggle
├── .gitignore
├── README.md
└── requirements.txt
```

## Configuração do Ambiente

### 1. Criar e ativar o ambiente virtual

```bash
python -m venv venv
```

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 2. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 3. Configurar credenciais da API do Kaggle

O carregamento dos dados utiliza `python-dotenv` e a API oficial do Kaggle em `src/download_data.py`.

1. Acesse sua conta no Kaggle, vá em **Settings → API** e gere um token de acesso.
2. Crie um arquivo `.env` na raiz do projeto (este arquivo já está listado no `.gitignore` para não expor credenciais):

```env
KAGGLE_API_TOKEN=seu_token_do_kaggle_aqui
```

> Caso utilize o formato legado de credenciais do Kaggle, configure `KAGGLE_USERNAME` e `KAGGLE_KEY` no arquivo `.env`.

## Como Executar

1. Com o ambiente virtual ativado, inicie o JupyterLab (ou abra o notebook diretamente no VS Code selecionando o kernel `venv`):

```bash
jupyter lab
```

2. Abra o arquivo `notebooks/heart_failure_prediction.ipynb` e execute as células em ordem.
3. A função `fetch_and_load_data` (em `src/download_data.py`) autentica na API do Kaggle, realiza o download de `heart.csv` para a pasta `data/` e retorna o `DataFrame` pronto para análise.

## Etapas do Fluxo de Machine Learning

1. **Aquisição de Dados:** Download automatizado do dataset via Kaggle API.
2. **Análise Exploratória (EDA):** Inspeção de distribuições, valores ausentes ou inconsistentes (como zeros em `Cholesterol` e `RestingBP`), correlações e balanceamento da classe alvo.
3. **Pré-processamento:** Separação estratificada entre treino e teste, tratamento de inconsistências, codificação de variáveis categóricas e escalonamento de variáveis numéricas em pipelines do `scikit-learn`.
4. **Modelagem e Comparação:** Treinamento e validação cruzada de algoritmos de classificação (como Regressão Logística, Random Forest, Gradient Boosting, SVM e KNN).
5. **Avaliação e Ajuste Fino:** Otimização de hiperparâmetros e análise de métricas adequadas ao domínio clínico, com foco em **Recall** (minimização de falsos negativos), **Precision**, **F1-Score**, **ROC-AUC** e **Matriz de Confusão**.
6. **Exportação do Modelo:** Salvamento do pipeline treinado em `models/` com `joblib`.

## Principais Bibliotecas

- **Aquisição e configuração:** `kaggle`, `python-dotenv`
- **Manipulação e análise numérica:** `pandas`, `numpy`, `scipy`
- **Visualização:** `matplotlib`, `seaborn`
- **Machine Learning e serialização:** `scikit-learn`, `joblib`
- **Ambiente interativo:** `jupyterlab`, `notebook`, `ipykernel`
