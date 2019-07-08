# Estrutura

```sql

                       Table "cadastro.loteam"
   Column   |         Type          | Collation | Nullable | Default 
------------+-----------------------+-----------+----------+---------
 j34_loteam | integer               |           | not null | 0
 j34_descr  | character varying(40) |           |          | 
 j34_areacc | double precision      |           |          | 0
 j34_areapc | double precision      |           |          | 0
 j34_areato | double precision      |           |          | 0
Indexes:
    "loteam_lote_pk" PRIMARY KEY, btree (j34_loteam)
Referenced by:
    TABLE "loteamcgm" CONSTRAINT "loteamcgm_loteam_fk" FOREIGN KEY (j120_loteam) REFERENCES loteam(j34_loteam)
    TABLE "loteloteam" CONSTRAINT "loteloteam_loteam_fk" FOREIGN KEY (j34_loteam) REFERENCES loteam(j34_loteam) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

-[ RECORD 1 ]--------------------------------------------------------------
codarq      | 20
nomearq     | loteam                                  
descricao   | Cadastro dos Loteamentos Incluidos e liberados pelo Municipio
sigla       | j34  
dataincl    | 2003-01-01
rotulo      | Loteamento

```

## Campos

```sql

-[ RECORD 1 ]---------------------------------------
codcam    | 87
nomecam   | j34_descr                               
conteudo  | varchar(40)                             
descricao | Descrição do loteamento
rotulo    | Descrição
-[ RECORD 2 ]---------------------------------------
codcam    | 88
nomecam   | j34_areacc                              
conteudo  | float8                                  
descricao | Área construída do Condomínio
rotulo    | Área Construída
-[ RECORD 3 ]---------------------------------------
codcam    | 89
nomecam   | j34_areapc                              
conteudo  | float8                                  
descricao | Área Pública do Condomínio
rotulo    | Área Pública
-[ RECORD 4 ]---------------------------------------
codcam    | 90
nomecam   | j34_areato                              
conteudo  | float8                                  
descricao | Área total do Condomínio
rotulo    | Área Total
-[ RECORD 5 ]---------------------------------------
codcam    | 86
nomecam   | j34_loteam                              
conteudo  | int4                                    
descricao | Código do Loteamento
rotulo    | Cód. Loteamento

```

# Exemplo

`select * from loteam limit 1`

```sql

-[ RECORD 1 ]--------------------------------
j34_loteam | 1
j34_descr  | 0001 - AMELIA D COSTA FIGUEIREDO
j34_areacc | 0
j34_areapc | 0
j34_areato | 0

```