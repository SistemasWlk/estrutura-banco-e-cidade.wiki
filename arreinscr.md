# Estrutura

```sql

                    Table "caixa.arreinscr"
   Column   |       Type       | Collation | Nullable | Default 
------------+------------------+-----------+----------+---------
 k00_numpre | integer          |           | not null | 0
 k00_inscr  | integer          |           | not null | 0
 k00_perc   | double precision |           |          | 100
Indexes:
    "arreinscr_nump_insc_pk" PRIMARY KEY, btree (k00_numpre, k00_inscr)
    "arreinscr_inscr_in" btree (k00_inscr)
Foreign-key constraints:
    "arreinscr_inscr_fk" FOREIGN KEY (k00_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
Triggers:
    tg_arreinscr_alt AFTER UPDATE ON arreinscr FOR EACH ROW EXECUTE PROCEDURE fc_arreinscr_alt()
    tg_arreinscr_inc AFTER INSERT ON arreinscr FOR EACH ROW EXECUTE PROCEDURE fc_arreinscr_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      | sigla |  dataincl  
--------+------------------------------------------+---------------------+-------+------------
     88 | arreinscr                                | inscricao do numpre | k00   | 2003-09-18

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                descricao                                |             rotulo              
--------+------------------------------------------+------------------------------------------+-------------------------------------------------------------------------+---------------------------------
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito                          | Numpre
    490 | k00_inscr                                | int4                                     | Inscrição do alvará para identificar a origem de um determinado débito. | Inscrição
   5195 | k00_perc                                 | float8                                   | Percentual em relação ao débito                                         | Percentual em relação ao débito

```

# Exemplo

`select * from arreinscr limit 1`

```sql

-[ RECORD 1 ]-------
k00_numpre | 1287003
k00_inscr  | 43523
k00_perc   | 100

```