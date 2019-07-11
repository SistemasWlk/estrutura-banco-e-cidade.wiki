# Estrutura

```sql

               Table "divida.divmatric"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 v01_coddiv | integer |           | not null | 0
 v01_matric | integer |           | not null | 0
Indexes:
    "divmatric_codd_pk" PRIMARY KEY, btree (v01_coddiv)
    "divmatric_matric_in" btree (v01_matric)
Foreign-key constraints:
    "divmatric_coddiv_fk" FOREIGN KEY (v01_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE
    "divmatric_matric_fk" FOREIGN KEY (v01_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      | sigla |  dataincl  
--------+------------------------------------------+---------------------+-------+------------
     97 | divmatric                                | matricula da divida | v01   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                                                                          descricao                                                                                           |              rotulo               
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------------------
    508 | v01_coddiv                               | int4                                     | codigo sequencial para cada divida ativa lancada, onde por exemplo, se uma matricula tiver divida lancada de iptu 2000 e 2001, serao 2 registros lancados com 2 codigos de divida diferentes | codigo da divida
    524 | v01_matric                               | int4                                     | matricula do cadastro imobiliário                                                                                                                                                            | matricula do cadastro imobiliário

```

# Exemplo

`select * from divmatric limit 1`

```sql

-[ RECORD 1 ]-----
v01_coddiv | 34110
v01_matric | 2107

```