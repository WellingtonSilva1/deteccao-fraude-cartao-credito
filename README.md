# Detecção de fraude em cartão de crédito

Projeto de classificação para identificar transações fraudulentas. Notebook: [`deteccao_fraude.ipynb`](deteccao_fraude.ipynb).

Base: [creditcard.csv](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv), lida direto pelo link (não está no repositório).

## O problema
São 284.807 transações e apenas 492 fraudes (0,17%). Um modelo que sempre responde "normal" tem 99,83% de acurácia e não encontra nenhuma fraude. Por isso a avaliação usa, para a classe de fraude:

- **Recall:** quantas das fraudes reais foram encontradas.
- **Precisão:** quantos dos alertas eram mesmo fraude.
- **F1:** equilíbrio entre os dois.
- **PR-AUC:** resume precisão e recall em vários limiares.

## Preparação dos dados
- Remoção de 1.081 linhas duplicadas.
- `np.log1p` no valor (`Amount_log`) e criação de `Hour` a partir de `Time`.
- Divisão estratificada: 60% treino, 20% validação, 20% teste.
- `StandardScaler` dentro do `Pipeline`, ajustado só no treino.
- Under e oversampling aplicados somente no treino.

## Comparação dos modelos (teste, limiar 0,5)

| Modelo | Recall | Precisão | F1 | PR-AUC |
|---|---|---|---|---|
| Regressão Logística | 0,589 | 0,836 | 0,691 | 0,694 |
| Regressão Logística balanced | 0,874 | 0,050 | 0,094 | 0,680 |
| Regressão Logística under | 0,863 | 0,026 | 0,050 | 0,323 |
| Regressão Logística over | 0,874 | 0,050 | 0,094 | 0,682 |
| Random Forest balanced | 0,747 | 0,845 | 0,793 | 0,793 |
| Random Forest under | 0,853 | 0,045 | 0,085 | 0,681 |
| Random Forest ajustado (GridSearch) | 0,832 | 0,120 | 0,210 | 0,670 |
| XGBoost | 0,695 | 0,971 | 0,810 | 0,821 |
| XGBoost com peso | 0,800 | 0,784 | 0,792 | 0,821 |
| XGBoost under | 0,863 | 0,032 | 0,061 | 0,570 |
| XGBoost over | 0,810 | 0,810 | 0,810 | 0,818 |

Maior recall não significa melhor modelo: as opções com recall perto de 0,87 geram quase só alarmes falsos. O mesmo aconteceu com o GridSearch guiado apenas por recall, que escolheu árvores rasas (`max_depth=4`) com precisão baixa.

## Modelo e limiar escolhidos
Regra, aplicada na **validação**: modelo com maior PR-AUC e, depois, o limiar com maior recall mantendo precisão mínima de 80% (meta adotada para o projeto).

Resultado: **XGBoost com peso, limiar 0,6**.

| Limiar (teste) | Recall | Precisão | F1 |
|---|---|---|---|
| 0,3 | 0,800 | 0,673 | 0,731 |
| 0,5 | 0,800 | 0,784 | 0,792 |
| **0,6** | **0,800** | **0,854** | **0,826** |

No teste, o modelo encontrou 76 das 95 fraudes, com 13 alarmes falsos. Baixar o limiar para 0,3 não encontrou nenhuma fraude a mais, só aumentou os alarmes falsos.

Na validação o recall foi 0,87 e no teste 0,80. Com poucas fraudes em cada conjunto, essa variação precisa ser considerada.

## O que o SHAP mostrou
- As variáveis de maior peso foram `V14`, `V4`, `V12`, `V11` e `V10`.
- Na fraude detectada analisada, `V14`, `V12` e `V10` foram os principais fatores a favor do alerta.
- Na fraude que passou, `V4` e `V14` puxaram a decisão para "normal", mesmo com `V10` apontando para fraude.

Como `V1` a `V28` vêm de PCA, não é possível traduzir essas variáveis em comportamentos de negócio.

## O que mudei em relação ao roteiro da Expert
- Removi duplicatas antes da divisão.
- Separei um conjunto de validação para escolher modelo e limiar sem usar o teste.
- Comparei undersampling e oversampling.
- Levei o Random Forest para o Pipeline com GridSearchCV.
- Escolhi o limiar 0,6 em vez de 0,3, pela regra acima.

## Limitações
A base cobre apenas dois dias, a divisão é aleatória (não temporal) e não há identificador de cartão para analisar o histórico de cada cliente.

## Como executar
Abra o notebook no Google Colab e use **Ambiente de execução > Executar tudo**.
