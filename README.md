# 🛒 Análise Exploratória — E-commerce Olist

## 📌 Descrição do Projeto
Análise exploratória e estatística do dataset público da Olist — maior plataforma de marketplace do Brasil — com foco em extrair insights de negócio sobre faturamento, comportamento de clientes, logística e satisfação.

O projeto foi desenvolvido como Tech Challenge e contempla desde a exploração inicial dos dados até a aplicação de modelos de regressão para previsão de métricas de negócio.

---

## 🏆 Principais Resultados

| Indicador | Resultado |
|---|---|
| Pedidos analisados | **98.666** |
| Pedidos entregues | **96.478 (97,8%)** |
| Receita total (produtos + frete) | **R$ 15,84 milhões** |
| Ticket médio por pedido | **R$ 160,58** |
| Pedidos entregues com atraso | **6,8%** |
| Nota média — entregue no prazo | **4,21** |
| Nota média — entregue com atraso | **2,26** |

**Insights:**
1. **O atraso é o principal fator de insatisfação.** Pedidos atrasados recebem praticamente metade da nota dos pedidos entregues no prazo (2,26 vs 4,21), mesmo representando só 6,8% das entregas.
2. **A receita está concentrada em consumo pessoal e lifestyle.** As 5 categorias que mais faturam são health_beauty, watches_gifts, bed_bath_table, sports_leisure e computers_accessories.
3. **A operação cresceu de forma consistente.** O volume passou de quase nenhum pedido em 2016 para crescimento acelerado em 2017.

**Recomendações:** priorizar a redução de atrasos nas rotas e categorias mais críticas, comunicar proativamente o cliente quando houver risco de atraso e usar as categorias de maior receita em ações de recompra e cross-sell.

---

## 🧱 Preparação e Modelagem dos Dados
- Validação de qualidade das 9 tabelas: nulos, duplicados, chaves e relacionamentos
- Verificação de coerência temporal (nenhum pedido aprovado ou entregue antes da compra)
- Criação da tabela **fato_vendas** (112.650 linhas, granularidade de item de pedido) com métricas derivadas: receita, dias de entrega, dias de atraso e flag de atraso
- Modelagem em **esquema estrela** para o Power BI: `fato_vendas` + `dim_clientes`, `dim_produtos`, `dim_vendedores` e `dim_calendario`

---

## 🗂️ Estrutura do Dataset
O dataset da Olist é composto por 8 tabelas relacionais com informações de pedidos realizados entre 2016 e 2018:

| Arquivo | Descrição |
|---|---|
| `olist_customers_dataset.csv` | Dados cadastrais dos clientes |
| `olist_orders_dataset.csv` | Pedidos e seus status |
| `olist_order_items_dataset.csv` | Itens de cada pedido |
| `olist_order_payments_dataset.csv` | Formas e valores de pagamento |
| `olist_order_reviews_dataset.csv` | Avaliações e scores dos clientes |
| `olist_products_dataset.csv` | Cadastro de produtos e categorias |
| `olist_sellers_dataset.csv` | Dados dos vendedores |
| `olist_geolocation_dataset.csv` | Coordenadas geográficas por CEP |
| `product_category_name_translation.csv` | Tradução das categorias |

---

## 🎯 Objetivos da Análise
- Analisar o faturamento mensal e trimestral ao longo do período
- Calcular e monitorar o ticket médio por pedido
- Identificar as categorias que mais vendem e faturam
- Mapear a distribuição geográfica do faturamento por estado
- Avaliar a satisfação dos clientes (review score) por categoria
- Medir a taxa de recompra e fidelização de clientes
- Analisar o impacto do atraso na entrega sobre a satisfação
- Aplicar modelos de regressão para ajuste e previsão de curvas

---

## 📈 Análises Realizadas

### 💰 Faturamento
- Faturamento mensal (2016–2018) com gráfico de linha e barras
- Faturamento trimestral por ano
- Ticket médio mensal e trimestral
- Previsão de receita via regressão cúbica

### 🛍️ Produtos e Categorias
- Top 6 e Top 10 categorias por volume de vendas e faturamento
- Participação percentual das categorias no faturamento total
- Volume mensal de itens vendidos (todas as categorias e top 6)
- Categorias com mais feedbacks negativos

### ⭐ Satisfação do Cliente
- Distribuição das notas de feedback (gráfico de barras e pizza)
- Score médio por categoria
- Relação entre atraso na entrega e score de review
- Análise de regressão: atraso × score (entregas atrasadas e adiantadas)

### 🚚 Logística
- Atraso médio na entrega por pedido
- Estatísticas descritivas do atraso (média, mediana, desvio padrão, amplitude)
- Distribuição de pedidos: adiantados, no prazo e atrasados
- Status dos pedidos (entregues, em andamento, com problema)

### 🔄 Fidelização
- Taxa de recompra dos clientes
- Distribuição do número de compras por cliente único
- Regressão: atraso na entrega × taxa de recompra
- Regressão: valor do frete × taxa de recompra

### 🗺️ Geografia
- Mapa de calor do faturamento por estado (GeoPandas)
- Top 10 estados por faturamento

---

## 📐 Modelos de Regressão Aplicados
Para cada variável analisada foram testados e comparados os seguintes modelos:

| Modelo | Equação |
|---|---|
| Linear | y = ax + b |
| Quadrática | y = ax² + bx + c |
| Cúbica | y = ax³ + bx² + cx + d |
| Logarítmica | y = a·ln(x) + b |
| Potência | y = a·xᵇ |

O melhor modelo foi selecionado pelo maior R² e verificado com correlação de Pearson e p-value.

### 🔮 Previsões Realizadas
Utilizando a equação cúbica com melhor ajuste, foram calculadas previsões para:
- **Receita mensal:** janeiro, julho e dezembro de 2019
- **Volume de itens:** setembro a dezembro de 2018

---

## 📊 Principais Visualizações

| Gráfico | Tipo |
|---|---|
| Faturamento mensal e trimestral | Linha + Barras |
| Ticket médio mensal | Scatter + Regressão |
| Top categorias por faturamento e volume | Barras horizontais |
| Volume de vendas × Score de feedback | Barras + Linha secundária |
| Atraso × Score de review | Scatter + Regressão |
| Atraso × Taxa de recompra | Scatter + Regressão |
| Frete × Taxa de recompra | Scatter + Regressão |
| Taxa de recompra e fidelização | Barras |
| Status dos pedidos | Barras horizontais |
| Mapa de calor por estado | GeoPandas |
| Ajuste de curvas no faturamento | Linha + 3 modelos |

---

## 🛠️ Tecnologias Utilizadas
```
Python 3.10+
├── pandas        — manipulação e análise de dados
├── numpy         — operações matemáticas e vetoriais
├── matplotlib    — visualizações e gráficos
├── seaborn       — gráficos estatísticos
├── scipy         — ajuste de curvas e regressão (curve_fit, pearsonr)
├── geopandas     — mapa de calor geográfico
└── scikit-learn  — suporte a modelos estatísticos
```

---

## 🚀 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/apcondessa/analise_exploratorias_dataset_olist.git
   cd analise_exploratorias_dataset_olist
   ```

2. Instale as dependências:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy geopandas scikit-learn
   ```

3. Baixe o [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data) no Kaggle.

4. Coloque os arquivos CSV na pasta `/content/` (padrão do Google Colab) ou ajuste o caminho no início do notebook.

5. Execute o notebook principal, `Tech_challenge_Analise_exploratoria.ipynb`.

---

## 📁 Estrutura do Repositório
```
analise_exploratorias_dataset_olist/
│
├── 📓 Tech_challenge_Analise_exploratoria.ipynb   # Notebook principal com as análises
├── 📓 Desafio_Fase_1.ipynb                        # Qualidade dos dados, tabela fato + dimensões e KPIs para o Power BI
└── 📄 README.md                                   # Este arquivo
```

> Os arquivos CSV não estão versionados no repositório: baixe-os no Kaggle (passo 3).

---

## 👩‍💻 Autores
**Ana Paula Machado Condessa** e **Pedro Paulo Goes Alves**

### Minha contribuição (Ana)
Participei de todas as etapas do projeto, em conjunto com o Pedro:
- Validação de qualidade, tratamento e integração das 9 tabelas
- Construção da tabela `fato_vendas` e da modelagem em esquema estrela
- Análise exploratória, estatística e modelos de regressão
- Desenvolvimento do dashboard em Power BI
- Interpretação dos resultados e recomendações de negócio

Desenvolvido como parte do Tech Challenge — Pós-Graduação em Data Analytics (FIAP).
