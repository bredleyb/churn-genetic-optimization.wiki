# Dados

## Fonte

O projeto usa o [Telco Customer Churn (Kaggle, blastchar)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn),
baseado em dados de exemplo da IBM. São **7.043 clientes** e **21 colunas**:

- `customerID`: identificador, descartado;
- `Churn`: resposta (`Yes` = cancelou), que é a **classe positiva**;
- **19 características candidatas**, listadas abaixo.

## As 19 características

A ordem da tabela é a mesma dos genes do cromossomo (posição 0 a 18). Veja [Algoritmo genético](Algoritmo-Genetico).

| # | Característica | Tipo | Valores |
|---:|---|---|---|
| 0 | `gender` | categórica | `Female`, `Male` |
| 1 | `SeniorCitizen` | categórica | `0`, `1` |
| 2 | `Partner` | categórica | `No`, `Yes` |
| 3 | `Dependents` | categórica | `No`, `Yes` |
| 4 | `tenure` | numérica | meses de contrato (0–72 na base) |
| 5 | `PhoneService` | categórica | `No`, `Yes` |
| 6 | `MultipleLines` | categórica | `No`, `Yes`, `No phone service` |
| 7 | `InternetService` | categórica | `DSL`, `Fiber optic`, `No` |
| 8 | `OnlineSecurity` | categórica | `No`, `Yes`, `No internet service` |
| 9 | `OnlineBackup` | categórica | `No`, `Yes`, `No internet service` |
| 10 | `DeviceProtection` | categórica | `No`, `Yes`, `No internet service` |
| 11 | `TechSupport` | categórica | `No`, `Yes`, `No internet service` |
| 12 | `StreamingTV` | categórica | `No`, `Yes`, `No internet service` |
| 13 | `StreamingMovies` | categórica | `No`, `Yes`, `No internet service` |
| 14 | `Contract` | categórica | `Month-to-month`, `One year`, `Two year` |
| 15 | `PaperlessBilling` | categórica | `No`, `Yes` |
| 16 | `PaymentMethod` | categórica | `Electronic check`, `Mailed check`, `Bank transfer (automatic)`, `Credit card (automatic)` |
| 17 | `MonthlyCharges` | numérica | valor mensal (18,25–118,75) |
| 18 | `TotalCharges` | numérica | valor acumulado (18,80–8.684,80) |

## Análise exploratória

| Indicador | Resultado |
|---|---:|
| Cancelaram (`Yes`) | **1.869 (26,54%)** |
| Permaneceram (`No`) | 5.174 (73,46%) |
| Identificadores ou linhas duplicadas | 0 |
| Valores ausentes em `TotalCharges` | 11, todos com `tenure = 0` |

A classe positiva é minoritária (cerca de 1 em cada 4 clientes). Por isso a avaliação usa **F1-score**, precisão e revocação
em vez de depender só da acurácia: um modelo que dissesse "ninguém cancela" já acertaria 73% dos casos.

**Taxa de cancelamento por grupo**

| Contrato | Taxa | | Internet | Taxa |
|---|---:|---|---|---:|
| Mensal | **42,71%** | | Fibra óptica | **41,89%** |
| Anual | 11,27% | | DSL | 18,96% |
| Bienal | 2,83% | | Sem internet | 7,40% |

Essas diferenças são associações observadas na base, não relações de causa e efeito.

Para reproduzir: `python -m scripts.analyze_data`. Os números completos estão em
[docs/analise_exploratoria.md](https://github.com/bredleyb/churn-genetic-optimization/blob/main/docs/analise_exploratoria.md).

## Preparação e pré-processamento

| Etapa | Como | Por quê |
|---|---|---|
| Resposta | `Churn`: `Yes → 1`, `No → 0` | Define o cancelamento como classe positiva |
| `TotalCharges` | Convertida para número, sem apagar os 11 vazios | Um valor em branco não é cobrança zero; os registros são preservados para imputação |
| `SeniorCitizen` | Tratada como categórica | 0 e 1 são categorias, não uma grandeza |
| Divisão | 80% desenvolvimento / 20% teste, estratificada, `random_state=42` | Reserva um teste independente com a mesma proporção de churn |
| Numéricas (3) | Imputação pela **mediana** e depois **padronização** | Prepara as escalas para a regressão logística |
| Categóricas (16) | Imputação pela **moda** e depois **one-hot** (ignora categorias desconhecidas) | Converte categorias em colunas binárias |

O pré-processamento é um `ColumnTransformer` dentro de um `Pipeline` do scikit-learn ([src/preprocessing.py](https://github.com/bredleyb/churn-genetic-optimization/blob/main/src/preprocessing.py)).
Por isso ele é **ajustado de novo dentro de cada partição de treino** da validação cruzada: medianas, modas e médias nunca
"veem" os dados de validação ou de teste. Isso evita vazamento de dados (*data leakage*).

A seleção genética escolhe **características originais**, antes do one-hot. Quando uma característica categórica é
selecionada, todas as colunas one-hot dela entram juntas.
