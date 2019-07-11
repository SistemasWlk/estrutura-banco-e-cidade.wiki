# Estrutura

```sql

               Table "caixa.arreinstit"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 k00_numpre | integer |           |          | 0
 k00_instit | integer |           | not null | 0
Indexes:
    "arreinstit_numpre_instit_uk" UNIQUE, btree (k00_numpre, k00_instit)
    "arreinstit_instit_in" btree (k00_instit)
Foreign-key constraints:
    "arreinstit_instit_fk" FOREIGN KEY (k00_instit) REFERENCES db_config(codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao               | sigla |  dataincl  |                rotulo                
--------+------------------------------------------+--------------------------------------+-------+------------+--------------------------------------
   1820 | arreinstit                               | Instituição do Código de Arrecadação | k00   | 2007-09-19 | Instituição do Código de Arrecadação

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    |   rotulo    
--------+------------------------------------------+------------------------------------------+------------------------------------------------+-------------
    361 | k00_numpre                               | int4                                     | Número de Arrecadação que identifica um débito | Numpre
  10555 | k00_instit                               | int4                                     | Instituição                                    | Instituição

```

# Exemplo

`select * from arreinstit limit 1`

```sql

-[ RECORD 1 ]---
k00_numpre | 146
k00_instit | 1

```