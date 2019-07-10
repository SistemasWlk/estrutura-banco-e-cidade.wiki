# Estrutura

```sql

                    Table "caixa.arrematric"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 k00_numpre | integer          |           | not null | 0
 k00_matric | integer          |           | not null | 0
 k00_perc   | double precision |           |          | 100
Indexes:
    "arrematric_nump_matr_pk" PRIMARY KEY, btree (k00_numpre, k00_matric)
    "arrematric_matric_in" btree (k00_matric)
Foreign-key constraints:
    "arrematric_matric_fk" FOREIGN KEY (k00_matric) REFERENCES iptubase(j01_matric) MATCH FULL DEFERRABLE
Triggers:
    tg_arrematric_alt AFTER UPDATE ON arrematric FOR EACH ROW EXECUTE PROCEDURE fc_arrematric_alt()
    tg_arrematric_inc AFTER INSERT ON arrematric FOR EACH ROW EXECUTE PROCEDURE fc_arrematric_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      | sigla |  dataincl  
--------+------------------------------------------+---------------------+-------+------------
     87 | arrematric                               | matricula do numpre | k00   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                          descricao                                           |             rotulo              
--------+------------------------------------------+------------------------------------------+----------------------------------------------------------------------------------------------+---------------------------------
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito                                               | Numpre
    489 | k00_matric                               | int4                                     | Matricula para identificar a origem do débito que relaciona com o Cadastro Técnico Municipal | Matrícula
   5195 | k00_perc                                 | float8                                   | Percentual em relação ao débito                                                              | Percentual em relação ao débito

```

# Exemplo

`select * from socios limit 1`

```sql

-[ RECORD 1 ]-------
k00_numpre | 1222763
k00_matric | 56
k00_perc   | 100

```