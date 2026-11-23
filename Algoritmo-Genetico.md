# Algoritmo genético

O algoritmo genético procura, entre os 2¹⁹ − 1 (≈ 524 mil) subconjuntos possíveis das 19 características, um que mantenha
o F1-score da regressão logística usando poucas variáveis. Implementação:
[src/genetic.py](https://github.com/bredleyb/churn-genetic-optimization/blob/main/src/genetic.py).

## Representação

Cada **indivíduo** é um **cromossomo binário de 19 bits**, com um bit por característica original, na ordem da tabela em [Dados](Dados).
Um bit `1` significa que a característica entra no modelo.

```
posição:   0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18
melhor:    0 1 0 0 1 0 1 1 0 1  0  0  0  0  1  1  1  0  1   → 9 características
```

Cromossomos sem nenhum bit ligado são proibidos. Se um aparecer, um bit aleatório é ligado.

## Função de aptidão

$$
\text{aptidão} = \overline{F1}_{CV} - \lambda \cdot \frac{k}{19}
$$

- $\overline{F1}_{CV}$: F1-score médio da regressão logística em **validação cruzada estratificada de 3 partições**, calculado só nos dados de desenvolvimento;
- $k$: número de características selecionadas;
- $\lambda = 0{,}02$: peso da penalização.

A penalização funciona como critério de desempate. Usar as 19 características custa no máximo 0,02 de aptidão, então um subconjunto
menor só vence se o F1 dele estiver próximo do F1 do conjunto completo. As partições da validação cruzada são fixas, para que
todos os candidatos sejam comparados nas mesmas divisões.

## Ciclo evolutivo

```
população inicial = [todas as 19 características] + 23 cromossomos aleatórios
para cada geração de 1 a 15:
    avaliar a aptidão de cada indivíduo (com cache de subconjuntos já vistos)
    registrar o melhor indivíduo encontrado até aqui
    nova população = o 1 melhor indivíduo (elitismo)
    enquanto a nova população tiver menos de 24 indivíduos:
        pai1, pai2 = torneio(3), torneio(3)
        filho1, filho2 = cruzamento de um ponto (p = 0,8)
        aplicar mutação a cada filho (p = 0,2) e adicioná-los
```

| Parâmetro | Valor | Observação |
|---|---:|---|
| População | 24 | inclui o cromossomo com todas as características, igual ao modelo de referência |
| Gerações | 15 | |
| Seleção | torneio de 3 | os 3 competidores são sorteados sem reposição |
| Cruzamento | um ponto, p = 0,8 | o ponto de corte é sorteado entre 1 e 18 |
| Mutação | p = 0,2 por indivíduo | no indivíduo mutado, cada bit é invertido com probabilidade 1/19 |
| Elitismo | 1 | o melhor indivíduo passa intacto para a próxima geração |
| Penalização λ | 0,02 | |
| Semente | 42 | a busca é reprodutível |

Como a população inicial já contém o conjunto completo, a busca nunca termina com uma aptidão pior que a dele.
O **cache** evita treinar de novo um subconjunto que já apareceu: foram 121 subconjuntos distintos avaliados nas 15 gerações.

## O que foi escolhido

```powershell
python -m scripts.run_genetic
```

As 9 características selecionadas foram `SeniorCitizen`, `tenure`, `MultipleLines`, `InternetService`, `OnlineBackup`,
`Contract`, `PaperlessBilling`, `PaymentMethod` e `TotalCharges`.

| | Valor |
|---|---:|
| F1 médio (CV) do subconjunto escolhido | 0,6059 |
| Aptidão após a penalização | 0,596442 |
| F1 médio (CV) da referência com 19 características | 0,5952 |
| Subconjuntos distintos avaliados | 121 |
| Tempo da busca | ≈ 9,7 s |

Ficaram de fora, entre outras, `gender`, `Partner`, `Dependents` e `MonthlyCharges`. O que acontece quando os dois modelos
chegam ao conjunto de teste está em [Resultados](Resultados).

## Configurar a busca

`run_genetic` e `compare_models` aceitam `--population`, `--generations`, `--seed`, `--data` e `--output`:

```powershell
python -m scripts.run_genetic --population 6 --generations 2   # teste rápido
python -m scripts.compare_models --seed 7                      # outra semente para a divisão e a busca
```

Os valores padrão estão em `GeneticConfig` ([src/genetic.py](https://github.com/bredleyb/churn-genetic-optimization/blob/main/src/genetic.py)),
que também valida combinações inválidas, como um torneio maior que a população.
