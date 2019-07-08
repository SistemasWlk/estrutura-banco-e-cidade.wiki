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

-[ RECORD 1 ]------------------------------------------------------------------
codarq      | 16
nomearq     | setor                                   
descricao   | Cadastro dos setores que identificao os lotes incluido no sistema
sigla       | j30  
dataincl    | 2003-01-01

```

## Campos

```sql

-[ RECORD 1 ]---------------------------------------
codcam    | 71
nomecam   | j30_codi                                
conteudo  | char(4)                                 
descricao | Codigo que identifica um setor
rotulo    | Setor
-[ RECORD 2 ]---------------------------------------
codcam    | 72
nomecam   | j30_descr                               
conteudo  | varchar(40)                             
descricao | Descricao do setor
rotulo    | Descricao
-[ RECORD 3 ]---------------------------------------
codcam    | 651
nomecam   | j30_alipre                              
conteudo  | float8                                  
descricao | Aliquota para imóveis tipo predial
rotulo    | Alíquota Predial
-[ RECORD 4 ]---------------------------------------
codcam    | 652
nomecam   | j30_aliter                              
conteudo  | float8                                  
descricao | Alíquota para ímóveis tipo territorial
rotulo    | Alíquota Territorial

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