# Estrutura

```sql

               Table "issqn.ativprinc"
  Column   |  Type   | Collation | Nullable | Default 
-----------+---------+-----------+----------+---------
 q88_inscr | integer |           | not null | 0
 q88_seq   | integer |           |          | 0
Indexes:
    "ativprinc_insc_pk" PRIMARY KEY, btree (q88_inscr)
Foreign-key constraints:
    "ativprinc_inscr_seq_fk" FOREIGN KEY (q88_inscr, q88_seq) REFERENCES tabativ(q07_inscr, q07_seq) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON ativprinc FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |              descricao              | sigla |  dataincl  
--------+------------------------------------------+-------------------------------------+-------+------------
     49 | ativprinc                                | atividade principal da inscricao.\r+| q88   | 2003-08-21
        |                                          | guarda a sequencia do tabativ.      |       | 

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao       |  rotulo   
--------+------------------------------------------+------------------------------------------+----------------------+-----------
    246 | q88_inscr                                | int4                                     | Atividade principal  | Principal
    247 | q88_seq                                  | int4                                     | sequencia do tabativ | sequencia

```

# Exemplo

`select * from ativprinc limit 1`

```sql

-[ RECORD 1 ]----
q88_inscr | 40932
q88_seq   | 1

```