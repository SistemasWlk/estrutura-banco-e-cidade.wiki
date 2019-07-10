# Estrutura

```sql

                      Table "issqn.socios"
   Column    |       Type       | Collation | Nullable | Default 
-------------+------------------+-----------+----------+---------
 q95_cgmpri  | integer          |           | not null | 0
 q95_numcgm  | integer          |           | not null | 0
 q95_perc    | double precision |           |          | 0
 q95_tipo    | integer          |           |          | 
 q95_datainc | date             |           |          | 
Indexes:
    "socios_numc_cgmp_pk" PRIMARY KEY, btree (q95_numcgm, q95_cgmpri)
    "socios_cgmpri_in" btree (q95_cgmpri)
    "socios_numcgm_in" btree (q95_numcgm)
Triggers:
    tg_socios_numcgm_alt AFTER UPDATE ON socios FOR EACH ROW EXECUTE PROCEDURE fc_socios_numcgm_alt()
    tg_socios_numcgm_exc AFTER DELETE ON socios FOR EACH ROW EXECUTE PROCEDURE fc_socios_numcgm_exc()
    tg_socios_numcgm_inc AFTER INSERT ON socios FOR EACH ROW EXECUTE PROCEDURE fc_socios_numcgm_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |     descricao     | sigla |  dataincl  
--------+------------------------------------------+-------------------+-------+------------
     66 | socios                                   | socios da empresa | q95   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao             |      rotulo       
--------+------------------------------------------+------------------------------------------+----------------------------------+-------------------
   3414 | q95_cgmpri                               | int4                                     | Numcgm da empresa.               | Numcgm da Empresa
    290 | q95_numcgm                               | int4                                     | numero do CGM                    | Numero do CGM
    647 | q95_perc                                 | float8                                   | participação do sócio na empresa | Valor do capital
  16684 | q95_tipo                                 | int4                                     | Tipo de Sócio                    | Tipo de Sócio

```

# Exemplo

`select * from socios limit 1`

```sql

-[ RECORD 1 ]------
q95_cgmpri  | 76183
q95_numcgm  | 79300
q95_perc    | 0
q95_tipo    | 1
q95_datainc | 

```