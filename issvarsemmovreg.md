# Estrutura

```sql

                Table "issqn.issvarsemmovreg"
      Column      |  Type   | Collation | Nullable | Default 
------------------+---------+-----------+----------+---------
 q15_sequencial   | integer |           | not null | 0
 q15_issvarsemmov | integer |           | not null | 0
 q15_issvar       | integer |           |          | 0
Indexes:
    "issvarsemmovreg_sequ_pk" PRIMARY KEY, btree (q15_sequencial)
Foreign-key constraints:
    "issvarsemmovreg_issvarsemmov_fk" FOREIGN KEY (q15_issvarsemmov) REFERENCES issvarsemmov(q08_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |            descricao             | sigla |  dataincl  |          rotulo           
--------+------------------------------------------+----------------------------------+-------+------------+---------------------------
   1723 | issvarsemmovreg                          | issqn variável sem mov. registro | q15   | 2007-05-16 | issqn variável sem movreg

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |               descricao                |            rotulo            
--------+------------------------------------------+------------------------------------------+----------------------------------------+------------------------------
  10032 | q15_issvarsemmov                         | int4                                     | codigo do issqn variável sem movimento | issqn variável sem movimento
  10033 | q15_issvar                               | int4                                     | codigo da Issvar                       | Issvar
  10031 | q15_sequencial                           | int4                                     | Sequencial                             | Sequencial

```

# Exemplo

`select * from issvarsemmovreg limit 1`

```sql

-[ RECORD 1 ]----+-----
q15_sequencial   | 1
q15_issvarsemmov | 1
q15_issvar       | 7867

```