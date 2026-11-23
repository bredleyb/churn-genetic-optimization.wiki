# Previsão de clientes

O script `predict` recebe um cliente em JSON, valida as 19 características e devolve a previsão (**cancelamento** ou
**permanência**) com a probabilidade estimada de cancelamento.

## Pré-requisito

Os modelos treinados precisam existir em `results/`:

```powershell
python -m scripts.compare_models
```

## Uso

```powershell
python -m scripts.predict --cliente examples/cliente_exemplo.json                     # os dois modelos
python -m scripts.predict --cliente examples/cliente_exemplo.json --modelo genetico   # só a seleção genética
python -m scripts.predict --cliente examples/cliente_exemplo.json --modelo baseline   # só a referência
```

## Perfis de exemplo

| Perfil | Descrição resumida | Referência | Seleção genética | Previsão |
|---|---|---:|---:|---|
| `cliente_exemplo.json` | 3 meses, contrato mensal, fibra, cheque eletrônico, sem serviços de proteção | 82,04% | 76,66% | **Cancelamento** |
| `cliente_exemplo_2.json` | Cliente de baixo risco | 0,37% | 0,71% | **Permanência** |

Os perfis são fictícios. Os percentuais são estimativas do modelo para aquele perfil, não uma garantia sobre um cliente real.

## Formato do JSON

O arquivo deve ter **exatamente** as 19 características, sem `customerID` e sem `Churn`:

```json
{
  "gender": "Female",
  "SeniorCitizen": 0,
  "Partner": "No",
  "Dependents": "No",
  "tenure": 3,
  "PhoneService": "Yes",
  "MultipleLines": "Yes",
  "InternetService": "Fiber optic",
  "OnlineSecurity": "No",
  "OnlineBackup": "No",
  "DeviceProtection": "No",
  "TechSupport": "No",
  "StreamingTV": "Yes",
  "StreamingMovies": "Yes",
  "Contract": "Month-to-month",
  "PaperlessBilling": "Yes",
  "PaymentMethod": "Electronic check",
  "MonthlyCharges": 95.5,
  "TotalCharges": 286.5
}
```

## Regras de validação

| Regra | Exemplo de erro |
|---|---|
| Nenhuma característica pode faltar nem sobrar | `Características ausentes: tenure` |
| Categorias devem usar os valores originais do dataset (em inglês) | `Valor inválido para Contract: 'Mensal'` |
| `SeniorCitizen` aceita `0` ou `1` | |
| `tenure` deve ser um inteiro não negativo (meses) | `tenure deve representar uma quantidade inteira de meses.` |
| `MonthlyCharges` e `TotalCharges` devem ser números não negativos | |
| `TotalCharges` aceita `null`, preenchido pela imputação do modelo | |
| Sem telefone (`PhoneService = No`), `MultipleLines` deve ser `No phone service` | |
| Sem internet (`InternetService = No`), os 6 serviços de internet devem ser `No internet service` | |

Os valores aceitos para cada categoria estão na tabela de [Dados](Dados#as-19-características).

> **Segurança:** carregue apenas arquivos `.joblib` gerados pelo próprio projeto. O formato pode executar código ao ser aberto.
