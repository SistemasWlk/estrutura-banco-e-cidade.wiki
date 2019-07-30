# Estrutura

```sql

                Table "fiscal.procfiscalprot"
      Column       |  Type   | Collation | Nullable | Default 
-------------------+---------+-----------+----------+---------
 y105_sequencial   | integer |           | not null | 0
 y105_procfiscal   | integer |           | not null | 0
 y105_protprocesso | integer |           | not null | 0
Indexes:
    "procfiscalprot_sequ_pk" PRIMARY KEY, btree (y105_sequencial)
Foreign-key constraints:
    "procfiscalprot_procfiscal_fk" FOREIGN KEY (y105_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE
    "procfiscalprot_protprocesso_fk" FOREIGN KEY (y105_protprocesso) REFERENCES protprocesso(p58_codproc) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao    |  dataincl  |     rotulo     
--------+------------------------------------------+----------------+------------+----------------
   2089 | procfiscalprot                           | procfiscalprot | 2008-08-20 | procfiscalprot

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao      |     rotulo      
--------+------------------------------------------+------------------------------------------+--------------------+-----------------
  12055 | y105_procfiscal                          | int4                                     | Processo Fiscal    | Processo Fiscal
  12054 | y105_protprocesso                        | int4                                     | Código do processo | Processo
  12053 | y105_sequencial                          | int4                                     | codigo             | Código

```

# Exemplo

`select * from procfiscalprot limit 1`

```sql
```