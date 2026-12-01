# ☕ Coffee Shop Sales | Análise de Vendas

Projeto de análise exploratória de dados e Business Intelligence desenvolvido para investigar o desempenho comercial de uma rede fictícia de cafeterias com três unidades em Nova York. A partir de dados transacionais, foram analisados padrões de vendas, desempenho de produtos, comportamento temporal e diferenças entre lojas, transformando dados em informações relevantes para a tomada de decisões.

## Dashboard

O projeto conta com um dashboard interativo desenvolvido no **Power BI**, que permite explorar os indicadores de vendas e comparar os resultados entre as unidades.

**[Acessar o dashboard interativo no Power BI](https://app.powerbi.com/view?r=eyJrIjoiYTRhYjBmNDAtNGFiYS00ODliLWI4MDItMWUyZDlhYzZjMzFiIiwidCI6IjU3NTI5OTdmLTBkODUtNDI0My04ZjgxLTNiYmZlMTI5ODhjYiJ9)**

**Visão Geral**

Apresenta os principais indicadores de vendas e permite acompanhar o desempenho comercial no período analisado.

![Visão geral do dashboard](./imagens/visao_geral.png)

**Análise por Lojas**

Apresenta o desempenho comercial das lojas, permitindo acompanhar a evolução mensal da receita, identificar as categorias e os produtos que mais contribuem para o faturamento e observar os horários de maior movimento. 

![Visão das lojas](./imagens/visao_loja.png)

**Análise por Produto**

Explora o desempenho dos produtos e das categorias em relação à receita. 

![Visão por produto](./imagens/visao_produto.png)

## Objetivo e perguntas de negócio

O objetivo é compreender os padrões de vendas da cafeteria e identificar oportunidades de melhoria na gestão comercial.

A análise foi orientada pelas seguintes perguntas:

- Como a receita e o volume de vendas se comportaram ao longo do período?
- Quais categorias e produtos apresentam maior participação na receita?
- Quais dias e horários concentram maior volume de vendas?
- Qual é o desempenho de cada unidade em receita e ticket médio?
- Quais produtos se destacam em cada loja?

## Dados utilizados

O conjunto de dados foi obtido no Kaggle: [Coffee Shop Sales Dataset](https://www.kaggle.com/datasets/ahmedabbas757/coffee-sales).

| Característica | Descrição |
|---|---|
| Período | Janeiro a junho de 2023 |
| Registros | 149.116 |
| Unidades | 3 lojas |
| Localidades | Hell's Kitchen, Astoria e Lower Manhattan |
| Variáveis | 11 colunas |

Entre as principais informações disponíveis estão data e horário da venda, quantidade de produtos, preço unitário, categoria, tipo e descrição do produto, além da identificação da loja.

A variável `receita_total` foi criada a partir da multiplicação da quantidade vendida pelo preço unitário:

`receita_total = transaction_qty × unit_price`

## Ferramentas e tecnologias

- **Python:** análise exploratória e preparação dos dados.
- **Pandas:** manipulação, transformação e agregação dos dados.
- **NumPy:** operações numéricas.
- **Matplotlib e Seaborn:** visualização e análise gráfica.
- **Jupyter Notebook:** documentação e execução das análises.
- **Power BI:** modelagem, construção de indicadores e dashboard interativo.

## Etapas da análise

### 1. Preparação e qualidade dos dados

- Importação e inspeção da base de vendas.
- Verificação de tipos de dados, valores ausentes e duplicidades.
- Validação da consistência entre identificadores e descrições de lojas e produtos.
- Criação de variáveis derivadas para análise de receita e comportamento temporal.

### 2. Análise geral de vendas

- Receita total e quantidade de produtos vendidos.
- Número de transações e ticket médio.
- Distribuição dos valores de venda.
- Evolução mensal da receita e do volume comercializado.

### 3. Análise de produtos

- Receita e quantidade vendida por categoria.
- Identificação dos produtos com maior volume de vendas.
- Comparação de desempenho por produto e tipo.
- Análise dos produtos de maior receita em cada unidade.

### 4. Análise temporal

- Distribuição das vendas por dia da semana.
- Identificação dos horários de maior movimento.
- Comparação do volume e da receita ao longo dos meses.
- Investigação dos padrões de vendas por período.

### 5. Desempenho das unidades

- Comparação da receita total entre as lojas.
- Análise do número de transações e ticket médio.
- Distribuição da receita por categoria em cada unidade.
- Identificação dos produtos de destaque por loja.

## Principais resultados

A análise identificou alguns padrões relevantes no desempenho comercial:

| Indicador | Resultado |
|---|---:|
| Receita total | US$ 698.812,33 |
| Produtos vendidos | 214.470 |
| Ticket médio geral | US$ 4,69 |
| Receita em junho | US$ 166.485,88 |
| Maior volume de vendas por hora | 10h — 26.713 produtos |

### Desempenho das unidades

Hell's Kitchen apresentou a maior receita total no período, enquanto Lower Manhattan registrou o maior ticket médio.

| Unidade | Receita total | Ticket médio |
|---|---:|---:|
| Hell's Kitchen | US$ 236.511,17 | US$ 4,66 |
| Astoria | US$ 232.243,91 | US$ 4,59 |
| Lower Manhattan | US$ 230.057,25 | US$ 4,81 |

### Categorias de destaque

Coffee e Tea foram as categorias com maior receita no período, seguidas por Bakery e Drinking Chocolate.

### Comportamento temporal

O mês de junho apresentou a maior receita, enquanto o horário das 10h concentrou o maior volume de produtos vendidos. Esses resultados ajudam a identificar períodos relevantes para o planejamento de estoque e de operações.

## Oportunidades de negócio

Com base nos resultados, algumas possibilidades de investigação e ação são:

- **Planejamento de estoque:** acompanhar a demanda por categoria e produto para orientar a reposição.
- **Gestão operacional:** considerar os horários de maior volume de vendas no planejamento das equipes.
- **Estratégia comercial:** avaliar oportunidades de combos e vendas complementares entre categorias.
- **Gestão por unidade:** acompanhar diferenças de ticket médio, receita e mix de produtos para identificar oportunidades específicas em cada loja.

As recomendações representam oportunidades de investigação e não estimativas de impacto financeiro.

## Organização do repositório

```text
Coffee_shop_sales_EDA/
│
├── data/
│   └── Coffee_Shop_Sales.xlsx
│
├── imagens/
│   ├── visao_geral.jpeg
│   ├── visao_loja.png
│   └── visao_produto.png
│
├── notebook/
│   └── analise_exploratoria.ipynb
│
├── power_BI/
│   ├── Coffee_shop_sale.Report/
│   ├── Coffee_shop_sale.SemanticModel/
│   └── Coffee_shop_sale.pbip
│
├── .gitignore
└── README.md
```

## Como reproduzir o projeto

### Pré-requisitos

- Python 3
- Git
- Jupyter Notebook ou Visual Studio Code
- Power BI Desktop (para abrir o projeto do dashboard)

### 1. Clonar o repositório

```bash
git clone https://github.com/YumiiOnoue/Coffee_shop_sales_EDA.git
```

### 2. Acessar a pasta do projeto

```bash
cd Coffee_shop_sales_EDA
```

### 3. Instalar as bibliotecas Python

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### 4. Executar a análise exploratória

Abra o notebook `notebook/analise_exploratoria.ipynb` no Jupyter Notebook ou Visual Studio Code e execute as células em sequência.

O arquivo de dados está disponível em `data/Coffee_Shop_Sales.xlsx`.

### 5. Abrir o dashboard

Para explorar o dashboard localmente, abra o arquivo `power_BI/Coffee_shop_sale.pbip` no Power BI Desktop.

Caso necessário, ajuste os caminhos das fontes de dados no Power Query para corresponder ao diretório local do projeto antes de atualizar os dados.

## Limitações da análise

O conjunto de dados contém informações de vendas, mas não apresenta custos operacionais ou custos de aquisição dos produtos. Por esse motivo, os resultados permitem avaliar receita e volume comercializado, mas não calcular lucro, margem ou rentabilidade.

As conclusões também estão restritas ao período de janeiro a junho de 2023 e às três unidades contempladas na base.
