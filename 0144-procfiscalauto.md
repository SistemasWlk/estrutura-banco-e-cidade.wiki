# Estrutura

```sql

               Table "fiscal.procfiscalauto"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 y111_sequencial | integer |           | not null | 0
 y111_procfiscal | integer |           | not null | 0
 y111_auto       | integer |           | not null | 0
Indexes:
    "procfiscalauto_sequ_pk" PRIMARY KEY, btree (y111_sequencial)
Foreign-key constraints:
    "procfiscalauto_auto_fk" FOREIGN KEY (y111_auto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "procfiscalauto_procfiscal_fk" FOREIGN KEY (y111_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |            descricao             |  dataincl  |     rotulo     
--------+------------------------------------------+----------------------------------+------------+----------------
   2084 | procfiscalauto                           | Ligação do auto com a procfiscal | 2008-08-20 | procfiscalauto

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |         descricao          |           rotulo           
--------+------------------------------------------+------------------------------------------+----------------------------+----------------------------
  12037 | y111_procfiscal                          | int4                                     | Código sequencial          | Sequencial
  12036 | y111_auto                                | int4                                     | Código do Auto de Infração | Código do Auto de Infração
  12035 | y111_sequencial                          | int4                                     | Código sequencial          | Código

```

# Exemplo

`select * from procfiscalauto limit 1`

```sql
```