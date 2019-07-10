# Estrutura

```sql

                Table "issqn.atividcbo"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q75_ativid | integer |           | not null | 0
 q75_rhcbo  | integer |           | not null | 0
Indexes:
    "atividcbo_ativ_rhcb_pk" PRIMARY KEY, btree (q75_ativid, q75_rhcbo)
Foreign-key constraints:
    "atividcbo_ativid_fk" FOREIGN KEY (q75_ativid) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    "atividcbo_rhcbo_fk" FOREIGN KEY (q75_rhcbo) REFERENCES rhcbo(rh70_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao | sigla |  dataincl  |  rotulo   
--------+------------------------------------------+-----------+-------+------------+-----------
   1755 | atividcbo                                | atividcbo | q75   | 2007-07-19 | atividcbo

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |   descricao   |   rotulo   
--------+------------------------------------------+------------------------------------------+---------------+------------
  10193 | q75_ativid                               | int4                                     | Atividade     | Atividade
  10194 | q75_rhcbo                                | int4                                     | Código da CBO | Código CBO

```

# Exemplo

`select * from atividcbo limit 1`

```sql

-[ RECORD 1 ]--------
q75_ativid | 22110501
q75_rhcbo  | 1454

```