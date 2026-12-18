# MVP - Análise Exploratória das Exportações Brasileiras de Café em Grão (2016–2025)

## Objetivo

Este projeto foi desenvolvido como parte da disciplina **Análise de Dados e Boas Práticas**.

O objetivo consiste em realizar uma análise exploratória e um processo de preparação de dados utilizando **informações oficiais de comércio exterior** disponibilizadas pelo **Comex Stat**, investigando o comportamento das **exportações brasileiras de café** em grão ao longo do período de 2016 a 2025.

---

## Fonte dos Dados

**Comex Stat (MDIC)**

https://www.gov.br/mdic/pt-br/assuntos/comercio-exterior/estatisticas/base-de-dados-bruta

---

## Escopo do Estudo

**Produto analisado**

- NCM 09011110
- Café não torrado
- Não descafeinado
- Em grão

**Período**

- Janeiro de 2016 a dezembro de 2025

**Base consolidada**

- 33.030 registros
- 10 variáveis originais

---

## Hipóteses Investigadas

### H1

As exportações brasileiras de café em grão apresentam comportamento sazonal ao longo dos meses do ano.

### H2

O valor FOB por quilograma das exportações brasileiras de café em grão variou ao longo do período de 2016 a 2025.

---

## Principais Resultados

- Foram identificadas evidências compatíveis com comportamento sazonal das exportações brasileiras de café em grão ao longo dos meses do ano.
- O valor FOB por quilograma apresentou variação variação expressiva ao longo do período analisado, com tendência de crescimento especialmente a partir de 2021.
- A base analisada apresentou boa qualidade, sem valores ausentes e sem registros duplicados.
- Foram implementadas decisões de pré-processamento relacionadas ao tratamento de registros com peso igual a zero, construção da variável FOB_KG e avaliação de transformação logarítmica.

---

## Principais Etapas do MVP

- Consolidação dos arquivos anuais do Comex Stat
- Filtragem da NCM 09011110
- Análise exploratória dos dados
- Avaliação da qualidade da base
- Tratamento de registros com KG_LIQUIDO igual a zero
- Construção da variável FOB_KG
- Avaliação de transformação logarítmica
- Documentação das decisões de preparação dos dados

---

## Estrutura do Repositório

### Dados

```text
dados/
└── cafe_09011110_2016_2025.csv
```

Dataset consolidado utilizado no MVP.

### Notebook

```text
notebooks/
└── MVP_Paulo_Marcarini_Cafe_2016_2025.ipynb
```

Notebook completo da análise.

---

## Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

---

## Reprodutibilidade

O notebook pode ser executado diretamente no Google Colab.

O dataset utilizado encontra-se disponível neste próprio repositório.

---

## Autor

Paulo Augusto Marcarini Braga

MBA / Pós-graduação em Ciência de Dados e Analytics

---

## Links

### Repositório GitHub

https://github.com/pamarcarini-777/MVP-Exportacoes-Cafe-Brasil

### Notebook Google Colab

Acesso direto ao notebook do MVP:

Link 1: https://colab.research.google.com/github/pamarcarini-777/MVP-Exportacoes-Cafe-Brasil/blob/main/notebooks/MVP_Paulo_Marcarini_Cafe_2016_2025.ipynb 

Link 2: https://colab.research.google.com/drive/1-dEH56AXLy7HDmbbtWT2ZuuZnqFKYjR-?usp=sharing 

---

## Licença

Este repositório foi desenvolvido exclusivamente para fins acadêmicos como parte da disciplina Análise de Dados e Boas Práticas.

