# Estrutura

```sql

           Table "configuracoes.db_sysarqcamp"
    Column    |  Type   | Collation | Nullable | Default 
--------------+---------+-----------+----------+---------
 codarq       | integer |           | not null | 0
 codcam       | integer |           | not null | 0
 seqarq       | integer |           | not null | 0
 codsequencia | integer |           |          | 0
Indexes:
    "db_sysarqcamp_codc_coda_seqa_pk" PRIMARY KEY, btree (codcam, codarq, seqarq)
    "db_sysarqcamp_codcam_in" btree (codcam)
Foreign-key constraints:
    "db_sysarqcamp_codarq_fk" FOREIGN KEY (codarq) REFERENCES db_sysarquivo(codarq) DEFERRABLE
    "db_sysarqcamp_codcam_fk" FOREIGN KEY (codcam) REFERENCES db_syscampo(codcam) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                                            descricao                                             |  dataincl  |      rotulo      
--------+------------------------------------------+--------------------------------------------------------------------------------------------------+------------+------------------
    141 | db_sysarqcamp                            | Este arquivo contém a identificacao da tabela e quais os campos que fazem parte da sua estrutura | 2003-01-01 | Campos e tabelas

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                       descricao                       |     rotulo     
--------+------------------------------------------+------------------------------------------+-------------------------------------------------------+----------------
    759 | codarq                                   | int4                                     | Código para identificar o arquivo de dados no sistema | Codigo Arquivo
    752 | codcam                                   | int4                                     | Código do campo para identificar na tabela            | Código
    783 | seqarq                                   | int4                                     | Sequencia do campo no arquivo                         | Sequencia
    766 | codsequencia                             | int4                                     | Código da Sequência                                   | Código

```

# Exemplo

`select * from db_sysarqcamp limit 1`

```sql

-[ RECORD 1 ]+--------
codarq       | 3010192
codcam       | 3009245
seqarq       | 1
codsequencia | 3000268

```