# Estrutura

```sql

                Table "issqn.clasativ"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q82_ativ   | integer |           | not null | 0
 q82_classe | integer |           | not null | 0
Indexes:
    "clasativ_ativ_clas_pk" PRIMARY KEY, btree (q82_ativ, q82_classe)
    "clasativ_classe_in" btree (q82_classe)
Foreign-key constraints:
    "clasativ_ativ_fk" FOREIGN KEY (q82_ativ) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    "clasativ_classe_fk" FOREIGN KEY (q82_classe) REFERENCES classe(q12_classe) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao       | sigla |  dataincl  
--------+------------------------------------------+-----------------------+-------+------------
     56 | clasativ                                 | classes por atividade | q82   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao      |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------+---------------------
    306 | q82_ativ                                 | int4                                     | codigo da atividade | codigo da atividade
    307 | q82_classe                               | int4                                     | codigo da classe    | codigo da classe

```

# Exemplo

`select * from clasativ limit 1`

```sql

-[ RECORD 1 ]---------
q82_ativ   | 522909905
q82_classe | 5

```