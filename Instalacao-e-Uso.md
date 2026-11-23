# Instalação e uso

## Requisitos

- **Python 3.10 ou superior**
- O arquivo CSV do *Telco Customer Churn* (não incluído no repositório)
- **Node.js**, apenas para os testes visuais com Playwright

Os comandos abaixo são para PowerShell no Windows e devem ser executados na raiz do repositório. No Linux e no macOS, ative o
ambiente com `source .venv/bin/activate`.

## 1. Clonar e instalar

```powershell
git clone https://github.com/bredleyb/churn-genetic-optimization.git
cd churn-genetic-optimization
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Dependências principais: `numpy`, `pandas`, `scikit-learn`, `joblib`, `streamlit` e `pytest`.

## 2. Obter os dados

1. Baixe o CSV em [Telco Customer Churn (Kaggle, blastchar)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
2. Salve o arquivo exatamente em `data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv`, criando a pasta `data/raw/` se ela não existir.

O CSV fica fora do Git. Todos os scripts procuram o arquivo nesse caminho por padrão.

## 3. Rodar o experimento

O caminho mais curto é um único comando, que treina, seleciona e avalia os dois modelos:

```powershell
python -m scripts.compare_models
```

Se quiser acompanhar cada etapa separadamente:

| Comando | O que faz | Gera em `results/` |
|---|---|---|
| `python -m scripts.analyze_data` | Análise exploratória: qualidade, classes e churn por contrato e por conexão | `analise_dados.json`, `analise_dados.md` |
| `python -m scripts.train_baseline` | Validação cruzada da regressão logística com as 19 características | `baseline_cv.json`, `baseline.joblib` |
| `python -m scripts.run_genetic` | Busca genética e treino com o subconjunto escolhido | `genetic_selection.json`, `genetic.joblib` |
| `python -m scripts.compare_models` | Treina os dois modelos e compara os dois no conjunto de teste | `comparacao_modelos.json`, `comparacao_modelos.md`, `*.joblib` |
| `python -m scripts.predict --cliente <arquivo.json>` | Previsão para um cliente novo | — |

Opções úteis:

```powershell
# outro caminho para o CSV ou outra pasta de saída
python -m scripts.analyze_data --data caminho/do/arquivo.csv --output outra-pasta

# teste rápido do algoritmo genético (alguns segundos)
python -m scripts.run_genetic --population 6 --generations 2
```

O experimento oficial usa os parâmetros padrão (24 indivíduos, 15 gerações). A busca completa leva cerca de 10 segundos,
dependendo da máquina.

## 4. Abrir o dashboard

```powershell
python -m streamlit run streamlit_app.py
```

O navegador abre o painel em `http://localhost:8501`. Veja [Dashboard](Dashboard).

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `CSV não encontrado: data/raw/...` | O CSV não foi baixado ou está com outro nome ou em outra pasta | Confira o caminho e o nome do arquivo no passo 2 |
| `Activate.ps1 cannot be loaded` | A política de execução do PowerShell bloqueia scripts | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `scripts.predict` não encontra os modelos | Os arquivos `.joblib` ainda não foram gerados | Rode antes `python -m scripts.compare_models` |
| Resultados um pouco diferentes dos publicados | Versões diferentes do scikit-learn ou do NumPy | Use as versões do `requirements.txt` |
