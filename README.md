# Agrupamento de Vinhos — Machine Learning Não Supervisionado

## Sobre o Projeto

Este projeto tem como objetivo aplicar e comparar diferentes algoritmos de Aprendizado de Máquina Não Supervisionado (Unsupervised Learning), utilizando características químicas de amostras de vinhos para identificar padrões e formar grupos com características semelhantes.

O desenvolvimento foi realizado utilizando uma base de dados com 178 amostras e 13 variáveis numéricas, explorando diferentes técnicas de agrupamento, redução de dimensionalidade e análise dos resultados.

Foram implementados seis algoritmos de clustering, avaliando seus comportamentos com os atributos originais padronizados e com os dados transformados por PCA.

## Objetivos

- Realizar análise exploratória dos dados.
- Identificar padrões e relações entre as variáveis químicas.
- Preparar e padronizar os dados para os algoritmos.
- Aplicar redução de dimensionalidade utilizando PCA.
- Implementar seis algoritmos de agrupamento.
- Comparar os resultados utilizando PCA e os 13 atributos originais.
- Analisar a influência dos hiperparâmetros na formação dos grupos.
- Interpretar os resultados e identificar diferenças entre os algoritmos.

## Tecnologias e Bibliotecas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- SciPy
- Jupyter Notebook

## Etapas do Projeto

### 1. Análise Exploratória dos Dados

Inicialmente, foi realizada uma análise da estrutura da base de dados, incluindo:

- Visualização das primeiras amostras.
- Verificação das dimensões da base.
- Identificação de valores ausentes.
- Análise estatística das variáveis.
- Distribuição dos dados por meio de histogramas.
- Análise de correlação utilizando mapa de calor.

### 2. Pré-processamento e Padronização

Foi utilizado o `StandardScaler` para padronizar as 13 variáveis numéricas.

Essa etapa é importante porque os algoritmos baseados em distância podem ser influenciados pelas diferentes escalas das características.

### 3. Redução de Dimensionalidade — PCA

Foi aplicado o algoritmo PCA (Principal Component Analysis), reduzindo as 13 variáveis originais para duas componentes principais.

As duas componentes representam aproximadamente 55,4% da variância total dos dados.

A redução foi utilizada principalmente para visualizar os agrupamentos em gráficos bidimensionais e comparar os resultados com aqueles obtidos utilizando todas as variáveis.

## Algoritmos Implementados

### 1. K-Means

Aplicação do algoritmo K-Means para identificar grupos de vinhos com características químicas semelhantes.

Foram utilizados:

- Método Elbow para auxiliar na escolha do número de grupos.
- Definição de três clusters.
- Identificação dos centroides.
- Análise da distribuição das amostras.
- Visualização dos agrupamentos utilizando PCA.

### 2. Agrupamento Hierárquico (Agglomerative Clustering)

Aplicação do agrupamento hierárquico para analisar a proximidade entre as amostras e construir estruturas de agrupamento.

Foram utilizados:

- Dendrogramas.
- Distância euclidiana.
- Diferentes métodos de ligação, incluindo Complete e Average.
- Comparação entre PCA e os 13 atributos originais.

### 3. DBSCAN

Aplicação do algoritmo DBSCAN, baseado na densidade dos dados, para identificar regiões de concentração de amostras e observações classificadas como ruído.

Foram explorados:

- Parâmetros `eps` e `min_samples`.
- Agrupamento utilizando PCA.
- Agrupamento utilizando os 13 atributos originais.
- Identificação e análise das amostras classificadas como ruído.

### 4. Mean Shift

Aplicação do Mean Shift para identificar regiões de maior concentração de dados sem definir previamente o número de clusters.

Foram explorados:

- Diferentes valores de `bandwidth`.
- Agrupamento utilizando PCA.
- Agrupamento utilizando os 13 atributos originais.
- Comparação da formação dos grupos em diferentes configurações.

### 5. Gaussian Mixture Models (GMM)

Aplicação do GMM, um modelo probabilístico que utiliza distribuições gaussianas para identificar agrupamentos.

Foram realizadas duas experimentações:

- Agrupamento utilizando PCA.
- Agrupamento utilizando os 13 atributos originais.

Foi utilizado o parâmetro `n_components=3` para definir três componentes gaussianas em cada experimento.

### 6. HDBSCAN

Aplicação do HDBSCAN, algoritmo de agrupamento baseado em densidade e estrutura hierárquica.

Foram explorados:

- Parâmetro `min_cluster_size=5`.
- Agrupamento utilizando PCA.
- Agrupamento utilizando os 13 atributos originais.
- Identificação de diferentes grupos e amostras classificadas como ruído.

## Comparação dos Resultados

Os experimentos demonstraram diferenças importantes no comportamento dos algoritmos, principalmente quando utilizados os dados com redução de dimensionalidade ou os 13 atributos originais.

| Algoritmo | Utilizando PCA | Utilizando 13 atributos |
|---|---|---|
| K-Means | 3 grupos | 3 grupos |
| Hierárquico | 3 grupos | 5 grupos |
| DBSCAN | 10 grupos e 50 amostras classificadas como ruído | 3 grupos e 40 amostras classificadas como ruído |
| Mean Shift | 5 grupos | 10 grupos |
| GMM | 3 grupos | 3 grupos |
| HDBSCAN | 7 grupos e amostras classificadas como ruído | 2 grupos e amostras classificadas como ruído |

Os resultados mostram que a escolha do algoritmo, a configuração dos hiperparâmetros e a representação dos dados influenciam diretamente a formação dos agrupamentos.

## Conclusão Geral

O desenvolvimento do projeto permitiu observar, na prática, como diferentes algoritmos de aprendizado não supervisionado identificam padrões e organizam conjuntos de dados.

O K-Means e o GMM apresentaram uma divisão em três grupos utilizando os 13 atributos originais, demonstrando comportamentos interessantes na identificação de estruturas presentes na base.

O agrupamento hierárquico apresentou diferentes resultados conforme o método de ligação e a representação dos dados.

O DBSCAN demonstrou sensibilidade aos parâmetros de densidade, apresentando diferenças na quantidade de grupos e observações classificadas como ruído.

O Mean Shift apresentou variações na formação dos grupos conforme o valor de `bandwidth`.

Já o HDBSCAN permitiu explorar agrupamentos baseados em densidade sem a necessidade de definir manualmente o parâmetro `eps`, identificando também observações classificadas como ruído.

De maneira geral, o projeto proporcionou uma experiência prática com diferentes técnicas de clustering, permitindo compreender melhor suas características, limitações e aplicações na análise de dados.

## Estrutura do Projeto

```text
agrupamento-vinhos-machine-learning/
│
├── data/
│   └── wine-clustering.csv
│
├── notebooks/
│   └── wine-clustering.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Como Executar o Projeto

Clone o repositório:

```bash
git clone https://github.com/caioamb08/agrupamento-vinhos-machine-learning.git
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Abra o Jupyter Notebook e execute as células para acompanhar todas as etapas da análise.

## Observação

Os grupos identificados pelos algoritmos representam agrupamentos gerados a partir das características químicas das amostras. Os rótulos numéricos dos clusters são identificadores atribuídos pelos modelos e não representam, por si só, categorias comprovadas de vinhos.

O projeto foi desenvolvido de forma prática, com implementação dos algoritmos, experimentação de hiperparâmetros, análise dos gráficos e comparação dos resultados. A inteligência artificial foi utilizada como ferramenta de apoio técnico na revisão e interpretação das conclusões.
