
## 📓 Camada Notebooks:

A camada de notebooks será dividida em **4 etapas principais**, organizando o processo de extração, análise, tratamento e exploração dos dados.

### 01. Extração dos Dados

Realizar a extração dos dados utilizando a biblioteca `requests`, obtendo os dados da fonte original e armazenando-os na camada Bronze, preservando sua estrutura original.

### 02. Análise de Metadados

Analisar as características e estruturas dos dados extraídos, dividindo o processo em duas partes:

- **Análise via código:** identificação dos tipos de dados, dimensões, colunas, valores únicos e demais características.
- **Análise gráfica:** utilização de visualizações para validar e complementar os resultados identificados na análise via código.

### 03. Análise da Qualidade dos Dados

Realizar a avaliação e o tratamento dos dados, identificando inconsistências, valores ausentes, duplicidades e possíveis erros.

Após as transformações, utilizar gráficos para validar a qualidade dos dados tratados, disponibilizando o resultado na camada Silver.

### 04. Análise Exploratória dos Dados

Com os dados tratados e armazenados na camada Silver, realizar a exploração e análise dos dados, dividindo o processo em duas partes:

- **Análise via código:** aplicação de filtros, agrupamentos, agregações e consultas para identificar padrões e informações relevantes.
- **Análise gráfica:** utilização de visualizações para validar e complementar os resultados obtidos nas análises.

Por fim, as consultas e agregações relevantes serão organizadas e exportadas em formatos como `CSV` ou `Parquet`, compondo a camada Gold.
