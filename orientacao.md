# Estrutura

```sql

                       Table "cadastro.orientacao"
     Column     |         Type          | Collation | Nullable | Default 
----------------+-----------------------+-----------+----------+---------
 j64_sequencial | integer               |           | not null | 0
 j64_descricao  | character varying(20) |           |          | 
Indexes:
    "orientacao_sequ_pk" PRIMARY KEY, btree (j64_sequencial)
Referenced by:
    TABLE "lotedist" CONSTRAINT "lotedist_orientacao_fk" FOREIGN KEY (j54_orientacao) REFERENCES orientacao(j64_sequencial) MATCH FULL DEFERRABLE
    TABLE "tesinter" CONSTRAINT "tesinter_orientacao_fk" FOREIGN KEY (j39_orientacao) REFERENCES orientacao(j64_sequencial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao        | sigla |  dataincl  |         rotulo          
--------+------------------------------------------+-------------------------+-------+------------+-------------------------
   1712 | orientacao                               | Cadastro de Orientaçoes | j64   | 2007-03-07 | Cadastro de Orientaçoes

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao       |  rotulo   
--------+------------------------------------------+------------------------------------------+----------------------+-----------
   9971 | j64_descricao                            | varchar(20)                              | Descrição            | Descrição
   9970 | j64_sequencial                           | int4                                     | Código da orientação | Código

```

# Exemplo

`select * from orientacao limit 1`

```sql

-[ RECORD 1 ]--+------
j64_sequencial | 1
j64_descricao  | NORTE

```