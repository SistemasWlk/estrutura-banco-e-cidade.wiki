# Estrutura

```sql

              Table "fiscal.procfiscallevanta"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 y112_sequencial | integer |           | not null | 0
 y112_procfiscal | integer |           | not null | 0
 y112_levanta    | integer |           | not null | 0
Indexes:
    "procfiscallevanta_sequ_pk" PRIMARY KEY, btree (y112_sequencial)
Foreign-key constraints:
    "procfiscallevanta_levanta_fk" FOREIGN KEY (y112_levanta) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    "procfiscallevanta_procfiscal_fk" FOREIGN KEY (y112_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao              |  dataincl  |      rotulo       
--------+------------------------------------------+-------------------------------------+------------+-------------------
   2085 | procfiscallevanta                        | ligação da procfiscal com a levanta | 2008-08-20 | procfiscallevanta

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |    rotulo    
--------+------------------------------------------+------------------------------------------+------------------------+--------------
  12039 | y112_procfiscal                          | int4                                     | Procfiscal             | Fiscal
  12040 | y112_levanta                             | int4                                     | Código do Levantamento | Levantamento
  12038 | y112_sequencial                          | int4                                     | Código sequencial      | Código

```

# Exemplo

`select * from procfiscallevanta limit 1`

```sql
```