# Estrutura

```sql

                Table "issqn.issbairro"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 q13_inscr  | integer |           | not null | 0
 q13_bairro | integer |           |          | 0
Indexes:
    "issbairro_insc_pk" PRIMARY KEY, btree (q13_inscr)
    "issbairro_bairro_in" btree (q13_bairro)
Foreign-key constraints:
    "issbairro_bairro_fk" FOREIGN KEY (q13_bairro) REFERENCES bairro(j13_codi) MATCH FULL DEFERRABLE
    "issbairro_inscr_fk" FOREIGN KEY (q13_inscr) REFERENCES issbase(q02_inscr) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON issbairro FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |      descricao      | sigla |  dataincl  
--------+------------------------------------------+---------------------+-------+------------
     44 | issbairro                                | Bairro da inscricao | q13   | 2003-08-21

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |      descricao      |       rotulo        
--------+------------------------------------------+------------------------------------------+---------------------+---------------------
    281 | q13_inscr                                | int4                                     | inscricao           | inscricao
    282 | q13_bairro                               | int4                                     | bairro da inscricao | bairro da inscricao

```

# Exemplo

`select * from issbairro limit 1`

```sql

-[ RECORD 1 ]-----
q13_inscr  | 59463
q13_bairro | 48

```