# Estrutura

```sql

                Table "cadastro.iptunumpold"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 j130_sequencial | integer |           | not null | 0
 j130_anousu     | integer |           | not null | 0
 j130_matric     | integer |           | not null | 0
 j130_numpre     | integer |           |          | 0
Indexes:
    "iptunumpold_sequ_pk" PRIMARY KEY, btree (j130_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |   descricao   | sigla |  dataincl  |   rotulo    
--------+------------------------------------------+---------------+-------+------------+-------------
   3177 | iptunumpold                              | iptunumpold\r+| j130  | 2011-04-20 | iptunumpold
        |                                          |               |       |            | 

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |  descricao   |   rotulo   
--------+------------------------------------------+------------------------------------------+--------------+------------
  17980 | j130_anousu                              | int4                                     | Exercício\r +| Exercício
        |                                          |                                          |              | 
  17981 | j130_matric                              | int4                                     | Matrícula\r +| Matrícula
        |                                          |                                          |              | 
  17982 | j130_numpre                              | int4                                     | Numpre\r    +| Numpre
        |                                          |                                          |              | 
  17979 | j130_sequencial                          | int4                                     | Sequencial\r+| Sequencial
        |                                          |                                          |              | 

```

# Exemplo

`select * from iptunumpold limit 1`

```sql

-[ RECORD 1 ]---+--------
j130_sequencial | 1
j130_anousu     | 2011
j130_matric     | 94754
j130_numpre     | 6609569

```