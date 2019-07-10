# Estrutura

```sql

                      Table "protocolo.cgmjuridico"
     Column     |         Type          | Collation | Nullable | Default 
----------------+-----------------------+-----------+----------+---------
 z08_sequencial | integer               |           | not null | 0
 z08_numcgm     | integer               |           | not null | 0
 z08_nire       | character varying(11) |           |          | 
Indexes:
    "cgmjuridico_sequ_pk" PRIMARY KEY, btree (z08_sequencial)
    "cgmjuridico_numcgm_in" btree (z08_numcgm)
Foreign-key constraints:
    "cgmjuridico_numcgm_fk" FOREIGN KEY (z08_numcgm) REFERENCES cgm(z01_numcgm)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |  descricao   | sigla |  dataincl  |    rotulo    
--------+------------------------------------------+--------------+-------+------------+--------------
   2940 | cgmjuridico                              | Cgm Jurídico | z08   | 2010-07-01 | Cgm Jurídico

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao     |   rotulo   
--------+------------------------------------------+------------------------------------------+-------------------+------------
  16717 | z08_sequencial                           | int4                                     | Código Sequencial | Código
  16719 | z08_numcgm                               | int4                                     | Código CGM        | Código CGM
  16720 | z08_nire                                 | varchar(11)                              | Nire              | Nire

```

# Exemplo

`select * from cgmjuridico limit 1`

```sql

-[ RECORD 1 ]--+-------
z08_sequencial | 1
z08_numcgm     | 213522
z08_nire       | 

```