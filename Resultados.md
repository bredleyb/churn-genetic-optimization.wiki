# Resultados

Os dois modelos foram ajustados nos **5.634 registros de desenvolvimento** e avaliados uma única vez no mesmo
**conjunto de teste de 1.409 registros** (374 cancelamentos e 1.035 permanências), com o limiar padrão de 0,5.

```powershell
python -m scripts.compare_models
```

## Métricas no teste

| Métrica | Referência (19 características) | Seleção genética (9 características) | Diferença |
|---|---:|---:|---:|
| **F1-score** | **0,6040** | 0,5869 | −0,0172 |
| Precisão | 0,6572 | 0,6463 | −0,0109 |
| Revocação | 0,5588 | 0,5374 | −0,0214 |
| Acurácia | 0,8055 | 0,7991 | −0,0064 |
| ROC-AUC | 0,8419 | 0,8401 | −0,0018 |

## Matrizes de confusão

| | Referência | Seleção genética |
|---|---:|---:|
| Verdadeiros negativos (ficou, previsto ficar) | 926 | 925 |
| Falsos positivos (ficou, previsto cancelar) | 109 | 110 |
| **Falsos negativos (cancelou, previsto ficar)** | **165** | **173** |
| Verdadeiros positivos (cancelou, previsto cancelar) | 209 | 201 |

Os **falsos negativos** são o erro mais caro no contexto de churn: clientes que iam cancelar e não foram sinalizados para
uma ação de retenção. O modelo reduzido deixou passar **8 cancelamentos a mais** que a referência e gerou 1 falso positivo a mais.

## Discussão

**A seleção genética reduziu as características pela metade com pouca perda.** A ROC-AUC quase não mudou (−0,0018),
o que indica que a capacidade de ordenar clientes por risco foi preservada. As perdas maiores aparecem no limiar fixo,
principalmente na revocação.

**A vantagem da validação não se repetiu no teste.** Na validação cruzada, o subconjunto genético teve F1 maior que o da
referência (0,6059 contra 0,5952). No teste, ficou abaixo. Ao avaliar 121 subconjuntos nas mesmas partições, a busca pode
escolher combinações que se ajustam às particularidades dessas partições, um tipo de sobreajuste à validação. É por isso
que o conjunto de teste ficou isolado até o fim.

**A escolha entre os modelos é um compromisso.** O modelo com 9 características exige coletar menos dados por cliente e é
mais fácil de interpretar. O modelo completo identifica um pouco mais de cancelamentos. A escolha depende do custo de obter
cada variável e do custo de não reter um cliente que ia cancelar.

## Reprodutibilidade

Todos os passos usam semente 42: a divisão, as partições e o algoritmo genético. Com o mesmo CSV e as versões do
`requirements.txt`, os números acima devem se repetir. Só o tempo de execução depende da máquina. O relatório completo
está em [docs/resultados_experimentais.md](https://github.com/bredleyb/churn-genetic-optimization/blob/main/docs/resultados_experimentais.md),
e o que estes números **não** permitem concluir está em [Limitações](Limitacoes).
