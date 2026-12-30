
## 🗄️ Camada Data:

Responsável por armazenar todos os arquivos gerados ou utilizados durante o projeto, como `CSV`, `Parquet` e `SQL`, seguindo a arquitetura Medalhão, dividida em três camadas:

- **Bronze:** armazena os dados brutos, preservando sua estrutura e conteúdo original, sem transformações.
- **Silver:** armazena os dados tratados, limpos e padronizados, com correções de inconsistências e validações de qualidade.
- **Gold:** armazena os dados prontos para consumo, contendo agregações, consultas e indicadores preparados para análises e tomadas de decisão.

O objetivo é garantir a **organização, rastreabilidade e integridade dos dados**, estruturando seu ciclo de vida desde a extração até o consumo final.
