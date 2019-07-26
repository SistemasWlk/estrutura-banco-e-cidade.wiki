# Estrutura

```sql

               Table "fiscal.aidofnumeracao"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 y115_numeracao | integer |           | not null | 0
Indexes:
    "aidofnumeracao_nume_pk" PRIMARY KEY, btree (y115_numeracao)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      |  dataincl  |       rotulo       
--------+------------------------------------------+---------------------+------------+--------------------
   3567 | aidofnumeracao                           | Numeração de notas. | 2013-05-07 | Numeração de Notas

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |          descricao           |  rotulo   
--------+------------------------------------------+------------------------------------------+------------------------------+-----------
  19917 | y115_numeracao                           | int4                                     | Numeração continua do AIDOF. | Numeração

```

# Exemplo

`select * from aidofnumeracao limit 1`

```sql

-[ RECORD 1 ]--+--
y115_numeracao | 1

```