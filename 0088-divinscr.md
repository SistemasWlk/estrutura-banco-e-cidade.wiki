# Estrutura

```sql

                Table "divida.divinscr"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 v01_coddiv | integer |           | not null | 0
 v01_inscr  | integer |           | not null | 0
Indexes:
    "divinscr_codd_pk" PRIMARY KEY, btree (v01_coddiv)
    "divinscr_inscr_in" btree (v01_inscr)
Foreign-key constraints:
    "divinscr_coddiv_fk" FOREIGN KEY (v01_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    "divinscr_inscr_fk" FOREIGN KEY (v01_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      | sigla |  dataincl  
--------+------------------------------------------+---------------------+-------+------------
     98 | divinscr                                 | inscricao da divida | v01   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                                          descricao                                                                                           |       rotulo       
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------
    508 | v01_coddiv                               | int4                                     | codigo sequencial para cada divida ativa lancada, onde por exemplo, se uma matricula tiver divida lancada de iptu 2000 e 2001, serao 2 registros lancados com 2 codigos de divida diferentes | codigo da divida
    525 | v01_inscr                                | int4                                     | inscricao do issqn                                                                                                                                                                           | inscricao do issqn

```

# Exemplo

`select * from divinscr limit 1`

```sql

-[ RECORD 1 ]-----
v01_coddiv | 1
v01_inscr  | 40932

```