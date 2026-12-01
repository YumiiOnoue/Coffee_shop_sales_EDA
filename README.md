# ☕ Painel de Vendas da Cafeteria ☕

## Objetivo do projeto
Este projeto tem como objetivo analisar o desempenho de vendas de uma cafeteria com três unidades distintas, utilizando dados transacionais para gerar insights estratégicos. 

Por meio da criação de dashboards interativos no Power BI, buscamos compreender o comportamento das vendas ao longo do tempo, identificar os produtos mais lucrativos, os horários de maior movimento, e comparar o desempenho entre as lojas. 

A análise visa gerando insights com os dados disponíveis e apoiar a tomada de decisões comerciais.
- Os dados foram retirados do [Kaggle](https://www.kaggle.com/datasets/ahmedabbas757/coffee-sales)

## Premissas do negócio
- O banco de dados possui 149.116 transações de três lojas (Hell's Kitchen, Astoria e Lower Manhattan). 
- A média de produtos por transação é de 1,44 e no máximo 8 produtos. 
- O maior preço único é de US$45 do café civete e preço mínimo é US$0,80 de quatro produtos (calda de caramelo, calda de chocolate, calda de avelã e calda sem açúcar sabor baunilha).
- O período da análise é de janeiro a junho de 2023.
- Não há valores nulos nos dados. Desta forma, não foi necessário fazer o tratamento dos dados.

## Resultados
A análise descritiva da cafeteria foi realizada no Microsoft Power BI, clique nesse [link](https://app.powerbi.com/view?r=eyJrIjoiYmMwMmQyNzgtMzJjMC00ZTViLThjNzAtYWRlODFhOGE0Y2E1IiwidCI6IjJlYjE0NDQ3LTQ0YWQtNDllZi04YjhmLTA5OWEzNTlhYjZkYSJ9)
para visualizar o dashboard.


<img src="imagens/visao_geral.jpeg" alt="Análise Geral" />


## Conclusão

Com essa análise, podemos concluir que as vendas das três lojas estão em crescimento, com destaque para a unidade de Hell's Kitchen, que apresenta uma receita levemente superior em comparação às demais.

Verifica-se também a necessidade de atenção ao horário de atendimento: a unidade de Astoria tem desempenho inferior de vendas em relação às outras duas, possivelmente devido ao menor tempo de funcionamento.

Outro ponto relevante é o desempenho dos produtos sustentáveis e orgânicos, que merecem destaque. Pode ser interessante investir em promoções ou programas de fidelidade focados nesses itens, aproveitando a preferência dos clientes.

Quanto às categorias, a padaria mostra potencial de crescimento e pode se beneficiar de um maior investimento estratégico.

Por outro lado, produtos como Chili Mayan, Caramel Syrup, Brazilian Organic, Chocolate Chip Biscotti e Almond Croissant apresentam baixo desempenho e precisam de maior atenção estratégica, seja para reposicionamento, ajuste de preço ou revisão da oferta.


## Organização do Repositório
```
├── data/
|   └── Cofee_Shop_Sales.xlsx
|
├── imagens/
|   ├── visao_geral.png
|   ├── visao_loja.png
│   └── visao_produto.png
├── notebook/
│   └── analise_exploratoria.ipynb
├── power_BI/
|   ├── Coffee_shop_sale.Report/
|   ├── Coffee_shop_sale.SemanticModel/
│   └── Coffee_shop_sale.pbip
├── .gitignore
└── README.md

```

## Como reproduzir o projeto

Para explorar ou reproduzir o projeto localmente, siga as etapas:

1. **Clone o repositório**
   ```bash
   git clone https://github.com/YumiiOnoue/Coffee_shop_sales_EDA.git
   ```

2. **Acesse a pasta do projeto**
   ```bash
   cd Coffee_shop_sale
   ```

3. **Explore os dados**
   
   Os dados estão disponíveis na pasta `data/`.

4. **Abra o projeto no Power BI Desktop**
   
   Acesse a pasta `power_BI/` e abra o arquivo `Coffee_shop_sale.pbip`.

5. **Atualize os dados, se necessário**
   
   Verifique os caminhos das fontes de dados no Power Query e ajuste-os para o diretório local do repositório. Em seguida, atualize as consultas no Power BI.

**Requisitos:** Power BI Desktop e Git. Para executar a análise exploratória, também é necessário Python com as bibliotecas utilizadas no notebook.