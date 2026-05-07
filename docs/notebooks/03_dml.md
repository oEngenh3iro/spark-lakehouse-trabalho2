# 03 - Operações DML

## Objetivo
Demonstrar operações DML nas tabelas Delta Lake.

## Operações realizadas

### INSERT
- 3 novas marcas: TESLA, BYD, GWM
- 5 novos modelos: MODEL 3, MODEL Y, DOLPHIN, SONG PLUS, HAVAL H6
- 2 novos clientes

### UPDATE
- TESLA → TESLA MOTORS (via SQL)
- BYD → BYD AUTO (via DeltaTable API)
- Atualização de nome e CPF de cliente

### DELETE
- Marca GWM removida
- Cliente teste removido
- Modelo HAVAL H6 removido

### History e Time Travel
- Histórico completo de transações
- Leitura de versões anteriores com `versionAsOf`
