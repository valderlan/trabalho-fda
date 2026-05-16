# Trabalho 1 - Fundamentos de Analise de Dados (2026-1)

Projeto de regressao linear com decomposicao QR, com extensoes de engenharia de atributos, limpeza de dados, transformacao logaritmica e comparacao com k-NN Regressor.

## Tema

Regressao linear no dataset Diamonds, com foco em prever o preco a partir de caracteristicas fisicas e de qualidade.

## Arquivos do projeto

- [trabalho01.ipynb](trabalho01.ipynb): notebook principal com todo o desenvolvimento.
- [trabalho_2026-1.pdf](trabalho_2026-1.pdf): enunciado do trabalho.
- [pyproject.toml](pyproject.toml): configuracao de dependencias do projeto.

## Dataset utilizado

- Fonte: dataset `diamonds` do Seaborn.
- Dimensoes observadas no notebook: 53.940 amostras e 10 colunas.

## Objetivo

Implementar o fluxo de regressao solicitado no enunciado:

1. leitura e exploracao dos dados;
2. codificacao de variaveis categoricas;
3. criacao de matriz de atributos e vetor alvo;
4. divisao treino/teste (70/30);
5. adicao da coluna de 1s;
6. calculo de posto e remocao de colunas linearmente dependentes, se necessario;
7. decomposicao QR reduzida;
8. solucao de sistema triangular superior para obter coeficientes;
9. predicao;
10. calculo de RMSE;
11. grafico real x estimado com proporcao quadrada e linha a 45 graus.

## Metodologia aplicada

### 1) Modelo base (regressao linear por QR)

- One-hot encoding para `cut`, `color` e `clarity`.
- Separacao de `X` e `y` (`price`).
- Split 70/30 com `random_state=42`.
- Inclusao manual de bias (coluna de 1s).
- Verificacao de posto:
	- `Posto de X_train: 24 | Colunas: 24`
	- `Posto de X_test: 24 | Colunas: 24`
	- conclusao: posto completo, sem necessidade de remover colunas L.D.
- Decomposicao QR reduzida em `X_train`.
- Solucao de `R x = Q^T b` via sistema triangular superior.
- RMSE de teste obtido: **US$ 1115.69**.

### 2) Melhoria do modelo

- Engenharia de atributo: `carat_squared`.
- Limpeza de outliers em `price` com IQR:
	- amostras antes: 53.940
	- amostras depois: 50.400
- Transformacao do alvo: `y_log = log(price)`.
- Mesmo fluxo QR para ajuste.
- Predicoes revertidas para escala real com `exp`.
- Verificacao de posto no conjunto limpo:
	- `Posto de X_train: 25 | Colunas: 25`
	- conclusao: posto completo.
- RMSE de teste (escala real): **US$ 547.12**.

### 3) Comparacao com k-NN Regressor

- Padronizacao de atributos (`StandardScaler`).
- Treino de `KNeighborsRegressor(n_neighbors=5)` no conjunto limpo/log.
- Predicao revertida para escala real.
- RMSE k-NN: **US$ 540.95**.

## Resumo dos resultados

- Regressao base (QR, sem limpeza): **US$ 1115.69**
- Regressao aprimorada (QR + log + IQR): **US$ 547.12**
- k-NN Regressor (5 vizinhos): **US$ 540.95**

As tecnicas de limpeza e transformacao reduziram substancialmente o erro da regressao linear; o k-NN teve desempenho levemente melhor neste experimento.

