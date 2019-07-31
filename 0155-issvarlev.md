# Estrutura

```sql

                Table "issqn.issvarlev"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q18_codigo | integer |           | not null | 0
 q18_codlev | integer |           | not null | 0
Indexes:
    "issvarlev_codi_codl_pk" PRIMARY KEY, btree (q18_codigo, q18_codlev)
Foreign-key constraints:
    "issvarlev_codigo_fk" FOREIGN KEY (q18_codigo) REFERENCES issvar(q05_codigo) MATCH FULL DEFERRABLE
    "issvarlev_codlev_fk" FOREIGN KEY (q18_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao         |  dataincl  |          rotulo          
--------+------------------------------------------+--------------------------+------------+--------------------------
   1078 | issvarlev                                | Issvar dos Levantamentos | 2005-04-06 | Issvar dos Levantamentos

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    |    rotulo    
--------+------------------------------------------+------------------------------------------+------------------------------------------------+--------------
   6547 | q18_codigo                               | int4                                     | Número de Arrecadação que identifica um débito | Numpre
   6549 | q18_codlev                               | int4                                     | Código do Levantamento                         | Levantamento

```

# Exemplo

`select * from issvarlev limit 1`

```sql

-[ RECORD 1 ]-----
q18_codigo | 90067
q18_codlev | 28

```