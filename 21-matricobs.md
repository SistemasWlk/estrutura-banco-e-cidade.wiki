# Estrutura

```sql

              Table "cadastro.matricobs"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 j26_matric | integer |           | not null | 0
 j26_obs    | text    |           |          | 
Indexes:
    "matricobs_matr_pk" PRIMARY KEY, btree (j26_matric)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |        descricao         | sigla |  dataincl  |          rotulo          
--------+------------------------------------------+--------------------------+-------+------------+--------------------------
   1111 | matricobs                                | Observações da matrícula | j26   | 2005-05-23 | Observações da matrícula

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                       descricao                                       |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------------------------------------------------------------------------+---------------------
   6795 | j26_matric                               | int4                                     | Codigo da matrícula do imovel para identificar o proprietário de um determinado lote. | Matrícula do Imóvel
   6796 | j26_obs                                  | text                                     | Observações da matricula                                                              | Observações

```

# Exemplo

`select * from matricobs limit 1`

```sql

-[ RECORD 1 ]----------------------
j26_matric | 144463
j26_obs    | PROC VIRTUAL 21622/14.

```