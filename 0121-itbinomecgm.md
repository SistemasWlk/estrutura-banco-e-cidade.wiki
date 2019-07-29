# Estrutura

```sql

                  Table "itbi.itbinomecgm"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 it21_sequencial | integer |           | not null | 0
 it21_itbinome   | bigint  |           | not null | 0
 it21_numcgm     | integer |           | not null | 0
Indexes:
    "itbinomecgm_sequ_pk" PRIMARY KEY, btree (it21_sequencial)
    "itbinomecgm_numcgm_in" btree (it21_numcgm)
Foreign-key constraints:
    "itbinomecgm_itbinome_fk" FOREIGN KEY (it21_itbinome) REFERENCES itbinome(it03_seq) MATCH FULL DEFERRABLE
    "itbinomecgm_numcgm_fk" FOREIGN KEY (it21_numcgm) REFERENCES cgm(z01_numcgm) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |  descricao  |  dataincl  |   rotulo    
--------+------------------------------------------+-------------+------------+-------------
   1539 | itbinomecgm                              | itbinomecgm | 2006-06-13 | itbinomecgm

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                                     descricao                                     |   rotulo   
--------+------------------------------------------+------------------------------------------+-----------------------------------------------------------------------------------+------------
   8998 | it21_sequencial                          | int4                                     | Sequencial                                                                        | Sequencial
   8999 | it21_itbinome                            | int8                                     | Sequencia                                                                         | Sequencia
   9000 | it21_numcgm                              | int4                                     | Numero de Identificação do Contribuinte ou Empresa no Cadastro geral do Município | Numcgm

```

# Exemplo

`select * from itbinomecgm limit 1`

```sql

-[ RECORD 1 ]---+-------
it21_sequencial | 500000
it21_itbinome   | 500000
it21_numcgm     | 13068

```