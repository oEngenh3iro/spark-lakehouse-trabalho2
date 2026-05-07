# Spark Lakehouse - Trabalho 2

Projeto desenvolvido para a disciplina de Engenharia de Dados.

## Objetivo

Implementar um pipeline de dados completo utilizando Apache Spark, MinIO e SQL Server, convertendo dados relacionais para o formato Delta Lake.

## Arquitetura
## Tecnologias

- Apache Spark 3.5
- Delta Lake 3.2
- MinIO (Object Storage)
- SQL Server 2025
- Python 3.11
- Docker

## Como Executar

### Pré-requisitos
- Docker e Docker Compose
- Python 3.11
- Java 17
- UV (gerenciador de pacotes)

### Passos

```bash
# 1. Clonar o repositório
git clone https://github.com/oEngenh3iro/spark-lakehouse-trabalho2.git
cd spark-lakehouse-trabalho2

# 2. Subir os containers
docker compose up -d

# 3. Criar ambiente virtual
uv venv --python 3.11
source .venv/bin/activate
uv sync

# 4. Abrir o JupyterLab
jupyter lab
```

Execute os notebooks na ordem: 00 → 01 → 02 → 03
