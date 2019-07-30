# Estrutura

```sql

                Table "fiscal.autoinscr"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 y52_codauto | integer |           | not null | 0
 y52_inscr   | integer |           | not null | 0
Indexes:
    "autoinscr_coda_pk" PRIMARY KEY, btree (y52_codauto)
Foreign-key constraints:
    "autoinscr_codauto_fk" FOREIGN KEY (y52_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "autoinscr_inscr_fk" FOREIGN KEY (y52_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                       descricao                        |  dataincl  |  rotulo   
--------+------------------------------------------+--------------------------------------------------------+------------+-----------
    702 | autoinscr                                | Número da Inscrição do issqn para lançamento do débito | 2004-07-19 | autoinscr

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |         descricao          |           rotulo           
--------+------------------------------------------+------------------------------------------+----------------------------+----------------------------
   4997 | y52_codauto                              | int4                                     | Código do Auto de Infração | Código do Auto de Infração
   4998 | y52_inscr                                | int4                                     | Inscricao no issqn         | Inscricao

```

# Exemplo

`select * from autoinscr limit 1`

```sql

-[ RECORD 1 ]-----
y52_codauto | 1
y52_inscr   | 2474

```