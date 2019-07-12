# Estrutura

```sql

            Table "juridico.processoforoinicial"
      Column      |  Type   | Collation | Nullable | Default 
------------------+---------+-----------+----------+---------
 v71_sequencial   | integer |           | not null | 0
 v71_id_usuario   | integer |           | not null | 0
 v71_inicial      | integer |           | not null | 0
 v71_processoforo | integer |           | not null | 0
 v71_data         | date    |           | not null | 
 v71_anulado      | boolean |           | not null | false
Indexes:
    "processoforoinicial_sequ_pk" PRIMARY KEY, btree (v71_sequencial)
    "processoforoinicial_id_usuario_in" btree (v71_id_usuario)
    "processoforoinicial_inicial_in" btree (v71_inicial)
    "processoforoinicial_processoforo_in" btree (v71_processoforo)
Foreign-key constraints:
    "processoforoinicial_inicial_fk" FOREIGN KEY (v71_inicial) REFERENCES inicial(v50_inicial)
    "processoforoinicial_processoforo_fk" FOREIGN KEY (v71_processoforo) REFERENCES processoforo(v70_sequencial)
    "processoforoinicial_usuario_fk" FOREIGN KEY (v71_id_usuario) REFERENCES db_usuarios(id_usuario)

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      | sigla |  dataincl  |       rotulo        
--------+------------------------------------------+---------------------+-------+------------+---------------------
   3070 | processoforoinicial                      | processoforoinicial | v71   | 2010-09-21 | processoforoinicial

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |     descricao     |       rotulo        
--------+------------------------------------------+------------------------------------------+-------------------+---------------------
  17350 | v71_id_usuario                           | int4                                     | Id usuário        | Id usuário
  17351 | v71_inicial                              | int4                                     | Inicial           | Inicial
  17352 | v71_processoforo                         | int4                                     | Processo foro     | Processo do Sistema
  17353 | v71_data                                 | date                                     | Data              | Data
  17354 | v71_anulado                              | bool                                     | Anulado           | Anulado
  17349 | v71_sequencial                           | int4                                     | Código Sequencial | Código Sequencial

```

# Exemplo

`select * from processoforoinicial limit 1`

```sql

-[ RECORD 1 ]----+-----------
v71_sequencial   | 486394
v71_id_usuario   | 318
v71_inicial      | 130174
v71_processoforo | 129008
v71_data         | 2012-01-18
v71_anulado      | f

```