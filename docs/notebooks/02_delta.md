# 02 - CSV para Delta Lake

## Objetivo
Converter os CSVs do MinIO para o formato Delta Lake.

## O que faz
- Inicia uma SparkSession com suporte a Delta Lake e MinIO
- Lê cada CSV do bucket `landing-zone`
- Salva no formato Delta Lake no bucket `bronze`

## Resultado
11 tabelas Delta Lake no bucket `bronze` do MinIO.
