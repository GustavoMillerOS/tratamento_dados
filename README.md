# 🧹 DataClean Co. - Desafio de Tratamento de Dados
Este projeto faz parte de um desafio prático de análise de dados, onde atuei como Analista de Dados para a empresa fictícia DataClean Co. O objetivo principal foi transformar um conjunto de dados bruto e "sujo" em um dataset confiável, limpo e pronto para gerar insights estratégicos.

# 📋 Contexto do Desafio
O dataset original (dados_clientes.csv) apresentava diversas inconsistências comuns no dia a dia de um analista, como valores ausentes, registros duplicados e outliers que poderiam distorcer análises futuras.

* Etapas Realizadas:
  
* Exploração Inicial: Identificação de tipos de dados, contagem de registros e inspeção das primeiras linhas.

* Limpeza de Dados:

* Tratamento de valores nulos (preenchimento com mediana e remoção estratégica).

* Eliminação de duplicatas de IDs e registros redundantes.

* Análise de Outliers:

* Identificação de valores extremos em Renda e Valor de Compra utilizando IQR (Intervalo Interquartil) e visualização com Boxplots.

* Decisão Estratégica:

* Manutenção dos outliers (6,67% da base) para preservar o segmento de alto valor em um estudo de caso limitado.

* Engenharia de Dados:

* Conversão de tipos (Datas).

* Criação de colunas derivadas (Ano, Mês, Dia da Semana).

* Preparação para Machine Learning (Normalização e Encoding).

# 📊 Visualizações e Insights
* Para validar o tratamento, foram geradas visualizações estatísticas:

* Distribuição de Renda: Histograma para verificar a concentração financeira dos clientes.

* Análise por Categoria: Boxplot comparando a dispersão de gastos em diferentes setores de produtos.

* Correlação: Heatmap para entender a relação entre idade, renda e comportamento de compra.

* Dispersão: Scatterplot relacionando idade e valor gasto, identificando padrões de consumo por faixa etária.

# 🛠️ Tecnologias Utilizadas
* Linguagem: Python

* Bibliotecas:

* Pandas: Manipulação e tratamento de dados.

* NumPy: Suporte matemático.

* Seaborn & Matplotlib: Visualização de dados estatísticos.

# 💻 Como Executar o Projeto no Colab

*	Ambiente: O projeto utiliza a biblioteca pandas, numpy, matplotlib, seaborn.
  
*	Execução: Execute as células em ordem sequencial para garantir que as variáveis (como o DataFrame df_clientes) sejam instanciadas corretamente.

# 💡 Aprendizados
Este desafio consolidou conceitos de limpeza de dados, reforçando a importância de decisões críticas (como remover ou manter outliers) e como o tratamento adequado impacta diretamente a qualidade das decisões de negócio.
