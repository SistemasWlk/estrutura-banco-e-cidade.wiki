# Estrutura

```sql

                  Table "fiscal.autousu"
     Column     |  Type   | Collation | Nullable | Default 
----------------+---------+-----------+----------+---------
 y56_codauto    | integer |           | not null | 0
 y56_id_usuario | integer |           | not null | 0
 y56_obs        | text    |           |          | 
Indexes:
    "autousu_coda_usua_pk" PRIMARY KEY, btree (y56_codauto, y56_id_usuario)
Foreign-key constraints:
    "autousu_codauto_fk" FOREIGN KEY (y56_codauto) REFERENCES auto(y50_codauto) MATCH FULL DEFERRABLE
    "autousu_id_fk" FOREIGN KEY (y56_id_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                     descricao                     |  dataincl  | rotulo  
--------+------------------------------------------+---------------------------------------------------+------------+---------
    706 | autousu                                  | código dos fiscais que geraram o auto de infração | 2004-07-19 | autousu

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |         descricao          |           rotulo           
--------+------------------------------------------+------------------------------------------+----------------------------+----------------------------
   5005 | y56_codauto                              | int4                                     | Código do Auto de Infração | Código do Auto de Infração
   5006 | y56_id_usuario                           | int4                                     | codigo do usuario          | Cod. Usuário
   5007 | y56_obs                                  | text                                     | Observação do Fiscal       | Observação do Fiscal

```

# Exemplo

`select * from autousu limit 1`

```sql

-[ RECORD 1 ]--+----
y56_codauto    | 2
y56_id_usuario | 277
y56_obs        | 

```