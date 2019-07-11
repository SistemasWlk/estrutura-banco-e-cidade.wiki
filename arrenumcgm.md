# Estrutura

```sql

               Table "caixa.arrenumcgm"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 k00_numcgm | integer |           | not null | 0
 k00_numpre | integer |           | not null | 0
Indexes:
    "arrenumcgm_nump_numc_pk" PRIMARY KEY, btree (k00_numpre, k00_numcgm)
    "arrenumcgm_cgm_in" btree (k00_numcgm)
Foreign-key constraints:
    "arrenumcgm_numcgm_fk" FOREIGN KEY (k00_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE
Triggers:
    tg_arrenumcgm_exc AFTER DELETE ON arrenumcgm FOR EACH ROW EXECUTE PROCEDURE fc_arrenumcgm_exc()
    tg_arrenumcgm_inc AFTER INSERT ON arrenumcgm FOR EACH ROW EXECUTE PROCEDURE fc_arrenumcgm_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |          descricao          | sigla |  dataincl  |           rotulo            
--------+------------------------------------------+-----------------------------+-------+------------+-----------------------------
    511 | arrenumcgm                               | Grava os numpres dos cgm´s. | k00   | 2004-04-21 | Grava os numpres dos cgm´s.

```

## Campos
 
```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    | rotulo 
--------+------------------------------------------+------------------------------------------+------------------------------------------------+--------
    372 | k00_numcgm                               | int4                                     | cgm                                            | cgm
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito | Numpre

```

# Exemplo

`select * from arrenumcgm limit 1`

```sql

-[ RECORD 1 ]--------
k00_numcgm | 13708
k00_numpre | 20757220

```