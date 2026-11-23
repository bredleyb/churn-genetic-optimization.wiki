# Testes

O projeto tem duas suítes: **pytest**, para o código Python e a lógica da aplicação, e **Playwright**, para o dashboard
rodando num navegador real.

## pytest

```powershell
python -m pytest -q                # todos
python -m pytest -q tests/client   # só o painel Cliente
```

| Arquivo | Cobre |
|---|---|
| `test_data.py` | Leitura do CSV, esquema, rótulos, valores numéricos inválidos e IDs duplicados |
| `test_preprocessing.py` | `ColumnTransformer`: imputação, one-hot, padronização, subconjuntos |
| `test_model.py` | Pipeline da regressão logística e validação cruzada |
| `test_genetic.py` | Operadores, validação da configuração, cromossomo não vazio, reprodutibilidade |
| `test_genetic_monitor.py` | Eventos emitidos para o monitor do dashboard |
| `test_evaluation.py` | Métricas de teste, matriz de confusão e relatórios gerados por `compare_models` |
| `test_prediction.py` | Validação do JSON de cliente e previsão |
| `test_analysis.py` | Indicadores da análise exploratória |
| `test_ui_data.py` | Dados preparados para os painéis |
| `test_visual_package.py` | Empacotamento das evidências visuais |
| `client/` | Contratos dos 19 campos, perfis 1–5, restauração, exclusão, campo de meses e ciclo do botão de cálculo |

## Playwright (testes visuais)

Exigem Node.js.

```powershell
npm install
npx playwright install chromium
npm run test:visual          # sobe o Streamlit na porta 8517 e roda os testes
npm run test:visual:report   # abre o relatório HTML
npm run test:visual:package  # gera de novo o ZIP de evidências sem rodar os testes
```

O que é verificado:

- **Geometria e tipografia:** alinhamentos (±2 px), alturas dos campos, botões do mesmo tamanho, fontes e cores lidas do estilo computado;
- **Interação:** foco, teclado, criação, restauração e exclusão de perfis, campo de meses;
- **Rolagem e sombras** do formulário;
- **Responsividade** em seis resoluções: 1440×900, 1366×768, 1280×720, 1024×768, 768×900 e 390×900;
- **E2E (`CL-B03`):** executa o algoritmo de verdade pelo botão de cálculo.

Cada cenário anexa capturas `CL-*` ao relatório. Cada rodada gera `results/testes-visuais-para-revisao.zip`, mesmo quando
algum teste falha. Os critérios dependem de asserções, não de snapshots aceitos automaticamente.

> O teste `CL-B03` precisa do CSV original. Sem ele, o teste é marcado como *skipped* e a validação de ponta a ponta fica pendente.

A matriz completa de requisitos (IDs `CL-U*` e `CL-B*`) e os critérios de aceite estão em
[docs/roteiro_testes_cliente.md](https://github.com/bredleyb/churn-genetic-optimization/blob/main/docs/roteiro_testes_cliente.md).
