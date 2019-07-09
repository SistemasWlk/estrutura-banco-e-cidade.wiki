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

 codarq |                 nomearq                  |                           descricao                           | sigla |  dataincl  |   rotulo   
--------+------------------------------------------+---------------------------------------------------------------+-------+------------+------------
     20 | loteam                                   | Cadastro dos Loteamentos Incluidos e liberados pelo Municipio | j34   | 2003-01-01 | Loteamento

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |           descricao           |     rotulo      
--------+------------------------------------------+------------------------------------------+-------------------------------+-----------------
     87 | j34_descr                                | varchar(40)                              | Descrição do loteamento       | Descrição
     88 | j34_areacc                               | float8                                   | Área construída do Condomínio | Área Construída
     89 | j34_areapc                               | float8                                   | Área Pública do Condomínio    | Área Pública
     90 | j34_areato                               | float8                                   | Área total do Condomínio      | Área Total
     86 | j34_loteam                               | int4                                     | Código do Loteamento          | Cód. Loteamento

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