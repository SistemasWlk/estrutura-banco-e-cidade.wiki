# Estrutura

```sql

               Table "diversos.diverimportareg"
      Column       |  Type   | Collation | Nullable | Default 
-------------------+---------+-----------+----------+---------
 dv12_sequencial   | integer |           | not null | 0
 dv12_diversos     | integer |           | not null | 0
 dv12_diverimporta | bigint  |           |          | 0
Indexes:
    "diverimportareg_sequ_pk" PRIMARY KEY, btree (dv12_sequencial)
    "diverimportareg_diverimporta_in" btree (dv12_diverimporta)
    "diverimportareg_diversos_in" btree (dv12_diversos)
Foreign-key constraints:
    "diverimportareg_diverimporta_fk" FOREIGN KEY (dv12_diverimporta) REFERENCES diverimporta(dv11_sequencial)
    "diverimportareg_diversos_fk" FOREIGN KEY (dv12_diversos) REFERENCES diversos(dv05_coddiver)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |             descricao             | sigla |  dataincl  |     rotulo      
--------+------------------------------------------+-----------------------------------+-------+------------+-----------------
   3294 | diverimportareg                          | Registros das dividas importadas  | dv12  | 2012-01-17 | diverimportareg

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                 |       rotulo       
--------+------------------------------------------+------------------------------------------+-------------------------------------------+--------------------
  18612 | dv12_diversos                            | int4                                     | Código do diversos                        | Código do diversos
  18611 | dv12_diverimporta                        | int8                                     | Sequencial do registro de importação      | Código
  18610 | dv12_sequencial                          | int4                                     | Código sequencial dos registros da divida | Código

```

# Exemplo

`select * from diverimportareg limit 1`

```sql

```