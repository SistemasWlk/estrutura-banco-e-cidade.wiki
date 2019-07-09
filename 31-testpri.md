# Estrutura

```sql

               Table "cadastro.testpri"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 j49_idbql  | integer |           | not null | 0
 j49_face   | integer |           | not null | 0
 j49_codigo | integer |           |          | 0
Indexes:
    "testpri_idbq_face_pk" PRIMARY KEY, btree (j49_idbql, j49_face)
    "testpri_codigo_in" btree (j49_codigo)
Foreign-key constraints:
    "testpri_codigo_fk" FOREIGN KEY (j49_codigo) REFERENCES ruas(j14_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                 descricao                  | sigla |  dataincl  
--------+------------------------------------------+--------------------------------------------+-------+------------
     25 | testpri                                  | Testada principal ou testadas principais\r+| j49   | 2003-01-01
        |                                          |                                            |       | 

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao            | rotulo  
--------+------------------------------------------+------------------------------------------+---------------------------------+---------
    134 | j49_idbql                                | int4                                     | Codigo de identificacao do Lote | Id Lote
    135 | j49_face                                 | int4                                     | Codigo da face de quadra        | Face
    136 | j49_codigo                               | int4                                     | Codigo da rua no cadastro ruas  | Rua

```

# Exemplo

`select * from testpri limit 1`

```sql

-[ RECORD 1 ]-----
j49_idbql  | 47380
j49_face   | 14653
j49_codigo | 358

```