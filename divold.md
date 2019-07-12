# Estrutura

```sql

                   Table "divida.divold"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 k10_sequencial | integer |           | not null | 0
 k10_coddiv     | integer |           | not null | 0
 k10_numpre     | integer |           |          | 0
 k10_numpar     | integer |           |          | 0
 k10_receita    | integer |           | not null | 0
Indexes:
    "divold_sequ_pk" PRIMARY KEY, btree (k10_sequencial)
    "divold_k10_coddiv_in" btree (k10_coddiv)
    "divold_np_in" btree (k10_numpre)
Foreign-key constraints:
    "divold_coddiv_fk" FOREIGN KEY (k10_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    "divold_receita_fk" FOREIGN KEY (k10_receita) REFERENCES tabrec(k02_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                        descricao                        | sigla |  dataincl  | rotulo 
--------+------------------------------------------+---------------------------------------------------------+-------+------------+--------
   1215 | divold                                   | guarda numpre antigo com codigo da divida para controle | k10   | 2005-08-26 | divold

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                                          descricao                                                                                           |          rotulo          
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------
   7316 | k10_coddiv                               | int4                                     | codigo sequencial para cada divida ativa lancada, onde por exemplo, se uma matricula tiver divida lancada de iptu 2000 e 2001, serao 2 registros lancados com 2 codigos de divida diferentes | codigo da divida
   7317 | k10_numpre                               | int4                                     | Número de Arrecadação que identifica um débito.\r                                                                                                                                           +| Numpre Antigo(arreold)
        |                                          |                                          | Numpre Antigo(arreold)                                                                                                                                                                       | 
   7318 | k10_numpar                               | int4                                     | Número que identifica a Parcela de um determinado débito. Parcela Antiga(arreold)                                                                                                            | Parcela Antiga(arreold)
   7319 | k10_receita                              | int4                                     | codigo da receita(antes)                                                                                                                                                                     | codigo da receita(antes)
   9208 | k10_sequencial                           | int4                                     | Sequencial                                                                                                                                                                                   | Sequencial

```

# Exemplo

`select * from divold limit 1`

```sql

-[ RECORD 1 ]--+--------
k10_sequencial | 27
k10_coddiv     | 1125191
k10_numpre     | 504416
k10_numpar     | 1
k10_receita    | 105

```