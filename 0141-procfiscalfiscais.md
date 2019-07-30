# Estrutura

```sql

              Table "fiscal.procfiscalfiscais"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 y106_sequencial | integer |           | not null | 0
 y106_procfiscal | integer |           | not null | 0
 y106_cadfiscais | integer |           | not null | 0
 y106_principal  | boolean |           |          | false
Indexes:
    "procfiscalfiscais_sequ_pk" PRIMARY KEY, btree (y106_sequencial)
    "cadfiscais_procfiscal_un" UNIQUE, btree (y106_procfiscal, y106_cadfiscais)
Foreign-key constraints:
    "procfiscalfiscais_cadfiscais_fk" FOREIGN KEY (y106_cadfiscais) REFERENCES cadfiscais(id_usuario) MATCH FULL DEFERRABLE
    "procfiscalfiscais_procfiscal_fk" FOREIGN KEY (y106_procfiscal) REFERENCES procfiscal(y100_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao |  dataincl  | rotulo  
--------+------------------------------------------+-----------+------------+---------
   2087 | procfiscalfiscais                        | Fiscais   | 2008-08-20 | Fiscais

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |    descricao     |     rotulo      
--------+------------------------------------------+------------------------------------------+------------------+-----------------
  12044 | y106_sequencial                          | int4                                     | Código           | Código 
  12045 | y106_procfiscal                          | int4                                     | Processo Fiscal  | Processo Fiscal
  12046 | y106_cadfiscais                          | int4                                     | Fiscal           | Fiscal
  12074 | y106_principal                           | bool                                     | Fiscal principal | Principal

```

# Exemplo

`select * from procfiscalfiscais limit 1`

```sql
```