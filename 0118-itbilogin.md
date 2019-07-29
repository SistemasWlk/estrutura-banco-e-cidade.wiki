# Estrutura

```sql

                   Table "itbi.itbilogin"
     Column      |  Type   | Collation | Nullable | Default 
-----------------+---------+-----------+----------+---------
 it13_guia       | bigint  |           | not null | 0
 it13_id_usuario | integer |           | not null | 0
Indexes:
    "itbilogin_guia_pk" PRIMARY KEY, btree (it13_guia)
Foreign-key constraints:
    "itbilogin_guia_fk" FOREIGN KEY (it13_guia) REFERENCES itbi(it01_guia) MATCH FULL DEFERRABLE
    "itbilogin_id_fk" FOREIGN KEY (it13_id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |    descricao    |  dataincl  |     rotulo      
--------+------------------------------------------+-----------------+------------+-----------------
    804 | itbilogin                                | Usuário da guia | 2004-10-11 | Usuário da guia

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |       descricao        |         rotulo         
--------+------------------------------------------+------------------------------------------+------------------------+------------------------
   5427 | it13_guia                                | int8                                     | Número da guia de ITBI | Número da guia de ITBI
   5428 | it13_id_usuario                          | int4                                     | codigo do usuario      | Cod. Usuário

```

# Exemplo

`select * from itbilogin limit 1`

```sql

-[ RECORD 1 ]---+-------
it13_guia       | 538415
it13_id_usuario | 155

```