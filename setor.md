# Estrutura

```sql

                       Table "cadastro.setor"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j30_codi   | character(4)          |           | not null | 
 j30_descr  | character varying(40) |           |          | 
 j30_alipre | double precision      |           |          | 0
 j30_aliter | double precision      |           |          | 0
Indexes:
    "setor_codi_pk" PRIMARY KEY, btree (j30_codi)
Referenced by:
    TABLE "face" CONSTRAINT "face_setor_fk" FOREIGN KEY (j37_setor) REFERENCES setor(j30_codi) MATCH FULL DEFERRABLE
    TABLE "lote" CONSTRAINT "lote_setor_fk" FOREIGN KEY (j34_setor) REFERENCES setor(j30_codi) MATCH FULL DEFERRABLE
    TABLE "zonassetorvalor" CONSTRAINT "zonassetorvalor_setor_fk" FOREIGN KEY (j141_setor) REFERENCES setor(j30_codi)

```

# Dados sobre estrutura

## Tabelas

```sql

 codarq |                 nomearq                  |                             descricao                             | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------------------------------------+-------+------------
     16 | setor                                    | Cadastro dos setores que identificao os lotes incluido no sistema | j30   | 2003-01-01

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |               descricao                |        rotulo        
--------+------------------------------------------+------------------------------------------+----------------------------------------+----------------------
     71 | j30_codi                                 | char(4)                                  | Codigo que identifica um setor         | Setor
     72 | j30_descr                                | varchar(40)                              | Descricao do setor                     | Descricao
    651 | j30_alipre                               | float8                                   | Aliquota para imóveis tipo predial     | Alíquota Predial
    652 | j30_aliter                               | float8                                   | Alíquota para ímóveis tipo territorial | Alíquota Territorial

```

# Exemplo

`select * from setor limit 1`

```sql

-[ RECORD 1 ]------------------------
j30_codi   | 0999
j30_descr  | 0999 - ANTIGO SETOR 0000
j30_alipre | 0
j30_aliter | 0

```