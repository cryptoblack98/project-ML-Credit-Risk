# ML Credit Risk Analysis

- Modelo de Machine Learning para prever a probabilidade de inadimplência utilizando a base de dados **Give Me Some Credit** do Kaggle.


## Objetivo

- Construir e avaliar um modelo capaz de identificar clientes com risco de inadimplência nos próximos dois anos, com base em variáveis de comportamento financeiro.


## Resultados

| Modelo                              | Recall Classe 1 | ROC-AUC | Acurácia |
|-------------------------------------|----------------|---------|----------|
| Random Forest (base)                | 18%            | 0.84    | 94%      |
| Regressão Logística (final)         | 66%            | 0.80    | 78%      |
| Regressão Logística + Threshold 0.45| 75%            | 0.80    | 67%      |

**Modelo final:** Regressão Logística com Pipeline (StandardScaler + class_weight='balanced')  
**Threshold selecionado:** 0.45 — melhor equilíbrio entre detectar inadimplentes e não bloquear clientes adimplentes.


## Estrutura do Projeto


project-credit-risk/
│
├── data/
│   ├── raw/
│   │   └── cs-training.csv
│   └── processed/
│       └── cs-training-clean.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore


## Pipeline


Data Loading → Data Understanding → Data Cleaning → EDA → Feature Preparation → Modeling → Evaluation


## Principais Conclusões

- O dataset apresenta forte desbalanceamento: 93,3% adimplentes e 6,6% inadimplentes
- As variáveis mais relevantes para prever inadimplência foram: histórico de atrasos, utilização de crédito rotativo e renda mensal
- O ajuste de threshold foi essencial para aumentar o recall da classe minoritária de 18% para 75%
- O ROC-AUC de 0.80 confirma boa capacidade de separação entre as classes


## Tecnologias

- Python 3.12
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- JupyterLab


## Como Reproduzir


# Crie e ative o ambiente virtual
python -m venv venv
venv\Scripts\activate  # Windows

# Instale as dependências
pip install -r requirements.txt

# Abra o notebook
jupyter lab notebooks/analysis.ipynb


## Dataset

- **Fonte:** [Give Me Some Credit — Kaggle](https://www.kaggle.com/c/GiveMeSomeCredit)
- **Tamanho:** 150.000 linhas | 10 features | 1 variável alvo