# Análise Financeira com Python — Rocketseat

ClearBank — desafio final do módulo de Fundamentos de Python para Análise de Dados (Rocketseat).

Desafio final do módulo de Fundamentos de Python para Análise de Dados. O notebook lê e valida um arquivo CSV de transações bancárias, agrupa os dados por mês, calcula métricas financeiras, sinaliza movimentações suspeitas e exporta o resultado em JSON.

## Como executar

1. Abra `desafio-final.ipynb` no Google Colab ou no Jupyter Notebook local (Python 3.10+).
2. Garanta que `transacoes.csv` esteja na mesma pasta do notebook.
3. Execute todas as células em ordem, de cima para baixo.
4. A célula de Execução Principal (última) roda o pipeline completo.

Requisitos para execução local:

```
pip install pandas matplotlib
```

## O que o notebook gera

- Resumo de validação no terminal (linhas lidas, válidas e inválidas).
- Relatório mensal formatado (transações, totais de crédito/débito, saldo, média, maior e menor valor).
- Lista de transações suspeitas (valor acima de R$ 10.000,00).
- `relatorio.json` com o resultado completo da análise.
- `grafico.png` com a comparação de crédito vs débito por mês (matplotlib).
- Comparação dos resultados com uma versão alternativa usando pandas.
