# Estrutura

```sql

                   Table "fiscal.levusu"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 y61_codlev     | integer |           | not null | 0
 y61_id_usuario | integer |           | not null | 0
 y61_obs        | text    |           |          | 
Indexes:
    "levusu_codl_usua_pk" PRIMARY KEY, btree (y61_codlev, y61_id_usuario)
Foreign-key constraints:
    "levusu_codlev_fk" FOREIGN KEY (y61_codlev) REFERENCES levanta(y60_codlev) MATCH FULL DEFERRABLE
    "levusu_id_fk" FOREIGN KEY (y61_id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                   descricao                   |  dataincl  | rotulo 
--------+------------------------------------------+-----------------------------------------------+------------+--------
    710 | levusu                                   | nome dos fiscais que efetuaram o levantamento | 2004-07-19 | levusu

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------+------------------------
   5020 | y61_codlev                               | int4                                     | Código do Levantamento | Código do Levantamento
   5021 | y61_id_usuario                           | int4                                     | codigo do fisacal      | Cod. Fiscal
   5022 | y61_obs                                  | text                                     | Observação do Fiscal   | Observação do Fiscal

```

# Exemplo

`select * from levusu limit 1`

```sql

-[ RECORD 1 ]--+----
y61_codlev     | 27
y61_id_usuario | 277
y61_obs        | 

```