# Estrutura

```sql

                   Table "issqn.issvarsemmov"
     Column     |     Type     | Collation | Nullable | Default 
----------------+--------------+-----------+----------+---------
 q08_sequencial | integer      |           | not null | 0
 q08_usuario    | integer      |           |          | 0
 q08_data       | date         |           |          | 
 q08_hora       | character(5) |           |          | 
 q08_tipolanc   | integer      |           |          | 0
Indexes:
    "issvarsemmov_sequ_pk" PRIMARY KEY, btree (q08_sequencial)
Referenced by:
    TABLE "issvarsemmovreg" CONSTRAINT "issvarsemmovreg_issvarsemmov_fk" FOREIGN KEY (q15_issvarsemmov) REFERENCES issvarsemmov(q08_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |          descricao           | sigla |  dataincl  |            rotulo            
--------+------------------------------------------+------------------------------+-------+------------+------------------------------
   1722 | issvarsemmov                             | issqn variável sem movimento | q08   | 2007-05-16 | issqn variável sem movimento

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                  descricao                  |       rotulo       
--------+------------------------------------------+------------------------------------------+---------------------------------------------+--------------------
  10027 | q08_usuario                              | int4                                     | Usuário                                     | Usuário
  10028 | q08_data                                 | date                                     | Data da inclusão sem movimento              | Data
  10029 | q08_hora                                 | char(5)                                  | Hora                                        | Hora
  10030 | q08_tipolanc                             | int4                                     | Tipo de lançamento, 0 - dbportal, 1- dbpref | Tipo de lançamento
  10026 | q08_sequencial                           | int4                                     | Sequencial                                  | Sequencial

```

# Exemplo

`select * from issvarsemmov limit 1`

```sql

-[ RECORD 1 ]--+-----------
q08_sequencial | 1
q08_usuario    | 197
q08_data       | 2012-04-02
q08_hora       | 15:41
q08_tipolanc   | 0

```