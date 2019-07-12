# Estrutura

```sql

                   Table "issqn.atividcnae"
      Column       |  Type   | Collation | Nullable | Default 
-------------------+---------+-----------+----------+---------
 q74_cnaeanalitica | integer |           | not null | 0
 q74_ativid        | integer |           | not null | 0
Indexes:
    "atividcnae_cnae_ativ_pk" PRIMARY KEY, btree (q74_cnaeanalitica, q74_ativid)
Foreign-key constraints:
    "atividcnae_ativid_fk" FOREIGN KEY (q74_ativid) REFERENCES ativid(q03_ativ) MATCH FULL DEFERRABLE
    "atividcnae_cnaeanalitica_fk" FOREIGN KEY (q74_cnaeanalitica) REFERENCES cnaeanalitica(q72_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  | descricao  | sigla |  dataincl  |   rotulo   
--------+------------------------------------------+------------+-------+------------+------------
   1754 | atividcnae                               | atividcnae | q74   | 2007-07-19 | atividcnae

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                 descricao                 |  rotulo   
--------+------------------------------------------+------------------------------------------+-------------------------------------------+-----------
  10191 | q74_cnaeanalitica                        | int4                                     | Código sequencial da tabela cnaeanalitica | Código
  10192 | q74_ativid                               | int4                                     | Atividade                                 | Atividade

```

# Exemplo

`select * from atividcnae limit 1`

```sql

-[ RECORD 1 ]-----+---------
q74_cnaeanalitica | 8
q74_ativid        | 11300000

```