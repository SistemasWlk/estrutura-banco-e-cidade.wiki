# Estrutura

```sql

                     Table "arrecadacao.histocorrencia"
      Column       |          Type          | Collation | Nullable | Default 
-------------------+------------------------+-----------+----------+---------
 ar23_sequencial   | integer                |           | not null | 0
 ar23_id_usuario   | integer                |           |          | 0
 ar23_instit       | integer                |           |          | 0
 ar23_modulo       | integer                |           |          | 0
 ar23_id_itensmenu | integer                |           |          | 0
 ar23_data         | date                   |           |          | 
 ar23_hora         | character varying(5)   |           |          | 
 ar23_tipo         | integer                |           |          | 0
 ar23_descricao    | character varying(100) |           |          | 
 ar23_ocorrencia   | text                   |           |          | 
Indexes:
    "histocorrencia_sequ_pk" PRIMARY KEY, btree (ar23_sequencial)
    "histocorrencia_ar23_data_in" btree (ar23_data)
    "histocorrencia_db_config_in" btree (ar23_instit)
    "histocorrencia_db_itensmenu_in" btree (ar23_id_itensmenu)
    "histocorrencia_db_modulos_in" btree (ar23_modulo)
    "histocorrencia_db_usuarios_in" btree (ar23_id_usuario)
Foreign-key constraints:
    "histocorrencia_instit_fk" FOREIGN KEY (ar23_instit) REFERENCES db_config(codigo)
    "histocorrencia_itensmenu_fk" FOREIGN KEY (ar23_id_itensmenu) REFERENCES db_itensmenu(id_item)
    "histocorrencia_modulo_fk" FOREIGN KEY (ar23_modulo) REFERENCES db_modulos(id_item)
    "histocorrencia_usuario_fk" FOREIGN KEY (ar23_id_usuario) REFERENCES db_usuarios(id_usuario)
Referenced by:
    TABLE "histocorrenciacgm" CONSTRAINT "histocorrenciacgm_histocorrencia_fk" FOREIGN KEY (ar24_histocorrencia) REFERENCES histocorrencia(ar23_sequencial)
    TABLE "histocorrenciainscr" CONSTRAINT "histocorrenciainscr_histocorrencia_fk" FOREIGN KEY (ar26_histocorrencia) REFERENCES histocorrencia(ar23_sequencial)
    TABLE "histocorrenciamatric" CONSTRAINT "histocorrenciamatric_histocorrencia_fk" FOREIGN KEY (ar25_histocorrencia) REFERENCES histocorrencia(ar23_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |           descricao           | sigla |  dataincl  |     rotulo     
--------+------------------------------------------+-------------------------------+-------+------------+----------------
   2651 | histocorrencia                           | Hist&#341;ocio de ocorrências | ar23  | 2009-12-02 | histocorrencia

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |             descricao             |         rotulo          
--------+------------------------------------------+------------------------------------------+-----------------------------------+-------------------------
  15074 | ar23_sequencial                          | int4                                     | Código do historico de ocorrencia | Código Histórico
  15075 | ar23_id_usuario                          | int4                                     | codigo do usuario                 | Cod. Usuário
  15079 | ar23_instit                              | int4                                     | Código da Instituição             | Cod. Instituição
  15086 | ar23_modulo                              | int4                                     | Código do módulo                  | Codigo do Módulo
  15087 | ar23_id_itensmenu                        | int4                                     | código que identifica o ítem      | Código do ítem
  15088 | ar23_data                                | date                                     | Data da ocorrencia                | Data
  15089 | ar23_hora                                | varchar(5)                               | Hora da ocorrência                | Hora
  15090 | ar23_tipo                                | int4                                     | Tipo de registro                  | Tipo Registro
  15091 | ar23_descricao                           | varchar(100)                             | Descrição da ocorrencia           | Descrição da Ocorrência
  15092 | ar23_ocorrencia                          | text                                     | Ocorrência                        | Ocorrência

```

# Exemplo

`select * from histocorrencia limit 1`

```sql

-[ RECORD 1 ]-----+----------------------------------
ar23_sequencial   | 1
ar23_id_usuario   | 1
ar23_instit       | 1
ar23_modulo       | 1985522
ar23_id_itensmenu | 7929
ar23_data         | 2000-06-01
ar23_hora         | 10:52
ar23_tipo         | 2
ar23_descricao    | migracao SITM - operador: MIGRADO
ar23_ocorrencia   | ACERTO COD. LOG.

```