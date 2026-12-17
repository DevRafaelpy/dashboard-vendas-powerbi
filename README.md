# 📊 Dashboard de Vendas - Power BI

Dashboard interativo desenvolvido no **Power BI** para análise comercial de faturamento, volume de vendas, desempenho por marca e evolução mensal entre **junho de 2017 e agosto de 2019**.

---

## 🎯 Visão Geral do Projeto

O painel consolida métricas essenciais de vendas em uma única página executiva, permitindo explorar os resultados de forma dinâmica através de filtros cruzados entre os visuais:

- **Faturamento Total:** `64,17 Mi`
- **Produto Mais Vendido (Geral):** `DVD M360 Preto`
- **Principais Marcas por Faturamento:**
  - **Contoso:** `19,6 Mi`
  - **Litware:** `16,8 Mi`
  - **Proseware:** `11,6 Mi`
  - **Southridge Video:** `6,6 Mi`
  - **Hashtag Toys:** `5,7 Mi`
  - **Wide World Importers:** `3,0 Mi`
  - **Northwind Traders:** `0,9 Mi`

---

## 📈 Visuais e Interatividade

1. **Cartão de Faturamento:** mostra a soma total de faturamento no contexto filtrado.
2. **Cartão de Produto Mais Vendido:** exibe dinamicamente o item de maior destaque conforme a marca ou período selecionado.
3. **Faturamento por Marca (Barras Horizontais):** ranking das marcas para rápida identificação das líderes de receita.
4. **Faturamento e Qtd. Vendida por Ano e Mês (Colunas + Linha):** acompanha a sazonalidade e a correlação entre receita e volume vendido.

---

## 🖼️ Capturas de Tela

### Visão Geral
![Visão Geral do Dashboard](img/IMG5.png)

### Exemplos com Filtros Cruzados
| Filtro: Contoso | Filtro: Litware |
| :---: | :---: |
| ![Filtro Contoso](img/IMG2.png) | ![Filtro Litware](img/IMG4.png) |

| Filtro: Período (Nov/2017) | Filtro: Período (Abr/2019) |
| :---: | :---: |
| ![Filtro Nov 2017](img/IMG3.png) | ![Filtro Abr 2019](img/IMG1.png) |

---

## 📁 Estrutura do Repositório

```text
dashboard-vendas-powerbi/
├── img/                        # Capturas de tela do dashboard
│   ├── IMG1.png
│   ├── IMG2.png
│   ├── IMG3.png
│   ├── IMG4.png
│   └── IMG5.png
├── dashboard-vendas.pbix       # Arquivo do projeto no Power BI Desktop
├── Vendas.xlsx                 # Base de dados em Excel
├── LICENSE                     # Licença MIT
└── README.md                   # Documentação do projeto
