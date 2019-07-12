# Estrutura

```sql

                        Table "caixa.cancdebitosproc"
       Column        |         Type         | Collation | Nullable | Default 
---------------------+----------------------+-----------+----------+---------
 k23_codigo          | bigint               |           | not null | 0
 k23_data            | date                 |           |          | 
 k23_hora            | character varying(5) |           |          | 
 k23_usuario         | integer              |           | not null | 0
 k23_obs             | text                 |           |          | 
 k23_cancdebitostipo | integer              |           | not null | 1
Indexes:
    "cancdebitosproc_codi_pk" PRIMARY KEY, btree (k23_codigo)
Foreign-key constraints:
    "cancdebitosproc_cancdebitostipo_fk" FOREIGN KEY (k23_cancdebitostipo) REFERENCES cancdebitostipo(k73_sequencial) MATCH FULL DEFERRABLE
    "cancdebitosproc_usuario_fk" FOREIGN KEY (k23_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "cancdebitosprocconcarpeculiar" CONSTRAINT "cancdebitosprocconcarpeculiar_cancdebitosproc_fk" FOREIGN KEY (k74_cancdebitosproc) REFERENCES cancdebitosproc(k23_codigo) MATCH FULL DEFERRABLE
    TABLE "cancdebitosprocreg" CONSTRAINT "cancdebitosprocreg_codigo_fk" FOREIGN KEY (k24_codigo) REFERENCES cancdebitosproc(k23_codigo) MATCH FULL DEFERRABLE

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao               | sigla |  dataincl  |                rotulo                
--------+------------------------------------------+--------------------------------------+-------+------------+--------------------------------------
   1233 | cancdebitosproc                          | Processamento dos Debitos Cancelados | k23   | 2005-09-08 | Processamento dos Debitos Cancelados

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |        descricao        |    rotulo    
--------+------------------------------------------+------------------------------------------+-------------------------+--------------
   7405 | k23_codigo                               | int8                                     | Código                  | Código
   7406 | k23_data                                 | date                                     | Data                    | Data
   7407 | k23_hora                                 | varchar(5)                               | Hora                    | Hora
   7408 | k23_usuario                              | int4                                     | codigo do usuario       | Cod. Usuário
   7409 | k23_obs                                  | text                                     | Observação              | Observação
  11750 | k23_cancdebitostipo                      | int4                                     | Tipo da cancdebitostipo | Tipo

```

# Exemplo

`select * from cancdebitosproc limit 1`

```sql

-[ RECORD 1 ]-------+----------------------------------
k23_codigo          | 1
k23_data            | 2011-08-28
k23_hora            | 00:00
k23_usuario         | 1
k23_obs             | MIGRACAO SITM - STATUS DESATIVADO
k23_cancdebitostipo | 1

```