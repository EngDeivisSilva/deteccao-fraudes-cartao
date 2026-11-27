# Detecção de Fraudes em Cartões de Crédito

<img src="./Imagem01.png" alt="Capa — Detecção de Fraudes em Cartões de Crédito" width="1004" height="565">

## Sobre o projeto

Projeto de Machine Learning desenvolvido em Python para identificar transações fraudulentas em cartões de crédito, utilizando uma base de dados pública com forte desbalanceamento entre as classes.

O trabalho explora técnicas de análise de dados, preparação de variáveis, treinamento de modelos de classificação e avaliação de desempenho, com foco na identificação de transações fraudulentas.

## Objetivo

Desenvolver e comparar modelos de classificação capazes de identificar operações fraudulentas, avaliando o equilíbrio entre a detecção de fraudes e a ocorrência de falsos positivos.

## Base de dados

Foi utilizada uma base pública de transações com cartão de crédito, disponibilizada pelo TensorFlow.

**Fonte:** [Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

A base é carregada diretamente pela URL no notebook, sem necessidade de armazenar o arquivo CSV no repositório.

**Características da base:**
- 284.807 transações;
- 31 colunas, sendo 30 variáveis explicativas e uma variável-alvo (`Class`);
- 284.315 transações legítimas;
- 492 transações fraudulentas;
- Aproximadamente 0,17% de operações fraudulentas.

A distribuição demonstra um forte desbalanceamento entre as classes, tornando a avaliação dos modelos um aspecto fundamental do projeto.

## Tecnologias e bibliotecas

- **Python:** linguagem utilizada no desenvolvimento.
- **Pandas e NumPy:** manipulação e preparação dos dados.
- **Matplotlib e Seaborn:** visualização e análise exploratória.
- **Scikit-learn:** pré-processamento, treinamento e avaliação dos modelos.
- **XGBoost:** implementação do algoritmo de classificação baseado em boosting.

## Metodologia

O desenvolvimento foi organizado nas seguintes etapas:

1. **Análise exploratória:** inspeção da estrutura, distribuição das classes e identificação de valores ausentes.
2. **Preparação dos dados:** transformação da variável `Amount`, separação entre variáveis preditoras e variável-alvo e divisão dos conjuntos de dados.
3. **Regressão Logística:** treinamento de um modelo baseline com padronização das variáveis.
4. **Balanceamento de classes:** aplicação de `class_weight="balanced"` para avaliar o impacto do desbalanceamento.
5. **Ajuste do threshold:** comparação de diferentes limiares de decisão para melhorar a identificação de fraudes.
6. **Validação:** seleção do limiar de decisão utilizando um conjunto específico de validação.
7. **XGBoost:** treinamento e avaliação de um segundo algoritmo de classificação.
8. **Comparação final:** análise dos resultados utilizando Precision, Recall e F1-score.

## Resultados

Os modelos foram avaliados no mesmo conjunto de teste, considerando três métricas principais:

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística — Baseline | 83,12% | 65,31% | 0,73 |
| Regressão Logística — Threshold 10% | 72,00% | 78,57% | 0,75 |
| XGBoost — Threshold 50% | **94,05%** | **80,61%** | **0,87** |

### Melhor resultado

O XGBoost apresentou o melhor desempenho entre as configurações avaliadas, com:

- **Precision:** 94,05%;
- **Recall:** 80,61%;
- **F1-score:** 0,87.

Na matriz de confusão, o modelo identificou corretamente 79 das 98 transações fraudulentas, registrando 5 falsos positivos.

## Conclusão

Os resultados demonstraram a importância de avaliar modelos de classificação por meio de métricas que considerem o desbalanceamento das classes.

O ajuste do threshold permitiu melhorar a capacidade de detecção da Regressão Logística, enquanto o XGBoost apresentou o melhor equilíbrio entre Precision e Recall neste experimento.

O projeto proporcionou a aplicação prática de conceitos de análise de dados e Machine Learning em um problema de classificação com aplicação no contexto financeiro.

## Possibilidades de evolução

- Otimização dos hiperparâmetros dos modelos;
- Aplicação de técnicas de interpretabilidade, como SHAP;
- Avaliação dos custos associados a falsos positivos e falsos negativos;
- Testes com outras estratégias de tratamento do desbalanceamento.

## Estrutura do projeto

```text
deteccao-fraudes-cartao/
│
├── deteccao_fraudes.ipynb
├── README.md
├── Imagem01.png
├── requirements.txt
└── .gitignore
```

**Observação:** o arquivo CSV não faz parte do repositório. Os dados são obtidos diretamente da fonte pública indicada na seção Base de dados.

## Autor

Projeto desenvolvido como estudo prático de análise de dados e Machine Learning.
