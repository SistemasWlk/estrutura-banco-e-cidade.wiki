# Estrutura

```sql

                      Table "cadastro.iptuant"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j40_matric | integer               |           | not null | 0
 j40_refant | character varying(20) |           |          | 
Indexes:
    "iptuant_matr_pk" PRIMARY KEY, btree (j40_matric)
Foreign-key constraints:
    "iptuant_matric_fk" FOREIGN KEY (j40_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                         descricao                                         | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------------------------------------------------------------+-------+------------
     29 | iptuant                                  | cadastro para identificar as matricula quando troca oo nunmero nas conversoes de sistemas | j40   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                descricao                |    rotulo     
--------+------------------------------------------+------------------------------------------+-----------------------------------------+---------------
    148 | j40_matric                               | int4                                     | Matricula do imovel                     | Matricula
    149 | j40_refant                               | varchar(20)                              | Codigo da matricula no sistema anterior | Ref. Anterior

```

# Exemplo

`select * from iptuant limit 1`

```sql

-[ RECORD 1 ]-----------------
j40_matric | 84212
j40_refant | 42894332450531000

```