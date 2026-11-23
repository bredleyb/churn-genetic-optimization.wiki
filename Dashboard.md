# Dashboard

O dashboard em Streamlit reúne a previsão para um cliente e todo o experimento em uma tela, pensada para apresentação em sala.

```powershell
python -m streamlit run streamlit_app.py
```

É preciso ter o CSV em `data/raw/`. Veja [Instalação e uso](Instalacao-e-Uso).

## Visual

- Paleta **preta, cinza e branca**. Verde e vermelho aparecem só nos estados **Permanência** e **Cancelamento**.
- Fontes grandes, legíveis em projetor. A fonte é a Familjen Grotesk, distribuída localmente sob a SIL Open Font License 1.1.
- A página não rola: os painéis ocupam a altura da janela e rolam internamente quando preciso.
- **Resolução prioritária: 1280 × 720.** A partir de 621 px de altura, todos os painéis aparecem na grade. No celular,
  a comparação fica visível e as abas **Análise / Execução** dão acesso ao resto.

## Painéis

| Painel | Conteúdo |
|---|---|
| **Cliente** | Formulário com as 19 características em abas (Perfil, Conta, Serviços, Extras) e o botão de cálculo |
| **Comparação** | Probabilidade de cancelamento do cliente segundo os dois modelos |
| **Gráfico** | Melhor F1 em validação cruzada a cada geração (eixo começando em zero) |
| **Características e teste** | O cromossomo de 19 bits, o F1 de teste dos dois modelos, ΔF1 e a taxa de redução |
| **Monitor** | Eventos reais do algoritmo genético, com os mais recentes primeiro, e o botão **Baixar log** |

## Painel Cliente

- **Perfis:** botões circulares numerados. Os perfis **1 e 2** são os exemplos originais e não podem ser excluídos.
  O botão **+** cria até o perfil 5, copiando os valores atuais.
- **Restaurar** devolve o perfil aos valores originais e fica escurecido quando não há alterações.
  **Excluir** remove os perfis 3 a 5; os perfis seguintes são renumerados sem perder dados.
- **Tempo de contrato:** um campo numérico com a unidade fixa ("mês" ou "meses"), aceitando de 0 a 999.
- Os serviços dependentes são sincronizados: sem internet, os seis serviços de internet passam automaticamente para
  "sem serviço de internet".

## Botão de cálculo

| Estado | Texto |
|---|---|
| Antes da primeira execução | **Calcular previsão** |
| Durante a execução | **Calculando. → Calculando.. → Calculando...** (cinza, desabilitado) |
| Depois da execução | **Recalcular previsão** |

O botão executa **o experimento inteiro** com a configuração original: divisão, validação da referência, algoritmo genético
(24 × 15), treino, avaliação no teste e previsão. Os modelos salvos em `results/` não são sobrescritos. Durante o cálculo, o
painel Cliente fica bloqueado. Se os dados do cliente forem alterados depois, o estado muda para **Dados alterados** e as
probabilidades antigas ficam ocultas até o próximo cálculo.
