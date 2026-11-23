# Seleção de características com algoritmo genético para previsão de churn

Esta wiki documenta um estudo que verifica se um **algoritmo genético** consegue reduzir as variáveis de entrada de uma
**regressão logística** que prevê o cancelamento de clientes (*customer churn*) sem perder poder preditivo.
Os dados vêm de uma operadora de telecomunicações fictícia: o conjunto público *Telco Customer Churn*, com 7.043 clientes.

Projeto de Aprendizagem de Máquina de **Bredley Bauer**, **Gabriel Coelho** e **Gustavo Haiduk Pereira**.

## Pergunta do estudo

> Um subconjunto de características escolhido por algoritmo genético mantém o desempenho da regressão logística que usa todas as 19 características?

## Resposta curta

**Quase.** O algoritmo genético reduziu as características de **19 para 9 (−52,6%)**. No conjunto de teste, o F1-score caiu
de **0,6040 para 0,5869** (−0,017) e a ROC-AUC ficou praticamente igual (0,8419 → 0,8401). O modelo menor é mais simples
de alimentar, mas deixa de identificar alguns cancelamentos a mais. Detalhes em [Resultados](Resultados).

## Por onde começar

| Quero… | Página |
|---|---|
| Rodar o projeto na minha máquina | [Instalação e uso](Instalacao-e-Uso) |
| Entender os dados e o pré-processamento | [Dados](Dados) |
| Entender como o algoritmo genético funciona | [Algoritmo genético](Algoritmo-Genetico) |
| Ver as métricas e a discussão | [Resultados](Resultados) |
| Prever o churn de um cliente novo | [Previsão de clientes](Previsao-de-Clientes) |
| Usar o painel interativo | [Dashboard](Dashboard) |
| Rodar ou entender os testes automatizados | [Testes](Testes) |
| Saber o que os resultados **não** dizem | [Limitações](Limitacoes) |

## Visão geral do experimento

```
CSV Telco (7.043 clientes, 19 características)
  └─ divisão estratificada 80/20 (seed 42)
       ├─ desenvolvimento (5.634)
       │    ├─ referência: regressão logística com as 19 características
       │    └─ algoritmo genético: busca o melhor subconjunto (validação cruzada, 3 partições)
       └─ teste (1.409): avaliação final dos dois modelos, usado uma única vez
```

Os dois modelos usam o mesmo classificador (regressão logística) e o mesmo pré-processamento. A única diferença entre eles
é o conjunto de características de entrada.

## Material complementar

- [Artigo acadêmico (PDF, padrão SBC)](https://github.com/bredleyb/churn-genetic-optimization/blob/main/docs/artigo/artigo-n3.pdf)
- [Código-fonte](https://github.com/bredleyb/churn-genetic-optimization)
