# Estrutura

```sql

                     Table "divida.certdiv"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 v14_certid | integer          |           | not null | 0
 v14_coddiv | integer          |           | not null | 0
 v14_vlrhis | double precision |           |          | 0
 v14_vlrcor | double precision |           |          | 0
 v14_vlrjur | double precision |           |          | 0
 v14_vlrmul | double precision |           |          | 0
Indexes:
    "certdiv_cert_codd_pk" PRIMARY KEY, btree (v14_certid, v14_coddiv)
    "certdiv_coddiv_in" btree (v14_coddiv)
Foreign-key constraints:
    "certdiv_certid_fk" FOREIGN KEY (v14_certid) REFERENCES certid(v13_certid) MATCH FULL DEFERRABLE
    "certdiv_coddiv_fk" FOREIGN KEY (v14_coddiv) REFERENCES divida(v01_coddiv) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |         descricao          | sigla |  dataincl  
--------+------------------------------------------+----------------------------+-------+------------
    101 | certdiv                                  | certidoes de divida normal | v14   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |    descricao     |      rotulo      
--------+------------------------------------------+------------------------------------------+------------------+------------------
    531 | v14_certid                               | int4                                     | certidao         | certidão
    532 | v14_coddiv                               | int4                                     | codigo da divida | codigo da divida
    533 | v14_vlrhis                               | float8                                   | valor historico  | valor historico
    534 | v14_vlrcor                               | float8                                   | valor corrigido  | valor corrigido
    535 | v14_vlrjur                               | float8                                   | valor dos juros  | valor dos juros
    536 | v14_vlrmul                               | float8                                   | valor da multa   | valor da multa

```

# Exemplo

`select * from certdiv limit 1`

```sql

-[ RECORD 1 ]------
v14_certid | 6218
v14_coddiv | 3
v14_vlrhis | 161.07
v14_vlrcor | 161.07
v14_vlrjur | 0
v14_vlrmul | 0

```