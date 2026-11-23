# Limitações

## Do experimento

- **Uma divisão e uma execução.** Os resultados vêm de uma única divisão treino/teste e de uma única execução da busca
  genética (semente 42). Com outras sementes, o subconjunto escolhido e a diferença de F1 podem mudar. Uma avaliação mais
  robusta repetiria o experimento com várias sementes ou com validação cruzada aninhada.
- **Sobreajuste à validação.** A busca avaliou 121 subconjuntos nas mesmas partições. A vantagem que o subconjunto teve
  na validação (F1 0,6059 contra 0,5952) não se confirmou no teste. Veja [Resultados](Resultados#discussão).
- **Um único classificador e um único limiar.** Só a regressão logística com limiar 0,5 foi avaliada. Outro limiar mudaria o
  equilíbrio entre precisão e revocação, e outro classificador poderia preferir outro subconjunto.
- **Busca curta.** Foram 24 indivíduos e 15 gerações, uma pequena fração dos ≈ 524 mil subconjuntos possíveis.

## Da interpretação

- **Associação não é causa.** O fato de o contrato mensal ou a fibra óptica estarem associados a mais cancelamentos não
  significa que eles causem o cancelamento.
- **Base específica.** Os dados vêm de uma única operadora fictícia, baseada em dados de exemplo da IBM. Os resultados não
  se transferem automaticamente para outras empresas ou setores.
- **Probabilidades individuais** são estimativas do modelo, não garantias sobre um cliente.

## De representatividade dos dados

A coluna `gender` do dataset tem apenas `Male` e `Female`, exibidas como Masculino e Feminino. Essa divisão binária vem do
esquema do dataset e **não representa todas as identidades de gênero**. Também não é possível avaliar a qualidade ou a
equidade das previsões para grupos que não estão nos dados.

A aplicação mantém só essas duas categorias para que o experimento seja reprodutível, sem criar categorias que não existiram
no treinamento. O modelo de referência usa `gender`. O algoritmo genético não incluiu `gender` no subconjunto final, mas isso
não elimina a limitação dos dados usados para treinar e avaliar os dois modelos.

Mais detalhes:
- [Nota metodológica de representatividade](https://github.com/bredleyb/churn-genetic-optimization/blob/main/docs/artigo/nota-representatividade.md)
- [Texto do slide de limitações](https://github.com/bredleyb/churn-genetic-optimization/blob/main/docs/apresentacao/limites-dos-dados.md)
