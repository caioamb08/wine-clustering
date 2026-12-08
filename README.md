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

Quando necessário, os resultados foram projetados nos componentes principais para facilitar a visualização. Essa projeção não significa que o algoritmo tenha sido treinado utilizando apenas os componentes do PCA.

## Avaliação dos modelos

Para comparar os resultados, foram utilizadas três métricas de avaliação:

- **Silhouette Score:** avalia a proximidade entre as amostras de um mesmo cluster e a separação em relação aos demais grupos. Quanto maior, melhor.
- **Davies-Bouldin Index:** avalia a semelhança entre os clusters. Quanto menor, melhor.
- **Calinski-Harabasz Index:** analisa a separação entre os grupos em relação à dispersão interna. Quanto maior, melhor.

Também foram observados:

- Quantidade de clusters identificados.
- Quantidade de amostras classificadas como ruído.
- Percentual de ruído em relação ao total de amostras.

Nas avaliações de DBSCAN e HDBSCAN, as amostras classificadas como ruído foram consideradas separadamente, sendo excluídas do cálculo das métricas de qualidade dos clusters.

## Resultados e conclusões

Ao longo do projeto, foram analisadas as diferenças entre os algoritmos, considerando a quantidade de grupos formados, a identificação de ruídos e os resultados das métricas de avaliação.

A comparação entre PCA e os 13 atributos originais permitiu observar como a representação dos dados influencia a formação dos agrupamentos e o desempenho dos algoritmos.

Os resultados demonstram que cada algoritmo apresenta características próprias e que a escolha de uma técnica depende da estrutura dos dados e do objetivo da análise.

As conclusões individuais de cada algoritmo, as comparações quantitativas, os gráficos e a análise final estão documentados no notebook.

## Como executar o projeto

Clone o repositório:

```bash
git clone https://github.com/caioamb08/wine-clustering.git
```

Entre na pasta:

```bash
cd wine-clustering
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Abra o Jupyter Notebook:

```bash
jupyter notebook
```

Execute o arquivo `wine-clustering.ipynb`.

## Estrutura do repositório

```text
wine-clustering/
│
├── wine-clustering.ipynb
├── wine.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Objetivo do aprendizado

Este projeto foi desenvolvido para aprofundar conhecimentos em Machine Learning não supervisionado, explorando diferentes técnicas de agrupamento, redução de dimensionalidade, visualização de dados e avaliação de modelos.
Este projeto foi desenvolvido para aprofundar conhecimentos em Machine Learning não supervisionado, explorando diferentes técnicas de agrupamento, redução de dimensionalidade, visualização de dados e avaliação de modelos.
