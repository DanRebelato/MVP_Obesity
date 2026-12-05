# MVP — Análise de Dados e Boas Práticas: obesidade e hábitos de vida

Análise exploratória e pré-processamento da base *Estimation of Obesity Levels Based On Eating Habits and Physical Condition* (UCI Machine Learning Repository, id 544).

## O que o trabalho faz

- Examina a qualidade da base (duplicatas, valores intermediários em escalas de questionário, valores extremos).
- Verifica se o rótulo `NObeyesdad` é coerente com o IMC calculado (H1) e como gênero, hábitos e histórico familiar se distribuem entre as classes (H2).
- Documenta três decisões de pré-processamento, com comparação de alternativas, e prepara treino e teste sem vazamento.
- Nenhum modelo é treinado.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `MVP_Obesidade.ipynb` | Notebook com todo o relatório |
| `ObesityDataSet_raw_and_data_sinthetic.csv` | Dados originais da UCI, sem alterações |

## Como executar

1. Abra `MVP_Obesidade.ipynb` no Google Colab.
2. Execute todas as células na ordem (Ambiente de execução > Executar tudo). Os dados são lidos pela URL raw do GitHub definida em `URL_DADOS`; não é preciso conta nem credencial.

## Dependências

pandas, numpy, matplotlib, scipy e scikit-learn, já presentes no Colab. As versões usadas aparecem na saída da seção 3 do notebook. A semente aleatória é fixa (`SEMENTE = 42`).

## Fonte e licença dos dados

Palechor, F. M.; De la Hoz Manotas, A. (2019). *Estimation of Obesity Levels Based On Eating Habits and Physical Condition*. UCI Machine Learning Repository. https://doi.org/10.24432/C5H31Z. Licença CC BY 4.0. Segundo a UCI, 77% dos registros são sintéticos (SMOTE) e 23% foram coletados por formulário web.
