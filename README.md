
# 📊 Data Analysis Medallion Template

Template reutilizável para projetos de análise de dados, baseado na **Arquitetura Medalhão (Medallion Architecture)**, com estrutura modular para extração, tratamento, validação, análise e documentação dos dados.

## 🎯 Objetivo

Estabelecer uma estrutura padronizada, modular e reutilizável para projetos de análise de dados, promovendo organização, rastreabilidade, qualidade e boas práticas durante todo o processo analítico.

## 🏗️ Arquitetura do Projeto

O projeto está organizado em diretórios com responsabilidades específicas:

| Diretório     | Responsabilidade                                           |
| -------------- | ---------------------------------------------------------- |
| `configs/`   | Configurações gerais do projeto.                         |
| `data/`      | Armazenamento dos dados nas camadas Bronze, Silver e Gold. |
| `err/`       | Exceções personalizadas.                                 |
| `metadata/`  | Documentação e metadados das fontes de dados.            |
| `notebooks/` | Extração, tratamento e análises exploratórias.         |
| `reports/`   | Documentação dos processos e resultados.                 |
| `utils/`     | Funções e módulos reutilizáveis.                       |

## 🥉🥈🥇 Arquitetura Medalhão

O armazenamento dos dados segue três níveis de processamento:

- **Bronze:** dados brutos, preservando a estrutura original da fonte.
- **Silver:** dados tratados, limpos e padronizados.
- **Gold:** dados agregados e preparados para consultas, indicadores e consumo analítico.

## 🔄 Fluxo de Trabalho

1. Extração dos dados da fonte original.
2. Análise dos metadados e da estrutura dos dados.
3. Avaliação da qualidade e tratamento dos dados.
4. Análise exploratória e geração de consultas.
5. Armazenamento dos resultados na camada Gold.
6. Documentação dos processos e resultados em Reports.

## 🛠️ Tecnologias

- **Python:** linguagem principal.
- **Pandas:** manipulação e análise de dados.
- **Requests:** consumo de APIs e extração de dados.
- **Jupyter Notebook:** exploração e documentação das análises.
- **Parquet / CSV:** armazenamento dos dados.
- **uv:** gerenciamento de dependências e ambiente Python.

## 🚀 Utilização

### 1. Criando um novo projeto

Utilize a funcionalidade **Use this template** do GitHub para criar um novo repositório a partir desta estrutura.

Repositório: [my-data-works/data-analysis-medallion-template](https://github.com/my-data-works/data-analysis-medallion-template)

### 2. Clonando o projeto

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO
```

### 3. Configurando o ambiente

Instale as dependências:

```bash
uv sync
```

### 4. Personalizando o projeto

Após criar o repositório, adapte as configurações conforme o novo estudo de caso:

- Atualize o nome e as informações do projeto no `pyproject.toml`.
- Adicione as dependências necessárias.
- Configure as fontes de dados e endpoints em `metadata/`.
- Defina as variáveis de ambiente e caminhos em `configs/`.
- Desenvolva o fluxo analítico em `notebooks/`.

## 📁 Estrutura de Diretórios

```text
data-analysis-medallion-template/
├── configs/
├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
├── err/
├── metadata/
├── notebooks/
├── reports/
├── utils/
├── LICENSE
├── pyproject.toml
├── README.md
└── uv.lock
```

## 📄 Licença

Este projeto está sob a licença definida no arquivo [LICENSE](LICENSE).
