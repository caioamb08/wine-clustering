# Wine Clustering — Análise Comparativa de Algoritmos de Agrupamento

## Sobre o projeto

Este projeto tem como objetivo explorar e comparar diferentes algoritmos de Machine Learning não supervisionado por meio de técnicas de agrupamento (*Clustering*), utilizando uma base de dados de vinhos.

Foram aplicados seis algoritmos, analisando seus comportamentos, a formação dos clusters e a capacidade de identificar padrões nos dados.

Além da análise com os 13 atributos originais padronizados, também foi realizada uma abordagem utilizando PCA (Principal Component Analysis), reduzindo a dimensionalidade para dois componentes principais e permitindo visualizar os agrupamentos em duas dimensões.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- SciPy
- HDBSCAN
- Jupyter Notebook

## Base de dados

O projeto utiliza uma base de dados de vinhos com 178 amostras e 13 atributos numéricos.

Os dados foram padronizados utilizando `StandardScaler`, preparando as variáveis para aplicação dos algoritmos de agrupamento.

## Etapas do projeto

1. Importação das bibliotecas e carregamento dos dados.
2. Análise exploratória dos dados.
3. Verificação e preparação das variáveis.
4. Padronização dos atributos com StandardScaler.
5. Redução de dimensionalidade utilizando PCA.
6. Aplicação dos algoritmos de clustering.
7. Visualização dos agrupamentos.
8. Avaliação e comparação dos resultados.
9. Análise individual de cada algoritmo e conclusão geral.

## Algoritmos utilizados

### 1. K-Means

Algoritmo baseado na divisão dos dados em um número definido de clusters, buscando minimizar a distância entre as amostras e os centroides de seus respectivos grupos.

### 2. Hierarchical Clustering

Técnica de agrupamento hierárquico que organiza as amostras em uma estrutura de clusters, permitindo visualizar as relações entre os grupos por meio de dendrogramas.

### 3. DBSCAN

Algoritmo baseado em densidade, capaz de identificar agrupamentos de diferentes formatos e classificar amostras isoladas como ruído.

### 4. Mean Shift

Algoritmo que identifica regiões de maior concentração de dados, formando clusters a partir da densidade das amostras.

### 5. Gaussian Mixture Model (GMM)

Modelo probabilístico que utiliza distribuições gaussianas para representar os grupos, permitindo atribuições baseadas em probabilidades.

### 6. HDBSCAN

Algoritmo baseado em densidade hierárquica, capaz de identificar agrupamentos com diferentes densidades e detectar amostras consideradas ruído.

## Abordagens de análise

Foram realizadas duas análises independentes para observar como os algoritmos se comportam em diferentes representações dos dados.

### Análise 1 — PCA (2 componentes principais)

Nesta abordagem, os dados foram reduzidos para dois componentes principais por meio do PCA.

Os algoritmos foram aplicados nessa representação reduzida, permitindo comparar os agrupamentos e visualizar os resultados em gráficos bidimensionais.

### Análise 2 — 13 atributos originais

Nesta segunda abordagem, os algoritmos foram aplicados utilizando todos os 13 atributos numéricos após a padronização.

O objetivo foi observar o comportamento dos modelos considerando a totalidade das variáveis disponíveis, sem a redução de dimensionalidade.

Quando necessário, os resultados foram projetados nos componentes
