# Estrutura

```sql

                  Table "itbi.itbinumpre"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 it15_guia       | bigint  |           | not null | 0
 it15_numpre     | bigint  |           |          | 0
 it15_sequencial | bigint  |           | not null | 0
 it15_ultimaguia | boolean |           |          | false
Indexes:
    "itbinumpre_seq_pk" PRIMARY KEY, btree (it15_sequencial)
    "itbi_numpre_guia_in" btree (it15_guia)
Foreign-key constraints:
    "itbinumpre_guia_fk" FOREIGN KEY (it15_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |       descricao        |  dataincl  |         rotulo         
--------+------------------------------------------+------------------------+------------+------------------------
    882 | itbinumpre                               | Numpre da guia de itbi | 2004-10-14 | Numpre da guia de itbi

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------+------------------------
   5566 | it15_guia                                | int8                                     | Número da guia de ITBI | Número da guia de ITBI
   5567 | it15_numpre                              | int8                                     | Numpre da guia de itbi | Numpre da guia de itbi
  18285 | it15_ultimaguia                          | bool                                     | Ultima Guia Emitida    | Ultima Guia Emitida
  18284 | it15_sequencial                          | int8                                     | Sequencial da Tabela   | Sequencial da Tabela

```

# Exemplo

`select * from ibinumpre limit 1`

```sql

-[ RECORD 1 ]---+--------
it15_guia       | 538415
it15_numpre     | 1222592
it15_sequencial | 1
it15_ultimaguia | t

```