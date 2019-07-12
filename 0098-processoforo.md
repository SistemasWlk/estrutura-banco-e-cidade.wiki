# Estrutura

```sql

                        Table "juridico.processoforo"
       Column        |         Type          | Collation | Nullable | Default 
---------------------+-----------------------+-----------+----------+---------
 v70_sequencial      | integer               |           | not null | 0
 v70_codforo         | character varying(30) |           | not null | 
 v70_processoforomov | integer               |           |          | 0
 v70_id_usuario      | integer               |           | not null | 0
 v70_vara            | integer               |           | not null | 0
 v70_data            | date                  |           | not null | 
 v70_valorinicial    | numeric               |           |          | 0
 v70_observacao      | text                  |           |          | 
 v70_anulado         | boolean               |           | not null | false
 v70_instit          | integer               |           |          | 
 v70_cartorio        | integer               |           |          | 
Indexes:
    "processoforo_sequ_pk" PRIMARY KEY, btree (v70_sequencial)
    "processoforo_id_usuario_in" btree (v70_id_usuario)
    "processoforo_instit_in" btree (v70_instit)
    "processoforo_processoforomov_in" btree (v70_processoforomov)
    "processoforo_v70_codforo_in" btree (v70_codforo)
    "processoforo_vara_in" btree (v70_vara)
Foreign-key constraints:
    "processoforo_instit_fk" FOREIGN KEY (v70_instit) REFERENCES db_config(codigo)
    "processoforo_processoforomov_fk" FOREIGN KEY (v70_processoforomov) REFERENCES processoforomov(v73_sequencial)
    "processoforo_usuario_fk" FOREIGN KEY (v70_id_usuario) REFERENCES db_usuarios(id_usuario)
    "processoforo_vara_fk" FOREIGN KEY (v70_vara) REFERENCES vara(v53_codvara)
Referenced by:
    TABLE "processoforocodforoant" CONSTRAINT "processoforocodforoant_processoforo_fk" FOREIGN KEY (v85_processoforo) REFERENCES processoforo(v70_sequencial)
    TABLE "processoforoinicial" CONSTRAINT "processoforoinicial_processoforo_fk" FOREIGN KEY (v71_processoforo) REFERENCES processoforo(v70_sequencial)
    TABLE "processoforomov" CONSTRAINT "processoforomov_processoforo_fk" FOREIGN KEY (v73_processoforo) REFERENCES processoforo(v70_sequencial)
    TABLE "processoforonumcgm" CONSTRAINT "processoforonumcgm_seqprocforo_fk" FOREIGN KEY (v75_seqprocforo) REFERENCES processoforo(v70_sequencial)
    TABLE "processoforopartilha" CONSTRAINT "processoforopartilha_processoforo_fk" FOREIGN KEY (v76_processoforo) REFERENCES processoforo(v70_sequencial)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |  descricao   | sigla |  dataincl  |    rotulo    
--------+------------------------------------------+--------------+-------+------------+--------------
   3069 | processoforo                             | processoforo | v70   | 2010-09-21 | processoforo

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |                   descricao                    |        rotulo         
--------+------------------------------------------+------------------------------------------+------------------------------------------------+-----------------------
  17343 | v70_sequencial                           | int4                                     | Seqüencial do processo do foro                 | Sequencial
  17367 | v70_codforo                              | varchar(30)                              | Código Processo Foro                           | Código Processo Foro
  17344 | v70_processoforomov                      | int4                                     | Movimentação do processo do foro               | Movimentação
  17345 | v70_id_usuario                           | int4                                     | Id usuário                                     | Id usuário
  17346 | v70_vara                                 | int4                                     | Vara                                           | Vara
  17347 | v70_data                                 | date                                     | Data                                           | Data
  17436 | v70_valorinicial                         | float4                                   | Valor Inicial da Ação                          | Valor Inicial da Ação
  17437 | v70_observacao                           | text                                     | Observação                                     | Observação
  17348 | v70_anulado                              | bool                                     | Anulado                                        | Anulado
  17812 | v70_instit                               | int4                                     | Instituição                                    | Instituição
  18155 | v70_cartorio                             | int4                                     | Código do cartório responsável pelo processo\r+| Cartório
        |                                          |                                          |                                                | 

```

# Exemplo

`select * from processoforo limit 1`

```sql

-[ RECORD 1 ]-------+---------------
v70_sequencial      | 129000
v70_codforo         | 20020310164762
v70_processoforomov | 
v70_id_usuario      | 1
v70_vara            | 2
v70_data            | 2011-11-25
v70_valorinicial    | 
v70_observacao      | 
v70_anulado         | f
v70_instit          | 1
v70_cartorio        | 430010

```