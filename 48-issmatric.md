# Estrutura

```sql

                Table "issqn.issmatric"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q05_inscr  | integer |           | not null | 0
 q05_matric | integer |           | not null | 0
 q05_idcons | integer |           |          | 0
Indexes:
    "issmatric_matr_insc_pk" PRIMARY KEY, btree (q05_matric, q05_inscr)
    "issmatric_matric_in" btree (q05_matric)
Foreign-key constraints:
    "issmatric_inscr_fk" FOREIGN KEY (q05_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
    "issmatric_matric_idcons_fk" FOREIGN KEY (q05_matric, q05_idcons) REFERENCES iptuconstr(j39_matric, j39_idcons) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                      descricao                       | sigla |  dataincl  
--------+------------------------------------------+------------------------------------------------------+-------+------------
     46 | issmatric                                | Matricula no cadastro tecnico municipal da inscricao | q05   | 2013-02-06

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |               descricao                |   rotulo   
--------+------------------------------------------+------------------------------------------+----------------------------------------+------------
    325 | q05_inscr                                | int4                                     | inscricao                              | inscricao
    324 | q05_matric                               | int4                                     | Matricula                              | Matricula
   4798 | q05_idcons                               | int4                                     | Código para identificar as construções | Construção

```

# Exemplo

`select * from issmatric limit 1`

```sql

-[ RECORD 1 ]------
q05_inscr  | 50005
q05_matric | 123018
q05_idcons | 1

```