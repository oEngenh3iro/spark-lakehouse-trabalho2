# 01 - Extração SQL Server → MinIO

## Objetivo
Extrair todas as tabelas do SQL Server e salvar como CSV no MinIO.

## O que faz
- Conecta ao SQL Server e ao MinIO
- Lê cada tabela com Pandas
- Salva como CSV no bucket `landing-zone`

## Resultado
11 arquivos CSV no bucket `landing-zone` do MinIO.
