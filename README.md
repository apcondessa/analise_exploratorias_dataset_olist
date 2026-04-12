📌 Descrição do Projeto
Análise exploratória e estatística do dataset público da Olist — maior plataforma de marketplace do Brasil — com foco em extrair insights de negócio sobre faturamento, comportamento de clientes, logística e satisfação.
O projeto foi desenvolvido como Tech Challenge e contempla desde a exploração inicial dos dados até a aplicação de modelos de regressão para previsão de métricas de negócio.

🗂️ Estrutura do Dataset
O dataset da Olist é composto por 8 tabelas relacionais com informações de pedidos realizados entre 2016 e 2018:
ArquivoDescriçãoolist_customers_dataset.csvDados cadastrais dos clientesolist_orders_dataset.csvPedidos e seus statusolist_order_items_dataset.csvItens de cada pedidoolist_order_payments_dataset.csvFormas e valores de pagamentoolist_order_reviews_dataset.csvAvaliações e scores dos clientesolist_products_dataset.csvCadastro de produtos e categoriasolist_sellers_dataset.csvDados dos vendedoresolist_geolocation_dataset.csvCoordenadas geográficas por CEPproduct_category_name_translation.csvTradução das categorias

🎯 Objetivos da Análise

Analisar o faturamento mensal e trimestral ao longo do período
Calcular e monitorar o ticket médio por pedido
Identificar as categorias que mais vendem e faturam
Mapear a distribuição geográfica do faturamento por estado
Avaliar a satisfação dos clientes (review score) por categoria
Medir a taxa de recompra e fidelização de clientes
Analisar o impacto do atraso na entrega sobre a satisfação
Aplicar modelos de regressão para ajuste e previsão de curvas


📈 Análises Realizadas
💰 Faturamento

Faturamento mensal (2016–2018) com gráfico de linha e barras
Faturamento trimestral por ano
Ticket médio mensal e trimestral
Previsão de receita via regressão cúbica

🛍️ Produtos e Categorias

Top 6 e Top 10 categorias por volume de vendas e faturamento
Participação percentual das categorias no faturamento total
Volume mensal de itens vendidos (todas as categorias e top 6)
Categorias com mais feedbacks negativos

⭐ Satisfação do Cliente

Distribuição das notas de feedback (gráfico de barras e pizza)
Score médio por categoria
Relação entre atraso na entrega e score de review
Análise de regressão: atraso × score (entregas atrasadas e adiantadas)

🚚 Logística

Atraso médio na entrega por pedido
Estatísticas descritivas do atraso (média, mediana, desvio padrão, amplitude)
Distribuição de pedidos: adiantados, no prazo e atrasados
Status dos pedidos (entregues, em andamento, com problema)

🔄 Fidelização

Taxa de recompra dos clientes
Distribuição do número de compras por cliente único
Regressão: atraso na entrega × taxa de recompra
Regressão: valor do frete × taxa de recompra

🗺️ Geografia

Mapa de calor do faturamento por estado (GeoPandas)
Top 10 estados por faturamento


📐 Modelos de Regressão Aplicados
Para cada variável analisada foram testados e comparados os seguintes modelos:
ModeloEquaçãoLineary = ax + bQuadráticay = ax² + bx + cCúbicay = ax³ + bx² + cx + dLogarítmicay = a·ln(x) + bPotênciay = a·xᵇ
O melhor modelo foi selecionado pelo maior R² e verificado com correlação de Pearson e p-value.

🔮 Previsões Realizadas
Utilizando a equação cúbica com melhor ajuste, foram calculadas previsões para:

Receita mensal: Janeiro, Julho e Dezembro de 2019
Volume de itens: Setembro a Dezembro de 2018


📊 Principais Visualizações
GráficoTipoFaturamento mensal e trimestralLinha + BarrasTicket médio mensalScatter + RegressãoTop categorias por faturamento e volumeBarras horizontaisVolume de vendas × Score de feedbackBarras + Linha secundáriaAtraso × Score de reviewScatter + RegressãoAtraso × Taxa de recompraScatter + RegressãoFrete × Taxa de recompraScatter + RegressãoTaxa de recompra e fidelizaçãoBarrasStatus dos pedidosBarras horizontaisMapa de calor por estadoGeoPandasAjuste de curvas no faturamentoLinha + 3 modelos

🛠️ Tecnologias Utilizadas
Python 3.10+
├── pandas          — manipulação e análise de dados
├── numpy           — operações matemáticas e vetoriais
├── matplotlib      — visualizações e gráficos
├── seaborn         — gráficos estatísticos
├── scipy           — ajuste de curvas e regressão (curve_fit, pearsonr)
├── geopandas       — mapa de calor geográfico
└── scikit-learn    — (suporte a modelos estatísticos)

🚀 Como Executar

Clone o repositório:
bashgit clone https://github.com/seu-usuario/tech-challenge-olist.git
cd tech-challenge-olist

Instale as dependências:
bashpip install pandas numpy matplotlib seaborn scipy geopandas

Faça o download do dataset no Kaggle: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data
Brazilian E-Commerce Public Dataset by Olist
Coloque os arquivos CSV na pasta /content/ e execute o notebook principal.


📁 Estrutura do Repositório
tech-challenge-olist/
│
├── 📓 analise_olist.ipynb          # Notebook principal com todas as análises
├── 📄 README.md                    # Este arquivo
│
├── 📂 data/                        # Datasets (não versionados — ver .gitignore)
│   └── *.csv
│
└── 📂 outputs/                     # Gráficos exportados em PNG
    ├── faturamento_mensal.png
    ├── faturamento_trimestral.png
    ├── ticket_medio_trimestral.png
    ├── grafico_feedback.png
    ├── top10_categorias_faturamento.png
    ├── mapa_calor_faturamento.png
    ├── recompra_clientes.png
    ├── scatter_atraso_vs_recompra.png
    └── ...

📋 Estatísticas Descritivas — Principais Variáveis
Atraso na Entrega
MétricaValorMínimocalculado no notebookMáximocalculado no notebookAmplitudecalculado no notebookMédiacalculado no notebookMedianacalculado no notebookDesvio Padrãocalculado no notebook
Ticket Médio por Pedido
MétricaValorMínimocalculado no notebookMáximocalculado no notebookAmplitudecalculado no notebookMédiacalculado no notebookMedianacalculado no notebookDesvio Padrãocalculado no notebook

Os valores exatos são exibidos ao executar o notebook.


👨‍💻 Autor: Ana Paula Machado Condessa e Pedro Alves 
Desenvolvido como parte do Tech Challenge — Pós-Graduação em Data Analytics.
