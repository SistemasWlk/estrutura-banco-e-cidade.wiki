# Estrutura

```sql

              Table "diversos.diverimportaold"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 dv13_sequencial | bigint  |           | not null | 0
 dv13_diversos   | integer |           | not null | 0
 dv13_numpre     | bigint  |           | not null | 0
 dv13_numpar     | bigint  |           | not null | 0
 dv13_receita    | integer |           |          | 0
Indexes:
    "diverimportaold_sequ_pk" PRIMARY KEY, btree (dv13_sequencial)
    "diversos_diversos_in" btree (dv13_diversos)
    "tabrec_receita_in" btree (dv13_receita)
Foreign-key constraints:
    "diverimportaold_diversos_fk" FOREIGN KEY (dv13_diversos) REFERENCES diversos(dv05_coddiver)
    "diverimportaold_receita_fk" FOREIGN KEY (dv13_receita) REFERENCES tabrec(k02_codigo)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |           descricao           | sigla |  dataincl  |     rotulo      
--------+------------------------------------------+-------------------------------+-------+------------+-----------------
   3295 | diverimportaold                          | Guarda os numpres anteriores  | dv13  | 2012-01-17 | diverimportaold

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                descricao                |       rotulo       
--------+------------------------------------------+------------------------------------------+-----------------------------------------+--------------------
  18614 | dv13_diversos                            | int4                                     | Código do diversos                      | Código do diversos
  18615 | dv13_numpre                              | int8                                     | Numpre da divida antes de ser importada | Numpre
  18616 | dv13_numpar                              | int8                                     | Numpar da divida                        | Numpar
  18617 | dv13_receita                             | int4                                     | Código da Receita                       | Receita
  18613 | dv13_sequencial                          | int8                                     | Código sequencial dos registros         | Código

```

# Exemplo

`select * from diverimportaold limit 1`

```sql

```