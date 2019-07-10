# Estrutura

```sql

                          Table "caixa.cancdebitos"
       Column        |         Type          | Collation | Nullable | Default 
---------------------+-----------------------+-----------+----------+---------
 k20_codigo          | bigint                |           | not null | 0
 k20_descr           | character varying(50) |           |          | 
 k20_hora            | character varying(5)  |           |          | 
 k20_data            | date                  |           |          | 
 k20_usuario         | integer               |           | not null | 0
 k20_instit          | integer               |           | not null | 
 k20_cancdebitostipo | integer               |           | not null | 1
Indexes:
    "cancdebitos_codi_pk" PRIMARY KEY, btree (k20_codigo)
    "cancdebitos_instit_in" btree (k20_instit)
Foreign-key constraints:
    "cancdebitos_cancdebitostipo_fk" FOREIGN KEY (k20_cancdebitostipo) REFERENCES cancdebitostipo(k73_sequencial) MATCH FULL DEFERRABLE
    "cancdebitos_instit_fk" FOREIGN KEY (k20_instit) REFERENCES db_config(codigo) MATCH FULL DEFERRABLE
    "cancdebitos_usuario_fk" FOREIGN KEY (k20_usuario) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Referenced by:
    TABLE "cancdebitosconcarpeculiar" CONSTRAINT "cancdebitosconcarpeculiar_cancdebitos_fk" FOREIGN KEY (k72_cancdebitos) REFERENCES cancdebitos(k20_codigo) MATCH FULL DEFERRABLE
    TABLE "cancdebitosissplan" CONSTRAINT "cancdebitosissplan_cancdebitos_fk" FOREIGN KEY (q78_cancdebitos) REFERENCES cancdebitos(k20_codigo) DEFERRABLE
    TABLE "cancdebitosprot" CONSTRAINT "cancdebitosprot_cancdebitos_fk" FOREIGN KEY (k25_cancdebitos) REFERENCES cancdebitos(k20_codigo) MATCH FULL DEFERRABLE
    TABLE "cancdebitosreg" CONSTRAINT "cancdebitosreg_codigo_fk" FOREIGN KEY (k21_codigo) REFERENCES cancdebitos(k20_codigo) MATCH FULL DEFERRABLE
    TABLE "cancdebitossusp" CONSTRAINT "cancdebitossusp_cancdebitos_fk" FOREIGN KEY (ar21_cancdebitos) REFERENCES cancdebitos(k20_codigo) DEFERRABLE
Triggers:
    tg_cancdebitos_inc BEFORE INSERT ON cancdebitos FOR EACH ROW EXECUTE PROCEDURE fc_cancdebitos_inc()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |     descricao      | sigla |  dataincl  |       rotulo       
--------+------------------------------------------+--------------------+-------+------------+--------------------
   1217 | cancdebitos                              | Debitos a cancelar | k20   | 2005-08-28 | Debitos a cancelar

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |             descricao              |               rotulo               
--------+------------------------------------------+------------------------------------------+------------------------------------+------------------------------------
   7326 | k20_codigo                               | int8                                     | Código                             | Código
  11749 | k20_cancdebitostipo                      | int4                                     | Tipo da cancdebitos tipo           | Tipo
  10680 | k20_instit                               | int4                                     | Código instituição                 | Cód. Instituição
   7763 | k20_descr                                | varchar(50)                              | Descrição resumida do cancelamento | Descrição resumida do cancelamento
   7328 | k20_hora                                 | varchar(5)                               | Hora                               | Hora
   7327 | k20_data                                 | date                                     | Data                               | Data
   7329 | k20_usuario                              | int4                                     | codigo do usuario                  | Cod. Usuário

```

# Exemplo

`select * from cancdebitos limit 1`

```sql

-[ RECORD 1 ]-------+----------------------------------
k20_codigo          | 1
k20_descr           | MIGRACAO SITM - STATUS DESATIVADO
k20_hora            | 00:00
k20_data            | 2011-08-28
k20_usuario         | 1
k20_instit          | 1
k20_cancdebitostipo | 1

```