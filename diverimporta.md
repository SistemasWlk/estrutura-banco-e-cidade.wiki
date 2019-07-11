# Estrutura

```sql

                  Table "diversos.diverimporta"
     Column      |     Type     | Collation | Nullable | Default 
-----------------+--------------+-----------+----------+---------
 dv11_sequencial | bigint       |           | not null | 0
 dv11_instit     | integer      |           | not null | 0
 dv11_id_usuario | integer      |           | not null | 0
 dv11_data       | date         |           | not null | 
 dv11_hora       | character(5) |           | not null | 
 dv11_tipo       | integer      |           |          | 0
 dv11_obs        | text         |           |          | 
Indexes:
    "diverimporta_sequ_pk" PRIMARY KEY, btree (dv11_sequencial)
    "diverimporta_id_usuario_in" btree (dv11_id_usuario)
    "diverimporta_instit_in" btree (dv11_instit)
Foreign-key constraints:
    "diverimporta_instit_fk" FOREIGN KEY (dv11_instit) REFERENCES db_config(codigo)
    "diverimporta_usuario_fk" FOREIGN KEY (dv11_id_usuario) REFERENCES db_usuarios(id_usuario)
Referenced by:
    TABLE "diverimportareg" CONSTRAINT "diverimportareg_diverimporta_fk" FOREIGN KEY (dv12_diverimporta) REFERENCES diverimporta(dv11_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                        descricao                        | sigla |  dataincl  |    rotulo    
--------+------------------------------------------+---------------------------------------------------------+-------+------------+--------------
   3293 | diverimporta                             | Registros da importação de divida de iptu para diversos | dv11  | 2012-01-19 | diverimporta

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |              descricao               |      rotulo      
--------+------------------------------------------+------------------------------------------+--------------------------------------+------------------
  18604 | dv11_sequencial                          | int8                                     | Sequencial do registro de importação | Código
  18609 | dv11_instit                              | int4                                     | Código da Instituição                | Cod. Instituição
  18605 | dv11_id_usuario                          | int4                                     | codigo do usuario                    | Cod. Usuário
  18606 | dv11_data                                | date                                     | Data de operação                     | Data Operação
  18607 | dv11_hora                                | char(5)                                  | Hora da operação                     | Hora
  18608 | dv11_tipo                                | int4                                     | Tipo de importação                   | Tipo
  19285 | dv11_obs                                 | text                                     | Observação                           | Observação

```

# Exemplo

`select * from diverimporta limit 1`

```sql

```