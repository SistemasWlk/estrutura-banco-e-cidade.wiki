# Estrutura

```sql

               Table "juridico.inicialmov"
    Column    |  Type   | Collation | Nullable | Default 
--------------+---------+-----------+----------+---------
 v56_codmov   | integer |           | not null | 0
 v56_inicial  | integer |           | not null | 0
 v56_codsit   | integer |           | not null | 0
 v56_obs      | text    |           |          | 
 v56_data     | date    |           |          | 
 v56_id_login | integer |           | not null | 0
Indexes:
    "inicialmov_codm_pk" PRIMARY KEY, btree (v56_codmov)
    "inicialmov_inicial_in" btree (v56_inicial)
Foreign-key constraints:
    "inicialmov_codsit_fk" FOREIGN KEY (v56_codsit) REFERENCES situacao(v52_codsit) MATCH FULL DEFERRABLE
    "inicialmov_id_fk" FOREIGN KEY (v56_id_login) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
    "inicialmov_inicial_fk" FOREIGN KEY (v56_inicial) REFERENCES inicial(v50_inicial) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao               | sigla |  dataincl  |         rotulo          
--------+------------------------------------------+--------------------------------------+-------+------------+-------------------------
    420 | inicialmov                               | Controle da movimentação da inicial. | v56   | 2005-05-25 | Movimentação da inicial

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |           descricao            |     rotulo     
--------+------------------------------------------+------------------------------------------+--------------------------------+----------------
   2565 | v56_codmov                               | int4                                     | Código do Movimento da inicial | Movimento
   2571 | v56_inicial                              | int4                                     | Número da inicial              | Inicial Numero
   2572 | v56_codsit                               | int4                                     | Código da situação             | Situação
   2573 | v56_obs                                  | text                                     | Observação da movimentação     | Observações
   1866 | v56_data                                 | date                                     | data                           | Data
   2575 | v56_id_login                             | int4                                     | Código do usuário              | Usuário

```

# Exemplo

`select * from inicialmov limit 1`

```sql

-[ RECORD 1 ]+-----------
v56_codmov   | 1
v56_inicial  | 1
v56_codsit   | 1
v56_obs      | 
v56_data     | 2008-07-23
v56_id_login | 1

```