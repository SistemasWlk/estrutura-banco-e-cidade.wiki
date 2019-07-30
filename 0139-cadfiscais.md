# Estrutura

```sql

               Table "fiscal.cadfiscais"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 id_usuario | integer |           | not null | 0
Indexes:
    "cadfiscais_usua_pk" PRIMARY KEY, btree (id_usuario)
Foreign-key constraints:
    "cadfiscais_usuario_fk" FOREIGN KEY (id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "procfiscalfiscais" CONSTRAINT "procfiscalfiscais_cadfiscais_fk" FOREIGN KEY (y106_cadfiscais) REFERENCES cadfiscais(id_usuario) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao               |  dataincl  |  rotulo  
--------+------------------------------------------+--------------------------------------+------------+----------
    680 | cadfiscais                               | numero do id que identifica o fiscal | 2004-07-19 | cadfisca

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao     |      rotulo       
--------+------------------------------------------+------------------------------------------+-------------------+-------------------
    568 | id_usuario                               | int4                                     | Código do Usuário | Código do Usuário

```

# Exemplo

`select * from cadfiscais limit 1`

```sql

-[ RECORD 1 ]---
id_usuario | 224

```