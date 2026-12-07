# Análise de jogos da Steam

Comecei com uma pergunta simples: quais distribuidoras e gêneros concentram mais avaliações na base? Antes de montar os gráficos, precisei acertar o formato das datas, limpar os preços e decidir o que fazer com os valores ausentes.

## Da base bruta aos gráficos

1. [Limpeza e tratamento](limpeza_e_tratamento.ipynb): corrigi datas e preços, somei as avaliações positivas e negativas em `Total_de_Reviews` e exportei o CSV tratado. Depois de remover as datas que não consegui converter, ficaram **29.916 registros**.
2. [Análise exploratória](analise.ipynb): comparei distribuidoras e gêneros por volume de avaliações e montei os gráficos em Matplotlib.
3. [Notas do projeto](notas_de_projeto.md): deixei anotados os erros que encontrei e como resolvi cada um, incluindo o formato das datas e os símbolos na coluna de preço.

## O que a análise mede

A base não informa quantas cópias foram vendidas nem o faturamento. Mesmo quando uma anotação antiga fala em “vendas” ou “lucro”, os gráficos do notebook somam **avaliações**, não receita. Também usei valores de preenchimento para alguns campos ausentes; eles são convenções da limpeza, não informações confirmadas sobre os jogos.

![Participação nas avaliações entre as dez distribuidoras com mais avaliações](participacao-avaliacoes.svg)

## Para abrir ou rodar

Os notebooks podem ser lidos aqui no GitHub com as saídas já salvas. Para rodar localmente com Python:

```bash
python -m pip install pandas numpy matplotlib notebook
jupyter notebook
```

Rode primeiro `limpeza_e_tratamento.ipynb` para gerar `SteamGames_clean.csv`, ou use o CSV tratado que já está no repositório. Abra `analise.ipynb` a partir da pasta do projeto para que o notebook encontre o arquivo. O CSV tratado publicado ainda traz a coluna `VendasEstimadas`; o notebook aceita os dois nomes. Os valores são a soma das avaliações positivas e negativas.

**Power BI:** estou usando o CSV tratado como base para um painel. O arquivo do painel ainda não está publicado neste repositório.

Enuk Nogueira · [LinkedIn](https://www.linkedin.com/in/enuknogueira/)
