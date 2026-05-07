# Arquitetura do Projeto

## Visão Geral

O projeto segue a arquitetura Medalhão, onde os dados passam por camadas de qualidade crescente.

## Camadas

### Landing Zone
- Bucket MinIO: `landing-zone`
- Formato: CSV
- Origem: SQL Server 2025
- 11 tabelas extraídas

### Bronze
- Bucket MinIO: `bronze`
- Formato: Delta Lake
- Suporte a INSERT, UPDATE, DELETE
- Histórico completo de transações (Time Travel)

## Banco de Dados - SeguroDB

Banco de dados de uma seguradora com as seguintes tabelas:

| Tabela | Registros |
|--------|-----------|
| regiao | 5 |
| estado | 27 |
| municipio | 5570 |
| marca | 10 |
| modelo | 100 |
| cliente | 20010 |
| endereco | 20010 |
| telefone | 20010 |
| carro | 10002 |
| apolice | 10000 |
| sinistro | 10000 |

## Fluxo de Dados

1. **Extração**: SQL Server → CSV (MinIO landing-zone)
2. **Conversão**: CSV → Delta Lake (MinIO bronze)
3. **DML**: INSERT, UPDATE, DELETE nas tabelas Delta
4. **Time Travel**: Consulta de versões anteriores
