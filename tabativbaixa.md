# Estrutura

```sql

                      Table "issqn.tabativbaixa"
    Column    |         Type         | Collation | Nullable | Default 
--------------+----------------------+-----------+----------+---------
 q11_inscr    | integer              |           | not null | 0
 q11_seq      | integer              |           | not null | 0
 q11_processo | integer              |           |          | 0
 q11_oficio   | boolean              |           |          | false
 q11_obs      | text                 |           |          | 
 q11_login    | integer              |           | not null | 0
 q11_data     | date                 |           |          | 
 q11_hora     | character varying(5) |           |          | 
 q11_numero   | character varying    |           |          | 
Indexes:
    "tabativbaixa_insc_seq_pk" PRIMARY KEY, btree (q11_inscr, q11_seq)
Foreign-key constraints:
    "tabativbaixa_inscr_seq_fk" FOREIGN KEY (q11_inscr, q11_seq) REFERENCES tabativ(q07_inscr, q07_seq) MATCH FULL DEFERRABLE
    "tabativbaixa_login_fk" FOREIGN KEY (q11_login) REFERENCES db_usuarios(id_usuario) MATCH FULL DEFERRABLE
Triggers:
    tg_atualiza_issbaseintegracaoexterna AFTER INSERT OR DELETE OR UPDATE ON tabativbaixa FOR EACH ROW EXECUTE PROCEDURE fc_issqn_atualiza_issbaseintegracaoexterna()

```

# Dados sobre Estrutura

## Tabela

```sql

 codarq |                 nomearq                  |                  descricao                  | sigla |  dataincl  |    rotulo    
--------+------------------------------------------+---------------------------------------------+-------+------------+--------------
    390 | tabativbaixa                             | controle das baixas das atividades de issqn | q11   | 2004-01-30 | tabativbaixa

```

## Campos

```sql

 codcam |                 nomecam                  |                 conteudo                 |            descricao            |        rotulo         
--------+------------------------------------------+------------------------------------------+---------------------------------+-----------------------
    298 | q11_inscr                                | int4                                     | inscricao                       | inscricao
    299 | q11_seq                                  | int4                                     | sequencia                       | sequencia
   2408 | q11_processo                             | int4                                     | Número do processo do protocolo | Processo do protocolo
   2409 | q11_oficio                               | bool                                     | se baixa por oficio ou normal   | Tipo de baixa
   6849 | q11_obs                                  | text                                     | Observação                      | Observação
   6850 | q11_login                                | int4                                     | codigo do usuario               | Cod. Usuário
   6851 | q11_data                                 | date                                     | Data                            | Data
   6852 | q11_hora                                 | char(5)                                  | Hora                            | Hora
  12477 | q11_numero                               | varchar(10)                              | q11_numero                      | q11_numero

```

# Exemplo

`select * from tabativbaixa limit 1`

```sql

-[ RECORD 1 ]+-----------
q11_inscr    | 40005
q11_seq      | 1
q11_processo | 1
q11_oficio   | f
q11_obs      | migracao
q11_login    | 1
q11_data     | 2011-02-07
q11_hora     | 00:00
q11_numero   | 

```